Source
https://support.subbly.co/growth-tools/adding-conversion-tracking-to-the-checkouts

1. Go [here](https://www.subbly.co/admin/marketing/conversion-tracking)
2. Paste the code below in the blank field.
![](https://files.helpdocs.io/h1fi47vfhz/articles/l76o6xf02j/1645965131337/image.png)
3. Click save, and you're done!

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