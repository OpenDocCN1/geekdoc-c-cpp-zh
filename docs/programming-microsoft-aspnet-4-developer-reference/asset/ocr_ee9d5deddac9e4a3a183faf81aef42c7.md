# TABLE 19-13 Properties of the Roles Class

| Property | Description |
| :--- | :--- |
| ApplicationName | Returns the provider's nickname. |
| CookieIsInCookie | Returns true if cookie storage for role data is enabled. |
| CookieName | Specifies the name of the cookie used by the role manager to store the roles. It defaults to ASPXROLES. |
| CookiePath | Specifies the cookie path. |
| CookieProtectionValue | Specifies an option for securing the roles cookie. Possible values are All, Clear, Hashed, and Encrypted. |
| CookieRequireSSL | Indicates whether the cookie requires SSL. |
| CookieSlidingExpiration | Indicates whether the cookie has a fixed expiration time or a sliding expiration. |
| CookieTimeout | Returns the time, in minutes, after which the cookie will expire. |
| CreatePersistantCookie | Creates a role cookie that survives the current session. |
| Domain | Indicates the domain of the role cookie. |
| Enabled | Indicates whether role management is enabled. |
| MaxCachedResults | Indicates the maximum number of roles that can be stored in a cookie for a user. |
| Provider | Returns the current role provider. |
| Providers | Returns a list of all supported role providers. |

Some methods in the Roles class need to query continuously for the roles associated with a given user, so when possible, the roles for a given user are stored in an encrypted cookie. On each request, ASP.NET checks to see whether the cookie is present; so, if it decrypts the role ticket and attaches any role information to the User object. By default, the cookie is a session cookie and expires as soon as the user closes the browser.

Note that the cookie is valid only if the request is for the current user. When you request role information for other users, the information is read from the data store using the configured role provider.

> Note Role management passes through the role manager HTTP module. The module is responsible for adding the appropriate roles to the current identity object, such as the User object. The module listens for the AuthenticateRequest event and does its job.

# The Role Provider

For its I/O activity, the role manager uses the provider model and a provider component. The role provider is a class that inherits the RoleProvider class. The schema of a role provider is not much different from that of a membership provider. Table 19-14 details the members of the RoleProvider class.