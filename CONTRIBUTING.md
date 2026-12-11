# Contributing

## Guidelines

- Document only endpoints and fields listed in an official Riot source.
- Include the official source link on every endpoint page.
- Do not infer request parameters, routing values, response fields, or authentication requirements.
- Mark shortened examples as illustrative and use synthetic values only.
- If Riot does not publish a response schema, state that explicitly instead of inventing an example response.
- Never include a real API key, account credential, or other secret.
- Keep Markdown formatting consistent and update the relevant service index when adding a page.
- Link to [API_GUIDE.md](./API_GUIDE.md) for shared authentication, routing, rate-limit, and error guidance rather than duplicating it.

## Endpoint pages

Use this structure for each endpoint:

```markdown
# {Endpoint name}

**Method:** `{HTTP method}`  
**URL:** `{path}`  
**Authentication:** `{officially documented requirement}`

## Parameters

| Name | Location | Required | Type | Description |
| ---- | -------- | -------- | ---- | ----------- |

## Example request

{Request example using an environment variable for the API key.}

## Response

{Documented response shape or a link to the official schema.}

## Example response

{Abbreviated JSON example with synthetic values, or a note that Riot does not publish a response schema.}

## Source

{Official Riot Developer Portal link}
```

## Sources

- [Riot Games API reference](https://developer.riotgames.com/apis)
- [VALORANT Developer API Policy](https://developer.riotgames.com/docs/valorant)
- [Riot Developer Portal documentation](https://developer.riotgames.com/docs/portal)
