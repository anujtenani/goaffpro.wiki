Source
https://support.subbly.co/growth-tools/adding-conversion-tracking-to-the-checkouts

```html
<script type="text/javascript">
window.goaffpro_order = {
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
if(typeof goaffproTrackConversion !== "undefined"){
        goaffproTrackConversion(window.goaffpro_order);
   }else if(window.top !== window.self){
        //embedded within an iframe
       window.top.postMessage({
           goaffproOrder: window.goaffpro_order
      },'*')
}
</script>

```