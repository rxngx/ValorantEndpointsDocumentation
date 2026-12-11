# VAL-RANKED-V1

Official reference: [VAL-RANKED-V1](https://developer.riotgames.com/apis#val-ranked-v1)

## Get leaderboard by act

**Method:** `GET`  
**URL:** `/val/ranked/v1/leaderboards/by-act/{actId}`  
**Description:** Gets the competitive leaderboard for an act.

### Path parameters

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| `actId` | Yes | String | Act identifier. Act IDs are available from the VAL-CONTENT-V1 API. |

### Query parameters

| Name | Required | Type | Default | Description |
| --- | --- | --- | --- | --- |
| `size` | No | Integer | `200` | Number of players to return; valid values are 1 through 200. |
| `startIndex` | No | Integer | `0` | Index at which to start returning players. |

## Response

The `LeaderboardDto` contains:

| Field | Type | Description |
| --- | --- | --- |
| `shard` | string | Shard for the leaderboard. |
| `actId` | string | Act identifier. |
| `totalPlayers` | long | Number of players in the leaderboard. |
| `players` | `PlayerDto[]` | |

Each `PlayerDto` contains `puuid`, `gameName`, and `tagLine` (strings; may be omitted for an anonymized player), plus `leaderboardRank`, `rankedRating`, and `numberOfWins` (long).

Abbreviated example:

```json
{
  "shard": "na",
  "actId": "example-act-id",
  "totalPlayers": 1000,
  "players": [
    {
      "puuid": "example-player-puuid",
      "gameName": "ExamplePlayer",
      "tagLine": "NA1",
      "leaderboardRank": 1,
      "rankedRating": 1000,
      "numberOfWins": 50
    }
  ]
}
```

## Example request

```bash
curl --get "https://na.api.riotgames.com/val/ranked/v1/leaderboards/by-act/${ACT_ID}" \
  --data-urlencode "size=20" \
  --data-urlencode "startIndex=0" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

## Authentication and routing

Use a Riot API key. Riot lists `AP`, `BR`, `EU`, `KR`, `LATAM`, and `NA` routing values for this operation. See the [shared API access guide](../../API_GUIDE.md).
