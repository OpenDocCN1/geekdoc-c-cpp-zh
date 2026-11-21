# (I) What are benefits and limitations of using Cookies?

Following are benefits of using cookies for state management :

+   No server resources are required as they are stored in client.

+   They are light weight and simple to use

Following are limitation of using cookies :

+   Most browsers place a 4096-byte limit on the size of a cookie, although support for 8192-byte cookies is becoming more common in the new browser and client device versions available today.

+   Some users disable their browser or client device's ability to receive cookies, thereby limiting the use of cookies.

+   Cookies can be tampered and thus creating a security hole.

+   Cookies can expire thus leading to inconsistency;

Below is sample code of implementing cookies

```
Request.Cookies.Add(New HttpCookie("name", "user1"))
```

# (I) What is Query String and What are benefits and limitations of using Query Strings?

A query string is information sent to the server appended to the end of a page URL.

Following are the benefits of using query string for state management :

+   No server resources are required. The query string containing in the HTTP requests for a specific URL.

+   All browsers support query strings.

Following are limitations of query string :

+   Query string data is directly visible to user thus leading to security problems.-

+   Most browsers and client devices impose a 255-character limit on URL length.

Below is a sample "Login" query string passed in URL. http://www.querystring.com/login.asp?login=testing. This query string data can then be requested later by using Request.QueryString("login").

# (I) What is Absolute and Sliding expiration?

Absolute Expiration allows you to specify the duration of the cache, starting from the time the cache is activated. The following example shows that the cache has a cache dependency specified, as well as an expiration time of one minute.

```
Cache.Insert("announcement", announcement, depends, _ DateTime.Now.AddMinutes(1), Nothing)
```

Sliding Expiration specifies that the cache will expire if a request is not made within a specified duration. Sliding expiration policy is useful whenever you have a large number of items that need to be cached, because this policy enables you to keep only the most frequently accessed items in memory. For example, the following code specifies that the cache will have a sliding duration of one minute. If a request is