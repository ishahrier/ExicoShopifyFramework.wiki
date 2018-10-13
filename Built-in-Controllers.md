## Base Controllers

(WIP)



## Default Controllers

When you create a project using the the **ExicoShopifyApp** template you get the following controllers already created for you in the project's **controllers** folder.

- AccountController
- DashboardController
- HomeController
- MandatoryWebHookController
- MyProfileController
- ShopifyController
- UninstallController

In this guide we will discuss these controllers and their internal methods that you can override depending on your situations. Also we will discuss that you want to create your own controller then which controller you extend and when.



### AccountController

Account controller extends the [ABaseAccountController](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Controllers/BaseControllers/ABaseAccountController.cs) controller.  Two most important things it does are **Logs in** and **Logs off** a user. Beside these two functionalities the parent class has couple of  non action virtual methods that you might want to override if you want 

```csharp
public virtual async Task LogOffHappened(AppUser user) 
```

> This is called when a user is logged off. So if you want to do something when user logs off then override this method and do it there.

```csharp
 public virtual async Task LogInHappened(AppUser user) 
```

> This is one called when a user (store) logs into the app. So override it if you need to do something upon user(store) login.

```csharp
public virtual async Task LoginErrorHappened(LoginViewModel data)
```

> This one gets on in case of error during log in process. So override it if you need to know the details or take some actions in such scenarios. 



This is all you have to know about account controller. 

> Now the default name is *AccountController* because if of the [ACCOUNT_CONTOLLER ](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Settings#2-database-settings) in the database setting.



### DashboardController

This controller inherits from [ABaseAppDashBoardController](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Controllers/BaseControllers/ABaseAppDashboardController.cs) controller which also inherits from [ABaseSubscriberController](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Controllers/BaseControllers/ABaseSubscriberController.cs). 



> [ABaseSubscriberController](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Controllers/BaseControllers/ABaseSubscriberController.cs)  ensures that no one can access a controller (that inherits from it) unless it is a paid valid user (store).
>
> That why dashboard controller and couple other controller inherits from [ABaseSubscriberController](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Controllers/BaseControllers/ABaseSubscriberController.cs)to make sure the accessor is a valid subscribed app user.



 [ABaseAppDashBoardController](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Controllers/BaseControllers/ABaseAppDashboardController.cs) has methods for rendering the default support page, sending support emails and showing the index page where user will land with after logging on to the app.

Typically you do not have to override any method here. Mostly you would want to have a custom view for the controller's index action. For that you can just override the view. Know more on overriding/customizing view [here](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Customizing-Views).

There are also two interesting action method in this controller that deserve a little bit attention.

```csharp
public virtual async Task<IActionResult> ConsiderUpgradingPlan()
```

This is called and a default view is rendered in cases where system detects that the current plan is not enough for the for a particular request. You can always redirect to this method from anywhere if you would like to tell user that he/she should consider upgrading the app subscription plan. 

```csharp
public virtual async Task<IActionResult> PlanDoesNotAllow()
```

This is kind of like the previous one. But sometimes you just do not suggest the user to upgrade the plan, but want to be a bit straight forward and tell him request got cancelled 9to do something) because your plan doesn't support it.



For now this is all about the **DashboardController**. If you need to know more please visit the source code. 

> The name of the controller comes from the [DASHBOARD_CONTOLLER ](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Settings#2-database-settings) in the database setting.

