# EVR Game Server wiki

## API

### /v2/rpc/match - Match Details

Request Payload:

```json
{
  "match_ids": [
    "8b09382d-3df5-4f5a-ae66-58ca4cb87ee9.dev-nakama",
  ],
}
```

NOTE: If the request payload is empty, all matches are returned.

## System Groups


### Bots

Member of the *Global Bots* group may join multiple matches. The session id to identify players in a match through
 nakama, but echo use the EVRID (e.g. DMO-123412341234). If the bot tries to
join a match that another bot with the same EVR ID, it will be rejected.
