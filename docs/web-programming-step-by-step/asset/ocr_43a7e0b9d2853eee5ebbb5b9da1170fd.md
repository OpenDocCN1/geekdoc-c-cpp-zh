# 14.2 Programming with Cookies

Now that we've discussed what cookies are and how they are generally used, we'll dive into the guts of actually programming a web page that utilizes cookies. You can write code that interacts with cookies on the server side (in a language such as PHP) and on the client side (in JavaScript). We will explore both approaches in this section.

# 14.2.1 Cookies in PHP

| Function | Description |
| :--- | :--- |
| setcookie(name, value) | sets a cookie with the given name, storing the given value, to be sent to the client and sent back by the client for future page requests; by default, cookie will expire when user's browser is closed |
| setcookie(name, value, expire) | optional expire parameter indicates the second at which cookie should be deleted; setting to 0 indicates a session cookie (equivalent to omitting); pass a negative expire value to delete the cookie |
| setrawcookie(name, value, expire) | equivalent to setcookie but does not URL-encode the cookie's value before sending (rarely used) |

Table 14.1 PHP functions for cookies

Cookies are relatively simple to set in PHP. This is done by calling the global function setcookie, which accepts parameters for the cookie's name and the value to store (both strings). By default, the cookie will be created as a session cookie, meaning that the browser will keep it temporarily until the current user session ends and the browser shuts down, and then it will be discarded. Example 14.1 demonstrates various calls to setcookie.

If you want a persistent cookie, you can pass a third parameter indicating the time at which the cookie should be deleted. The times to pass are integers representing the number of seconds elapsed since the epoch on January 1, 1970. To indicate a particular point in the future, first call PHP's time function to get an integer representing the number of seconds from 1/1/1970 to now, and then add an appropriate number of seconds to that number. If you pass 0 as the expiration, it is equivalent to not passing a value; you'll get a session cookie. To delete an existing cookie, call setcookie and pass that cookie's name, any value you like, and a negative expiration time.

```
setcookie("heroname", "Lancelot");            # session cookies
setcookie("quest", "To seek the Holy Grail");
$expire = time() + 60 * 60 * 24 * 7;                # a persistent cookie, expiring
setcookie("favoritecolor", "blue", $expire);   # one week from now
setcookie("swallowvelocity", "", -1);          # deleting a cookie
```

Example 14.1 Setting cookies in PHP

Because of limitations of the HTTP protocol and its headers, you must call setcookie early in your PHP file, prior to any HTML output being generated. That includes not only the page body, but also the <html> tag, the <head> section, or even any printed whitespace. Decide what cookies (if