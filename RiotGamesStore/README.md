# Riot Games Merch Store

## Scope and status

Riot does not list a supported merchandise-store API in its [Developer API reference](https://developer.riotgames.com/apis). The pages below document read-only product queries observed in the public [Riot Games Merch Store](https://merch.riotgames.com/en-us/) website frontend. They use the storefront's Shopify GraphQL proxy; they are **undocumented website implementation details**, not official Riot Developer APIs, and may change or stop working without notice.

These examples cover product listings and product details only. They do not cover sign-in, customer data, carts, orders, checkout, or purchases. The website uses a region-specific public storefront access token; its current value is intentionally not reproduced here.

## Endpoints

- [Product listing](./Products.md) — query available products and basic card data.
- [Product details](./Product.md) — query product options, variants, and prices by handle.

The storefront frontend also renders promotions and homepage layout, but this documentation does not claim a stable public endpoint for those features.

## Important

For official listings and purchases, use the [Riot Games Merch Store](https://merch.riotgames.com/en-us/). Do not rely on these observed requests for a production integration; consult Riot's [Developer Portal](https://developer.riotgames.com/) for supported APIs.

Endpoint behavior was checked against the public storefront on 2026-12-11. Example product values are illustrative and can change.

## Sources

- [Riot Games Merch Store](https://merch.riotgames.com/en-us/)
- [Riot Games API reference](https://developer.riotgames.com/apis)
- [Shopify Storefront API documentation](https://shopify.dev/docs/api/storefront)
