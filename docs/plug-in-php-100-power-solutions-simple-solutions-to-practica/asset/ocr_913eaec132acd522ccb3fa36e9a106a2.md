When developing with JavaScript, you often need ways to store and retrieve data from both the user’s web browser and the web server. This chapter provides you with the plug-ins you need to manage the transfer of cookies between the web document and browser and to handle Ajax calls between the browser and web server.

There are also a couple of plug-ins you can use to bust a web page out of frames if it has been loaded inside one and to allow you to put your e-mail address in a web document in such a way that it is easily clickable or copyable by a surfer, but not by web bots that harvest e-mail addresses for spamming.

# 84 ProcessCookie()

With this plug-in, you can save cookies to a user’s computer and read them back again later. This lets you keep track user names, shopping carts, or any data you need to keep current as a user browses your site and changes pages. Figure 11-1 shows the cookie ‘username’ being read back and its value displayed using an alert( ) message.

# About the Plug-in

This plug-in can save a cookie, read it in from the computer, or delete it. It requires the following arguments:

+   - action The action to take with the cookie, out of ‘save’, ‘read’, or ‘erase’
+   - name The cookie’s name
+   - value The value to be stored in the cookie
+   - seconds The number of seconds after which the cookie should expire
+   - path The domain and path to which the cookie applies
+   - domain The domain name of the website, such as mydomain.com
+   - secure If this has the value 1, the browser should use SSL when sending the cookie

![](bbox=[0.23, 0.65, 0.77, 0.88])

FIGURE 11-1 Setting and reading cookie values with this plug-in