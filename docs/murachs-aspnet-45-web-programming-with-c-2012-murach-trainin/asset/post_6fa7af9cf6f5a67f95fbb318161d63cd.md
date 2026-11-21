
## The _Layout.cshtml file

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width" />
<title>@ViewBag.Title</title>
@Styles.Render("~/Content/css")
@Scripts.Render("~/bundles/modernizr")
<link href="~/Content/Main.css" rel="stylesheet" />
@RenderSection("css", required: false)
</head>
<body>
<header><img src="~/Content/Images/banner.jpg" alt="Store" /></header>
<aside>
<nav>
<ul id="menu">
<li>@Html.ActionLink("Home", "Index", "Home")</li>
<li>@Html.ActionLink("Order", "Index", "Order")</li>
<li>@Html.ActionLink("Cart", "List", "Cart")</li>
<li>@Html.ActionLink("Contact Us", "Contact", "Home")</li>
</ul>
</nav>
</aside>
<section>
@RenderBody()
</section>
<footer>
@RenderSection("footer", required: false)
<div id="copyright">
&copy; @DateTime.Now.Year - My ASP.NET MVC Application</p>
</div>
</footer>
@Scripts.Render("~/bundles/jquery")
<script src="~/Scripts/halloween.js" type="text/javascript"></script>
@RenderSection("scripts", required: false)
</body>
</html>
```

## Description

- The layout view is in the _Layout.cshtml file in the Shared view folder. This view is similar to a master page, and this file is automatically created when you use the Basic or Internet Application template.
- The _ViewStart.cshtml file in the Views folder is also created automatically, and it is similar to setting the master page for the application in the web.config file.
- The RenderBody and RenderSection Razor methods are similar to master page content placeholders.
- By default, the layout view contains several Styles.Render and Scripts.Render methods. These render the default styles and scripts in the Content and Scripts folders. You can also use traditional style and script elements in a layout view.

## How to work with regular views

Figure 24-10 shows the Home page of the Shopping Cart MVC application, and the controller action method and view that produced it.

The Index action method in this figure returns a ViewResult object in response to an HTTP GET request. Because there are no other action methods named Index in the controller, you don’t have to add the HttpGet attribute to the method. Including it, though, makes it clear when this action method will be called.

This action method loads string data into the ViewBag and ViewData objects. The ViewData object is a dictionary collection that stores data as key/value pairs. The key is a string data type and the value is stored as an object data type. The ViewBag key, by contrast, is a dynamic object. This means that you add properties to it on the fly, and it dynamically adds the properties and determines their data types. Under the covers, this object stores these properties in the ViewData dictionary and handles the type casting.

One thing to note about the Index action method is that it loads hard-coded strings as data. This is to keep the example simple, but in real life you wouldn’t want to hard code data in a controller.

The Index.cshtml view file in this figure is located in the Home subfolder of the Views folder. That’s because it’s associated with the Index action method of the Home controller. As you learned earlier, naming the view this way and placing it in this location allows the MVC framework to hook it up with its controller.

This view starts with a block of Razor code that contains a ViewBag.Title property assignment. This code block and assignment are added by default when you create the view. You can also add any other code that you might use in your view to this code block. For instance, this example creates a string variable named day that holds the name of the current day of the week.

The view then adds a link to an external style sheet called Home.css that is located in the Content folder. It adds this link by using a Razor @section code block. As you may recall from the last figure, anything within the @section code block will be rendered by the RenderSection method in the layout view that has the same name.

Next, the view works with the data sent by the action method of the controller. First, it adds the HeaderText property of the ViewBag object inside the h1 element. Then, it adds the FooterText property of the ViewData collection to the footer @section block. Note that the data from the ViewData needs to be cast, but the data from the ViewBag object doesn’t. You should know, however, that you won’t have IntelliSense support for either object.

This view also adds the day variable declared in the opening block to a div element. It does this using Razor’s inline data binding.

## A regular view: Home/Index

![](img/5851b0288f4f8850a77a096ee3768af3_804_0.png)

## The HomeController Index action method

```
[HttpGet]
public ViewResult Index() {
    ViewBag.HeaderText = "Welcome to the Halloween Store";
    ViewData["FooterText"] = "Where every day is Halloween!";
    return View();
}
```

## The Home/Index.cshtml view

```
@{
    ViewBag.Title = "Shopping Cart";
    string day = DateTime.Now.DayOfWeek.ToString();
}
@section css {
    <link href="~/Content/Home.css" rel="stylesheet" />
}
<h1>@ViewBag.HeaderText</h1>
<div>Thank you for visiting us this beautiful @day!</div>
@section footer {
    <p>@ViewData["FooterText"].ToString()</p>
}
```

## Description

- The text you place in the ViewBag.Title object is added to the layout view's title element.
- Data in the ViewData object must be typecast. Data in the ViewBag object is dynamically typed and doesn't need to be cast. Neither has IntelliSense support.
- A Razor @section code block is rendered by a RenderSection method in the layout view that has the same name.

## How to work with strongly-typed views

Figure 24-11 shows the Contact Us page of the Shopping Cart MVC application, and the controller action method and view that produced it. Like the Index action method in the previous figure, the Contact action method in this figure returns a ViewResult object in response to an HTTP GET request. Unlike the Index action method, the Contact action method doesn’t use the ViewBag or ViewData objects to send data to the view.

Instead, the action method creates an instance of the ContactViewModel object. You may remember from the figure on models that the Contact view model contains contact information that’s hard-coded in read-only properties like Email and Phone. If you need to work with hard-coded data like this, putting the data in a view model is better than hard coding it in the controller.

Once the action method has retrieved the data, it sends the data to the view by passing the Contact view model as a parameter to the View method. Objects that are passed in this way are available to the view through the view’s Model property.

The Contact.cshtml view file in this figure is located in the Home subfolder of the Views folder because it is associated with the Contact action method of the Home controller. Again, this naming and placement is necessary for the MVC framework to hook the view up with its controller.

As mentioned above, the view’s Model property contains the ContactViewModel object that is passed to the View method in the Contact action method. In a regular view, the Model property works like the ViewBag object in that you don’t have to typecast its properties. However, you also don’t get IntelliSense support.

What makes a strongly-typed view different from a regular view is the @model directive you see at the top of the view file in this figure. This directive identifies the type of the object in the Model property, which is what allows Visual Studio to provide IntelliSense support.

Most of the time, you’ll make a view strongly-typed when you create it by checking the Create a strongly-typed View option in the Add View dialog box. But you can also make a regular view strongly-typed by manually adding the @model directive. If you add the directive manually, though, be sure it is fully qualified as shown in this figure.

This view uses inline Razor data binding to add the properties of the ContactViewModel to the user interface. One of the read-only properties of the ContactViewModel is a collection of URLs for the Halloween store’s social media sites. To display these, the view uses a block of Razor code and the foreach syntax to loop through the collection and display each URL within an anchor element.
