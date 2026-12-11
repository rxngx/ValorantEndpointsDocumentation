# Get recent matches by queue

**API:** VAL-MATCH-V1  
**Method:** `GET`  
**URL:** `/val/match/v1/recent-matches/by-queue/{queue}`  
**Description:** Gets recent matches for a queue.

Official reference: [VAL-MATCH-V1 — Get recent matches](https://developer.riotgames.com/apis#val-match-v1/GET_getRecent)

## Path parameters

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| `queue` | Yes | string | Queue identifier. Riot currently lists `competitive`, `unrated`, `spikerush`, `tournamentmode`, `deathmatch`, `onefa`, `ggteam`, `hurm`, `swiftplay`, `skirmish2v2`, `skirmishascension1v1`, `skirmishascension2v2`, `test`, and `abilitydraftarena`. |

## Response

The response is a `RecentMatchesDto` containing `currentTime` (long) and a list of recent `matchIds` (string array). See [Match response schemas](./ResponseSchemas.md#recent-matches-response-schema).

Abbreviated example:

```json
{
  "currentTime": 1730000000000,
  "matchIds": ["example-match-id"]
}
```

## Availability notes

According to the official reference, the endpoint returns matches completed in the last 10 minutes for live regions and the last 12 hours for the esports routing value. NA, LATAM, and BR share a match-history deployment, so their recent-match results are combined. Results may vary as matches are added or removed.

## Example request

```bash
curl --request GET \
  "https://na.api.riotgames.com/val/match/v1/recent-matches/by-queue/competitive" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

Riot lists routing values `AP`, `BR`, `ESPORTS`, `EU`, `KR`, `LATAM`, and `NA` for this operation. `ESPORTS` is a distinct route; it is not the standard live-region route.

See the [shared API access guide](../../API_GUIDE.md).
