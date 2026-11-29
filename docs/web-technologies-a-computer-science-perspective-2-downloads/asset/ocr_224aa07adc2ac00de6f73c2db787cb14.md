```
public class MyWrapper extends HttpServletRequestWrapper {

/** Construct a ''wrapper'' of the given request that
 * behaves exactly like the original request except
 * for any methods this class overrides.
 */
public MyWrapper(HttpServletRequest request) {
    super(request);
}

/** Override the original request's getParameter()
 * method to simulate the addition of a parameter named
 * "special".
 */
public String getParameter(String paramName) {
    String paramValue = null;
    if (paramName.equals("special")) {
        paramValue = "You Win!";
    }
    else {
        paramValue = super.getParameter(paramName);
    }
    return paramValue;
}

/* Should also override getParameterNames() and
 * getParameterValues(); see text. */
}
```

FIGURE 8.9 Class used to simulate the addition of a parameter special to an HttpServletRequest object.

The javax.servlet.http package also supplies a HttpServletResponse Wrapper class, so that an HttpServletResponse may also be wrapped in order to modify its behavior.

Finally, you may be wondering how the controller determines where to forward a request in a large application. In the examples just given, the controller used tests on parameter values or the session object to make such decisions. Another common approach is to include information in the path portion of URLs. Recall that the HttpServletRequest object provides a getPathInfo() method that returns the trailing portion of the request URL path when a servlet-mapping path-prefix pattern matches the URL. For example, if the pattern /controller/* matches a URL ending in /controller/help/prod-324324, then getPathInfo() will return the string /help. Thus, a web application's components can provide direction to the controller by adding path information to the URLs they generate. In essence, the controller acts as an object supplying a number of methods that can be invoked by specifying the name of the method as path information. The controller might accomplish this by implementing a switch operation that chooses the correct case based on the path information provided, perhaps consulting session, parameter, and other information as well. Now that we have seen how Java servlets can pass control to other components of a system, we turn to some MVC-related facilities within JSP.