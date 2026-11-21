# A customErrors element in the web.config file for custom error pages

```
<system.web>
  ...
  <customErrors mode="On" defaultRedirect="DefaultError.aspx">
    <error statusCode="404" redirect="404.aspx" />
    <error statusCode="500" redirect="500.aspx" />
  </customErrors>
  ...
</system.web>
```

# Common HTTP error codes

| Code | Description |
|---|---|
| 401 | Unauthorized request. The client must be authorized to access the resource. |
| 403 | Forbidden request. The client is not allowed to access the resource. |
| 404 | File Not Found. The resource could not be located. |
| 500 | Internal Server Error. This is usually the result of an unhandled exception. |

# Description

+   - The customErrors element in the web.config file lets you designate custom error pages that are automatically displayed when unrecoverable HTTP errors occur. You don't have to write any code to redirect or transfer to these pages.
+   - To enable custom error pages, add a customErrors element to the system.web element of the web.config file. Then, set the mode attribute to On, and set the defaultRedirect attribute to the name of the generic error page.
+   - To associate a custom error page with an HTTP error, add an error element that specifies the HTTP error code in the statusCode attribute and the name of the custom error page in the redirect attribute.
+   - You can also add a customErrors element to the web.config file using the Web Site Administration Tool. To do that, select the WEBSITE->ASP.NET Configuration command, display the Application tab, click the Define Default Error Page link, and select the appropriate settings.

# Note

+   - You shouldn't use a customErrors element if you use the Application_Error method to handle errors. If you do, the customErrors element will be ignored.