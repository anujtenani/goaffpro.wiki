

## Artstorefronts.com

Order Information

| Variable | Definition |
| --- | --- |
| {{ order.subtotal_before_discount }} | The subtotal before discount, shipping, tax. |
| {{ order.subtotal_after_discount }} | The subtotal after discount applied, but before shipping & tax. |
| {{ order.number }} | This will display the number of the order that is unique to your website (recommended). |
| {{ order.id }} | This will display the internal ID of the order, unique to Art Storefronts. |
| {{ order.total }} | This will display the grand total of the order, after shipping, taxes, etc. |
| {{ order.shipping_total }} | This will display the total shipping cost. |
| {{ order.tax_total }} | This will display the order's total tax. |

Code for order thank you page. To be added in  **Success Page: body**

Reference : https://artstorefrontssupport.zendesk.com/hc/en-us/articles/115006015767-How-To-Implement-Affiliate-Tracking-Variables

```html
<script type="text/javascript" src="https://api.goaffpro.com/loader.js?shop=your-shop-code"></script>
<script type="text/javascript">
var goaffproOrder = {
    id:'{{ order.id }}', // the internal order ID of your system (useful if you are using REST JSON file)
    number:'{{ order.number }}', // human readable order number displayed to the admins
    total: '{{ order.total }}', // the order total (the final amount that the customer paid)
    tax:'{{order.tax_total}}',
    subtotal: "{{ order.subtotal_after_discount }}", // order subtotal (order total minus shipping and taxes)
    shipping: "{{ order.shipping_total }}",  // the shipping charged on the order
}

goaffproTrackConversion(goaffproOrder);
</script>

```
