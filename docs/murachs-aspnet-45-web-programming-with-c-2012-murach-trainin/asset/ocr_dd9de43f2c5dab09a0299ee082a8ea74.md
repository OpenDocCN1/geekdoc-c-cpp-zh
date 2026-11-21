# A strongly-typed view: Home/Contact

![](bbox=[0.15, 0.11, 0.82, 0.41])

# The HomeController Contact action method

```
[HttpGet]
public ViewResult Contact() {
    ContactViewModel model = new ContactViewModel();
    return View(model);
}
```

# The Home/Contact.cshtml view

```
@model Ch24ShoppingCartMVC.Models.ContactViewModel
@{
    ViewBag.Title = "Contact Us";
}
<h1>Contact Us</h1>
<p>Email: @Model.Email</p>
<p>Phone: @Model.Phone</p>
<p>Fax: @Model.Fax</p>
<p>Address: @Model.Address</p>
<p>@foreach (string url in Model.SocialMediaUrls) {
    <a href="@url" target="_blank">@url</a><br />
}
</p>
```

# Description

+   - The view's Model property contains the object that was passed as a parameter to the view method in the action method of the controller.
+   - The Model property is available to all views, and you can use it without typecasting the values. But you'll only get IntelliSense support with a strongly-typed view.
+   - The @model directive at the top of the page is what makes a view strongly-typed.