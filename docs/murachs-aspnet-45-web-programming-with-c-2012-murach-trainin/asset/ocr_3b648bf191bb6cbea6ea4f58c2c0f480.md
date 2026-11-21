# Two values for the UnobtrusiveValidationMode setting

| Value | Description |
| :--- | :--- |
| WebForms | Uses the jQuery library for the validation that's done by the validation controls. |
| None | Uses the older method of generating the JavaScript code for the validation controls and including it within script elements in the HTML for the page. |

# The Manage NuGet Packages dialog box

![](bbox=[0.153, 0.226, 0.747, 0.492])

# How to install the NuGet package for jQuery validation

+   • Right-click on the project and select Manage NuGet Packages. In the left panel of the dialog box that appears, click on NuGet Official Package Source. Next, use the box in the upper right to search for AspNet.ScriptManager.jQuery. Then, click on the Install button.

# A Load event handler that turns off unobtrusive validation for a page

```
protected void Page_Load(object sender, EventArgs e) {
    UnobtrusiveValidationMode =
    System.Web.UI.UnobtrusiveValidationMode.None;
}
```

# A web.config setting that turns off unobtrusive validation for a site

```
<appSettings>
    <add key="ValidationSettings:UnobtrusiveValidationMode" value="None"/>
</appSettings>
```

# Description

+   • ASP.NET 4.5 provides a new option called unobtrusive validation. When it is enabled, a JavaScript library named jQuery is used to do the validation that's specified.

+   • Unobtrusive validation is on by default when you start a new web site from the Empty Web Site Template. So if you're using the validation controls, you either need to turn unobtrusive validation off or install the NuGet package for jQuery validation.