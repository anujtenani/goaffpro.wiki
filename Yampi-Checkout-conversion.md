
Compatibility code for YAMPI CHECKOUT


1. Open Settings -> Advanced Settings tab -> Third party tracking
2. Turn the option ON, then copy the code
The code looks something like this
```
<script type="text/javascript" src="https://api.goaffpro.com/loader.js?shop=your-my-shopify-url"></script>
```
3. Paste the code in the YAMPI Checkout `Additional Scripts` area

![](https://i.imgur.com/gt88mFF.png)

Also paste the following code in there

```
<script type="text/javascript">window.goaffpro_order = {id:'last_order'}</script>
```

Once you paste both the items, the code will look something like below
```
<script type="text/javascript" src="https://api.goaffpro.com/loader.js?shop=your-my-shopify-url"></script>
<script type="text/javascript">setTimeout(function(){window.goaffpro_order = {id:'last_order'}}, 3000)</script>
```

That's it. YAMPI CHECKOUT integration is now complete