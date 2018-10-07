## In this quick start guide I will cover the following things
* How to create a project using **ExicoShopifyFramework** 
* How to install the app to a actual shopify store 

### Install the project template
The easiest way to create a Shopify app using **ExicoShopifyFramework** is to use the ExicoShopifyApp template. Open up the command prompt and type in the following command

```
dotnet new -i ExicoShopifyApp
```

Now type in 

```
dotnet new 
```

And you should see that new **dotnet core**  project template has been added to your system called **ExicoShopifyApp**

## In this quick start guide I will cover the following things
* How to create a project using **ExicoShopifyFramework** 
* How to install the app to a actual shopify store 

### Install the project template
The easiest way to create a Shopify app using **ExicoShopifyFramework** is to use the ExicoShopifyApp template. Open up the command prompt and type in the following command

```
dotnet new -i ExicoShopifyApp
```

![Imgur](https://i.imgur.com/XJz6Hlv.png)

Now type in 

```
dotnet new 
```

And you should see that new **dotnet core**  project template has been added to your system called **ExicoShopifyApp**

![Imgur](https://i.imgur.com/lCzJvLV.png)



Now lets create a new Shopify app project using the template we just installed. Type 

```
dotnet new ExicoShopifyApp
```

The result would be something like this (I created the project inside an empty folder called demo; so my project name is demo.csproj)

![Imgur](https://i.imgur.com/WEgmcMW.png)



Now lets open the project in Visual studio 2017 (you can use any editor)  and have a look at the structure of the project

![Imgur](https://i.imgur.com/atamkOi.png)



The first thing is to update the ***Exico.Shopify.Web.Core*** nuget package.