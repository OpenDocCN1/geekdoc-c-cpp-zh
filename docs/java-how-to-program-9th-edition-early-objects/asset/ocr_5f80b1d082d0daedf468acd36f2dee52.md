![](bbox=[0.26, 0.11, 0.74, 0.37])

Fig. 31.6 | Testing WelcomeSOAP's welcome method.

# Testing the WelcomeSOAP Web Service from Another Computer

If your computer is connected to a network and allows HTTP requests, then you can test the web service from another computer on the network by typing the following URL (where _host_ is the hostname or IP address of the computer on which the web service is deployed) into a browser on another computer:

```
http://host:8080/welcomeSOAP/welcomeSOAPService?Tester
```

# 31.6.5 Describing a Web Service with the Web Service Description Language (WSDL)

To consume a web service, a client must determine its functionality and how to use it. For this purpose, web services normally contain a service description. This is an XML document that conforms to the Web Service Description Language (WSDL)—an XML vocabulary that defines the methods a web service makes available and how clients interact with them. The WSDL document also specifies lower-level information that clients might need, such as the required formats for requests and responses.

WSDL documents help applications determine how to interact with the web services described in the documents. You do not need to understand WSDL to take advantage of it—the GlassFish application server generates a web service's WSDL dynamically for you, and client tools can parse the WSDL to help create the client-side service endpoint interface class that a client uses to access the web service. Since GlassFish (and most other servers) generate the WSDL dynamically, clients always receive a deployed web service's most up-to-date description. To access the WelcomeSOAP web service, the client code will need the following WSDL URL:

```
http://localhost:8080/welcomeSOAP/welcomeSOAPService?WSDL
```

# Accessing the WelcomeSOAP Web Service's WSDL from Another Computer

Eventually, you'll want clients on other computers to use your web service. Such clients need the web service's WSDL, which they would access with the following URL: