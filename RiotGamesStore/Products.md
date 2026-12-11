# Riot Games Store - Products

Lists products using the read-only Shopify Storefront GraphQL query observed in Riot's public store frontend. This is an undocumented, unsupported website endpoint; see the [scope and warning](./README.md).

## Request

**Method:** `POST`  
**Authentication:** Region-specific public storefront access token in `X-Shopify-Storefront-Access-Token` (not a Riot API key).

| Store region | URL |
| --- | --- |
| North America | `https://checkout.merch.riotgames.com/api/graphql` |
| Europe | `https://checkout-eu.merch.riotgames.com/api/graphql` |

The storefront chooses a region based on its locale. Use the matching store region and its public storefront token. The token value is intentionally omitted.

### Headers

```http
Content-Type: application/json
X-Shopify-Storefront-Access-Token: {public_storefront_token}
```

### GraphQL query and variables

The storefront uses `BEST_SELLING` ordering and filters for products that are available and have a priced variant.

```json
{
  "query": "query StoreProducts($first: Int, $filterQuery: String) { products(first: $first, sortKey: BEST_SELLING, query: $filterQuery) { edges { node { id title handle priceRange { minVariantPrice { amount currencyCode } } featuredImage { url } } } } }",
  "variables": {
    "first": 10,
    "filterQuery": "available_for_sale:true AND variants.price:>0"
  }
}
```

`first` is the requested number of products. `filterQuery` uses Shopify product-search syntax; the filter above is the one observed in the store frontend.

## Example response

```json
{
  "data": {
    "products": {
      "edges": [
        {
          "node": {
            "id": "gid://shopify/Product/8327642742980",
            "title": "Riftbound: League of Legends TCG Proving Grounds",
            "handle": "riftbound-proving-grounds",
            "priceRange": {
              "minVariantPrice": {
                "amount": "39.99",
                "currencyCode": "USD"
              }
            },
            "featuredImage": {
              "url": "https://cdn.example.com/product-image.png"
            }
          }
        }
      ]
    }
  },
  "extensions": {
    "cost": {
      "requestedQueryCost": 6
    }
  }
}
```

The product and price above were observed in a live response; the image URL is illustrative. Store inventory, price, currency, ordering, and response extensions can vary.

## Field reference

| Field | Type | Description |
| --- | --- | --- |
| `data.products.edges` | `Array` | Product result edges. |
| `edges[].node.id` | `ID` | Shopify product identifier. |
| `edges[].node.title` | `String` | Product display title. |
| `edges[].node.handle` | `String` | URL-friendly product identifier, used by the product-details query. |
| `edges[].node.priceRange.minVariantPrice.amount` | `String` | Lowest variant price, represented as a decimal string. |
| `edges[].node.priceRange.minVariantPrice.currencyCode` | `String` | Currency code for the returned price. |
| `edges[].node.featuredImage.url` | `String \| null` | Featured product image URL, when present. |
| `extensions.cost.requestedQueryCost` | `Number` | Shopify GraphQL query-cost metadata, when returned. |
