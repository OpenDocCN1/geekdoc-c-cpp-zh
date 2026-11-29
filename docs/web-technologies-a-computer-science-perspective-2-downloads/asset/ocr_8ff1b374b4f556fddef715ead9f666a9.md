```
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
    response.setContentType("text/html; charset=UTF-8\");
    "
    <body> \n" +
    "<p>You have visited this page " + count + " time(s) \n" +
    " in the past year, or since clearing your cookies.</p> \n" +
    "</body> \n" +
    "..."
```

# **FIGURE 6.20** Portions of `doGet()` method of a servlet that counts the number of times a user visits a URL..

that it accepts from a single site. The cookie specification calls for the browser to accept at least 20 cookies, or possibly fewer if the cookies require a significant amount of storage. So, just as with edible cookies, don't overdo it.

Another thing to notice in the code is that I have used uppercase alphanumerics for the cookie name (COUNT). For maximum compatibility with various browsers, following this practice is advisable, although not strictly required. Also, because cookie values are strings,

![](bbox=[0.27, 0.78, 0.73, 0.9])

# **FIGURE 6.21** Output of `CookieCounter.java` after six visits to the servlet's URL.