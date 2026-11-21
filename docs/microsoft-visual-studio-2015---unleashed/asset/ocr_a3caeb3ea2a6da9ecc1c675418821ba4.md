```
return View();

}

public IActionResult Error()
{
    return View("~/Views/Shared/Error.cshtml");
}
}
}
```

Only the Error() action method explicitly specifies the cshtml to process via ViewResult. The other methods rely on ASP.NET MVC naming conventions to return the expected view. For example, a call to http://www.contoso.com/home/index will be routed to the HomeController.Index method (based on the URL); the method will return an empty ViewResult understood by MVC as the Index.cshtml view stored in the Home folder (again, based on the name taken from the URL convention—controller name and action method).

Note that the Index page in a folder and the HomeController are special in the MVC routing engine. MVC will look for an Index method (and page) if you simply send the URL http://www.contoso.com/home/ (regardless of which controller you are specifying). Similarly, the home controller is routed in a special way; a call to the domain such as http://www.contoso.com/ will route to the HomeController.Index method. Note that you can control how MVC handles routing inside the Startup.cs class using the asp.UseMvc( routes ) method call.

Notice that the About and Contact methods are settings values to ViewBag.Message. This is a simple means for the controller to set data that the view will use to display this data. The ViewBag is a dynamic container used as a key/value pair dictionary.

Again, the HomeController does not use a Model. So the only item left to discuss for this template-driven example is the views themselves. (We will discuss models shortly.) We cover views in the section “Coding for the UI (Views and Related Web UI Elements).”

The Index.cshtml view in the template is a lengthy listing of HTML and Razor code. We suggest that you peruse this in the IDE to familiarize yourself with the HTML. To round out this example, however, let’s take a quick look at the much shorter About.cshtml. Listing 17.3 shows an example.

# LISTING 17.3 The About.cshtml View Page

Click here to view code image

```
@{
    ViewBag.Title = "About";
}
<h2>@ViewBag.Title.</h2>
<h3>@ViewBag.Message</h3>

<p>Use this area to provide additional information.
</p>
```