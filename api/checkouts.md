---
title: "Checkouts"
description: "Create checkout sources directly from payer details without a prior invoice."

icon: "bag-shopping"


keywords: ["Dollr checkout API", "Dollr collect payment", "Dollr API", "Dollr hosted checkout"]
---

One-call shortcut: create party, counterparty, payment source (invoice or order), and checkout context from payer details.

**Try in API Reference:** [Create checkout source](/api-reference/checkouts/create-checkout-source)

## When to use

- Faster integration than the [document-first Quick Start](/quickstart)
- [Hosted checkout](/guides/hosted-checkout) with `mode: "HOSTED"` — customer pays with mobile money or card on a Dollr page
- [API-embedded collection](#api-embedded-flow) with `mode: "DIRECT"` — you build the payment screen, then continue with sessions → payment account → execute

Request body uses `source_kind`; session and execution calls use `source_type` for the same concept (`INVOICE` or `ORDER`).

## Required fields

| Field | Description |
|-------|-------------|
| `mode` | `HOSTED` for the Dollr-hosted payment page, `DIRECT` for your own |
| `source_kind` | `INVOICE` or `ORDER` |
| `party_phone` | Payer phone (E.164 without `+`). Not needed with `counterparty_id` |
| `party_name` | Payer name. Not needed with `counterparty_id` |
| `currency` | ISO 4217 code |
| `items` | Line items (`name`, `currency`, `amount`) |

## Hosted checkout example

```bash
curl -X POST "https://api.heydollr.app/v1/checkouts/create" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "HOSTED",
    "source_kind": "INVOICE",
    "party_name": "Amara Kamara",
    "party_phone": "231771234567",
    "party_email": "amara@example.com",
    "currency": "USD",
    "items": [{ "name": "Consulting", "currency": "USD", "amount": 250 }],
    "success_url": "https://yourstore.com/success",
    "cancel_url": "https://yourstore.com/cancel"
  }'
```

**Response highlights:**

| Field | Description |
|-------|-------------|
| `url` | Hosted payment URL — redirect customer here |
| `hosted_path_or_token` | Path/token for the hosted session |
| `source_id` | Invoice or order ID |
| `source_number` | Document number for link APIs |
| `success_url` / `cancel_url` | Post-payment redirects |

## API-embedded flow

Create the checkout with `mode: "DIRECT"`:

```bash
curl -X POST "https://api.heydollr.app/v1/checkouts/create" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "DIRECT",
    "source_kind": "INVOICE",
    "party_name": "Amara Kamara",
    "party_phone": "231771234567",
    "currency": "USD",
    "items": [{ "name": "Consulting", "currency": "USD", "amount": 250 }]
  }'
```

Keep `source_id` and `source_type` for the session, and `party_id` for the payment account. Then continue with [sessions](/api/sessions) → [payment accounts](/api/payment-accounts) → [executions](/api/executions). See [Quick Start](/quickstart).

## Checkout `mode` values

| Mode | Behavior |
|------|----------|
| `HOSTED` | Returns `url` — customer pays on Dollr page (MoMo + card). See [Hosted checkout](/guides/hosted-checkout). |
| `DIRECT` | You show the payment screen and make the calls in the [API-embedded flow](#api-embedded-flow). `hosted_path_or_token` is empty. |

`mode` is required, and no other value is accepted.

## `url` vs `hosted_path_or_token`

With `HOSTED`, use **`url`** for customer redirects. With `DIRECT`, ignore it. `hosted_path_or_token` is for internal Dollr routing — prefer `url` unless support directs otherwise.

## Optional fields

`party_email`, `party_relationship`, `reference_id`, `note`, `due_date`, `expires_at`, `counterparty_id`.

`connect` splits the payment between your connected sellers. For approved integrators only. See [Dollr Connect](/guides/connect#2-create-a-split-payment).

## How the payer is matched

Dollr looks only among your own customers.

1. **With `counterparty_id`**, that customer is used, and the payer fields can be left out.
2. **By phone.** A customer with the same `party_phone` is used, even if the name you send is different. If several share the phone, the one with the same name is used.
3. **By email**, for a customer saved without a phone.
4. **Otherwise** a new customer is created.

Missing details are filled in; saved details are never replaced. To correct one, see [Correct a name or email](/api/parties#correct-a-name-or-email).

If you send `counterparty_id` with a phone or email that belongs to another of your customers, the request fails with `400` and `type: "party_identity_mismatch"`. Send details that belong to one person, or only the `counterparty_id`.

## Related

- [Hosted checkout](/guides/hosted-checkout) · [Collect via checkout](/guides/collect-via-checkout)
- [Choose your integration](/guides/choose-integration)
