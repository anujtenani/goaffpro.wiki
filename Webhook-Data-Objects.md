## Order webhooks (orders/after, orders/before, orders/update)

```json
{
  "data": {
    "goaffpro_order_id": "23423223",
    "id": "6231423423",
    "number": "#1001",
    "currency": "USD",
    "total": 1000,
    "subtotal": 900,
    "commission": 90,
    "affiliate": {
      "id": 1323432,
      "name": "John Doe",
      "email": "john@example.com"
    },
    "date": "2024-03-01",
    "line_items": [
      {
        "name": "Product A",
        "price": 450,
        "quantity": 2,
        "total_price": 900,
        "commission_type": "percentage",
        "commission_value": "10",
        "commission": 90
      }],
    "customer": {
      "name": "Jane",
      "email": "jane@example.com"
    },
    "coupons": ["10OFF"],
    "status": "approved",
  },
  "webhook": "orders/after"
}

```