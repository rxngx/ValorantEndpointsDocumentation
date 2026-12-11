# Get match by ID

**API:** VAL-MATCH-V1  
**Method:** `GET`  
**URL:** `/val/match/v1/matches/{matchId}`  
**Description:** Gets a match by ID.

Official reference: [VAL-MATCH-V1 — Get match by ID](https://developer.riotgames.com/apis#val-match-v1/GET_getMatch)

## Path parameters

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| `matchId` | Yes | String | Match identifier. |

## Response

The response is a `MatchDto`. See [Match response schemas](./ResponseSchemas.md#shared-response-structure) for all documented response fields and types.

Abbreviated example (identifiers and values are illustrative):

```json
{
  "matchInfo": {
    "matchId": "example-match-id",
    "mapId": "example-map-id",
    "gameVersion": "example-version",
    "gameLengthMillis": 2400000,
    "region": "na",
    "gameStartMillis": 1730000000000,
    "isCompleted": true,
    "queueId": "competitive",
    "gameMode": "Bomb",
    "isRanked": true,
    "seasonId": "example-season-id"
  },
  "players": [],
  "coaches": [],
  "teams": [],
  "roundResults": []
}
```

## Example request

```bash
curl --request GET \
  "https://na.api.riotgames.com/val/match/v1/matches/${MATCH_ID}" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

VAL-MATCH-V1 routing values listed by Riot: `AP`, `BR`, `ESPORTS`, `EU`, `KR`, `LATAM`, and `NA`. See the [routing guide](../../API_GUIDE.md#regional-routing).

## Authentication

See the [shared API access guide](../../API_GUIDE.md#authentication-and-key-security).
