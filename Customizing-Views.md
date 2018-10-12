In this guide I will cover the following topics
- [How to customize/override default views](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Customizing-Views#how-to-customizeoverride-default-views)
- [Special view files](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Customizing-Views#special-view-files)

## How to Customize/Override Default Views
Exico Shopify Framework uses bootstrap CSS framework for styling its views. The views are razor cshtml files pre-compiled into the framework as dll. Almost each and every views that are rendered by the framework can be replaced by your own custom razor view. Each view is composed of a parent and several child views.So to change an entire page (parent view) or a single child view within the parent view all you need to know is the view name.Then create that view in your app's **views\shared** directory and you are done. 

Now the question is how do you know the name of the view! 
There are two ways to know the view name
1. [Using the **ViewNames** class](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Customizing-Views#1-using-the-viewnames-class)
2. [Using the **x-viewname** html attribute](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Customizing-Views#2-using-the-x-viewname-html-attribute)
### 1. Using the **ViewNames** Class
All view names are listed in the **ViewNames** class in the [ViewBagClasses.cs](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Domain/ViewModels/ViewBagClasses.cs) file.

Below is the content of the class

```csharp
public class ViewNames
{
	public const string SCRIPT_SECTION = "scripts";
	public const string STYLE_SECTION = "styles";
	public string ErrorPage = "XError";
	public string BuildNumber { get; set; } = "DefaultBuildNumber";
	public string VersionInfo { get; set; } = "DefaultVersionInfo";
	
	public DashboardViews Dashboard { get; set; } = new DashboardViews();
	public MetaViews Meta { get; set; } = new MetaViews();
	public MyProfileViews MyProfile { get; set; } = new MyProfileViews();
	public ShopifyViews Shopify { get; set; } = new ShopifyViews();
	public WebMsgViews WebMsg { get; set; } = new WebMsgViews();
	public NavBarViews NavBar { get; set; } = new NavBarViews();
	public AccountViews Account { get; set; } = new AccountViews();
	public LogoViews Logo { get; set; } = new LogoViews();
	public HomeViews Home { get; set; } = new HomeViews();
	public FooterViews Footer = new FooterViews();
}
```
>An instance of this **ViewNames** class is available in any controller that inherits the [Exico.Shopify.Web.Core.Controllers.BaseControllers.ABaseController](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Controllers/BaseControllers/ABaseController.cs) class and also available in the **ViewBag.Views** variable during run time.

#### Example 1
Let's go over a small exercise of finding out the view name of the _My Profile index page_. Let's  say we need to customize the My Profile index view.And If you haven't changed anything in the settings then the default controller for rendering profile page is [MyProfile](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Web.Core/Controllers/DefaultControllers/MyProfileController.cs). Now Let's go back to the  class **ViewNames** in file  [ViewBagClasses.cs](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Domain/ViewModels/ViewBagClasses.cs) where view names are listed and find out a class property that matches with the profile rendering controller name.If you look closely you will see a object type property called **MyProfileViews**.Now jump to the definition of the **MyProfileViews** class (in the same file  [ViewBagClasses.cs](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Domain/ViewModels/ViewBagClasses.cs)), the content looks like this

```csharp
public class MyProfileViews
{
    public string Index { get; set; } = "MyProfileIndex";
    public string IndexDefaultContent { get; set; } = "_MyProfileIndexDefaultContent";
    public string IndexOptionalContent { get; set; } = "_MyProfileIndexOptionalContent";
    public string ChangePlan { get; set; } = "MyProfileChangePlan";
}
```
In that above class you can see few string properties, these property values directly correspond to a single view name. Any value that starts with underscore is a child view, that is it is being called and rendered inside another view (parent view). We see a property called **Index** it means that this is the Index action's parent view name. Then we see two more properties that has the word **Index** in them ;  **IndexDefaultContent** and **IndexOptionalContent**. This means that **Index** has two children. **IndexDefaultContent** renders the default content and then **IndexOptionalContent** is called to render optional content(if available).

Now back to our exercise, if we we want to replace the default content of the _My Profile_'s _Index_ action content then we create a view called **_MyProfileIndexDefaultContent.cshtml** inside our **views\shared** directory and we will be done. But we we want to have the default content but add another section after that than we create a view **_MyProfileIndexOptionalContent.cshtml** in the **views\shared** directory and system will render it after rendering the **_MyProfileIndexDefaultContent.cshtml** view. And lastly if we want to completely change the layout and content for the _MyProfile's _Index_ action then we create a view called **_MyProfileIndex.cshtml** inside the same **views\shared** directory.Now if we run the app and try to access _MyProfile\Index_ then our view will be loaded instead of the system default.



#### Example 2

When the app is installed on a store for the first time and you access it from store admin, it takes you to **dashboard\index** and you see this view

![Imgur](https://i.imgur.com/qR6ilvO.png)

Well this page already tells you do create a view called **_DashboardIndexDefaultContent.cshtml** in that **views\shared** directory to replace the content. We can blindly do that or we can dig a little deeper. Let's pretend that we do not know the name of the view. Let's do it step by step to find it out

1. Open file  and find the **ViewNames** class

2. Look for the  property name starts with  **Dashboard ** (the controller name)

   Aha! found it  

   ```csharp
   public DashboardViews Dashboard { get; set; } = new DashboardViews();
   ```

3. Now let's find the the definition of class **DashboardViews** 

4. Aha found that one too!! In the same [ViewBagClasses.cs](https://github.com/ishahrier/ExicoShopifyFramework/blob/Development/eXico.Shopify.Domain/ViewModels/ViewBagClasses.cs) file

```csharp
public class DashboardViews
{
   public string Index { get; set; } = "DashboardIndex";
   public string IndexDefaultContent { get; set; } = "_DashboardIndexDefaultContent";
   public string IndexOptionalContent { get; set; } = "_DashboardIndexOptionalContent";
   public string PlanDoesNotAllow { get; set; } = "DashboardPlanDoesNotAllow";
   public string Support { get; set; } = "DashboardSupport";
   public string SupportDefaultContent { get; set; } = "_DashboardSupportDefaultContent";
   public string SupportOptionalContent { get; set; } = "_DashboardSupportOptionalContent";
   public string SupportContactusForm { get; set; } = "_DashboardSupportContactUsForm";
   public string SupportOurAddress { get; set; } = "_DashboardSupportOurAddress";
   public string ConsiderUpgradingPlan { get; set; } = "DashboardConsiderUpgradingPlan";
}
```


5. As you can see it has quite a number of properties. But we are interested in the ones that starts with our action name **Index**

```csharp
public class DashboardViews
{
    public string Index { get; set; } = "DashboardIndex";
    public string IndexDefaultContent { get; set; } = "_DashboardIndexDefaultContent";
    public string IndexOptionalContent { get; set; } = "_DashboardIndexOptionalContent";
    //...............
}   
```

**Index** ( DashboardIndex.chtml) is the parent view which renders **IndexDefaultContent** (_DashboardIndexDefaultContent.cshtml) inside of it and gives you the default view.

> Ignore **_DashboardIndexOptionalContent** for now.

Now lets create a view  **_DashboardIndexDefaultContent.cshtml** in our app's **views\shared folder** 

![Imgur](https://i.imgur.com/o5rjLPN.png)

And we get this now

![Imgur](https://i.imgur.com/6U1VWzx.png)

### 2. Using the x-viewname html attribute
This is the easiest way for finding the view name to replace a default view with your custom view file.

In the **appsettings.json/appserttings.Development.json** file there is a setting (in [Settings](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Settings#1-appsettingsjson-files)) called **PrintViewname**.
If you assign value **1** to that setting then Exico Shopify Framework will add a custom html attribute to every parent div of every views (razor cshtml) it renders.  Below is the screen shot of the plan/subscription choosing step showing the  subscription pricing table during installation process. It is rendering the default look for that step. But if you want to change the color, look and feel or even structure of that orange pricing table using **x-viewname** then you have to go to html source of that page.Once you are in the html source you will see **x-viewname** attributes for different divs. It will also give you an idea about two things 

1. Where in the hierarchy that pricing  div is (i.e. the immediate parent is shopifychooseplan.chtml** and the root parent is the **_Layout.cshtml** )
2. What is the name of the view that you should use to create a new view in order to override the default one.

![Imgur](https://i.imgur.com/uFSmmu7.png)
As you can see I am using developer tool on chrome and I can exactly pinpoint that orange div using **inspect** tool. And once I select it I can see that the view that is responsible for rendering the orange pricing div is called **_ShopifyChoosePlanRenderer.cshtml**. Now if I create a view named **_ShopifyChoosePlanRenderer.cshtml** in my **views\shared** directory then system will use your view instead of the default orange pricing table.

>One interesting thing, if you are okay with the pricing table structure but only want to change the CSS(may be for changing font, color etc) then you can just override the **_ShopifyChoosePlanRenderingCss.chtml** (by creating a view using the same name in the **views\shared** folder).Have your custom CSS in there and the default pricing table will be rendered using your CSS rules.

## Special View Files
There are some views that do not render directly as view. But they do some important tasks.
For example what if you need to add few html meta fields or what if you need to include a css in the main layour so that it is loaded for ever page?
To address these issues the framework has some special views. They are in fact razor files but instead of directly spitting out HTML they add html non-rendering elements into your views.

Let's go back to the [ViewNames]() class once again
```csharp
public class ViewNames
{
	public const string SCRIPT_SECTION = "scripts";
	public const string STYLE_SECTION = "styles";
	public string ErrorPage = "XError";
	public string BuildNumber { get; set; } = "DefaultBuildNumber";
	public string VersionInfo { get; set; } = "DefaultVersionInfo";
	//......skping few lines
	public MetaViews Meta { get; set; } = new MetaViews();
	//......skping remaining lines
}
```

Lets first talk about this **ErrorPage** (*XError.cshtml)* is used to render any error generated by the system.An instance of [ErrorViewModel]() is passed to this view to render the error details. 

```csharp
public string ErrorPage = "XError";
```

> Note that error details are shown based on IP addresses. If your IP address is listed as **Privileged IP** (see the [Settings](https://github.com/ishahrier/ExicoShopifyFramework/wiki/Settings) for more details) only then full details is revealed.

---

As for the 

```csharp
public const string SCRIPT_SECTION = "scripts";
public const string STYLE_SECTION = "styles";
```
They are the section names that you can use to render some CSS or JavaScript from any view. Section **styles** is rendered in the **Header** section of the page and the **scripts** section is rendered at the end of the **body** tag.

For example if you have a view_ myView.cshtml_ and you want to write some CSS for view but you want to put it inside the **Header** tag, then in your _myView.cshtml_ file do the following

```html
@section styles{
  <style>
	//your awesome css
 </style>
} 
```

Same goes for the JavaScript.If you write JavaScript anywhere in the _myView.cshtm _like below

```html
@section  scripts{
   <script type='text/JavaScript'>
	//your JavaScript code
  </script>
}
```
then your JavaScript will be placed to the bottom of the **body** tag.