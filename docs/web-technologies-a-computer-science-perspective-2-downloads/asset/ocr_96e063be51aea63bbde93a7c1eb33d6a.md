a WSDL document are defined using yet another XML vocabulary, XML Schema. For example, XML Schema defines the syntax and semantics for the decimal data type, which is used to represent arbitrary-precision decimal numbers. So a WSDL document is, in essence, an API specification: it tells us what operations (methods) a web service has, the data types of an operation's input parameters, and the data type of its return value.

High-level tools exist that can read a WSDL document and produce code that implements the API specified. The implementation will handle all of the details of converting an API method call into the corresponding SOAP document, embedding this document in an HTTP request, sending the request to the appropriate operation of the web service, and then unpacking the data contained in the reply SOAP message into the appropriate return-value data type as specified by the API. Once the high-level tool has generated such an API implementation, the implementation can be called on by user-written code in order to access the web service.

For example, I ran the wscompile tool supplied as part of JWSDP 1.3 using a URL for the NWS WSDL document as input. This tool generated Java interfaces and classes that allowed me to access the NWS web service using code similar to the following:

```
```
// Create an object representing
// the NWS web service.
NdfdXMLPortType ndfdWS =
    new NdfdXML_Impl().getNdfdXMLPort();

// Request a forecast from the web service
BigDecimal latitude = new BigDecimal(40.28);
BigDecimal longitude = new BigDecimal(-79.49);
String forecast =
    ndfdWS.NDFgen(latitude, longitude,
                  // other parameters ...
                  );
```
```

The NdfdXMLPortType interface and NdfdXML_Impl class were generated automatically by wscompile from the NWS WSDL document. The first line of the displayed code obtains an object named ndfdWS that implements the API described by the WSDL document. The last line accesses the NDFgen operation of the NWS web service by simply calling the method of the same name on ndfdWS. This method takes care of all of the communication and data conversion tasks described earlier. As we will learn in more detail later, the BigDecimal class, in the java.math package, is the Java equivalent of the XML Schema decimal data type, and String is the Java equivalent of the string data type (not surprisingly). The bottom line here is that, while SOAP is a key technology underlying web services, tools exist that make it possible to write web service clients without dealing with SOAP documents directly.

In fact, there are also tools that make it possible to write a web service itself without directly processing SOAP documents. For instance, using tools in JWSDP 1.3, you can write a web service by creating two Java modules: an interface that defines (in Java) the methods (operations) of your web service, and a class that implements this interface. JWSDP 1.3 tools can then package your modules as a Java servlet representing a web service, and can even automatically produce a WSDL document for your web service. If an HTTP