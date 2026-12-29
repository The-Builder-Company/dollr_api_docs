---
title: "Sessions"
description: "Declare checkout or refund intent before executing funds movement."

icon: "link"


keywords: ["Dollr checkout session", "Dollr API", "Dollr payment session"]
---

A **session** records intent to move money. Create the right session type, then [execute](/api/executions) before it expires.

**Try in API Reference:** [Checkout](/api-reference/sessions/create-checkout-session) · [Refund](/api-reference/sessions/create-refund-session)

## Session types


| Type     | Endpoint                     | Use with execution               |
| -------- | ---------------------------- | -------------------------------- |
| Checkout | `POST /v1/sessions/checkout` | `POST /v1/executions/collection` |
| Refund   | `POST /v1/sessions/refund`   | `POST /v1/executions/refund`     |


Checkout sessions require `source_id` + `source_type` (`INVOICE` or `ORDER`). Refund sessions take the `payment_reference_id` of a completed payment, with an optional `amount` and `reason` — see [Refunds](/concepts/transfer-and-refund#refund-send-a-payment-back). `GET /v1/sessions/refund/summary/{payment_reference_id}` shows how much of a payment can still be refunded.

<Note>
Payouts and transfers have no session endpoint: they are opened and confirmed in the dashboard. See [Payouts](/guides/payout-with-nodejs) and [Transfers](/concepts/transfer-and-refund).
</Note>

## Session lifetime

Sessions are short-lived. Create a session immediately before execute — do not cache session IDs across user sessions.

| Session type | Typical use |
|--------------|-------------|
| Checkout | Created when customer starts payment; execute collection before expiry |
| Refund | Response includes `expires_at` (30 minutes) and `payer_amount`, what the customer will get back. The session holds nothing until it is executed |

If execute returns session errors, see [Session expired](/knowledge-base/session-expired-or-invalid).

## Minimal example (checkout)

```bash
curl -X POST "https://api.heydollr.app/v1/sessions/checkout" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"source_id": 101, "source_type": "INVOICE"}'
```

## Related

- [Sessions & executions (concept)](/concepts/sessions-and-executions)
- [Integration guide](/guides/integration)

