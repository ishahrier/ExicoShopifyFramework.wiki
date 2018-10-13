When you create a project using the the **ExicoShopifyApp** template you get the following controller already created for you in the project **controllers** folder.

- AccountController
- DashboardController
- HomeController
- MandatoryWebHookController
- MyProfileController
- ShopifyController
- UninstallController


In this guide we will discuss these controllers and their internal methods that you can override depending on your situations. Also we will discuss that you want to create your own controller then which controller you extend and when.



## AccountController

Account controller extends the [ABaseAccountController](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Controllers/BaseControllers/ABaseAccountController.cs) controller.  Two most important things it does are **Logs in** and **Logs off** a user. Beside these two functionalities the parent class has couple of  non action virtual methods that you might want to override if you want 

 ```csharp
public virtual async Task LogOffHappened(AppUser user) 
 ```
>This is called when a user is logged off. So if you want to do something when user logs off then override this method and do it there.

```csharp
 public virtual async Task LogInHappened(AppUser user) 
```

> This is one called when a user (store) logs into the app. So override it if you need to do something upon user(store) login.

```csharp
public virtual async Task LoginErrorHappened(LoginViewModel data)
```

>This one gets on in case of error during log in process. So override it if you need to know the details or take some actions in such scenarios. 



This is all you have to know about account controller. Now the default name is *AccountController* because if of the [ACCOUNT_CONTOLLER ](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Settings#2-database-settings) in the database setting.



## DashboardController


(WIP)