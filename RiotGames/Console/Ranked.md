# Get console ranked leaderboard

**API:** VAL-CONSOLE-RANKED-V1  
**Method:** `GET`  
**URL:** `/val/console/ranked/v1/leaderboards/by-act/{actId}`  
**Description:** Gets the competitive leaderboard for an act.

Official reference: [VAL-CONSOLE-RANKED-V1](https://developer.riotgames.com/apis#val-console-ranked-v1)

## Path parameters

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| `actId` | Yes | String | Act identifier. Act IDs are available from the VAL-CONTENT-V1 API. |

## Query parameters

| Name | Required | Type | Default | Description |
| --- | --- | --- | --- | --- |
| `platformType` | Yes | String | — | Platform type. See the official reference for accepted values. |
| `startIndex` | No | Integer | `0` | Index at which to start returning players. |
| `size` | No | Integer | `200` | Number of players to return; valid values are 1 through 200. |

## Response

Returns `LeaderboardDto`:

| Field | Type | Description |
| --- | --- | --- |
| `actId` | string | Act identifier. |
| `totalPlayers` | long | Total players in the leaderboard. |
| `query` | string | |
| `shard` | string | Shard for the leaderboard. |
| `players` | `PlayerDto[]` | |
| `tierDetails` | `TierDto[]` | The current reference names this type but does not publish its fields. |

Each `PlayerDto` has `puuid`, `gameName`, and `tagLine` (all strings; they may be omitted for anonymized players), plus `leaderboardRank`, `rankedRating`, and `numberOfWins` (long).

Abbreviated example:

```json
{
  "actId": "example-act-id",
  "totalPlayers": 1000,
  "query": "",
  "shard": "na",
  "players": [
    {
      "puuid": "example-player-puuid",
      "gameName": "ExamplePlayer",
      "tagLine": "NA1",
      "leaderboardRank": 1,
      "rankedRating": 1000,
      "numberOfWins": 50
    }
  ],
  "tierDetails": []
}
```

## Example request

```bash
curl --get "https://na.api.riotgames.com/val/console/ranked/v1/leaderboards/by-act/${ACT_ID}" \
  --data-urlencode "platformType=playstation" \
  --data-urlencode "size=20" \
  --data-urlencode "startIndex=0" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

Riot lists `playstation` and `xbox` for `platformType`; the supported routing values for this operation are `AP`, `EU`, and `NA`.

## Authentication and routing

See the [shared API access guide](../../API_GUIDE.md).
