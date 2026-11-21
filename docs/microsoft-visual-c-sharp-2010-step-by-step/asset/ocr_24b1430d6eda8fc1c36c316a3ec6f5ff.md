scheme used by the Internet, but they use it in different ways. If you are building solutions that incorporate Web services hosted by third-party organizations, they might implement these Web services by using either of these models, so it helps to have a good understanding of both. The following sections briefly describe these architectures.

# SOAP Web Services

A SOAP Web service exposes functionality by using the traditional procedural model; the principal difference from an ordinary desktop application is that the procedures run remotely on the Web server. A client application’s view of a Web service is of an interface that exposes a number of well-defined methods, known as Web methods. The client application sends requests to these Web methods by using standard Internet protocols, passing parameters in an XML format and receiving responses also in an XML format. SOAP Web methods can query and modify data.

# The Role of SOAP

SOAP is the protocol used by client applications for sending requests to and receiving responses from Web services. SOAP is built on top of HTTP. SOAP defines an XML grammar for specifying the names of Web methods that a consumer can invoke on a Web service, for defining the parameters and return values, and for describing the types of parameters and return values. When a client calls a Web service, it must specify the method and parameters by using this XML grammar.

SOAP is an industry standard. Its function is to improve cross-platform interoperability. The strength of SOAP is its simplicity and also the fact that it is based on other industry-standard technologies, such as HTTP and XML. The SOAP specification defines a number of things. The most important are the following:

+   - The format of a SOAP message
+   - How data should be encoded
+   - How to send messages
+   - How to process replies

Descriptions of the exact details of how SOAP works and the internal format of a SOAP message are beyond the scope of this book. It is highly unlikely you will ever need to create and format SOAP messages manually because many development tools, including Visual Studio 2010, automate this process, presenting a programmer-friendly API to developers building Web services and client applications.