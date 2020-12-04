Normally, if you have enabled Customer affiliate connect option in the Settings -> Extras tab, the affiliate's are connected to their customers once the customer places the order

however, if you wish for the customer to be connected to the affiliate as soon as the customer signs up, then, you need to embed the following code in your theme -> `theme.liquid` file in Shopify

Replace `X-GOAFFPRO-PUBLIC-TOKEN` with the token from `Settings` -> `Advanced Settings` tab -> `API Keys` section

```html
<script type="text/javascript">
    {% if customer != nil and customer.has_account %}
      {% assign hash = customer.email | hmac_sha256: "X-GOAFFPRO-PUBLIC-TOKEN" %}
      window.GFPConnect = {
        customer: {
          id: "{{ customer.id }}",
          email: "{{ customer.email }}",
          first_name: "{{ customer.first_name }}",
          last_name:"{{ customer.last_name}}",
          hash: "{{ hash }}"
        }
      }
    {% endif %}
</script>
```