![](bbox=[0.35, 0.08, 0.65, 0.35])

FIGURE 6.1 High-level web-server-servlet interaction.

In somewhat more detail, a web server handling a servlet request generally operates as follows:

+   1. When an HTTP request message is received by a servlet-capable server, it first determines—based on the URL of the request—that the request should be handled by a servlet. For example, a server might be configured to treat any request to any URL for which the path component begins with servlet as a request that should be handled by a servlet.

+   2. The server next determines from the URL which servlet should handle the request and calls a method on that servlet. Two parameters are passed to the method: an object implementing the HttpServletRequest interface, and an object implementing the HttpServletResponse interface. Both of these interfaces are defined as part of the Java Servlet API, which is implemented by the server. The first object provides methods that can be used by the servlet to access the information contained in the HTTP request message received by the server. The second object can be used to record information that the servlet wishes to include in the HTTP response message that the server will send to the client in reply to the request.

+   3. The servlet method executes, typically calling methods on the HttpServletRequest and HttpServletResponse objects passed to it. The information stored in the latter object by the servlet method typically includes an entire HTML document along with some HTTP header information, such as the document Content-Type. When the servlet method has finished its processing, it returns control to the server.

+   4. The server formats the information stored in the HttpServletResponse object by the servlet into an HTTP response message, which it then sends to the client that initiated the HTTP request.