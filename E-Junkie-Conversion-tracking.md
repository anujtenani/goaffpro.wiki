Paste the following code in the thank you page in E-junkie. Make sure you use also add the code from Settings -> Advanced Settings tab -> Third party tracking section to load the general tracking code in the thank you page. 

### General Tracking code (IMPORTANT: get this from `Settings` -> `Advanced Settings` tab -> `Third party tracking` section
```html
<script type="text/javascript" href="https://api.goaffpro.com/loader.js?shop=[your-shop-code]"></script>
```
Below the general tracking code, paste the following code
### Conversion tracking code

```html
<script type="text/javascript">
var goaffproOrder = {
    id:'[%txn_id%]', // the internal order ID of your system (useful if you are using REST JSON file)
    number:'[%ej_txn_id%]', // human readable order number displayed to the admins
    total: '[%gross%]', // the order total (the final amount that the customer paid)
    subtotal: '[%total%]', // order subtotal (order total minus shipping and taxes)
    tax: '[%tax%]', // the tax charged on the order
    shipping: '[%shipping%]',  // the shipping charged on the order
    currency:'[%currency%]', //ISO-4217 three letter currency code of the order
    customer: { // customer details
        first_name:'[%first_name%]',
        last_name:'[%last_name%]',
        email:'[%payer_email%]'
    },
    status:"approved"
}

goaffproTrackConversion(goaffproOrder);
</script>
```

