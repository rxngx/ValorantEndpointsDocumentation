# Get recent console matches

**API:** VAL-CONSOLE-MATCH-V1  
**Method:** `GET`  
**URL:** `/val/match/console/v1/recent-matches/by-queue/{queue}`  
**Description:** Gets recent console matches for a queue.

Official reference: [VAL-CONSOLE-MATCH-V1 — Get recent matches](https://developer.riotgames.com/apis#val-console-match-v1/GET_getRecent)

## Parameters

| Name | Location | Required | Type | Description |
| --- | --- | --- | --- | --- |
| `queue` | Path | Yes | string | Queue identifier from the values below. |

### Queue values listed by Riot

`console_unrated`, `console_swiftplay`, `console_hurm`, `console_deathmatch`, `console_competitive`, `console_skirmish2v2`, `console_skirmishascension1v1`, `console_skirmishascension2v2`, `console_abilitydraftarena`.

## Response

Returns `RecentMatchesDto` with `currentTime` (long) and `matchIds` (string array). See [Match response schemas](../Match/ResponseSchemas.md#recent-matches-response-schema).

Abbreviated example:

```json
{
  "currentTime": 1730000000000,
  "matchIds": ["example-match-id"]
}
```

## Availability

The official reference says recent-match results cover matches completed in the last 10 minutes for live regions and 12 hours for the esports routing value. NA, LATAM, and BR share a match-history deployment, so their results are combined. Results can vary as matches are added or removed.

## Example request

```bash
curl --request GET \
  "https://na.api.riotgames.com/val/match/console/v1/recent-matches/by-queue/console_competitive" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

Use only a routing value listed by the [official reference](https://developer.riotgames.com/apis#val-console-match-v1).

## Authentication and routing

See the [shared API access guide](../../API_GUIDE.md).
