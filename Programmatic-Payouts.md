# Programmatic Payouts

Payouts are processed in three steps: create a session to group the payout run, fetch unpaid transactions, then submit the payments.

---

## Step 1 — Create a Payout Session

A payout session acts as a container to group and track a batch of payments.

API reference: https://api.goaffpro.com/docs/admin/#/payments/post_admin_payments_sessions

**`POST /admin/payments/sessions`**

```json
{
  "title": "April 2026 Payouts",
  "description": "Monthly payout run for April 2026"
}
```

**Response**

```json
{
  "id": 42
}
```

Save the returned `id` as `session_id` — you'll use it in Step 3.

---

## Step 2 — Fetch Unpaid Transactions

Retrieve all transactions that have not yet been paid out. You can filter by affiliate, group, tag, payment method, or date.

API reference: https://api.goaffpro.com/docs/admin/#/payments/get_admin_payments_transactions_unpaid

**`GET /admin/payments/transactions/unpaid`**

| Query param        | Description                                               |
| ------------------ | --------------------------------------------------------- |
| `upto`             | Only include transactions up to this date (`YYYY-MM-DD`)  |
| `affiliate_id`     | Filter to a specific affiliate                            |
| `group_id`         | Filter to affiliates in a group                           |
| `tag`              | Filter to affiliates with a tag                           |
| `payment_method`   | Filter by affiliate payment method                        |
| `affiliate_status` | `approved` (default), `invited`, `blocked`, or `all`      |
| `tx_type`          | `orders`, `rewards`, `compensation_plan`, or omit for all |

**Response shape**

```json
{
  "transactions": [
    {
      "tx_id": 283381,
      "affiliate_id": 227847,
      "amount": 35,
      "currency": "USD",
      "entity_type": "rewards",
      "created_at": "2019-09-09T09:05:49.000Z"
    }
  ],
  "affiliates": {
    "227847": {
      "name": "Dalinar Kholin",
      "email": "dalinar@example.com",
      "payment_method": "paypal",
      "currency": "USD"
    }
  },
  "currency_conversion_multiplier": {
    "USD": 1
  }
}
```

Group `transactions` by `affiliate_id` and sum the amounts to build the list of payments for Step 3.

---

## Step 3 — Submit Payments

Send the payment entries along with the session ID from Step 1.

API reference: https://api.goaffpro.com/docs/admin/#/payments/post_admin_payments_transactions_pay

**`POST /admin/payments/transactions/pay`**

```json
{
  "session_id": "42",
  "pay_via": "paypal",
  "encryption_key": "<your-encryption-key>",
  "items": [
    {
      "affiliate_id": 227847,
      "amount": 35,
      "tx_ids": [283381],
      "payment_method": "paypal",
      "payment_note": "April 2026 commission",
      "partner_message": "Here is your April payment!"
    }
  ]
}
```

Derive the `amount` in items array by adding up the amounts from the transactions as per specified tx_ids


**`pay_via` options**

| Value          | Description                                                      |
| -------------- | ---------------------------------------------------------------- |
| `paypal`       | Send via PayPal Payouts (requires `encryption_key`)              |
| `venmo`        | Send via Venmo (requires `encryption_key`)                       |
| `store_credit` | Issue as a store credit discount code                            |
| _(omitted)_    | Manual payout — marks transactions as paid without sending money |

**`encryption_key`** wallet password if paying via PayPal or Venmo

**`discount_config`** (only for `store_credit`)

```json
"discount_config": {
  "conversion_factor": 1.1,
  "collection_ids": ["123456789"],
  "shopify_combines_with": {}
}
```

**Response**

```json
{
  "success": 1
}
```

---

## Withholding Tax

If you need to deduct withholding tax from a payment, set both fields on the item:

```json
{
  "affiliate_id": 227847,
  "amount": 100,
  "amount_after_tax": 80,
  "withholding_tax_amount": 20,
  "tx_ids": [283381]
}
```

The affiliate receives `amount_after_tax`. The `withholding_tax_amount` is recorded for reporting.

---

## Full Example Flow

```bash
# 1. Create a session
SESSION_ID=$(curl -s -X POST https://api.goaffpro.com/admin/payments/sessions \
  -H "x-goaffpro-access-token: <token>" \
  -H "Content-Type: application/json" \
  -d '{"title":"April 2026 Payouts"}' | jq '.id')

# 2. Fetch unpaid transactions up to today
curl -s "https://api.goaffpro.com/admin/payments/transactions/unpaid?upto=2026-04-01" \
 -H "x-goaffpro-access-token: <token>" \

# 3. Pay transactions
curl -s -X POST https://api.goaffpro.com/admin/payments/transactions/pay \
 -H "x-goaffpro-access-token: <token>" \
  -H "Content-Type: application/json" \
  -d "{
    \"session_id\": \"$SESSION_ID\",
    \"pay_via\": \"paypal\",
    \"encryption_key\": \"<key>\",
    \"items\": [{
      \"affiliate_id\": 227847,
      \"amount\": 35,
      \"tx_ids\": [283381]
    }]
  }"
```
