
Source
https://support.subbly.co/growth-tools/adding-conversion-tracking-to-the-checkouts

```html
<script type="text/javascript">
var goaffproOrder = {
  id:"{{order.id}}",
  total:"{{order.amount}}",
  currency:"{{order.currency}}",
  customer:{
    id:"{{customer.id}}",
    first_name:"{{customer.first_name}}",
    last_name:"{{customer.last_name}}",
    email:"{{customer.email}}"
  }  
}
goaffproTrackConversion(goaffproOrder)
</script>

```