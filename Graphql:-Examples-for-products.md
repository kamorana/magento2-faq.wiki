# Products

## TOC
* Get Simple Products in GraphQL

### Get Simple Products in GraphQL
```
{
  products(filter: { sku: { eq: "24-MB01" } }) {
    total_count
    sort_fields {
      default
      options {
        label
        value
        __typename
      }
    }
    aggregations {
      count
      attribute_code
      label
      __typename
      options {
        count
        label
        value
      }
    }
    page_info {
      current_page
      page_size
      total_pages
      __typename
    }
    items {
      id
      name
      sku
      url_key
      stock_status
      new_from_date
      new_to_date
      special_price
      special_from_date
      special_to_date
      __typename
      short_description {
        html
      }
      description {
        html
      }
      sale
      new
      gender
      attribute_set_id
      meta_title
      meta_keyword
      meta_description
      manufacturer
      size
      color
      country_of_manufacture
      gift_message_available
      image {
        url
        label
      }
      small_image {
        url
        label
      }
      thumbnail {
        url
        label
      }
      swatch_image
      media_gallery {
        url
        label
      }
      categories {
        id
        name
        is_anchor
        url_key
        url_path
        level
        display_mode
        default_sort_by
        description
      }
      price_range {
        minimum_price {
          regular_price {
            value
            currency
          }
          final_price {
            value
            currency
          }
        }
        maximum_price {
          regular_price {
            value
            currency
          }
          final_price {
            value
            currency
          }
        }
      }
      price_tiers {
        quantity
        final_price {
          value
          currency
        }
      }
    }
  }
}
```