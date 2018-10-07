## In this quick start guide I will cover the following things

- How to create a project using **ExicoShopifyFramework** 
- How to install the app to a actual shopify store 

### Install the project template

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



### Making minimum changes to the appsettings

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

Now the item names are pretty self explanatory. A detail description of all settings in the **appsettings.json** and **appsettings.Development.json** files as well the settings in the database (table name **SystemSettings**)  is discussed in a separate wiki page.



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

Now one last thing, **ExicoShopifyFramework** uses a database and for my case the default connection in the **appsettings.Developer.json** file is just perfect. If you need to change the connection string then change it; it is the very first setting of the settings file.

```json
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost\\SQLEXPRESS;Database=MyShopifyApp-DEVELOPMENT;MultipleActiveResultSets=true;Trusted_Connection=True"

  },
```



### Build, run and install our app on a Shopify store

We we build the app, lets just check whether our project has the latest **Exico.Shopify.Web.Core**

NuGet package. Open up the package manager console and execute the following command

```powershell
Update-Package Exico.Shopify.Web.Core
```

After that, we are sure that we are using the latest version so now lets build the project and there should not be any error while building. Now run the app and you should see something similar to this

[pic]

Once the app runs it also creates the database in the background. If I connect to my database server then I see that the database is indeed created 

[pic]

Now we close the app for a minute. 

(to be continued...)

