speaking, this restriction will not cause you trouble as long as you always use a relative URL for this argument, as we did in Figure 7.5.

One other issue involves caching. By default, IE6 caches the response to each GET request that it generates. Furthermore, if a URL is visited first by a GET request and then by subsequent POST requests via XMLHttpRequest instances, IE6 might reply to the POST requests with the response cached as a result of the GET request. This will obviously cause problems for our implementation of the visitCountUpdate servlet, which is initially visited via a GET and subsequently by POST requests seeking updated visit counts. To avoid this difficulty, the servlet's doGet() method includes the statement

```
response.setHeader("Cache-Control", "no-cache");
```

before adding any content to the servlet's response buffer. The resulting Cache-Control header field in the servlet's response instructs IE6 not to cache the GET response.

While other techniques exist for communicating data between web clients and servers, the successful use of XMLHttpRequest for sophisticated tasks such as the Google Maps™ mapping application has made this a particularly popular approach. In fact, the combined use of XML, HTML, CSS, JavaScript, the JavaScript DOM, and the asynchronous communication mode of the XMLHttpRequest host object to provide highly interactive user interfaces for web applications has been given its own name, Asynchronous JavaScript and XML (Ajax).

# 7.5 DOM-Based XML Processing

We'll now turn to considering how to write server-side Java software for processing XML documents. The Java examples here and elsewhere in this chapter assume that you have installed the JWSDK 1.3 software and set your CLASSPATH environment variable as explained in Appendix A. No other software is required to run the examples, although some examples (those accessing an XML document stored at a URL, for instance) must be executed on a computer connected to the Internet.

There are several standard approaches to processing XML documents in Java. In this section, we'll cover an approach based on the Document Object Model, which we covered in some detail in Chapter 5. Later in this chapter we will consider several other Java XML packages.

In DOM-based XML processing, an XML document is first input and parsed, creating a tree of nodes representing elements, text, comments, and so on. After the tree has been constructed, methods similar to those described in Chapter 5 can be called to modify the tree, extract data from it, and so on. The Java DOM API is defined by the org.w3c.dom package as part of the standard Java API [Sun-Java-API-1.4.2]. The Java DOM API specifies a number of interfaces that correspond to DOM objects and classes we studied in the context of JavaScript, such as Node, Document (which is the interface implemented by an object corresponding to the window.document object in JavaScript), Element, and Text (the last three are all subinterfaces of Node). One key difference in Java is that many of the JavaScript nonmethod properties of DOM objects are accessed using methods in Java. The method name is normally formed by capitalizing the first letter of the JavaScript property name and then prefixing the name with the string get. For example, the parentNode