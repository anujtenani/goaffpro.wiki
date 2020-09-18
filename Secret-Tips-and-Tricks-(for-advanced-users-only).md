# Secret Tips and tricks

## Using top level domain as your affiliate portal URL
Instead of using a subdomain for your affiliate portal URL. You can set a top level domain as your affiliate portal URL as well. Simply set up an A record on that domain to point to 195.201.216.82

Since CNAME records can't be created for top level domains, you will need to set the A record

## Re-targeting campaigns, prevent affiliates from getting commission on their referred visitors
Consider this scenario. Affiliate sends you a customer. The customer does not make any purchase. You then re-target the customer via your retargeting campaigns (email or ads). The customer comes back to your store and makes a purchase. 
Should the affiliate get the commission for this sale ? The customer though originally sent by the affiliate, has actually made the purchase using your re-targeting efforts. So if you decide not to reward affiliate for this sale, you can use any of the two strategies outlined below to block that sale from generating commission for the affiliate

### SINKHOLE Strategy
1. Create a dummy affiliate.
2. Use his referral code for your re-targeting campaign links. 
3. The dummy affiliate gets the commission for the sale (not the original affiliate). 
This also has the advantage of independently tracking your re-targeting campaign's performance

### NOREF Strategy
1. Use our specially crafted referral code, for your re-targeting links. This clears the affiliate's referral cookie/tracking from the customer browser.

The referral code is noref

i.e. https://yourstore.com/?ref=noref
or you can also use hashlinks
https://yourstore.com/#noref

If a customer comes to your store using this link, the referral cookies get deleted from his browser and no affiliate gets commission for this sale.

# Zapier webhook to pull affiliate data

[https://zapier.com/developer/public-invite/109290/cfb8a362fbafecb380e5f459cf259b86/](https://zapier.com/developer/public-invite/109290/cfb8a362fbafecb380e5f459cf259b86/)