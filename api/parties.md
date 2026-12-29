---
title: "Parties"
description: "Create and manage contact records for people or entities you transact with."

icon: "user"


keywords: ["Dollr party API", "Dollr API", "Dollr customer record"]
---

Parties are contact records — name, phone, optional email and country — for anyone you collect from or pay out to.

**Try in API Reference:** [Create](/api-reference/parties/create-party) · [List](/api-reference/parties/list-parties) · [Retrieve](/api-reference/parties/retrieve-parties)

## When to use

- Document-first flows: create a party before a [counterparty](/api/counterparties) and invoice/order.
- Payouts: identify the recipient before registering a payment account.

Skip manual party creation when using [Hosted checkout](/guides/hosted-checkout) or [Collect via checkout](/guides/collect-via-checkout) — Dollr can match or create the payer from checkout fields.

## Create

```bash
curl -X POST "https://api.heydollr.app/v1/parties/create" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "fullname": "Amara Kamara",
    "phone": "231771234567",
    "email": "amara@example.com",
    "country_code": "LBR"
  }'
```

Phone numbers use E.164 **without** the leading `+`. See [API conventions](/api-conventions). `country_code` is `LBR` or `RWA`.

### If you already have this customer

| You send | What you get |
|----------|--------------|
| The same phone and the same name | The party you already have. A missing email or country is filled in; saved details are never replaced. |
| The same phone and another name | A new party. People in a family or shop often share a phone. |

So it is safe to send the same request again. Capital letters and spaces around the name make no difference.

## List

```bash
curl "https://api.heydollr.app/v1/parties/list?fullname=Amara" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Returns the parties you have added as [counterparties](/api/counterparties). A party you created but have not linked yet is not in the list, and retrieving it answers `404`.

## Retrieve

```bash
curl "https://api.heydollr.app/v1/parties/retrieve/42" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

## Correct a name or email

Open **Customers** in the [dashboard](https://merchant.heydollr.app) and choose **Edit**. The API cannot change a saved party. The phone number cannot be changed: create a new party for a different number.

The new details also show on that customer's past invoices and orders.

## Your customers are your own

Parties belong to your merchant account. Other merchants on Dollr cannot see or change them, and what they save about the same person never reaches you. A phone number or email used by another merchant's customer can always be used for yours.

## Related

- [Parties & counterparties (concept)](/concepts/parties-and-counterparties)
- [Quick Start](/quickstart) · [Counterparties](/api/counterparties)
