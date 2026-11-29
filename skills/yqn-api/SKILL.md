---
name: yqn-api
description: Call the shared 运去哪 gateway for inventory, orders, outbound records, fees, and products; use its guarded shipment workflow only when the user explicitly authorizes creating a real fulfillment order.
---

# 运去哪 API

Use the shared gateway at `https://szzwg.com/yqn` instead of calling 运去哪 directly. The gateway keeps the upstream credential on its server and gives each calling software its own Bearer credential.

## Credentials and data handling

- Read the caller's gateway credential at runtime from `YQN_GATEWAY_TOKEN` or the caller's approved secret manager. Send it only as `Authorization: Bearer …` to the configured HTTPS gateway.
- Never ask the user to paste a token into chat. Never print, log, commit, or include gateway or upstream credentials in request files, reports, or errors.
- Do not use the 运去哪 upstream API key as the gateway Bearer token. Do not copy production configuration or customer/order data into this skill or GitHub.
- Treat addresses, phone numbers, labels, and API responses as sensitive business data. Avoid persisting them unless the user asked for an auditable local artifact; redact them from summaries.
- Use only the fixed documented routes. Do not build a generic URL proxy or bypass gateway validation.

## Query workflow

Read [references/gateway-contract.md](references/gateway-contract.md) for route schemas and limits. For each query:

1. Confirm the requested account, SKU/order, warehouse, and time range. Do not silently broaden the request.
2. Send POST JSON to the relevant `/api/v1/...` route with the gateway Bearer credential.
3. Preserve the gateway envelope and native `response`; inspect returned pagination metadata and warnings.
4. If more pages exist, fetch every page sequentially or at low concurrency, verify page continuity and totals, and deduplicate only with an evidence-backed business key. Do not treat one page or `completeness: not_verified` as a complete snapshot.
5. Distinguish an empty response from a verified zero: confirm the query scope, all pages, and native success code first. Missing records do not prove deletion.
6. Report the actual query period, warehouse/account scope, collection time, row count, and any truncation or unresolved mapping.

The gateway's `/health` endpoint reports process health only; it does not verify upstream authentication or data access. A 429 requires backoff; do not fall back to direct upstream calls. A 502 is an upstream failure, not an empty result.

## Shipment creation

Creating a shipment can create a real fulfillment order. Only use this section when the user's current request explicitly authorizes creation for the specific order. A request to inspect, prepare, validate, or explain is not authorization to submit.

The gateway supports `own_label` and `yqn_logistics` modes through `/api/v1/shipments/validate`, `/submit`, and `/status`. Before any submission:

- Confirm the exact SKU quantities, recipient, destination, chosen mode, and stable unique `business_order_id` from the user's source system.
- Call `validate` first. It checks request shape and a server-maintained verified profile; it does not reserve inventory, validate deliverability, price a carrier, or prove warehouse acceptance.
- Stop if the response says the profile is unverified, shipping is disabled, or the requested mode/channel is not confirmed. Never guess warehouse, platform, channel, carrier, or label attachment type.
- For `own_label`, confirm that the supplied PDF is the correct customer's actual label. The service checks the PDF file signature and size, not the printed content. Do not submit if the label-to-order match is uncertain.
- For `yqn_logistics`, obtain the user's confirmation of the selected channel and expected carrier cost; the gateway does not quote rates or enforce a cost ceiling.
- Submit once only after the user has authorized that specific real order. Never create a test order to discover configuration.

Use the same `business_order_id` across all software calling the shared gateway. Never generate a different ID to bypass deduplication. On timeout, 502, `pending`, `unknown`, or any ambiguous result, check `/status` and reconcile in 运去哪 before taking further action. Do not automatically retry a create call. `accepted` means the upstream create request returned success; it does not mean the warehouse shipped the order. Verify shipment separately from actual order/shipment evidence.

## Result format

For queries, summarize the requested scope, verified rows/pages, collection time, and blockers. For shipment operations, state the exact order ID and mode, whether the result is only validated, accepted, pending, or unknown, and whether real shipment has separately been verified. Never describe a validated request as submitted or an accepted create response as shipped.
