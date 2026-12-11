# Riot API access guide

This guide covers common access, regional routing, rate-limit, and error behavior for the official VALORANT APIs in this repository. Riot's [Developer Portal](https://developer.riotgames.com/docs/portal) and [VALORANT policy](https://developer.riotgames.com/docs/valorant) are authoritative and can change.

## Authentication and key security

For API-key-authenticated requests, send the key in the `X-Riot-Token` header:

```http
X-Riot-Token: ${RIOT_API_KEY}
```

Use HTTPS. Keep keys on a trusted server, load them from an environment variable or secret manager, and never commit or ship them in a public client. Riot's API reference may allow a key as a query parameter for debugging; this repository uses the header to avoid leaking keys in URLs and logs.

Riot's development keys expire every 24 hours and are for prototyping, not public products. Riot's VALORANT policy currently says personal-key applications are not supported. Public products must use an approved production key. Riot Sign On (RSO) access requires a production-level key and is the required opt-in flow for VALORANT personal player data. See the [VALORANT policy](https://developer.riotgames.com/docs/valorant).

## Regional routing

Choose a routing value supported by the specific operation in the [Riot API reference](https://developer.riotgames.com/apis). The reference's region selector currently lists:

| API | Routing values shown by Riot |
| --- | --- |
| VAL-ACCOLADES-V1 | No region selector is exposed on the current reference page; do not infer a host from another API. |
| VAL-CONSOLE-MATCH-V1 | `AP`, `BR`, `EU`, `LATAM`, `NA`; the recent-match operation's notes also refer to the esports route. |
| VAL-CONSOLE-RANKED-V1 | `AP`, `EU`, `NA` |
| VAL-CONTENT-V1 | `AP`, `BR`, `ESPORTS`, `EU`, `KR`, `LATAM`, `NA` |
| VAL-MATCH-V1 | `AP`, `BR`, `ESPORTS`, `EU`, `KR`, `LATAM`, `NA` |
| VAL-RANKED-V1 | `AP`, `BR`, `EU`, `KR`, `LATAM`, `NA` |
| VAL-STATUS-V1 | `AP`, `BR`, `EU`, `KR`, `LATAM`, `NA` |

For example, the `NA` route is commonly addressed as `https://na.api.riotgames.com`. The route names are not interchangeable: use only values the operation exposes, and check the live reference for the exact URL before use. `ESPORTS` is a distinct route, not a substitute for a player's live-region route.

VAL-CONSOLE-RANKED-V1 and the console matchlist operation also require a `platformType` query parameter. Riot lists `playstation` and `xbox` as the accepted values.

## Rate limits

Riot can enforce application, method, and service limits. Limits are per region; service limits may be shared across applications. A separate upstream service can also return `429` without the edge `X-Rate-Limit-Type` header.

The Developer Portal currently lists these starting limits:

| Key type | Limit | VALORANT notes |
| --- | --- | --- |
| Development | Expires after 24 hours; refresh it in the Developer Portal. | Use only for development and prototypes, never for a public product. Check the key dashboard for its assigned limit. |
| Personal | Not available for VALORANT applications. | Riot's VALORANT policy currently says personal-key applications are not supported. |
| Production | `500` requests/10 seconds and `30,000` requests/10 minutes. | Starting application limits; approved limits can differ. |

These are not a guarantee that every VALORANT endpoint has the same effective allowance. Check the key dashboard and response headers for the current limits. On `429`, stop requests for the duration in `Retry-After`; do not keep retrying during the blocked period.

## Common HTTP responses

The API reference lists the following possible response codes. The description and remedy below summarize Riot's [response-code guidance](https://developer.riotgames.com/docs/portal).

| Code | Meaning | What to check |
| --- | --- | --- |
| `400` | Bad request | Required path/query parameter, parameter type, format, or value. Correct the request before retrying. |
| `401` | Unauthorized | The API key is missing or authentication was not supplied as expected. |
| `403` | Forbidden | The key may be invalid, revoked/blacklisted, lack access, or the path may be unsupported. |
| `404` | Not found | The identifier or requested resource may not exist, or no data matches the request. |
| `405` | Method not allowed | Confirm that the operation supports the HTTP method used. |
| `415` | Unsupported media type | Check `Content-Type` when sending a request body. |
| `429` | Rate limit exceeded | Follow `Retry-After` and the rate-limit headers; pause requests. |
| `500` | Internal server error | Unexpected server-side error. |
| `502` | Bad gateway | Upstream gateway error. |
| `503` | Service unavailable | Service is temporarily unavailable. |
| `504` | Gateway timeout | Upstream response timed out. |

Riot guarantees the documented JSON response for `200`. Non-`200` responses are not guaranteed to have a body or JSON content; error-body structure can change. Make decisions from the HTTP status and documented headers, not from an assumed error JSON shape.

Riot may omit empty response values to reduce bandwidth. Do not treat a missing field as proof that the field is unsupported; consult the endpoint schema and handle omitted values.

## Request example

Set `RIOT_API_KEY` in your local environment, then use a route and parameter supported by the operation:

```bash
curl --get "https://na.api.riotgames.com/val/content/v1/contents" \
  --data-urlencode "locale=fr-FR" \
  --header "X-Riot-Token: ${RIOT_API_KEY}"
```

## Sources

- [Riot API reference](https://developer.riotgames.com/apis)
- [Riot Developer Portal documentation](https://developer.riotgames.com/docs/portal)
- [VALORANT developer policy and RSO](https://developer.riotgames.com/docs/valorant)
- [VALORANT API](https://valorant-api.com/) is a separate community-maintained data API; it is not the source of Riot endpoint schemas or routing rules documented here.
