## What is a 'Plan' and a 'Feature'



**Plan**: A Plan is a subscription level. You can also refer to it as subscription plan too. A higher level subscription plan is more expansive to subscribe and provides more functionalities to the  customer.

**Feature:**  App features is a list of functionalities that are associated with a plan/subscription.

**Example**: Lets say you build an app that can create PDF catalog using the storefront products. You decided to create three levels of plans/subscriptions. They are priced differently and have different functionalities.

1. Basic Plan  ($5.99 / month)

   ​    1.1   Add products using  product custom collections only

   ​    1.2    Max 200 products per catalog

2. Standard Plan ($7.99 / month)

   ​    2.1  Products can be added from custom and smart collection

   ​    2.2  Max 400 products per catalog

3. Pro Plan ($10.99 / month)

   ​    3.1 Products can be added from custom/smart collections, vendor type, product type

   ​    3.2 Unlimited number of products per catalog

   

   In this above example, we have three **Plans** and each of them has two Fractures

   

## How to add 'Plans'/'Subscription Levels'

As of now there is no administration screen to manage  'Subscription Plans' and associated 'Features'. However an initial list of plans (with features) can be listed in the *appsettings.json file* and it will be picked up during the app start time and inserted in the database.

```json
  "PlansSeed": [
    {
      "Name": "Test",
      "TrialDays": 5,
      "IsTest": true,
      "DisplayOrder": 1,
      "Price": 0.01,
      "Description": "This is a test plan",
      "Footer": "Test footer.",
      "Active": true,
      "IsDev": false,
      "IsPopular": true,
      "PlanDefinitions": [
        {
          "OptionName": "Feature1",
          "OptionValue": "Value1",
          "Description": "Enables feature1"
        }
      ]
    }
  ]
```

Please refer to the [Settings](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Settings#1-appsettingsjson-files) page for details.

But what if you want to delete/modify or even add a new Plan and Features after the app is started. As I said before there is no administration screen for that; you will have to go to the database and add manually.

> There are two tables you have to manually entered the data in.
>
> 1. **Plans**       (where you store the plan descriptions)
>
>    <kbd>![](https://github.com/ishahrier/images/blob/master/plan%20table.png)</kbd>
>
> 2. **PlanDefinitions** (where you store plan specific features)
>
>    ![](https://github.com/ishahrier/images/blob/master/plan%20definitions%20table.png)



## How to use 'Plan' and 'Features'

