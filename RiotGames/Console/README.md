# VALORANT Console APIs

Official references:

- [VAL-CONSOLE-MATCH-V1](https://developer.riotgames.com/apis#val-console-match-v1)
- [VAL-CONSOLE-RANKED-V1](https://developer.riotgames.com/apis#val-console-ranked-v1)

| Operation | Method and path |
| --- | --- |
| [Get console match by ID](./Match.md) | `GET /val/match/console/v1/matches/{matchId}` |
| [Get console matchlist by PUUID](./Matchlist.md) | `GET /val/match/console/v1/matchlists/by-puuid/{puuid}` |
| [Get recent console matches](./RecentMatches.md) | `GET /val/match/console/v1/recent-matches/by-queue/{queue}` |
| [Get console ranked leaderboard](./Ranked.md) | `GET /val/console/ranked/v1/leaderboards/by-act/{actId}` |

Routing values and shared access notes are in the [API access guide](../../API_GUIDE.md).
