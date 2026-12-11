# VAL-MATCH-V1

Official reference: [VAL-MATCH-V1](https://developer.riotgames.com/apis#val-match-v1)

| Operation | Method and path |
| --- | --- |
| [Get match by ID](./Match.md) | `GET /val/match/v1/matches/{matchId}` |
| [Get matchlist by PUUID](./Matchlist.md) | `GET /val/match/v1/matchlists/by-puuid/{puuid}` |
| [Get recent matches by queue](./RecentMatches.md) | `GET /val/match/v1/recent-matches/by-queue/{queue}` |

See [Match response schemas](./ResponseSchemas.md) for documented DTO fields and types. Use the routing value shown in the official reference. The recent-matches operation has special routing and retention behavior; see its page before using it.
