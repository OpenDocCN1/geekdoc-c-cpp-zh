value pairs.

+   ▶ **WSDL (Web Service Description Language)**—WSDL is used to describe the contents of a web service and its web methods. The WSDL provides the message data contracts that enable clients to work with a given service.
+   
+   ▶ **XSD (XML Schema Document)**—XSD contains a set of predefined types (string, decimal, and so on) and a standard language for describing your own complex types. An XML Schema Document (also referred to as an XSD) uses these types to describe (and restrict) the contents of an XML message.
+   
+   ▶ **SOAP**—SOAP is an XML-based protocol for communicating between the client and the web service. It is helpful to think of SOAP as representing the format of the messages as they pass over the wire. SOAP wraps XML messages (in envelopes) for communication across the Web. Most SOAP messages are sent over HTTP. However, they can also be sent with transport protocols such as Simple Mail Transfer Protocol (SMTP) and File Transfer Protocol (FTP).
+   
+   ▶ **HTTP (Hypertext Transfer Protocol)**—HTTP represents the communication protocol used by web services to transfer SOAP-formatted (or encoded) messages. HTTP is also the way standard web page requests (`GET` and `POST`) communicate.
+   
+   ▶ **UDDI (Universal Description, Discovery, and Integration)**—UDDI is used to define a registry of web services. This capability is useful for the publication of services for developers to find and consume.
+   
+   ▶ **URI (uniform resource identifier)**—URIs provide a means for locating items on the web. In most cases, URLs are URLs (uniform resource locators) that point to a given service.
+   
+   ▶ **DISCO (Discovery Document)**—A DISCO file provides information that links to other key elements of a web service. This includes links to XSDs, SOAP bindings, and namespaces. A program can use a DISCO file to determine how to work with a given web service.
+   
+   ▶ **WS-***—This term represents the overall standards for web services.

# Use ASP.NET Web API to Build HTTP Services

Nearly all compute devices created these days speak HTTP. This includes computers, game consoles, and mobile devices running on all platforms, including Windows, iOS, Android, and more. These devices use HTTP because users want access to the Internet. In addition, HTTP is open on firewalls across nearly all networks. For this reason, HTTP web services based on REST have emerged as a default standard that is highly accessible on nearly all client devices and increases interoperability across platforms.

The Microsoft ASP.NET Web API eases the development of HTTP services. You can use the skills you learned in Chapter 17, “Building Modern Websites with ASP.NET 5,” regarding web development with MVC (Model-View-Controller) to build service-oriented websites that work with nearly all clients.

The Web API framework takes care of all the plumbing code for you. For