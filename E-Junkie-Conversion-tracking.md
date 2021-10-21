# E-Junkie Guide
Written with reference from the thank you page guide here - https://www.e-junkie.com/wiki/help-custom-thankyou-page

## Readme
Paste the following code in the thank you page in E-junkie. 

Make sure you use also add the code from Settings -> Advanced Settings tab -> Third party tracking section to load the general tracking code in the thank you page. 

### General Tracking code (IMPORTANT: get this from `Settings` -> `Advanced Settings` tab -> `Third party tracking` section
```html
<script type="text/javascript" href="https://api.goaffpro.com/loader.js?shop=[your-shop-code]"></script>
```
Below the general tracking code, paste the following code
### Conversion tracking code

```html
<script type="text/javascript">
var goaffproOrder = {
    id:'[%txn_id%]', 
    number:'[%ej_txn_id%]', 
    total: '[%gross%]',
    subtotal: '[%total%]', 
    tax: '[%tax%]',
    shipping: '[%shipping%]',
    currency:'[%currency%]',
    customer: { 
        first_name:'[%first_name%]',
        last_name:'[%last_name%]',
        email:'[%payer_email%]'
    },
    status:"approved"
}

goaffproTrackConversion(goaffproOrder);
</script>
```

