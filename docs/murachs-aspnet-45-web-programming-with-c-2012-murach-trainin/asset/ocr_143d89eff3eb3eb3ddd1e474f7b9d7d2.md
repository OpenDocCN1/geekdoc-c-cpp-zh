# The web.config files for the Authentication application

# For the root directory

```
<?xml version="1.0"?>
<configuration>
<system.web>
<authentication mode="Forms"/>
<roleManager enabled="True" ... >
</system.web>
</configuration>
```

# For the MyAccount directory

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
<system.web>
<authorization>
<deny users="?" />
</authorization>
</system.web>
</configuration>
```

# For the Maintenance directory

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
<system.web>
<authorization>
<allow roles="admin" />
<deny users="*" />
</authorization>
</system.web>
</configuration>
```

# Wildcard specifications in the users attribute

| Wildcard | Description |
| :--- | :--- |
| * | All users, whether or not they have been authenticated. |
| ? | All unauthenticated users. |

# Discussion

+   - When you use the Web Site Administration Tool, it automatically creates and modifies the web.config files for an application. If you prefer, you can manually edit these files and you can read them to review the settings for an application.
+   - To enable forms-based authentication, set the mode attribute of the authentication element to Forms. This attribute is set to Windows by default.
+   - To enable role management, set the enabled attribute of the roleManager element to True.
+   - To deny access to users, you can code a deny element within the authorization element. To allow access to users, you can code an allow element within the authorization element. Then, you can set the users and roles attributes of these elements.