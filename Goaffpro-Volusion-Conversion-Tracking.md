```html
<script type="text/javascript">
try {

  let items = []
  for (var i=0; i < OrderDetails.length; i++)
  {
    items.push(
      {
        "product_id": OrderDetails[i][2],
        "name": OrderDetails[i][3],
        "quantity": OrderDetails[i][6],
        "price": OrderDetails[i][5]
      });
  }
  window.goaffpro_order = {
    id: Order[0],
    number: Order[0],
    total: Order[2],
    shipping: Order[5],
    currency: 'USD',
    tax: Order[4],
    line_items: items,
    data: {
      Order, OrderDetails
    }
  }
  if(typeof window.goaffproTrackConversion !== "undefined"){
    window.goaffproTrackConversion(window.goaffpro_order)
  }

}
catch(e) {}
</script>
```