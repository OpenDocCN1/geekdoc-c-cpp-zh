# Two values for the UnobtrusiveValidationMode setting

| Value | Description |
| :--- | :--- |
| Webforms | Uses the jQuery library for the validation that's done by the validation controls. |
| None | Uses the older method of generating the JavaScript code for the validation controls and including it within script elements in the HTML for the page. |

# The NuGet Package Manager page

![](bbox=[0.15, 0.23, 0.8, 0.42])

# How to install the NuGet package for jQuery validation

+   * Right-click on the project in the Solution Explorer and select Manage NuGet Packages.
+   * In the page that appears, click “Browse” and type “aspnet.scriptmanager.jquery” in the search box.
+   * Select the package in the left pane and click on the Install button in the right pane.

# A Load event handler that turns off unobtrusive validation for a page

```
protected void Page_Load(object sender, EventArgs e) {
    UnobtrusiveValidationMode = UnobtrusiveValidationMode.None;
}
```

# A Web.config setting that turns off unobtrusive validation for an application

```
<appSettings>
    <add key="ValidationSettings:UnobtrusiveValidationMode" value="None" />
</appSettings>
```

# Description

+   * ASP.NET provides a feature called *unobtrusive validation*. When it’s enabled, a JavaScript library named *jQuery* is used to do the validation that’s specified.
+   * Unobtrusive validation is on by default when you start a new web application from the Empty template. So if you’re using the validation controls, you either need to turn unobtrusive validation off or install the NuGet package for jQuery validation.