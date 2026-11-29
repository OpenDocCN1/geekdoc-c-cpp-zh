
```
// VisitCountUpdate.js

// Start a timer that every three seconds retrieves from the
// server the current number of visitors to our site.
function init() {
    window.setInterval("getVisits()", 3000);
    return;
}

// Use XMLHttpRequest to request the current number of
// visitors to our site.
function getVisits() {
    var connection; // Object used to send HTTP requests to server
    // and receive HTTP responses from server

    // Create the connection object using the appropriate constructor.
    if (window.XMLHttpRequest) {
        connection = new XMLHttpRequest();
    } else if (window.ActiveXObject) {
        try {
            connection = new ActiveXObject("Microsoft.XMLHTTP");
        } catch (e) {
        }
    }
    if (connection) {
        // Associate this XMLHttpRequest object with a specific URL.
        connection.open("POST",
            "Servlet/VisitCountUpdate",
            true);
        // Send an HTTP request to the server after specifying the
        // function that should be called when the response is received.
        connection.onreadystatechange =
            function update() { updateVisits(connection); };
        connection.setRequestHeader("Content-Type",
            "application/x-www-form-urlencoded");
        connection.send("");
    }
    return;
}
```

FIGURE 7.5 Portion of JavaScript code for automatic visit count updating.

other than 200 (recall that this code indicates success), the function will ignore the response. The order of tests is significant: we want to ensure that the entire response has been received before testing the status value.

Once we have received a complete and successful response, we can use the JavaScript DOM API to extract information from the XML document contained in the response

```
// VisitCountUpdate.js (part 2)
// Update the associated HTML document when the HTTP response
// containing the visit count is received.
function updateVisits(connection) {
  if (connection.readyState == 4 && connection.status == 200) {
    var visits = document.getElementById("visits");
    var count = connection.responseXML.documentElement;
    visits.childNodes[0].data = count.childNodes[0].data;
    return;
  }
}
```

FIGURE 7.6 Remainder of JavaScript code for automatic visit count updating.

message. The responseXML property of the XMLHttpRequest instance represents a node of type Document, which is the type of the window.document object. Thus, the function has access to two Document nodes: document, the root of the tree representing the document displayed in the client area of the browser; and connection.responseXML, the root of the tree representing the XML response from the server. The code in the function uses DOM processing to replace the text within the visits element of the browser's tree with the character data in the response XML document's root element.

Each instance of XMLHttpRequest also has a responseText property that represents the body of the HTTP response as a JavaScript String. Thus, in our example, we could have returned the visit count as a simple string in the response rather than embedding this string within an XML document. However, even for a simple response as in this example, there are some advantages to sending the response as XML. For instance, we might in the future want to serve the visit count to a second client that would like to know the time of the last visit as well as the visit count. By adding this time as an attribute of the count element, a single XML document could be served to both clients, and our example client would not need any changes. Wrapping a string in an XML element also provides at least some level of documentation of the meaning of the string within the document itself, which can be helpful when debugging an application. And we can add XML comments to the document to provide further documentation without needing to change the client software at all.

On the other hand, there are some costs involved in using XML rather than a simple string for data transfer. The most obvious cost is that an XML document is larger than a simple string, so more characters must be transmitted if XML is used. In addition, the scripting engine must parse the received XML document, which requires some processing time. Along these lines, IE6 will only parse the XML document if application/xml is specified as the value of the Content-Type header field of the server's response, which is why we used this value in Figure 7.4.

There are a few issues to keep in mind when using XMLHttpRequest. One is that, for security reasons, the URL argument in the open() method must be in the same domain as that from which the XHTML document executing the call to the method is served. Generally speaking, this restriction will not cause you trouble as long as you always use a relative URL for this argument, as we did in Figure 7.5.

One other issue involves caching. By default, IE6 caches the response to each GET request that it generates. Furthermore, if a URL is visited first by a GET request and then by subsequent POST requests via XMLHttpRequest instances, IE6 might reply to the POST requests with the response cached as a result of the GET request. This will obviously cause problems for our implementation of the visitCountUpdate servlet, which is initially visited via a GET and subsequently by POST requests seeking updated visit counts. To avoid this difficulty, the servlet's doGet() method includes the statement

```
response.setHeader("Cache-Control", "no-cache");
```

before adding any content to the servlet's response buffer. The resulting Cache-Control header field in the servlet's response instructs IE6 not to cache the GET response.

While other techniques exist for communicating data between web clients and servers, the successful use of XMLHttpRequest for sophisticated tasks such as the Google Maps™ mapping application has made this a particularly popular approach. In fact, the combined use of XML, HTML, CSS, JavaScript, the JavaScript DOM, and the asynchronous communication mode of the XMLHttpRequest host object to provide highly interactive user interfaces for web applications has been given its own name, Asynchronous JavaScript and XML (Ajax).

## 7.5 DOM-Based XML Processing

We'll now turn to considering how to write server-side Java software for processing XML documents. The Java examples here and elsewhere in this chapter assume that you have installed the JWSDK 1.3 software and set your CLASSPATH environment variable as explained in Appendix A. No other software is required to run the examples, although some examples (those accessing an XML document stored at a URL, for instance) must be executed on a computer connected to the Internet.

There are several standard approaches to processing XML documents in Java. In this section, we'll cover an approach based on the Document Object Model, which we covered in some detail in Chapter 5. Later in this chapter we will consider several other Java XML packages.

In DOM-based XML processing, an XML document is first input and parsed, creating a tree of nodes representing elements, text, comments, and so on. After the tree has been constructed, methods similar to those described in Chapter 5 can be called to modify the tree, extract data from it, and so on. The Java DOM API is defined by the org.w3c.dom package as part of the standard Java API [Sun-Java-API-1.4.2]. The Java DOM API specifies a number of interfaces that correspond to DOM objects and classes we studied in the context of JavaScript, such as Node, Document (which is the interface implemented by an object corresponding to the window.document object in JavaScript), Element, and Text (the last three are all subinterfaces of Node). One key difference in Java is that many of the JavaScript nonmethod properties of DOM objects are accessed using methods in Java. The method name is normally formed by capitalizing the first letter of the JavaScript property name and then prefixing the name with the string get. For example, the parentNode
