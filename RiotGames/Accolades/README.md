# VAL-ACCOLADES-V1

Official reference: [VAL-ACCOLADES-V1](https://developer.riotgames.com/apis#val-accolades-v1)

## Get accolades

**Method:** `GET`  
**URL:** `/val/accolades/v1/accolades`  
**Description:** Gets accolades. By default, only enabled accolades are returned.

### Query parameters

| Name | Required | Type | Default | Description |
| --- | --- | --- | --- | --- |
| `enabledOnly` | No | Boolean | `true` | Return only enabled accolades. |

### Example request

The Riot reference currently does not expose a region selector for this API. Use the host specified by the current official reference; do not copy a host from another API.

```bash
curl --get "${RIOT_BASE_URL}/val/accolades/v1/accolades" \
  --data-urlencode "enabledOnly=true" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

### Response schema

The current Riot reference does not publish a response class or field schema for this operation. A response example is intentionally not fabricated; consult the live reference for updates.

## Get player accolades

**Method:** `GET`  
**URL:** `/val/accolades/v1/players/{puuid}`  
**Description:** Gets accolades for the specified player.

### Path parameters

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| `puuid` | Yes | String | Player PUUID. |

### Example request

```bash
curl --request GET \
  "${RIOT_BASE_URL}/val/accolades/v1/players/${PUUID}" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

### Response schema

The current Riot reference does not publish a response class or field schema for this operation. A response example is intentionally not fabricated; consult the live reference for updates.

## Authentication and routing

Use a Riot API key. The current [official reference](https://developer.riotgames.com/apis#val-accolades-v1) does not show a region selector for this API, so confirm the correct base URL there. See the [shared API access guide](../../API_GUIDE.md).
