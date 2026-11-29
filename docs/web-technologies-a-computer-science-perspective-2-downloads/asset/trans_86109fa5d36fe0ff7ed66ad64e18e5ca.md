

```java
private static final int oneYear = 60*60*24*365;

public void doGet (HttpServletRequest request,
                   HttpServletResponse response)
        throws ServletException, IOException {
    // Get count from cookie if available, otherwise
    // use initial value.
    int count = 0;
    Cookie[] cookies = request.getCookies();
    if (cookies != null) {
        for (int i=0; i<cookies.length && (count==0); i++) {
            if (cookies[i].getName().equals("COUNT")) {
                count = Integer.parseInt(cookies[i].getValue());
            }
        }
    }

    // Increment the count and add request to client to store it
    // for one year.
    count++;
    Cookie cookie = new Cookie("COUNT",
                               new Integer(count).toString());
    cookie.setMaxAge(oneYear);
    response.addCookie(cookie);

    // Set the HTML content type in response header
    response.setContentType("text/html; charset=UTF-8");
    out.println("<body>");
    out.println("<p>You have visited this page " + count + " time(s) in the past year, or since clearing your cookies.</p>");
    out.println("</body>");
    ...
}
```

## 图 6.20 统计用户访问 URL 次数的 servlet 中 `doGet()` 方法的部分代码

that it accepts from a single site. The cookie specification calls for the browser to accept at least 20 cookies, or possibly fewer if the cookies require a significant amount of storage. So, just as with edible cookies, don't overdo it.

Another thing to notice in the code is that I have used uppercase alphanumerics for the cookie name (COUNT). For maximum compatibility with various browsers, following this practice is advisable, although not strictly required. Also, because cookie values are strings,

![](img/c6d57da9075e1512a2e36abf96b9b0f2_347_0.png)

## 图 6.21 访问 servlet URL 六次后 `CookieCounter.java` 的输出

I have had to use the Integer class to perform conversions between the integer value that I need in order to perform increment operations and the String value that is stored in the cookie. The code shown here illustrates a standard technique for performing these types of conversions by using the `parseInt()` and `toString()` methods of Integer.

This servlet is fairly robust. For instance, restarting the server will not affect the count, since the count is stored on the client, not the server. Restarting the client also will not affect the count, because the client stores the count in a cookie file. However, as hinted at in the text of Figure 6.21, users can remove their cookies. In Mozilla 1.4, for example, cookie removal can be performed by selecting Tools | Cookie Manager | Manage Stored Cookies. A user can also choose to block (refuse to accept) cookies from particular web sites, or to block cookies entirely. Some browsers also allow cookies to be blocked based on whether or not a site maintains a privacy policy and, if there is a policy, what the policy says (see [W3C-P3P] for information on creating a site privacy policy). The Mozilla 1.4 browser can be instructed to consider privacy policies under Edit | Preferences, Category: Privacy & Security | Cookies, by selecting “Enable cookies based on privacy settings.” Mozilla also allows users to specify separate cookie policies for first-party cookies vs. third-party cookies. A first-party site is the web site that you intended to visit, the one whose URL is displayed in the Location bar of your browser. A third-party site is a site other than the one you intended to visit but that nonetheless supplies some of the content of the page you see, such as images (including banner ads).

In short, servers cannot rely on the availability of the cookie mechanism in order to implement the session abstraction, since many browsers can and do block cookies. However, there is an alternate method that can be used to maintain sessions, which we discuss next.

## 6.8 URL 重写

An alternative to passing a session ID between server and client through HTTP headers is to pass it via the HTML documents themselves. That is, an alternative is for the server to write the session ID within every HTML document it returns to the client in such a way that the URLs that the client subsequently requests will contain the session ID. The server accomplishes this by adding the session ID to every servlet URL appearing in any page sent to the client. This typically involves rewriting every URL referencing the servlet in the `href` attribute of any anchor and the action attribute of any form output by the servlet. Then, whenever the server receives an HTTP request, it must check the URL it receives for session ID information and, if found, use the session ID just as it would if it had been passed to the server via a cookie.

The `HttpServletResponse` interface supports this approach to maintaining session by defining an `encodeURL(String url)` method. Given a `url` argument, this method returns the same URL plus, if appropriate, a session ID (when it is “appropriate” to add a session ID is explained later in this section). The session ID is added via a little-used URL feature known as a path parameter. For example, if the `url` argument’s value is, say, `URLEncodedGreeting` (a String representing a relative URL), and it is appropriate to add a session ID to this URL, then `encodeURL(url)` will return something like

```
URLEncodedGreeting;jsessionid=0157B9E851270047E2BD464CEE116701
```

As shown, a path parameter is added to a URL by appending a semicolon to the URL followed by a name-value pair. While the path parameter looks much like a parameter in a query string, it is not, and will be invisible to query-string processing methods such as getParameter().

The server checks for the presence of session information within the request URL when getSession() is called. In particular, when getSession() is called, it will first search for a JSESSIONID cookie in the header of the HTTP request. If found, then the server will record that cookie processing can be used to maintain this session and proceed with its session object processing as described in the previous section. If a JSESSIONID cookie is not found, the server will check for a jsessionid path parameter in the request URL. If this is found, the server records that this session must be maintained using URL rewriting. It then continues with its session processing, using the session ID contained in the path parameter just as it would if the ID had come from a cookie. Typically, the mechanism used by the server to maintain session is transparent to the servlet code, but if desired the boolean HttpServletRequest methods isRequestedSessionIdFromCookie() and isRequestedSessionIdFromURL() can be called by the servlet code to determine how the session ID was transmitted in the current HTTP request.

Now we can return to the issue of when it is appropriate for encodeURL() to add the session ID to a URL. If, at the time this method is called, the servlet has already called getSession() and the server has not recorded that cookies can be used to maintain this session, then the session ID will be added to the URL. Otherwise, if either of these conditions does not hold, then encodeURL() will return its argument URL unchanged.

It's easy, then, to create a modified version of the greeting servlet that incorporates URL rewriting and that will therefore maintain session even for users that disallow cookies from this servlet. We'll call the modified servlet URLEncodedGreeting. The only significant modification is that all of the (relative) URL's output to the response are now passed through `encodeURL()` prior to output. So, for example, instead of

```
printSignInForm(servletOut, "Greeting");
```

we will now have

```
printSignInForm(servletOut,
response.encodeURL("URLEncodedGreeting"));
```

and other method calls containing “Greeting” are similarly changed. These changes plus changing the class name are all that is needed in order to maintain session without cookies. You might want to test this yourself: tell your browser to block cookies from your servlet server (using the Cookie Manager in Mozilla, and then run both Greeting and URLEncodedGreeting. Greeting will now fail to recognize you when you return after signing in, but URLEncodedGreeting should welcome you warmly, just as Greeting did before you turned cookies off. The only significant difference that you will see between running Greeting with cookies enabled and URLEncodedGreeting with cookies disabled is that in the latter case the jsessionid path parameter is displayed in the browser’s Location bar.

