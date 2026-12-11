# Riot Games Store - Product Details

Retrieves one product by its Shopify handle using the read-only Storefront GraphQL query observed in Riot's public store frontend. This is an undocumented, unsupported website endpoint; see the [scope and warning](./README.md).

## Request

**Method:** `POST`  
**Authentication:** Region-specific public storefront access token in `X-Shopify-Storefront-Access-Token` (not a Riot API key).

| Store region | URL |
| --- | --- |
| North America | `https://checkout.merch.riotgames.com/api/graphql` |
| Europe | `https://checkout-eu.merch.riotgames.com/api/graphql` |

Use the token that corresponds to the selected store region. Its value is intentionally omitted.

### Headers

```http
Content-Type: application/json
X-Shopify-Storefront-Access-Token: {public_storefront_token}
```

### GraphQL query and variables

Replace `riftbound-proving-grounds` with the product's `handle` from the [product listing](./Products.md).

```json
{
  "query": "query ProductByHandle($handle: String!) { product(handle: $handle) { id handle availableForSale productType options { name values } variants(first: 250) { edges { node { availableForSale id sku title compareAtPrice { amount currencyCode } price { amount currencyCode } selectedOptions { name value } image { url } } } } } }",
  "variables": {
    "handle": "riftbound-proving-grounds"
  }
}
```

## Example response

```json
{
  "data": {
    "product": {
      "id": "gid://shopify/Product/8327642742980",
      "handle": "riftbound-proving-grounds",
      "availableForSale": true,
      "productType": "simple",
      "options": [
        {
          "name": "Title",
          "values": ["Default Title"]
        }
      ],
      "variants": {
        "edges": [
          {
            "node": {
              "availableForSale": true,
              "id": "gid://shopify/ProductVariant/45057271922884",
              "sku": "810155273323",
              "title": "Default Title",
              "compareAtPrice": null,
              "price": {
                "amount": "39.99",
                "currencyCode": "USD"
              },
              "selectedOptions": [
                {
                  "name": "Title",
                  "value": "Default Title"
                }
              ],
              "image": {
                "url": "https://cdn.example.com/product-image.png"
              }
            }
          }
        ]
      }
    }
  },
  "extensions": {
    "cost": {
      "requestedQueryCost": 69
    }
  }
}
```

Product and variant data above were observed in a live response; the image URL is illustrative. Product details, availability, SKU, price, and query-cost metadata may change.

## Field reference

| Field | Type | Description |
| --- | --- | --- |
| `data.product` | `Object \| null` | Product matching the requested handle, or `null` if it is not found. |
| `product.id` | `ID` | Shopify product identifier. |
| `product.handle` | `String` | URL-friendly product identifier. |
| `product.availableForSale` | `Boolean` | Whether the product is available for sale. |
| `product.productType` | `String` | Store product-type value. |
| `product.options` | `Array` | Product option names and available values. |
| `product.variants.edges[].node.id` | `ID` | Shopify variant identifier. |
| `product.variants.edges[].node.availableForSale` | `Boolean` | Whether this variant is available. |
| `product.variants.edges[].node.sku` | `String \| null` | Variant SKU, when present. |
| `product.variants.edges[].node.title` | `String` | Variant display title. |
| `product.variants.edges[].node.price` | `MoneyV2` | Variant price, with decimal-string `amount` and `currencyCode`. |
| `product.variants.edges[].node.compareAtPrice` | `MoneyV2 \| null` | Original/comparison price, when present. |
| `product.variants.edges[].node.selectedOptions` | `Array` | Option name and selected value for this variant. |
| `product.variants.edges[].node.image.url` | `String \| null` | Variant image URL, when present. |
| `extensions.cost.requestedQueryCost` | `Number` | Shopify GraphQL query-cost metadata, when returned. |
