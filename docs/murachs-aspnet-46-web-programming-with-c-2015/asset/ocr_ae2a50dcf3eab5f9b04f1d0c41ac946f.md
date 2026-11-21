# Examples of cookies

ASP.NET_SessionId=jsswpu5530hcyx2w3jfa5u55
Email=grace@yahoo.com
user_ID=4993

# Two ways to create a cookie

```
New HttpCookie(name)
New HttpCookie(name, value)
```

# Common properties of the HttpCookie class

| Property | Description |
|---|---|
| Expires | A DateTime value that indicates when the cookie should expire. |
| Name | The cookie's name. |
| Secure | A Boolean value that indicates whether the cookie should be sent only when a secure connection is used. See chapter 19 for information on secure connections. |
| Value | The string value assigned to the cookie. |

# Code that creates a session cookie

```
HttpCookie nameCookie = new HttpCookie("UserName", userName);
```

# Code that creates a persistent cookie

```
HttpCookie nameCookie = new HttpCookie("UserName");
nameCookie.Value = userName;
nameCookie.Expires = DateTime.Now.AddYears(1);
```

# Description

+   - A cookie is a name/value pair that's stored in the user's browser or on the user's disk.
+   - A web application sends a cookie to a browser via an HTTP response. Then, each time the browser sends an HTTP request to the server, it attaches any cookies that are associated with that server.
+   - By default, ASP.NET uses a cookie to store the session ID for a session, but you can also create and send your own cookies to a user's browser.
+   - A session cookie is kept in the browser's memory and exists only for the duration of the browser session. A persistent cookie is kept on the user's disk and is retained until the cookie's expiration date.
+   - To create a cookie, you specify its name or its name and value. To create a persistent cookie, you must also set the Expires property to the time you want the cookie to expire.