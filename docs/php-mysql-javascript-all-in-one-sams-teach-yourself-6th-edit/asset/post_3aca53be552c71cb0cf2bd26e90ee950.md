
The function accepts the cookie's name, value, expiration date (in UNIX epoch format), path, domain, and integer (which should be set to 1 if the cookie is to be sent only over a secure connection). All arguments to this function are optional apart from the first (cookie name) parameter.

Listing 14.1 uses setcookie() to set a cookie.

## LISTING 14.1 Setting and Printing a Cookie Value

```
1: <?php
2: setcookie("vegetable", "artichoke", time()+3600, "/", ".yourdomain.com", 0);
3:
4: if (isset($_COOKIE['vegetable'])) {
5: echo "<p>Hello again! You have chosen: ".$_COOKIE['vegetable']."</p>";
6: } else {
7: echo "<p>Hello, you. This may be your first visit.</p>";
8: }
9: ?>
```

Even though the listing sets the cookie (line 2) when the script is run for the first time, the $_COOKIE[ 'vegetable' ] variable is not created at this point. Because a cookie is read-only when the browser sends it to the server, you cannot read it until the user revisits a page within this domain.

The cookie name is set to "vegetable" on line 2, and the cookie value to "artichoke". The time() function gets the current timestamp and adds 3600 to it (3,600 seconds in an hour). This total represents the expiration date. The code defines a path of "/", which means that a cookie should be sent for any page within this server environment. The domain argument is set to ".yourdomain.com" (you should make the change relevant to your own domain or leave it blank if you are working on localhost), which means that a cookie will be sent to any server in that group. Finally, the code passes 0 to setcookie(), signaling that cookies can be sent in an unsecure environment. If the value were 1, the cookie would only be valid in a secure (HTTPS) environment.

Passing setcookie() an empty string ("") for the string arguments or 0 for integer fields causes these arguments to be skipped.

## NOTE

When you're using a dynamically created expiration time in a cookie, as in Listing 14.1, note that the expiration time is created by adding a certain number of seconds to the current system time of the machine running Apache and PHP. If this system clock is not accurate, the machine may send the cookie at an expiration time that has already passed.

You can view your cookies in most modern web browsers using the Developer Tools baked into those browsers. Figure 14.1 shows the cookie information stored for Listing 14.1. The cookie name, content, and expiration date appear as expected; the domain name will differ when you run this script on your own domain.

![](img/fd1a045802321d7c8ab685a617971216_387_0.png)

**FIGURE 14.1** Viewing a cookie stored by PHP in a web browser.

For more information on using cookies, and the setcookie() function in particular, see the PHP Manual entry at http://www.php.net/setcookie.

To set the same cookie with JavaScript, you must be explicit with the header information, as in the first example in this section:

```
document.cookie = "vegetable=artichoke; expires=Sat, 15 Jul 2017 13:00:00 GMT; path=/; domain=.yourdomain.com";
```

Listing 14.2 shows setting a cookie in JavaScript and providing a button to check the value of that cookie.

## LISTING 14.2 Setting and Checking a Cookie with JavaScript

```
1: <!DOCTYPE html>
2: <html lang="en">
3: <head>
4: <title>Setting a Cookie</title>
5: <script type="text/javascript">
6: document.cookie = "vegetable=artichoke; expires=Sat, 15 Jul 2017 13:00:00 GMT;
7: domain=.yourdomain.com; path=/
```

Figure 14.2 shows the cookie information stored for Listing 14.2. The cookie's name, content, and expiration date appear as expected; the domain name will differ when you run this script on your own domain. You can see the cookie information in the Developer Tools as well as in the alert shown when the "Let's See!" button is clicked.

![](img/fd1a045802321d7c8ab685a617971216_388_0.png)

FIGURE 14.2 Viewing a stored cookie in a web browser by JavaScript.

### Deleting a Cookie

In PHP, to delete a cookie, you just have to call `setcookie()` with the name argument only, which effectively resets all stored values:

```
setcookie("vegetable");
```

To be absolutely sure your cookie is no longer valid or storing any values at all, you could also set the cookie with a date that you are sure has already expired—a date in the past:

```
setcookie("vegetable", "", time()-60, "/", ".yourdomain.com", 0);
```

When deleting a cookie in this manner, make sure you pass `setcookie()` the same path, domain, and secure parameters as you did when originally setting the cookie.

Similarly, in JavaScript you delete a cookie with reset values, like so:

```
document.cookie = "vegetable; expires=Thu, 01 Jan 1970 00:00:00 GMT";
```

In this case, the cookie expiration is set to a specific date in the past, meaning it is expired and thus will never be set.

### Overview of Server-Side Sessions

Server-side sessions provide a unique identifier to a user, which can then be used to store and acquire information linked to that ID. When a visitor accesses a PHP session-enabled page, either a new identifier is allocated or the user is reassociated with one that was already established in a previous visit. Any variables that have been associated with the session become available to your code through PHP's `$_SESSION` superglobal.

Session state is usually stored in a temporary file, although you can implement database storage or other server-side storage methods using a function called `session_set_save_handler()`. The use of `session_set_save_handler()` and a discussion about other advanced session functionality is beyond the scope of this book, but you can find more information in the PHP Manual section for sessions for all items not discussed here (http://php.net/manual/en/book.session.php).

To work with a PHP session, you need to explicitly start or resume that session `unless` you have changed your `php.ini` configuration file. By default, sessions do not start automatically. If you want to start this way, you must find the following line in your `php.ini` file and change the value from 0 to 1 (and restart the web server):

```
session.auto_start = 0
```

By changing the value of session.auto_start to 1, you ensure that a session initiates for every PHP document loaded by the web server. If you don't change this setting, you need to call the session_start() function in each script.

After a session is started, you instantly have access to the user's session ID via the session_id() function. The session_id() function enables you to either set or retrieve a session ID. Listing 14.2 starts a session and prints the session ID to the browser.

## LISTING 14.3 Starting or Resuming a Session

```
1: <?php
2: session_start();
3: echo "<p>Your session ID is ".session_id()."</p>";
4: ?>
```

When this script (let's call it session_checkid.php) is run for the first time from a browser, a session ID is generated by the session_start() function call on line 2. If the script is later reloaded or revisited, the same session ID is allocated to the user. This action assumes that the user has cookies enabled, as a cookie is created in the user's browser that holds this information for reference.

For example, when I run this script the first time, the output is as follows:

Your session ID is 59f8a4cd676c96986ce29372d6d6b070.

When I reload the page, the output is still

Your session ID is 59f8a4cd676c96986ce29372d6d6b070.

because I have cookies enabled and the session ID still exists.

Because start_session() sets a cookie when initiating a session for the first time, it is imperative that you call this function before you output anything else at all to the browser. If you do not follow this rule, your session will not be set, and you will likely see warnings on your page.

Sessions remain current as long as the web browser is active. When the user restarts the browser, the cookie is no longer stored. You can change this behavior by altering the session.cookie_lifetime setting in your php.ini file. The default value is 0, but you can set an expiry period in seconds.

## Working with Session Variables

Accessing a unique session identifier in each of your PHP documents is only the start of session functionality. When a session is started, you can store any number of variables in the $_SESSION superglobal and then access them on any session-enabled page.
