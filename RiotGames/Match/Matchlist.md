# Get matchlist by PUUID

**API:** VAL-MATCH-V1  
**Method:** `GET`  
**URL:** `/val/match/v1/matchlists/by-puuid/{puuid}`  
**Description:** Gets the matchlist for games played by a PUUID.

Official reference: [VAL-MATCH-V1 — Get matchlist](https://developer.riotgames.com/apis#val-match-v1/GET_getMatchlist)

## Path parameters

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| `puuid` | Yes | String | Player PUUID. |

## Response

The response is a `MatchlistDto` containing the requested `puuid` and a `history` list. Each `MatchlistEntryDto` contains `matchId`, `gameStartTimeMillis`, and `queueId`.

See [Match response schemas](./ResponseSchemas.md#matchlist-response-schemas) for field types.

Abbreviated example:

```json
{
  "puuid": "example-player-puuid",
  "history": [
    {
      "matchId": "example-match-id",
      "gameStartTimeMillis": 1730000000000,
      "queueId": "competitive"
    }
  ]
}
```

## Example request

```bash
curl --request GET \
  "https://na.api.riotgames.com/val/match/v1/matchlists/by-puuid/${PUUID}" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

Riot lists routing values `AP`, `BR`, `ESPORTS`, `EU`, `KR`, `LATAM`, and `NA` for this operation.

## Authentication and routing

See the [shared API access guide](../../API_GUIDE.md).
