| Name | Example | Postcontext Path Matched |
| :--- | :--- | :--- |
| Exact | /HelloCounter.jsp | The path /HelloCounter.jsp |
| Path-prefix | /visitor/* | The path /visitor or any path beginning with /visitor/ |
| Extension | *.jsp | Any path ending in .jsp |
| Default | / | Any path |

and default patterns will effectively be ignored. Finally, if no pattern at all matches the postcontext path, then the server falls back to its default nonservlet processing: it attempts to locate a resource (such as an image or HTML document) by treating the postcontext path as a path in the file system rooted at the document base directory. The post-context path /images/nifty.png, for example, would cause the server to look for an images subdirectory of the HelloCounter directory and, if found, to look for a nifty.png file within this subdirectory.

Returning to the four example postcontext paths given earlier and assuming that a deployment descriptor had exactly four servlet-mapping elements, each using one of the four example URL patterns given in Table 8.3 as the value of its url-pattern element, then the first postcontext path would be matched by the first pattern in Table 8.3, the second path would not be matched by the first pattern but would be matched by the second, and so on.

Let me add that the HttpServletRequest object provides several methods that enable a servlet to learn about the URL that invoked it. getContextPath() returns the context portion of the URL (beginning with a / but not ending with one), getServletPath() returns the portion of the URL matched by the URL pattern—excluding any portion of the path corresponding to the /* at the end of a path-prefix pattern—and getPathInfo() returns any portion of the URL path following the getServletPath() portion (if nonempty, this always begins with a /).

Finally, recall that sessions automatically time out after some length of time; session-config is used to set this time. Its value, which must be an integer, represents a time in minutes.

# 8.4 Basic JSP

Now that we've covered several preliminaries, we'll consider many of the facilities provided by JSP as they would be used in writing a JSP document. Our focus will be on writing documents without the use of embedded Java scriptlets. In later sections, we'll look behind the scenes to see how to write Java code so that it can be accessed from JSP documents via tags. Combining these techniques allows us to write JSP documents that are Java-free while still having indirect access to the full power of the Java language and APIs.

Overall, every valid JSP document consists of at most three types of information: JSP markup, JSP Expression Language (EL) expressions, and template data. The JSP markup