# Shared 运去哪 gateway contract

Base URL: `https://szzwg.com/yqn`

All business routes use `POST`, JSON request bodies, and `Authorization: Bearer $YQN_GATEWAY_TOKEN`. The gateway credential is specific to the calling software. Keep the token in that software's backend secret manager; do not embed it in a browser application, source code, or command transcript.

## Read routes

| Path | Request fields | Notes |
|---|---|---|
| `/api/v1/inventory` | `{"skus":["SKU-001"]}` | 1–100 SKU strings; returns native inventory response. |
| `/api/v1/inventory-pages` | `{"warehouseCodes":"BCF_CA_US,COPE_CA_US,MPR_NJ_US,RDW_CA_US","inventoryType":"0","page":1,"rows":100,"sidx":"id","sort":"asc"}` | Warehouse codes are explicit. Verify native page/total metadata. |
| `/api/v1/orders` | `{"beginDateTime":"2026-11-01","endDateTime":"2026-11-06","page":1,"rows":100}` | Up to 31 calendar days, max 100 rows/page; optional `poNumber` is not guaranteed to filter strictly. |
| `/api/v1/outbound` | `{"warehouseCode":["BCF_CA_US","COPE_CA_US","MPR_NJ_US","RDW_CA_US"],"startDate":"2026-11-05 00:00:00","endDate":"2026-11-06 00:00:00","page":1,"size":100}` | At most 500 rows/page and a range of up to 31 days. |
| `/api/v1/fees` | `{"costType":2,"snapshotStartDate":"2026-11-05","snapshotEndDate":"2026-11-05"}` | Cost types 1–4. Date filtering is verified only for storage (`costType: 2`), one day at a time unless SKU-scoped. |
| `/api/v1/products` | `{"pageNum":0,"pageSize":100}` | `pageNum` is zero-based; max page size 100. |

The gateway wraps the native response with `collected_at`, `request`, `completeness: "not_verified"`, `source_metadata`, `range_warnings`, and available pagination metadata. A cache hit may return an older `source_metadata.collected_at`; use that as the source collection time. The native response and actual pagination shape are authoritative. Do not assume a fixed pagination schema across endpoints.

Example:

```sh
curl --fail-with-body 'https://szzwg.com/yqn/api/v1/inventory' \
  -H "Authorization: Bearer ${YQN_GATEWAY_TOKEN:?set this in the caller's secret manager}" \
  -H 'Content-Type: application/json' \
  --data-binary '{"skus":["SKU-001"]}'
```

## Shipment routes

- `/api/v1/shipments/validate`: schema/profile preflight only; does not submit or query live stock.
- `/api/v1/shipments/submit`: may create a real upstream sales/fulfillment order.
- `/api/v1/shipments/status`: reads this gateway's durable submission ledger, not warehouse shipment tracking.

The request body is documented in the service's `SHIPPING.md`. A submission object contains `business_order_id`, `mode` (`own_label` or `yqn_logistics`), a server-verified `profile`, and the native `order` fields. The caller cannot override profile-controlled warehouse/channel fields. Own-label mode accepts one PDF attachment; the server's PDF signature check cannot verify its printed recipient/order details.

Known deployment state from the service handoff dated 2026-11-12: shipping was deployed but `shipping.enabled` was false and no verified production profiles were configured. This is historical deployment evidence, not a live status check. Always call `validate` and obey its current result; an unverified profile must stop the workflow.

## Errors and retry behavior

- `400`: invalid request.
- `401`: gateway credential rejected.
- `403`: caller lacks permission, or shipment creation is disabled.
- `404`: unsupported route or no caller-visible submission record.
- `409`: duplicate business ID with different content, or a pending/unknown prior submission.
- `422`: shipping profile is not verified.
- `429`: rate limit or busy; use bounded exponential backoff for read requests. Never switch to direct upstream calls.
- `502`: upstream failure; for shipment creation, reconcile status and 运去哪 before any retry.

The gateway does not provide a complete monthly bill export, inventory-batch Excel export, warehouse rate quote, shipment cancellation, or ERP write API.
