# Querying Leaderboards Through the HTTP RPC API

This guide explains how to call the Nakama HTTP RPC API to retrieve leaderboard data without the gRPC gateway or client SDKs. It focuses on the two server-side RPC handlers implemented in `server/evr_runtime_rpc_leaderboard.go`:

- `leaderboardrecordslist` for straight pagination from the top of a board
- `leaderboardhaystack` for fetching records around a specific owner ("haystack" view)

Both RPCs are available over HTTP via the `/v2/rpc/{id}` endpoint.

## Endpoint and Authentication

- **URL format:** `POST https://<host>:<port>/v2/rpc/<rpc_id>` (the handler also accepts `GET` but `POST` is recommended for JSON payloads)
- **Authentication:** Supply the configured HTTP key via `?http_key=<key>` or the `Authorization: Basic <base64(key:)>` header. A valid user session token (`Authorization: Bearer <token>`) may also be used.
- **Payload handling:** By default the HTTP handler mimics the gRPC gateway and expects the request body to be a JSON string literal (e.g. `"{...}"`). Add `?unwrap` to send raw JSON and receive the raw payload back.

Example `curl` call using the HTTP key and `unwrap`:

```bash
curl -X POST "https://localhost:7350/v2/rpc/leaderboardrecordslist?http_key=defaulthttpkey&unwrap" \
  -H "Content-Type: application/json" \
  -d '{
        "leaderboard_id": "guild123:Arena:skill_mu:alltime",
        "limit": 10
      }'
```

All responses use standard HTTP status codes. On success you receive either `{ "payload": "..." }` (default) or the raw JSON body if `unwrap` is present.

## `leaderboardrecordslist`

Use this RPC to page through a leaderboard from the top. Request fields mirror the `LeaderboardRecordsListRequest` struct:

| Field | Type | Description |
| --- | --- | --- |
| `leaderboard_id` | string | Full board ID. Takes precedence over the derived fields below. |
| `guild_id` | string | (Optional) Discord guild identifier. Converted to a Nakama `group_id`. |
| `group_id` | string | (Optional) Explicit group identifier used to build the board ID. Required if `leaderboard_id` is not provided. |
| `game_mode` | string | Symbol from `evr.Symbol` used in the board ID (examples: `Arena`, `CombatPublic`). |
| `stat_name` | string | Statistic name component within the board ID. |
| `reset_schedule` | string | `daily`, `weekly`, or `alltime`. Defaults to `alltime`. |
| `from_rank` | int64 | Convenience rank to skip directly to a page. Automatically converted into a cursor. |
| `limit` | int | Number of rows to return (1-100, default 25). |
| `cursor` | string | Pagination cursor from a previous response. Ignored if `from_rank` is set. |

### Request example

```json
{
  "group_id": "guild123",
  "game_mode": "Arena",
  "stat_name": "skill_mu",
  "reset_schedule": "alltime",
  "limit": 5
}
```

### Response shape

```json
{
  "leaderboard_id": "guild123:Arena:skill_mu:alltime",
  "prev_cursor": "",
  "next_cursor": "eyJzY29yZSI6MTAwMDAwMDAwMDAwMDMsInN1YnNjb3JlIjowLCJvZmZzZXQiOjV9",
  "records": [
    {
      "owner_id": "9f7c...",
      "username": "player_one",
      "rank": 1,
      "score": 1000000000000003,
      "subscore": 250000000,
      "num_score": 12,
      "create_time": "2024-11-15T10:12:00Z",
      "update_time": "2024-11-22T09:01:00Z",
      "metadata": {"guild_tag": "XYZ"}
    }
  ]
}
```

The handler flattens `api.LeaderboardRecord` values, clears `leaderboard_id` inside each record, and echoes `metadata` as raw JSON. Use `next_cursor`/`prev_cursor` verbatim to traverse pages. If you included `from_rank`, the handler internally calls `nk.LeaderboardRecordsListCursorFromRank` to create the starting cursor.

## `leaderboardhaystack`

Use this RPC to retrieve a narrow window of records centered around a specific owner. It wraps `nk.LeaderboardRecordsHaystack` and requires an `owner_id` (or an indirect `owner_discord_id`).

| Field | Type | Description |
| --- | --- | --- |
| `owner_id` | string | Nakama user ID to anchor the haystack query. Required unless `owner_discord_id` is set. |
| `owner_discord_id` | string | Discord identifier that will be resolved into `owner_id`. |
| `leaderboard_id` | string | Optional explicit board ID. When omitted the following fields build it. |
| `guild_id` | string | Discord guild → `group_id` shortcut. |
| `group_id` | string | Required if `leaderboard_id` is not provided. |
| `game_mode` | string | Required when deriving the board ID. Defaults to `Arena` if omitted. |
| `stat_name` | string | Statistic name inside the board ID. |
| `reset_schedule` | string | `daily`, `weekly`, or `alltime` (default). |
| `limit` | int | Window size (1-100, default 10). |
| `cursor` | string | Use cursors from previous responses for pagination. |

### Request example

```json
{
  "owner_id": "a4f1...",
  "group_id": "guild123",
  "game_mode": "Arena",
  "stat_name": "skill_mu",
  "limit": 7
}
```

### Response shape

```json
{
  "prev_cursor": "",
  "next_cursor": "eyJzY29yZSI6OTk5OTk5OTk5OTk5OTksInN1YnNjb3JlIjowLCJvZmZzZXQiOjV9",
  "rank_count": 12450,
  "owner_records": [
    {
      "owner_id": "a4f1...",
      "display_name": "player_anchor",
      "rank": 523,
      "score": 999999999999999,
      "subscore": 900000000,
      "num_score": 48,
      "create_time": 1699965600,
      "update_time": 1700566800,
      "metadata": {"guild_tag": "XYZ"}
    }
  ],
  "records": [
    {
      "owner_id": "b210...",
      "display_name": "player_before",
      "rank": 522,
      "score": 999999999999998,
      "subscore": 600000000,
      "num_score": 17,
      "create_time": 1699900000,
      "update_time": 1700500000,
      "metadata": {"guild_tag": "XYZ"}
    }
  ]
}
```

If neither the owner nor the surrounding window has records, the RPC returns `{}` with HTTP 200.

## Translating `score` / `subscore` into floats

Leaderboard values are stored as two integers. To display familiar floating-point stats (rating, K/D, percentages) you must convert each `(score, subscore)` pair back into a float64 using the offset encoding described in [[Leaderboard Score To Float64]]. That document explains the encoding range, precision, and includes ready-to-use helper code for Python, C#, and JavaScript.

Once decoded you can format the numbers however you want in your UI.
