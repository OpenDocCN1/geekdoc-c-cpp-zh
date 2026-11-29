header field when the servlet sends its HTTP response). The new session object is then returned to the servlet.

Servlets can also explicitly create and use cookies. The Java servlet API provides a class called Cookie for this purpose. Each instance of this class corresponds to a single cookie. This class can be used to create internal representations of new cookies and to access the name-value data in existing cookie objects (see the first three rows of Table 6.3). Two other methods are used to transfer the information between this internal representation and the representation of a cookie in an HTTP header: the getCookies() method on the HttpServletRequest parameter returns an array of cookie objects corresponding to the cookies sent by a browser in the HTTP request; and the addCookie(Cookie cookie) method on the HttpServletResponse parameter tells the server to add the information in the given cookie to the Set-Cookie header field when the server later sends its HTTP response to the client.

Cookies, like sessions, can expire, but the expiration is performed by the client, not the server. A browser will not send an expired cookie in subsequent HTTP requests. By default, a cookie expires when the browser that accepted the cookie is closed, but the server can request that this behavior be overridden using the setMaxAge() method shown at the end of Table 6.3. There are also several other cookie methods, not shown here, that determine which servlets on a server and which servlets within a domain receive a cookie as well as whether or not a cookie should be sent only over secure (encrypted) connections. Details of all Cookie methods are provided in [SUN-SERVLETS-2.4].

As an example of how cookies can be used, consider the following variation on the visit counter theme. We would now like to maintain a separate counter for each different visitor to our servlet. Each counter should record the number of times that its associated user has visited the servlet. Furthermore, the counter should not be reset unless it has been a full year since the user has visited the servlet. The essential portions of the doGet() method of a CookieCounter servlet for accomplishing this task are shown in Figure 6.20, and an example of the output produced by this servlet appears in Figure 6.21.

There are a few items to notice about this servlet's code. First, I called addCookie() early in the doGet() method. This was not arbitrary: all calls to addCookie() should be made before writing any HTML output to the HttpServletResponse parameter. The Tomcat server, at least, ignores calls made to addCookie() after printing to the PrintWriter object has begun. Also, while it is not shown here, you can add multiple cookies to the response by calling addCookie() multiple times. However, the browser may limit the number of cookies

# TABLE 6.3 Key Cookie Class Methods

| Method | Purpose |
|---|---|
| Cookie(String name, String value) | Constructor to create a cookie with given name and value. |
| String getName() | Return name of this cookie. |
| String getValue() | Return value of this cookie. |
| void setMaxAge(int seconds) | Set delay until cookie expires. Positive value is delay in seconds, negative value means that the cookie expires when the browser closes, and 0 means delete the cookie. |