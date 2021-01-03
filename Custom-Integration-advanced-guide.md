## Goaffpro conversion tracking with complete order schema

```javascript
var goaffproOrder = {
    id:'1001', // the internal order ID of your system (useful if you are using RPC JSON file)
    number:'#1001', // human readable order number displayed to the admins
    total: 1000, // the order total (the final amount that the customer paid)
    subtotal: 850, // order subtotal (order total minus shipping and taxes)
    discount: 50, // the discount received by the customer
    tax: 100, // the tax charged on the order
    shipping: 50,  // the shipping charged on the order
    currency:'USD', //ISO-4217 three letter currency code of the order

    customer: { // customer details
        first_name:'John',
        last_name:'Doe',
        email:'johndoe@example.com',
        phone:'+1 555-111-222', // optional
        is_new_customer:true //optional
    },
    coupons:['EASY10OFF'], // an array of discount codes applied to the order
    line_items:[ // array of products sold in this order
        {
            name:'Product A', // name of the product
            quantity:2, //total quantities sold
            price: 450,
            sku:'PD-110-1', //product SKU
            product_id: '21413232', // Internal product ID (used if you are using RPC JSON FILE)
            tax: 0, // tax charged on this product. USE this only if the product price has VAT included in the price
            discount: 50, // total discount received by the customer on this product. In this case, the customer got $25 discount per item.
        }
    ]
}

goaffproTrackConversion(goaffproOrder);
```

## RPC JSON File
RPC JSON file a simple JSON definition file which you can set in your store to have the app communicate with your backend with simple HTTP calls.



