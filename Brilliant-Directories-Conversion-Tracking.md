```javascript
<script type="text/javascript">
window.goaffpro_order = {
  id: "<?php echo $conversion_tracking['user_id']; ?>"
  coupons:["<?php echo $conversion_tracking['coupon_code']; ?>"],
  total:"<?php echo $conversion_tracking['amount']; ?>"
}

goaffproTrackConversion(window.goaffpro_order)
</script>
```