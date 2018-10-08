## In this quick intro guide I will cover the following things

- How to create a project using **ExicoShopifyFramework** 
- How to install the app to a actual shopify store 
- Walk over few built-in features of the ExicoShopifyFramework

### 1. Install the project template

The easiest way to create a Shopify app using **ExicoShopifyFramework** is to use the ExicoShopifyApp template. Open up the command prompt and type in the following command

```powershell
dotnet new -i ExicoShopifyApp
```

![Imgur](https://i.imgur.com/yymS3FP.png)

Now type in 

```powershell
dotnet new 
```

And you should see that new **dotnet core**  project template has been added to your system called **ExicoShopifyApp**

![Imgur](https://i.imgur.com/lCzJvLV.png)



Now lets create a new Shopify app project using the template we just installed. Type 

```powershell
dotnet new ExicoShopifyApp
```

The result would be something like this (I created the project inside an empty folder called demo; so my project name is demo.csproj)

![Imgur](https://i.imgur.com/WEgmcMW.png)



Now lets open the project in Visual studio 2017 (you can use any editor)  and have a look at the structure of the project

![Imgur](https://i.imgur.com/atamkOi.png)



> The first thing to do after creating a project using the template is to update the ***Exico.Shopify.Web.Core*** nuget package.



### 2. Making minimum changes to the appsettings

Now open up the **appsettings.Development.json** file and find the section called **SettingsSeed**

The minimum requirement to be able to install this newly created app of ours into any Shopify store is to modify the **SettingsSeed** for this section. Out of the box the that section would look something like this

```json
  "SettingsSeed": {
    "SECRET_KEY": "shopify-app-secret-key", /*from your partners dashboard*/
    "API_KEY": "shopify-app-api-key", /*from your partners dashboard*/
    "PRIVILEGED_IPS": "127.0.0.1", /*comma seperated ips*/
    "SEND_GRID_API_KEY": "sendgrid-api-key", /* get the free one https://sendgrid.com/pricing/ */
    "APP_BASE_URL": "https://localhost:44300", /*no trailing slash*/
    "APP_VERSION": "1.0.0",
    "SHOPIFY_EMAILS_FROM_ADDRESS": "an_email_address",
    "SHOPIFY_EVENT_EMAIL_SUBSCRIBERS": "email_addresses_comma_seperated",
    "APP_NAME": "My Shopify App",
    "APP_SUPPORT_EMAIL_ADDRESS": "aupport_email_address"
  },
```

Now the item names are pretty self explanatory. A detail description of all settings in the **appsettings.json** and **appsettings.Development.json** files as well the settings in the database (table name **SystemSettings**)  is discussed in the [Settings](https://github.com/ishahrier/ExicoShopifyFramework/wiki/5.-Settings) wiki page.



> However, because this guide is to enable you to quickly see the framework up and running without doing too much work, we will be running this app on local development machine (with https) and a local MSSQL database server will be used and also we are not interested in seeing the web hooks in action right now (because Shopify won't accept localhost as a part of the URL; even though technically we can do it using [ngrok](https://ngrok.com/) or something similar like that. But I am going to do it in this quick introduction page.



Now the only items that we will be changing are 

- SECRET_KEY (get it from the app setup page within the Shopify partner dashboard)

- API_KEY (get it from the app setup page within the Shopify partner dashboard)

  ![Imgur](https://i.imgur.com/7EzdNqn.png)

- SEND_GRID_API_KEY ([SendGrid](https://sendgrid.com))

- APP_BASE_URL (if you wish to run the app on different port on local machine)

- SHOPIFY_EMAILS_FROM_ADDRESS  

- SHOPIFY_EVENT_EMAIL_SUBSCRIBERS

- APP_SUPPORT_EMAIL_ADDRESS



> **ExicoShopifyFramework** uses *SendGrid* to send emails. *SendGrid* offers free plan (40k emails first 30 days then 100 emails/day) which is perfect for me. I  use their paid plan for other projects. However **ExicoShopifyFramework** is flexible enough that it allows you to write your own email plugin and hook it up with the core engine. You implement a simple interface and register that as your email service and you are done. 



Finally use same or different email address for the last three settings of the above list. It a quick start demo so using same email is better in my opinion. And again purpose of these settings along with all other framework settings are discussed in the settings wiki page.

Now one last thing, **ExicoShopifyFramework** uses a database and for my case the default connection in the **appsettings.Developer.json** file is just perfect. If you need to change the connection string then change it; it is the very first setting of the **appsettings.Developmenr.json** file.

```json
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost\\SQLEXPRESS;Database=MyShopifyApp-DEVELOPMENT;MultipleActiveResultSets=true;Trusted_Connection=True"

  },
```



### 3. Build and run the app  and create database

Before we build the app, lets just check whether our project has the latest **Exico.Shopify.Web.Core**

NuGet package. Open up the package manager console and execute the following command

```powershell
Update-Package Exico.Shopify.Web.Core
```

Now lets build the project and it should compile without error. Run the app and you should see something similar to this

![Imgur](https://i.imgur.com/YhEm5s6.png)

Once the app runs it also creates the database in the background. If you connect to your database server then you should see the database is indeed created 

![Imgur](https://i.imgur.com/8t7C6Yc.png)



### 4. App settings in Shopify partner dashboard

Now we have everything set up. Lets try installing our app into a development store. Assuming that you already created an app using Shopify partner dashboard. If you do not have an app created using the partner dashboard yet, then it time now.

For this demo I created one called **Exico Shopify Test App - Local Machine**

I will now go to the setup of the application and walk you over my settings (you have have similar settings)

![Imgur](https://i.imgur.com/wbwrfPJ.png)



Our local app is running on https://localhost:44300/ so my settings look like this

![Imgur](https://i.imgur.com/aaeRiNt.png)



> In this above settings you can see that all these requests are going to be handled by **Shopify** controller. It is a built in controller provided by the framework. Details about this and other built in controllers can be found in the  [Anatomy of default controllers](https://github.com/ishahrier/ExicoShopifyFramework/wiki/3.-Anatomy-of-default-controllers) page.



As for the mandatory controller settings leave them blank for now.

![Imgur](https://i.imgur.com/CXeUslP.png)



> The framework **does** come with handlers that can handle the **mandatory** webhooks. But since we are running our app locally Shopify won't Accept the URLs  because they will have localhost in the URL. Unacceptable for Shopify but technically correct values for these above settings , in our case, are :
>
> ![Imgur](https://i.imgur.com/UMUjHcK.png)
>
> NOTE: **MandatoryWebHooks** is a built in controller.



Now lets do one more thing, since our app is running locally ; let's just disable **Shopify Embedded App Sdk** 

![Imgur](https://i.imgur.com/2sRNmsC.png)

### 4. Let's install the app

In this step you need to create a development store if you do not have one already. I already created one called https://dev-3-store.myshopify.com (owner email is ishahrier@exico.ca)

Our goal is to install our demo app in this store. Now our app is running locally and it is not listed in the app store yet. So we need to install this manually. To install it manually on a development store do the following steps from the app setup page **More Actions->Install on development store**

![Imgur](https://i.imgur.com/OVP8xfs.png)



Then choose the development store (in this the store is https://dev-3-store.myshopify.com) 

![Imgur](https://i.imgur.com/0R3a4gc.png)



Hitting **install app on store**  will start the installation process and the framework will take over and handle the rest of the process (assuming our demo app is still running on local machine).

These are the following steps that will occur one after another as a part of the installation process and all of these steps will be handled by the **Exico Shopify Framework ** ; you do not  write a single line of code !



First screen that appears is this

![Imgur](https://i.imgur.com/qavNmosh.png)

>
>
>   The two permissions that are listed above are coming from our **appsettings.Developer.json** file's following section. Add remove permissions according to your need. 
>
> ```json
>     "Permissions": [
>       "read_inventory",
>       "write_inventory"
>       /* see the list here https://help.shopify.com/en/api/getting-started/authentication/oauth/scopes */
>     ],
> ```



Now click on the **Install unlisted app** you will see this screen

![Imgur](https://i.imgur.com/At6BPiBh.png)

> This **Test** plan is also comming from **appsettings.Development.json** file's following section.
>
> ```json
>   "PlansSeed": [
>     {
>       "Name": "Test",
>       "TrialDays": 5,
>       "IsTest": true,
>       "DisplayOrder": 1,
>       "Price": 0.01,
>       "Description": "This is a test plan",
>       "Footer": "Test footer.",
>       "Active": true,
>       "IsDev": false,
>       "IsPopular": true,
>       "PlanDefinitions": [
>         {
>           "OptionName": "Feature1",
>           "OptionValue": "Value1",
>           "Description": "Enables feature1"
>         }
>       ]
>     }
>   ],
> ```
>
> When we started our app the app created this plan inside the database using this setting, in the **Plans** and **PlanDefinitions**  table and now it is being loaded from database (after first read it is cached in memory though).



Now if you click in the subscribe button . Framework will handle your request and redirect you back to a new screen within the Shopify app to confirm the subscription charge

![Imgur](https://i.imgur.com/18lbjTDh.png)



Now if you decline the charge the framework will handle it and take appropriate step. But for our demo we will click **Approve charge ** to **complete** with the installation.

And that will be handled by the framework and will grant you immediate access to the app's dashboard.

![Imgur](https://i.imgur.com/qR6ilvOh.png)

### 5. Checkout few built in features that ship with the ExicoShopifyFramework

And now that we have successfully installed our demo app running on our local machine in the development store!!! Let's checkout some features of the framework.To do that go to the **Apps ** section in your development store. You will find that our app is listed as installed app :-). Click on the app name and it will take you to the app **dashboard** page. 

![Imgur](https://i.imgur.com/ldEjSEQh.png)



Now if you click on the app it will again take you to the dash board again. Once you are in you click on the **MyProfile** and you will see that the framework provides has nice profile page built into it. 

![Imgur](https://i.imgur.com/uUmAi0y.png)

Now click on the **Support**  button and you will see the build in support page

![Imgur](https://i.imgur.com/wLlo8p5.png)

> Note that all (razor cshtml) views rendered by the framework are customizable. You can replace the default look and feel with custom templates. How to replace these default pages with your own pages are discussed in [Customizing views](https://github.com/ishahrier/ExicoShopifyFramework/wiki/4.-Customizing-Views) wiki page.



Now during this installation in the background the framework has already produced three emails and sent to the appreciate recipients. There are total **three** emails that are sent during the installation process

1. An email to the app developer saying that some shop (in our case *dev-3-store*) has installed our app.

   ![Imgur](https://i.imgur.com/1UVhVWW.png)

2. A welcome message to the store owner with default welcome message (you can customize the message according to your need, we will see the details in the [settings](https://github.com/ishahrier/ExicoShopifyFramework/wiki/5.-Settings) wiki page).

   ![Imgur](https://i.imgur.com/6rADfFx.png)

3. An error event email. 

   ![Imgur](https://i.imgur.com/Y2RDae0.png)

   Because we did not specify the uninstall or any webhook definitions in the **appsettings.Development.json**  file,

   ```json
     "WebHooks": [
       /*{
         "Topic": "orders/create",
         "Callback": "callback-url"
       } */
     ],
   ```

   So the framework auto generated the uninstall webhook for us and it was using the app base URL setting from the database (that was seeded from the *appsettings.Development.json* file)

   ```json
     "SettingsSeed": {
   	....
       "APP_BASE_URL": "https://localhost:44300", /*no trailing slash*/
       ....
       }
   ```

   So the URL it generated was something like below and the creation of the hook failed because the URL contains **localhost** and Shopify will not allow any URL that contains **localhost** as a part call back URL for any webhooks. As a result Shopify API threw an exception and the framework notified us about this exception via email.

   ```powershell
   https://localhost:44300/AppUninstall/AppUninstalled?userId=[some-guid]
   ```

   > **AppUninstalled**  is a built in controller. We will talk about built in controllers in the [Anatomy of default controllers](https://github.com/ishahrier/ExicoShopifyFramework/wiki/3.-Anatomy-of-default-controllers) wiki page.



So, in summary, you get all of these pages,functionalities  and many more right out of the box when you use **Exico Shopify Framework**. This framework is extremely **customizable** , almost anything can be replaced by your custom implementation. Please browse other wiki pages and learn more!



Happy coding!!