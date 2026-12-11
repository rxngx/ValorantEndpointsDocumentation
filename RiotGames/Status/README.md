# VAL-STATUS-V1

Official reference: [VAL-STATUS-V1](https://developer.riotgames.com/apis#val-status-v1)

## Get platform status

**Method:** `GET`  
**URL:** `/val/status/v1/platform-data`  
**Description:** Gets VALORANT status for the selected platform.

## Response

The response is a `PlatformDataDto`:

| Field | Type |
| --- | --- |
| `id` | string |
| `name` | string |
| `locales` | string[] |
| `maintenances` | `StatusDto[]` |
| `incidents` | `StatusDto[]` |

`StatusDto` contains `id` (int), `maintenance_status` (string: `scheduled`, `in_progress`, or `complete`), `incident_severity` (string: `info`, `warning`, or `critical`), `titles` (`ContentDto[]`), `updates` (`UpdateDto[]`), `created_at` (string), `archive_at` (string), `updated_at` (string), and `platforms` (string array). Riot lists `windows`, `macos`, `android`, `ios`, `ps4`, `xbone`, and `switch` as platform values.

`ContentDto` contains `locale` (string) and `content` (string). `UpdateDto` contains `id` (int), `author` (string), `publish` (boolean), `publish_locations` (string array: `riotclient`, `riotstatus`, `game`), `translations` (`ContentDto[]`), `created_at` (string), and `updated_at` (string).

Abbreviated example (values are illustrative):

```json
{
  "id": "na",
  "name": "North America",
  "locales": ["en_US"],
  "maintenances": [],
  "incidents": [
    {
      "id": 1,
      "incident_severity": "info",
      "titles": [{"locale": "en_US", "content": "Example incident"}],
      "updates": [],
      "created_at": "2025-01-01T00:00:00Z",
      "platforms": ["windows"]
    }
  ]
}
```

## Example request

```bash
curl --request GET \
  "https://na.api.riotgames.com/val/status/v1/platform-data" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

## Authentication and routing

Use a Riot API key. Riot lists `AP`, `BR`, `EU`, `KR`, `LATAM`, and `NA` routing values for this operation. See the [shared API access guide](../../API_GUIDE.md).
