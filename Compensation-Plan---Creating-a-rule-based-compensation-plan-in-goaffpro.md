Note: This feature is still under construction. The API may change without prior notice. This document is intended for people with technical knowledge. If the terms functions, variables seem foreign to you, please get in touch with our team and we will help you build your comp-plan

## What is a compensation plan ? 
A compensation plan is a set of rules to compensate an affiliate for their personal or their network referral sales

## How does the plan work ?
Before building a compensation plan, one must decide a compensation schedule for the affiliates. The compensation schedule can be weekly, biweekly, monthly or quarterly. What this means is that, the plan's final calculation and allotment of money happens once a week in weekly and once month in monthly plans and running the plan multiple times of the same schedule, overrides the compensation given to the associates for the plan

For eg.
Let's say you have a plan as follows
- If affiliate's total sales in the current month < $100 = give him 10% commission on their sales
- If affiliate's total sales in current month is > $100 = give him 15% commission on their sales
- If affiliate's total sales in current month is > $500 = give him 20% commission on their sales

Now, the way you set it up, is that the affiliate either receives no commission until the month is over and when you run the plan, the total compensation is calculated for all their sales and given to the affiliate in one go

## Plan format
The compensation plan is written as a JSON configuration file.

## Example
To build a plan as above, you write JSON as below

```json5
{
  "schedule":"monthly", // schedule on which the plan will run. This constraints how often the final commission is calculated
  "id":"a-unique-id", // a unique ID (optional). The system will generate one if not provided
  "columns":[ // columns can be thought of as columns in a spreadsheet which compute values, affiliate's tier or ranks on which rewards are given
      {
         "name":"Total sales (last month)", // name of the column. 
         "key":"totalSales", // a unique key (so the value in this column can be referenced later on)
         "func":"salesVolume", // a function which derives the value in this column. For a list of available functions and their arguments see below
         "args":{ // arguments passed to this function
            "period":"lastmonth"
         }
      },
      // by this point we have computed a column for every affiliate which has their personal sales volume of the last month. Now we will decide which tier of commission this affiliate falls in

      {
         "name":"Bronze Tier",
         "key":"bronzeTier",
         "func":"math",
         "args":"totalSales < 100" // the affiliate is in bronze tier if total sales are less than 100
      },
      {
         "name":"Silver Tier",
         "key":"silverTier",
         "func":"math",
         "args":"totalSales >= 100 and totalSales < 500" // they are in silver tier if sales are between 100 and 500
      },
     {
         "name":"Gold Tier",
         "key":"goldTier",
         "func":"math",
         "args":"totalSales > 500" // they are in gold tier if sales are over $500
      }
  ],
 // now we have computed all the requisite columns and next we move onto the compensation
  "compensation":[
     {
        "to":"goldTier", // here we decide who gets this reward. So if the affiliate is in goldTier, they get this reward
        "rewards":{
           "type":"cash", //the reward is of type cash
           "value":"totalSales * 0.20" // and the amount is 20% of total sales
        }
     },
     {
        "to":"silverTier",
        "rewards":{
           "type":"cash",
           "value":"totalSales * 0.15" // similarly, silver tier gets 15% of total sales as their compensation
        }
     },
     {
        "to":"bronzeTier",
        "rewards":{
           "type":"cash",
           "value":"totalSales * 0.10" //bronze tier gets 10% of their sales as their compensation
        }
     }
  ]
}

```

## Available functions
`salesVolume`

The total amount of purchases made by the affiliate
### Accepts
Object
### Properties
| Name | Description | Default
-------|-------------| ----- 
`period` | The period in which the sale volume is totaled. Supported values `lastmonth`,`lastquerter`, `alltime`,`yesterday`,`lastweek`,`last2weeks` | `alltime`
`sku` | Totals volume only for the products with the given SKUs. Multiple SKUs can be specified in a csv format eg. `SKU-1001, SKU-1002`
`notSku` | Totals volume only for the products with SKUs other then the specified SKUs
`type` | Type of sales to count. Supported values `personal`,`referral`,`any` | `any` 

***
`salesCount`

The total number of sales made by the affiliate

### Accepts
Object
### Properties
| Name | Description | Default
-------|-------------| ----- 
`period` | The period in which the sale volume is totaled. Supported values `lastmonth`,`lastquerter`, `alltime`,`yesterday`,`lastweek`,`last2weeks` | `alltime`
`type` | Type of sales to count. Supported values `personal`,`referral`,`any` | `any` 

***
`skuCount`,

Counts the total number of products/skus sold by the affiliate

###
### Accepts
Object
### Properties
| Name | Description | Default
-------|-------------| ----- 
`period` | The period in which the sale volume is totaled. Supported values `lastmonth`,`lastquerter`, `alltime`,`yesterday`,`lastweek`,`last2weeks` | `alltime`
`type` | Type of sales to count. Supported values `personal`,`referral`,`any` | `any` 
`sku` | Counts total items sold only for the given SKUs. Multiple SKUs can be specified in a csv format eg. `SKU-1001, SKU-1002`
`notSku` | Counts total items sold except other then the specified SKUs

***
`teamSalesVolume`

Total sales volume generated by the affiliate's network/downlines
### Accepts
Object
### Properties
| Name | Description | Default
-------|-------------| ----- 
`period` | The period for which the sale volume is totaled. Supported values `lastmonth`,`lastquerter`, `alltime`,`yesterday`,`lastweek`,`last2weeks` | `alltime`
`levels` | Totals sale volumes only for the specified levels. Specify multiple levels as `1,2,3,4,5` etc | All levels 
`sku` | Totals sale volumes only for the given SKUs. Multiple SKUs can be specified in a csv format eg. `SKU-1001, SKU-1002`
`notSku` | Totals sale volumes for products other then the specified SKUs
`downlineIs` | Total sales generated by the downlines only if the downline has the specific property. Multiple properties can be specified in CSV format

***
