# VAL-CONTENT-V1

Official reference: [VAL-CONTENT-V1](https://developer.riotgames.com/apis#val-content-v1)

## Get content

**Method:** `GET`  
**URL:** `/val/content/v1/contents`  
**Description:** Gets VALORANT content, optionally filtered by locale.

### Query parameters

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| `locale` | No | String | Locale used to return localized content. |

## Response

The `ContentDto` response has the following fields:

| Field | Type |
| --- | --- |
| `version` | string |
| `characters`, `maps`, `chromas`, `skins`, `skinLevels`, `equips`, `gameModes`, `sprays`, `sprayLevels`, `charms`, `charmLevels`, `playerCards`, `playerTitles` | `ContentItemDto[]` |
| `acts` | `ActDto[]` |

`ContentItemDto`:

| Field | Type | Notes |
| --- | --- | --- |
| `name` | string | |
| `localizedNames` | `LocalizedNamesDto` | Omitted when `locale` is set. |
| `id` | string | |
| `assetName` | string | |
| `assetPath` | string | Included only for maps and game modes. |

`LocalizedNamesDto` maps each of these locale keys to a string: `ar-AE`, `de-DE`, `en-GB`, `en-US`, `es-ES`, `es-MX`, `fr-FR`, `id-ID`, `it-IT`, `ja-JP`, `ko-KR`, `pl-PL`, `pt-BR`, `ru-RU`, `th-TH`, `tr-TR`, `vi-VN`, `zh-CN`, and `zh-TW`.

`ActDto` has `name` (string), `localizedNames` (`LocalizedNamesDto`, omitted when `locale` is set), `id` (string), and `isActive` (boolean).

Abbreviated example (IDs and values are illustrative):

```json
{
  "version": "example-version",
  "characters": [
    {
      "name": "Example Agent",
      "localizedNames": {
        "en-US": "Example Agent",
        "fr-FR": "Agent exemple"
      },
      "id": "example-character-id",
      "assetName": "ExampleAgent"
    }
  ],
  "maps": [],
  "chromas": [],
  "skins": [],
  "skinLevels": [],
  "equips": [],
  "gameModes": [],
  "sprays": [],
  "sprayLevels": [],
  "charms": [],
  "charmLevels": [],
  "playerCards": [],
  "playerTitles": [],
  "acts": [
    {
      "name": "Example Act",
      "localizedNames": {
        "en-US": "Example Act"
      },
      "id": "example-act-id",
      "isActive": true
    }
  ]
}
```

## Example request

The sample response above shows a request without a locale filter. If `locale` is supplied, Riot returns localized content and omits `localizedNames` from items and acts.

```bash
curl --request GET \
  "https://na.api.riotgames.com/val/content/v1/contents" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

The current reference lists routing values `AP`, `BR`, `ESPORTS`, `EU`, `KR`, `LATAM`, and `NA`.

## Authentication and routing

See the [shared API access guide](../../API_GUIDE.md).
