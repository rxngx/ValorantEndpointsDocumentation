# VALORANT API Documentation

Community-maintained reference for the officially documented VALORANT APIs available through the [Riot Games Developer Portal](https://developer.riotgames.com/apis).

## Getting started

Create an API key in the [Riot Games Developer Portal](https://developer.riotgames.com/). Send it in the `X-Riot-Token` request header and keep it out of source control and public clients.

```http
X-Riot-Token: {your-api-key}
```

Requests use HTTPS and a Riot API routing host:

```text
https://{routing}.api.riotgames.com/{endpoint}
```

Use the routing value specified for the API and player region in Riot's reference. Routing groups are not interchangeable. The Riot portal documents the current region selector and API-key requirements.

See the shared [API access guide](./API_GUIDE.md) for authentication, routing, rate limits, and HTTP errors.

## Contents

- [Shared API access guide](./API_GUIDE.md)
- [VALORANT APIs](./VALORANT)
  - [Accolades](./VALORANT/Accolades/README.md)
  - [Console](./VALORANT/Console/README.md)
  - [Content](./VALORANT/Content/README.md)
  - [Match](./VALORANT/Match/README.md)
  - [Ranked](./VALORANT/Ranked/README.md)
  - [Status](./VALORANT/Status/README.md)
- [Riot Games Merch Store](./RiotGamesStore/README.md)
  - [VALORANT in-game Store](./VALORANT/Store/README.md)

## API access and player data

Riot API keys have different access and rate limits. Development keys expire regularly; use the Developer Portal for current key requirements and limits. Handle `429` responses according to Riot's rate-limit headers.

## Please Note
Riot does not publish a response schema for Accolades endpoints; I have noted this limitation rather than inventing responses. The local links and JSON examples have been verified. valorant-api.com is cited as a separate community source, not as a reference for Riot APIs.

VALORANT apps that display personal player data must follow Riot's opt-in and Riot Sign On requirements. Review the [VALORANT developer policy](https://developer.riotgames.com/docs/valorant) and Riot's [general policies](https://developer.riotgames.com/policies/general) before building a product.

## Sources and scope

This repository documents publicly listed Riot APIs only. It does not document private game-client endpoints. Riot's portal is the authoritative reference for current routes, schemas, routing values, access requirements, and policies; check it when details differ.

## Contributions

See [CONTRIBUTING.md](./CONTRIBUTING.md).

## Authors

- [Rxng/Anthxny](https://github.com/rxngx) (@.rxng)
