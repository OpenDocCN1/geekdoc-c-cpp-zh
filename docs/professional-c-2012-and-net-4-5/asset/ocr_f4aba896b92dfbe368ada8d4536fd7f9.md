users before they arrive with ASP.NET. The forms child element of authentication can define the login page to which users should be redirected if they are not authenticated. With the forms element you can also configure whether authentication cookies should be used, whether identifiers should be sent with the URL string, and whether HTTPS is a requirement:

```
<authentication mode="Forms">
    <forms defaultUrl="login.aspx" />
</authentication>
```

Configuring the authentication mode does not automatically mean that anonymous users are not allowed to access the website. The following authentication element defines that anonymous users are not allowed:

```
<authentication>
    <deny users="?" />
</authentication>
```

You can configure authentication and authorization either directly with the Web.config file and an XML editor or by using the ASP.NET Website Administration Tool, as shown in Figure 39-18.

![](bbox=[0.14, 0.34, 0.71, 0.65])

# FIGURE 39-18

With this configuration, users are automatically redirected to the login.aspx page if they are not authenticated.

The subdirectory AnonymousAllowed has a separate Web.config file that overrides the authorization section from the parent directory to allow anonymous users:

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <system.web>
        <authorization>
            <allow users="?" />
        </authorization>
    </system.web>
</configuration>
```

The default membership provider is defined with the machine.config file as shown in the following example. The AspNetSqlMembershipProvider offers many options for configuration. With the default configuration, it uses the same connection string name as the profile provider earlier, and thus