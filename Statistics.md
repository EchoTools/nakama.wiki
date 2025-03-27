# Statistics

Statistics are stored directly in Nakama's leaderboard system. Internally it uses a pair of int64 (referred to `score` and `subscore`). To avoid breaking sorting, leaderboard "operators", etc. all values are scaled by 1000000000 and stored in score. subscore is always 0 (for stats).

