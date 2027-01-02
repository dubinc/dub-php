# TrackSaleResponseBody

A sale was tracked. `customer` and `sale` can be `null` when an invoice ID or idempotency key is repeated.


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `eventName`                                                                  | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `customer`                                                                   | [Operations\TrackSaleCustomer](../../Models/Operations/TrackSaleCustomer.md) | :heavy_check_mark:                                                           | N/A                                                                          |
| `sale`                                                                       | [Operations\TrackSaleSale](../../Models/Operations/TrackSaleSale.md)         | :heavy_check_mark:                                                           | N/A                                                                          |