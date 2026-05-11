# 🧩 Configuring Postback URLs for Affiliate Tracking

Postback URLs let your system receive real-time conversion notifications whenever an order is tracked through your affiliate program.

You can include dynamic variables in the URL to automatically send order details, attribution data, and custom tracking parameters with every postback request.

---

# 🔧 Supported Variables

| Variable | Description |
|---|---|
| `{{order.number}}` | The order number |
| `{{order.amount}}` | Total order amount |
| `{{order.commission}}` | Commission generated for the order |
| `{{link.query.param}}` | Value of a query parameter from the referral link (replace `param` with the actual parameter name) |
| `{{link.hash}}` | Link hash parameter |
| `{{link.path}}` | Link path parameter |


---

# 📌 Basic Example

Send the order number and amount in the postback:

```text
https://yourpostback.com?number={{order.number}}&amount={{order.amount}}
```

---

# 📌 Include Commission Data

```text
https://yourdomain.com/postback?order={{order.number}}&amount={{order.amount}}&commission={{order.commission}}
```

---

# 📌 Capture Custom Query Parameters

If your incoming affiliate traffic contains additional URL parameters, you can forward those values in your postback.

For example, if the visitor lands using:

```text
https://store.com/?ref=abc&campaign=summer
```

You can access the `campaign` parameter using:

```text
{{link.query.campaign}}
```

Example postback:

```text
https://yourpostback.com?order={{order.number}}&campaign={{link.query.campaign}}
```
---

# 📌 Advanced Example: Passing Through Arbitrary Tracking Parameters

If traffic arrives using a URL like:

```text
https://store.com/?ref=abc&click_id=click-id-here&variable_a=some-other-variable
```

You can access those values in your postback using:

```text
{{link.query.click_id}}
```

and

```text
{{link.query.variable_a}}
```

Example:

```text
https://yourpostback.com?order={{order.number}}&click_id={{link.query.click_id}}&variable_a={{link.query.variable_a}}
```

---

# 📝 Notes

- Variables are automatically replaced with real order and tracking data before the postback request is sent.
- You can pass through any custom query parameter using the `{{link.query.PARAM_NAME}}` format.
- Ensure your postback URL is properly URL-encoded if you include special characters or nested URLs.
- Missing query parameters will typically resolve to an empty value.