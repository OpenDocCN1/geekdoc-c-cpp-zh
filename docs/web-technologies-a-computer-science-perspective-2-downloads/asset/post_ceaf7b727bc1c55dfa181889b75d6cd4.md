
Note that if URL rewriting is to be used to maintain session, it's important that _every_ URL referencing the servlet be rewritten. Otherwise, if cookies are disallowed and the user requests a servlet URL that has not been rewritten, then no session ID will be transmitted to the servlet in the request. And if there is no session ID in a request, then getSession() will create a new session, effectively losing all earlier session information.

In summary, with little effort on the part of a servlet developer—the addition of one method call for every servlet-referencing URL output by the servlet—session can be maintained with any client, whether or not the client allows cookies. That said, Exercise 6.7 explores a subtle security issue that should be considered when deciding whether or not to add URL rewriting to a servlet.

## 6.9 Other Servlet Capabilities

At this point, we've covered most of the major capabilities provided by servlets. This section briefly mentions several more servlet methods.

### 6.9.1 Additional HttpServletRequest Methods

Table 6.4 lists several methods on HttpServletRequest that return information that is part of the HTTP request received from the client. The method printInfo() shown in Figure 6.22 illustrates how these methods can be used to produce output such as that shown in Figure 6.23.

| Method | Purpose |
| --- | --- |
| String getRemoteAddr() | Return IP address of the client machine making this request. |
| String getRemoteHost() | Return fully qualified name of the client making this request, or its IP address if name is not available. |
| String getProtocol() | Return the type and version of communication protocol used by the client to make this request (e.g., "HTTP/1.1"). |
| boolean isSecure() | Return boolean indicating whether or not this request was made over a secure communication channel. |
| StringBuffer getRequestURL() | Return a StringBuffer containing the URL used to access this servlet, excluding any query string appended to the URL as well as any javax.servlet.path parameter. |
| Enumeration getHeaderNames() | Return an Enumeration of String objects representing names of all header fields in the request. |
| String getHeader(String fieldName) | Given a valid header field name, return a String representing the value of the field, or null if header field is not present in request. The match of fieldName against header field names is case insensitive. |

```java
/**
 * Add tables of HTTP protocol and header information to
 * servletOutput object.
 */
private void printInfo(HttpServletRequest request,
                       PrintWriter servletOut)
    throws IOException
{
    // Output protocol information
    servletOut.println(
        "<table border=\"0\">" +
        "<tr><th align=\"right\"><Client IP address:</th><td>" +
        request.getRemoteAddr() + "</td></tr>" +
        "<tr><th align=\"right\"><Client host name:</th><td>" +
        request.getRemoteHost() + "</td></tr>" +
        "<tr><th align=\"right\"><HTTP protocol:</th><td>" +
        request.getProtocol() + "</td></tr>" +
        "<tr><th align=\"right\"><Server port:</th><td>" +
        request.getServerPort() + "</td></tr>" +
        "<tr><th align=\"right\"><Request URI:</th><td>" +
        request.getRequestURI() + "</td></tr>" +
        "</table> ");
    // Output HTTP header fields
    String headerName; // holds name portion of one header field
    String headerValue; // holds value portion of one header field
    Enumeration headerNames = request.getHeaderNames();
    if (headerNames == null) {
        servletOut.println(
            "<p style=\"color:red\">Cannot access headers</p> ");
    } else {
        servletOut.println(
            "<table border=\"1\">" +
            "<caption>HTTP Header Fields</caption>" +
            "<tr><th>Name</th><th>Value</th></tr>");
        while (headerNames.hasMoreElements()) {
            headerName = (String)headerNames.nextElement();
            servletOut.println(
                "<tr><td>" + headerName +
                "</td><td>" + headerValue + "</td></tr>");
        }
        servletOut.println(
            "</table> ");
    }
}
```

FIGURE 6.22 Method for displaying HTTP communication and header information.

```
Client IP address: 209.114.161.203
Client host name: 209.114.161.203
HTTP protocol: HTTP/1.1
Secure channel: false
Request URL: http://localhost:2525/servlet/PrintHttpInfo
```

| Name | Value |
| --- | --- |
| host | fake.example.org:2525 |
| user-agent | Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US; rv:1.4) Gecko/20030624 |
| accept | text/xml,application/xml,application/xhtml+xml,text/html;q=0.9,text/plain;q=0.8 |
| accept-language | en-us,en;q=0.5 |
| accept-encoding | gzip,deflate |
| accept-charset | ISO-8859-1,utf-8;q=0.7,*;q=0.7 |
| keep-alive | 300 |
| connection | keep-alive |
| cookie | COUNT=7;JSESSIONID=8821304BC5C07E4E2A5DFC2DA90C9119 |

FIGURE 6.23 Example output produced using printInfo().

### 6.9.2 Additional HttpServletResponse Methods

Table 6.5 lists several methods that can be called on the HttpServletResponse parameter (response object) in order to control various aspects of the HTTP response generated.

In order to effectively use many of these methods, it is important to understand how the server generates an HTTP response. All output sent to the PrintWriter object of the HttpServletResponse is stored in a data structure known as the response buffer. When this buffer becomes full, the server flushes the buffer, that is, sends its content to the client and clears the buffer in preparation for storing additional information. However, before this buffer can be flushed the first time, the HTTP headers of the response must be sent to the client, since the HTTP protocol requires that the header precede the body of the response. Therefore, all calls to methods that set HTTP header fields or the status code must be made before the first buffer flush, since later calls cannot cause additional header fields to be sent to the client. Methods that must be called before the first buffer flush include setHeader(), setDateHeader(), setContentLength(), setStatus(), sendError(), and sendRedirect(). As noted in the table, setBufferSize() has the more stringent requirement that it must be called before any data is written to the buffer.

You might, then, be tempted to set the buffer size extremely large to ensure that the entire page generated by the servlet will fit in the buffer. This would have at least two advantages. First, the HTTP header fields and status code could be set at any time during generation of the page. Second, if the entire page fits within the buffer, then the server will automatically set the Content-Length header field before sending the HTTP response containing the page. This is useful because the TCP/IP connection over which the server and client communicate via HTTP can be kept open if content length information is contained in the response, and keeping the connection open means that subsequent requests can be made without taking the time to establish another connection. On the other hand, if the page content generated by your servlet will exceed the size of the buffer and you want the connection kept open, then your servlet should determine the total length of the content and set the Content-Length field explicitly by a call to setContentLength() before the first buffer flush.

Of course, there are disadvantages to using a large buffer as well. An obvious one is that a large buffer will require more memory than a small buffer. Another is that the client will not be able to begin processing the response until the servlet has completed generating the entire response, because the entire page will reside within the buffer on the server until flushed at the end of processing. On the other hand, if the page content is written to a small buffer that is flushed several times as content is generated, then the client can work on the data from these buffer flushes while the server continues generating additional data.

Notice that two of the methods listed in Table 6.5—sendError() and sendRedirect()—do more than just set parameters or headers: these methods actually cause

| Method | Purpose |
| --- | --- |
| void setHeader(String name, String value) | Include a header field with the given name and value in the HTTP response. |
| void setDateHeader(String name, long value) | Include a date header field (such as Expires) with the given name in the HTTP response. The given value is converted from milliseconds since 00:00 01 January 1970 UTC to an equivalent time in HTTP date format. |
| void setContentLength(int len) | Set the Content-Length header field to the given value. |
| void setBufferSize(int size) | Set the desired size of the response buffer (see text). The server may override the specified size and use a larger value. This method must be called before any data is written into the response buffer. |
| int getBufferSize() | Return an integer representing the actual size of the response buffer. |
| void setStatus(int statusCode) | Set the status code in the HTTP response (status code is 200 (OK) by default). Any information contained in the response buffer is cleared. Use only for nonerror status codes. |
| void sendError(int statusCode, String msg) | Set the status code in the HTTP response to the given error statusCode (status code beginning with 4 or 5), and in the body of the response send a server-generated HTML error page containing the given msg. |
| void sendRedirect(String url) | Cause HTTP response with status code 307 (Temporary Redirect) to be sent to the client, causing the client to send a new HTTP request to the given url. Client will behave as if it had sent request to the specified url. |
| void encodeRedirectURL(String url) | Perform URL rewriting (for session management) on url that will be used for redirection. |
