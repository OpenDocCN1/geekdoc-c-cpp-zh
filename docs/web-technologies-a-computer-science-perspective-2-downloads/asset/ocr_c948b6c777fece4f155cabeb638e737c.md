```
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

/**
 * Servlet acting as MVC controller in a very simple application.
 */
public class Controller extends HttpServlet
{
    /**
     * If session is new then increment and display the application
     * visit counter. Otherwise (this is the continuation of an
     * active session), display a message.
     */
    public void doGet (HttpServletRequest request,
                       HttpServletResponse response)
       throws ServletException, IOException
    {
        HttpSession session = request.getSession();
        if (session.isNew()) {
            RequestDispatcher visitDispatch =
                getServletContext().getNamedDispatcher("visit_count");
            visitDispatch.forward(request, response);
        } else {
            RequestDispatcher laterDispatch =
                getServletContext().getNamedDispatcher("visit_later");
            laterDispatch.forward(request, response);
        }
    }
}
```

# FIGURE 8.8 Example MVC controller servlet.

myWrappedRequest of this class is created,

```
MyWrapper myWrappedRequest = new MyWrapper(request);
```

then evaluating myWrappedRequest.getParameter("special") will return the string You Win, regardless of whether or not a parameter named special appears in the original HttpServletRequest object. In essence, we have added a parameter to the HttpServletRequest object (or we have overridden the value of the parameter if it was already present).

Notice that if getParameterNames() is called on an instance of MyWrapper, then special will not be one of the parameter names returned (unless it happens to be the name of a parameter in the original HttpServletRequest object). It is therefore good practice to also override methods related to getParameter(), such as getParameterNames() and getParameterValues(), so that their behavior is consistent with that of getParameter().