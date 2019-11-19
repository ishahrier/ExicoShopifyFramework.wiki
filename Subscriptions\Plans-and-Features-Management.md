## What is a 'Subscription'

A subscription means a payment agreement, that a customer subscribed to. It is a monthly recurring payment that the subscribed customer will be charged by Shopify every 30 days. For more information on recurring charge please refer to Shopify API documentation [API](https://help.shopify.com/en/api/reference/billing/recurringapplicationcharge)

## How to enforce 'Subscription'

If you want to make sure that only subscribed users should be able to access a certain area/features

of the app then you have two options

1.  Extend the [**ABaseSubscriberController**]( https://github.com/ishahrier/ExicoShopifyFramework/wiki/Built-in-Controllers#abasesubscribercontroller ) controller.  (Recommended)

2. Use [**RequireSubscription** ]( https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Filters/RequireSubscription.cs ) filter.

   

## What is a 'Plan' and a 'Feature'

**Plan**: A Plan is a subscription level. You can also refer to it as subscription plan too. A higher level subscription plan is more expansive to subscribe and provides more functionalities to the  customer.

**Feature:**  App features is a list of functionalities that are associated with a plan/subscription.

**Example**: Lets say you build an app that can create PDF catalog using the storefront products. You decided to create three levels of plans/subscriptions. They are priced differently and have different functionalities.

> 1. Basic Plan  ($5.99 / month)
>
>        1.1   Add products using  product custom collections only
>
>        1.2    Max 200 products per catalog
>
> 2. Standard Plan ($7.99 / month)
>
>        2.1  Products can be added from custom and smart collection
>
>        2.2  Max 400 products per catalog
>
> 3. Pro Plan ($10.99 / month)
>
>        3.1 Products can be added from custom/smart collections, vendor type, product type
>
>        3.2 Unlimited number of products per catalog>    
>
>    In this above example, we have three **Plans** and each of them has two Fractures
>



## How to add 'Plans'/'Subscription Levels'

As of now there is no administration screen to manage  'Subscription Plans' and associated 'Features'. However an initial list of plans (with features) can be listed in the *appsettings.json file* and it will be picked up during the app start time and inserted in the database.

```
  "PlansSeed": [
    {
      "Name": "Standard", // name of the plan
      "TrialDays": 5,     // free days 
      "IsTest": true,     // credit card wont be chared in test mode
      "DisplayOrder": 1,  // display sequence
      "Price": 5.99,      //usd
      "Description": "This is a standard plan",
      "Footer": "Plan footer text",
      "Active": true,     // show this plan 
      "IsDev": false,     // if true, only developer will see this plan  
      "IsPopular": true,  // if you want to mark a plan as featured plan
      "PlanDefinitions":  // define the list of features here
      [    
        {
          "OptionName": "MaxProducts",
          "OptionValue": "400",
          "Description": "400 products per catalog"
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

To enforce a plan or a specific feature use  [RequirePlan]( https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Filters/RequiresPlan.cs ) filter.

If you want to check if a user has a specific plan subscribed to be able to enjoy a feature. Then use the filter  like below. 

```c#
[TypeFilter(typeof(RequiresPlan), Arguments = new object[] { 1 /*plan id*/ }, Order = RequiresPlan.DEFAULT_ORDER)]
public IActionResult MyAwesomeFeatureAction(){
    .......
}
```

If you need to check user's plan and also want to check an one of its option's value of the plan then follow this example.  Lets say there is a plan with id =1 and we need to check if one of the options/features (coming from plan definitions table) of this plan called 'CanDoThat' has a value of  '1'.  If it  is '1' only then the user is allowed to access that particular feature (controller action).



```c#
[TypeFilter(typeof(RequiresPlan), Arguments = new object[] { 1 /*plan id*/, "CanDoThat","1" }, Order = RequiresPlan.DEFAULT_ORDER)]
public IActionResult MyAwesomeFeatureAction(){
    .......
}
```



TODO : Instead of ID in future you can supply plan name. I think that would be more convenient. Also I want to be able to pass a list of plan names and options and their values to determine if the user should  allowed to access a feature or not. 