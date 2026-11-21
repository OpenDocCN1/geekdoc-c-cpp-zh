
## How to work with regular views

Figure 25-10 shows the Home page of the Shopping Cart MVC application,
along with the controller action method and view that produced it.

The Index action method in this figure returns a ViewResult object in
response to an HTTP GET request. Because there are no other action methods
named Index in the controller, you don’t have to add the HttpGet attribute to the
method. Including it, though, makes it clear when this action method will be
called.

This action method loads string data into the ViewBag and ViewData
objects. The ViewData object is a dictionary collection that stores data as
key/value pairs. The key is a string data type and the value is stored as an object
data type. The ViewBag object, by contrast, is a dynamic object. This means that
you add properties to it on the fly, and it dynamically adds the properties and
determines their data types. Under the covers, this object stores these properties
in the ViewData dictionary and handles the type casting.

One thing to note about the Index action method is that it loads hard-coded
strings as data. This is to keep the example simple, but in real life you wouldn’t
want to hard code data in a controller like this.

The Index.cshtml view file in this figure is located in the Home subfolder
of the Views folder. That’s because it’s associated with the Index action method
of the Home controller. As you learned earlier, naming the view this way and
placing it in this location allows the MVC framework to hook it up with its
controller.

This view starts with a block of Razor code that contains a ViewBag.Title
property assignment. This code block and assignment are added by default when
you create the view. The value you add to the ViewBag.Title property will be
displayed in the title element of the layout view.

You can also add any other code that you might use in your view to this code
block. For instance, this example creates a string variable named day that holds
the name of the current day of the week.

Next, this view works with the data sent by the action method of the
controller and with the variable declared in the opening block. First, it adds the
HeaderText property of the ViewBag object inside the h1 element. Then, it adds
the day variable to the text in a div element using Razor’s inline data binding.

Finally, it adds the FooterText property of the ViewData collection to the
footer of the page. It does this by using a Razor @section block. As you may
recall from the last figure, anything within an @section code block will be
rendered by the RenderSection method in the layout view that has the same
name.

Note that the data from the ViewData object needs to be cast, but the data
from the ViewBag object doesn’t. You should also know that you won’t have
IntelliSense support for either object.

### A regular view: Home/Index

![](img/5cb033197cf93d63092d2de16fc45438_906_0.png)

### The HomeController Index action method

```csharp
[HttpGet]
public ViewResult Index() {
    ViewBag.HeaderText = "Welcome to the Halloween Store";
    ViewData["FooterText"] = "Where every day is Halloween!";
    return View();
}
```

### The Home/Index.cshtml view

```razor
@{
    ViewBag.Title = "Shopping Cart";
    string day = DateTime.Now.DayOfWeek.ToString();
}
<h1>@ViewBag.HeaderText</h1>
<div>Thank you for visiting us this beautiful @day!</div>
@section footer {
    <p>@ViewData["FooterText"].ToString()</p>
}
```

### Description

- The text you place in the ViewBag.Title object is added to the layout view's title element.
- Data in the ViewData object must be typecast. Data in the ViewBag object is dynamically typed and doesn't need to be cast. Neither has IntelliSense support.
- A Razor @section code block is rendered by a RenderSection method in the layout view that has the same name.

## How to work with strongly-typed views

Figure 25-11 shows the Contact Us page of the Shopping Cart MVC application, along with the controller action method and view that produced it. Like the Index action method in the previous figure, the Contact action method in this figure returns a ViewResult object in response to an HTTP GET request. Unlike the Index action method, though, the Contact action method doesn’t use the ViewBag or ViewData objects to send data to the view.

Instead, the action method creates an instance of the ContactViewModel object. You may remember from the figure on models that the Contact view model contains contact information that’s hard-coded in read-only properties like Email and Phone. If you need to work with hard-coded data like this, putting the data in a view model is better than hard coding it in the controller.

Once the action method has retrieved the data, it sends the data to the view by passing the Contact view model as a parameter to the View method. Objects that are passed in this way are available to the view through the view’s Model property.

The Contact.cshtml view file in this figure is located in the Home subfolder of the Views folder because it is associated with the Contact action method of the Home controller. Again, this naming and placement is necessary for the MVC framework to hook the view up with its controller.

As mentioned above, the view’s Model property contains the ContactViewModel object that is passed to the View method in the Contact action method. In a regular view, the Model property works like the ViewBag object in that you don’t have to typecast its properties. However, you also don’t get IntelliSense support.

What makes a strongly-typed view like this one different from a regular view is the @model directive you see here at the top of the view file. This directive identifies the type of object in the Model property, which is what allows Visual Studio to provide IntelliSense support.

Most of the time, you’ll make a view strongly-typed when you create it by following the procedure described in figure 25-8. But you can also make a regular view strongly-typed by manually adding the @model directive. If you add the directive manually, though, be sure it’s fully qualified as shown in this figure.

This view uses inline Razor data binding to add the properties of the ContactViewModel to the user interface. One of the read-only properties of the ContactViewModel is a collection of URLs for the Halloween store’s social media sites. To display these, the view uses a block of Razor code and the foreach syntax to loop through the collection and display each URL within an anchor element.

### A strongly-typed view: Home/Contact

![](img/5cb033197cf93d63092d2de16fc45438_908_0.png)

### The HomeController Contact action method

```csharp
[HttpGet]
public ViewResult Contact() {
    ContactViewModel model = new ContactViewModel();
    return View(model);
}
```

### The Home/Contact.cshtml view

```razor
@model Ch25Cart.Models.ContactViewModel
@{
    ViewBag.Title = "Contact Us";
}
<h1>Contact Us</h1>
<ul class="list-group">
    <li class="list-group-item">Email: @Model.Email</li>
    <li class="list-group-item">Phone: @Model.Phone</li>
    <li class="list-group-item">Address: @Model.Address</li>
    <li class="list-group-item">
        @foreach (string url in Model.SocialMediaUrls) {
            <a href="@url" target="_blank">@url</a><br />
        }
    </li>
</ul>
```

### Description

- The Model property contains the object that was passed to the View method. A strongly-typed view uses an @model directive to add IntelliSense support.

## How to work with controls and postbacks

Now you know how to send data from a controller to a view, and how to work with the data once it gets to the view. But the simple views you’ve seen so far only display data. In a real world MVC application, you also need to interact with users through controls on a form, and you need to be able to work with the form data once the page is posted to the server.

### How to work with controls

In a Web Forms application, you use server controls to interact with users. But server controls aren’t available in ASP.NET MVC. Instead, you can use HTML and Razor to add input or select fields. Or, you can use some of the MVC HTML helpers that are summarized in the table in figure 25-12. These helpers are similar to server controls. Each of the helpers has several overloaded methods, and most have a second For version. The HTML For helpers are used with model binding and you’ll see how they work later.

To see how to use both HTML with Razor and the MVC HTML helpers, you can review the examples shown here. Note that these examples are from the view that produces the Order page you saw in figure 25-2.

The first two examples show how to add a form element with a drop-down list to a page. If you want the values entered in an HTML element to post back to the server, you need to place that element inside a form. But unlike Web Forms, with MVC you can have more than one form element on a page. For example, the view for the Order page has two forms. The first one, shown here, posts to the Index action method of the Order controller when a product is selected from the drop-down list. The second one, not shown here, posts to the List action method of the Cart controller when the Add to Cart button is clicked.

As you can see, the first example uses a traditional form element. Note, though, that the action attribute is a friendly URL that contains the name of the controller and action method to post to. The second example, by contrast, uses the Html.BeginForm helper method. The first two parameters in this method are the controller name and the action method name. The third parameter is the post method, and the fourth is an optional object that contains HTML attributes like id or class. Note that either way, you don’t include the “Controller” part of the controller’s name.

The first two examples also show how to create the products drop-down list. To do this using HTML, you code a select element and use Razor syntax to create the list items inside a foreach loop. To do this with an HTML helper method, you pass the id of the select element, the collection of items to display, and another optional HTML attributes collection.

The last two examples show how to create the quantity text box and product id hidden field. If you followed the code in the first two examples, you should be able to follow this code.
