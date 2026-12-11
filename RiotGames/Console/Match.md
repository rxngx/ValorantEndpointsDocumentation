# Get console match by ID

**API:** VAL-CONSOLE-MATCH-V1  
**Method:** `GET`  
**URL:** `/val/match/console/v1/matches/{matchId}`  
**Description:** Gets a console match by ID.

Official reference: [VAL-CONSOLE-MATCH-V1](https://developer.riotgames.com/apis#val-console-match-v1)

## Path parameters

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| `matchId` | Yes | String | Match identifier. |

## Response

The response is a `MatchDto`. See the complete console-specific and shared field tables in [Match response schemas](../Match/ResponseSchemas.md#val-console-match-v1-matchinfodto).

Abbreviated example (all identifiers and values are illustrative):

```json
{
  "matchInfo": {
    "matchId": "example-match-id",
    "mapId": "example-map-id",
    "gameLengthMillis": 2400000,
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

Replace `NA` with a routing value supported by this operation. See the [API access guide](../../API_GUIDE.md#regional-routing).

```bash
curl --request GET \
  "https://na.api.riotgames.com/val/match/console/v1/matches/${MATCH_ID}" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

## Authentication

See the [shared API access guide](../../API_GUIDE.md#authentication-and-key-security).
