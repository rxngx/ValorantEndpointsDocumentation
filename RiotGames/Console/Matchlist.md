# Get console matchlist by PUUID

**API:** VAL-CONSOLE-MATCH-V1  
**Method:** `GET`  
**URL:** `/val/match/console/v1/matchlists/by-puuid/{puuid}`  
**Description:** Gets the matchlist for a PUUID and console platform.

Official reference: [VAL-CONSOLE-MATCH-V1 — Get matchlist](https://developer.riotgames.com/apis#val-console-match-v1/GET_getMatchlist)

## Parameters

| Name | Location | Required | Type | Description |
| --- | --- | --- | --- | --- |
| `puuid` | Path | Yes | string | Player PUUID. |
| `platformType` | Query | Yes | string | `playstation` or `xbox`. |

## Response

Returns `MatchlistDto`:

| Field | Type |
| --- | --- |
| `puuid` | string |
| `history` | `MatchlistEntryDto[]` |

Each `MatchlistEntryDto` contains `matchId` (string), `gameStartTimeMillis` (long), and `queueId` (string). See [Match response schemas](../Match/ResponseSchemas.md#matchlist-response-schemas).

Abbreviated example:

```json
{
  "puuid": "example-player-puuid",
  "history": [
    {
      "matchId": "example-match-id",
      "gameStartTimeMillis": 1730000000000,
      "queueId": "console_competitive"
    }
  ]
}
```

## Example request

```bash
curl --get "https://na.api.riotgames.com/val/match/console/v1/matchlists/by-puuid/${PUUID}" \
  --data-urlencode "platformType=playstation" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

`NA` is an example routing value; choose one allowed by the [official reference](https://developer.riotgames.com/apis#val-console-match-v1).

## Authentication and routing

See the [shared API access guide](../../API_GUIDE.md).
