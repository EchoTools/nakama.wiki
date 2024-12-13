# Matchmaking Overview

Here's a few helpful tips.. Please let other players know if you see them having trouble.

## Skill/Style-Based Matchmaking

- Do not restart matchmaking; it will only take longer.
- The matchmaker will try to match you with players of similar proficiencies (see "Rank Percentile", below), predicted balance, and common server pings.
- After three (3) minutes, it will ignore skill/rank, and relax the server ping requirements.
- After ~6 minutes, it will immediately create a match.
- When balancing teams, the matchmaker will balance based off your OpenSkill rating (see below).
- When a player early quits, and then start matchmaking, they will not match with players who are currently matchmaking.

- If you change your `/party group`, reopen your game.
- Matchmaking averages the rank percentile of players in a party.
- Party members will always be on the same team when joining a new match, or backfilling.

## Rank Percentile

The matchmaker uses rank percentile to find compatible players. This is how this is computed.

This is the weighted-average of your ranks among all players this week (resets on Thursday) for these stats:

```fix
| Tablet Stat             | Weight |
|-------------------------|--------|
| ArenaGamesPlayed        | 0.5    |
| ArenaWinPercentage      | 1      |
| AveragePointsPerGame    | 1      |
| AverageTopSpeedPerGame  | 1.5    |
| AssistsPerGame          | 1      |
| Passes                  | 1.5    |
| Catches                 | 1.5    |
| Clears                  | 0.5    |
| SavesPerGame            | 1.0    |
| BlockPercentage         | 1.25   |
| GoalScorePercentage     | 1      |
| GoalSavePercentage      | 1      |
| GoalsPerGame            | 1      |

```

Note: I'm constantly tuning the stats and weights. Let me know if you are constantly getting into too casual or too competitive of lobbies.

Rank percentile and rating will be in a discord slash command soon.

## OpenSkill Rating

Teams are balanced by sorting players onto teams by their OpenSkill rating. The rating is composed of an average and standard deviation.

I tend to explain it poorly, so here's the AI generated version of it.


> In the Plackett-Luce model, mu (μ) and sigma (σ) are parameters that help shape the skill ratings of players.
> 
> Mu (μ): Represents the "baseline" skill level of all players. It's like the average or starting point for all players in the system. If all players had the same skill level, the system would predict equal chances for winning, based on this baseline.
> 
> Sigma (σ): Represents the variability or spread of players' skill levels. A higher sigma means there’s a larger difference in skill between players (more skilled players are far better than less skilled ones). A lower sigma means players' skill levels are more similar.
> 
> Together, these values control how much player ratings influence match outcomes and how much skill differences matter. In simpler terms, mu sets the average skill level, while sigma defines how much players vary in skill.

## The matchmaker's process

Every 30-60 seconds, the matchmaker will compare hundreds-of-thousands, and sometimes millions, of possible matches between every matchmaking player. It will rate each one, and pick the ones that have the lowest rank spread, are most balanced team vs team, and have the lowest ping to a common server.


## Resources

### Code

- Ratings (`CalculateNewPlayerRating`): https://github.com/EchoTools/nakama/blob/main/server/evr_matchmaker_ratings.go
- Ranking (`CalculateSmoothedPlayerRankPercentile`): https://github.com/EchoTools/nakama/blob/main/server/evr_matchmaker_ranks.go
- Matchmaker (`processPotentialMatches`): https://github.com/EchoTools/nakama/blob/main/server/evr_matchmaker.go
