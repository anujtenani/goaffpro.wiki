# Sample payload for webhooks triggered for events

## Webhooks
### Affiliate Signup / Affiliate Update
```json
{
  "data": {
    "email": "affiliate@example.com",
    "name": "John Doe",
    "id": "affiliate123",
    "first_name": "John",
    "last_name": "Doe",
    "partner_website": "https://example.com/",
    "instagram": "john_doe_insta",
    "twitter": "john_doe_twitter",
    "payment_method": "PayPal",
    "payment_details": {
        "paypal_email": "john_doe_paypal@example.com"
    },
    "youtube": "john_doe_youtube",
    "facebook": "john_doe_fb",
    "tiktok": "john_doe_tiktok",
    "other_social_network": "john_doe_other",
    "phone": "123-456-7890",
    "country": "US",
    "city": "New York",
    "state": "NY",
    "zip": "10001",
    "tax_identification_number": "TIN123456",
    "address_1": "123 Main St",
    "parent_id": "parent123",
    "group_id": "group123",
    "company_name": "John Doe Inc.",
    "primary_ref_link": "https://goaffpro.com/john_doe",
    "is_redirect": false,
    "personal_message": "Welcome to our affiliate program!",
    "ref_code": "REF123",
    "status": "active",
    "cookie_duration": 30,
    "created_at": "2023-01-01T00:00:00Z",
    "updated_at": "2023-01-02T00:00:00Z"
 }
}
```

### Order Webhooks (orders/create, orders/update)

```json
{
 "data":{
    "goaffpro_order_id": "order123",
    "id": "platform_order123",
    "number": "1001",
    "currency": "USD",
    "total": 150,
    "subtotal": 140,
    "commission": 10,
    "affiliate": {
      "id": "affiliate123",
      "name": "John Doe",
      "email": "affiliate@example.com"
    },
    "date": "2023-01-01T00:00:00Z",
    "line_items": [
      {
        "product_id": "prod123",
        "quantity": 2,
        "price": 50
      }
    ],
    "customer": {
      "id":"12312434",
      "name": "Jane Smith",
      "email": "customer@example.com"
    },
    "coupons": [
      "COUPON123"
    ],
    "status": "approved",
    "created_at": "2023-01-01T00:00:00Z",
    "updated_at": "2023-01-02T00:00:00Z",
    "sub_id": "sub123",
    "conversion_source": "source123",
  }
}
```


### Payout Webhooks (payout/after, payout/request)

```json
{
  "data": {
    "affiliate": {
      "id": 123,
      "name": "John Doe",
      "email": "john@example.com"
    },
    "id": 9876,
    "amount": 150.75,
    "currency": "USD",
    "payment_method": "bank_transfer",
    "payment_details": {
      "account_name": "John Doe",
      "account_number": "******7890",
      "bank_name": "Chase Bank"
    },
    "created_at": "2026-03-15T10:30:00.000Z"
  },
  "webhook": {
    "topic": "payout.created",
    "url": "https://example.com/webhook-endpoint"
  }
}
```



