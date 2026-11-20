
creating the framework required to support the web service. Right click the project name WelcomeSOAP in the Projects tab and select Deploy to build and deploy the web application to the GlassFish server.

## 31.6.4 Testing the WelcomeSOAP Web Service with GlassFish Application Server's Tester Web Page

Next, you'll test the WelcomeSOAP web service. We previously selected the GlassFish application server to execute this web application. This server can dynamically create a web page that allows you to test a web service's methods from a web browser. To use this capability:

- 1. Expand the project's Web Services in the NetBeans Projects tab.
- 2. Right click the web service class name (WelcomeSOAP) and select Test Web Service.

The GlassFish application server builds the Tester web page and loads it into your web browser. Figure 31.5 shows the Tester web page for the WelcomeSOAP web service. The web service's name is automatically the class name followed by Service.

![](img/7bdfb16b216e105fe58410de9f72b932_1345_0.png)

Fig. 31.5 | Tester web page created by GlassFish for the WelcomeSOAP web service.

Once you've deployed the web service, you can also type the URL

```
http://localhost:8080/WelcomeSOAP/WelcomeSOAPService?Tester
```

in your web browser to view the Tester web page. WelcomeSOAPService is the name (specified in line 11 of Fig. 31.1) that clients use to access the web service.

To test WelcomeSOAP's web method, type your name in the text field to the right of the welcome button and click the button to invoke the method. Figure 31.6 shows the results of invoking WelcomeSOAP's welcome method with the value Paul.

### Application Server Note

You can access the web service only when the application server is running. If NetBeans launches GlassFish for you, it will automatically shut it down when you close NetBeans. To keep it up and running, you can launch it independently of NetBeans before you deploy or run web applications. The GlassFish Quick Start Guide at glassfish.java.net/downloads/quickstart/index.html shows how to manually start and stop the server.

![](img/7bdfb16b216e105fe58410de9f72b932_1346_0.png)

Fig. 31.6 | Testing WelcomeSOAP's welcome method.

### Testing the WelcomeSOAP Web Service from Another Computer

If your computer is connected to a network and allows HTTP requests, then you can test the web service from another computer on the network by typing the following URL (where _host_ is the hostname or IP address of the computer on which the web service is deployed) into a browser on another computer:

```
http://host:8080/welcomeSOAP/welcomeSOAPService?Tester
```

## 31.6.5 Describing a Web Service with the Web Service Description Language (WSDL)

To consume a web service, a client must determine its functionality and how to use it. For this purpose, web services normally contain a service description. This is an XML document that conforms to the Web Service Description Language (WSDL)—an XML vocabulary that defines the methods a web service makes available and how clients interact with them. The WSDL document also specifies lower-level information that clients might need, such as the required formats for requests and responses.

WSDL documents help applications determine how to interact with the web services described in the documents. You do not need to understand WSDL to take advantage of it—the GlassFish application server generates a web service's WSDL dynamically for you, and client tools can parse the WSDL to help create the client-side service endpoint interface class that a client uses to access the web service. Since GlassFish (and most other servers) generate the WSDL dynamically, clients always receive a deployed web service's most up-to-date description. To access the WelcomeSOAP web service, the client code will need the following WSDL URL:

```
http://localhost:8080/welcomeSOAP/welcomeSOAPService?WSDL
```

### Accessing the WelcomeSOAP Web Service's WSDL from Another Computer

Eventually, you'll want clients on other computers to use your web service. Such clients need the web service's WSDL, which they would access with the following URL:

```
http://host:8080/welcomeSOAP/welcomeSOAPService?WSDL
```

where host is the hostname or IP address of the server that hosts the web service. As we discussed in Section 31.6.4, this works only if your computer allows HTTP connections from other computers—as is the case for publicly accessible web and application servers.

## 31.6.6 Creating a Client to Consume the WelcomeSOAP Web Service

Now you'll consume the web service from a client application. A web service client can be any type of application or even another web service. You enable a client application to consume a web service by adding a web service reference to the application.

### Service Endpoint Interface (SEI)

An application that consumes a web service consists of an object of a service endpoint interface (SEI) class (sometimes called a proxy class) that's used to interact with the web service and a client application that consumes the web service by invoking methods on the service endpoint interface object. The client code invokes methods on the service endpoint interface object, which handles the details of passing method arguments to and receiving return values from the web service on the client's behalf. This communication can occur over a local network, over the Internet or even with a web service on the same computer. The web service performs the corresponding task and returns the results to the service endpoint interface object, which then returns the results to the client code. Figure 31.7 depicts the interactions among the client code, the SEI object and the web service. As you'll soon see, NetBeans creates these service endpoint interface classes for you.

Requests to and responses from web services created with JAX-WS (one of many different web service frameworks) are typically transmitted via SOAP. Any client capable of generating and processing SOAP messages can interact with a web service, regardless of the language in which the web service is written.

We now use NetBeans to create a client Java desktop GUI application. Then you'll add a web service reference to the project so the client can access the web service. When you add the reference, the IDE creates and compiles the client-side artifacts—the framework of Java code that supports the client-side service endpoint interface class. The client then calls methods on an object of the service endpoint interface class, which uses the rest of the artifacts to interact with the web service.

![](img/7bdfb16b216e105fe58410de9f72b932_1347_0.png)

Fig. 31.7 | Interaction between a web service client and a web service.

### Creating a Desktop Application Project in NetBeans

Before performing the steps in this section, ensure that the WelcomeSOAP web service has been deployed and that the GlassFish application server is running (see Section 31.6.3). Perform the following steps to create a client Java desktop application in NetBeans:

- 1. Select File > New Project... to open the New Project dialog.
- 2. Select Java from the Categories list and Java Application from the Projects list, then click Next >.
- 3. Specify the name WelcomeSOAPClient in the Project Name field and uncheck the Create Main Class checkbox. Later, you'll add a subclass of JFrame that contains a main method.
- 4. Click Finish to create the project.

### Step 2: Adding a Web Service Reference to an Application

Next, you'll add a web service reference to your application so that it can interact with the WelcomeSOAP web service. To add a web service reference, perform the following steps.

- 1. Right click the project name (WelcomeSOAPClient) in the NetBeans Projects tab and select New > Web Service Client... from the pop-up menu to display the New Web Service Client dialog.
- 2. In the WSDL URL field, specify the URL http://localhost:8080/WelcomeSOAP/WelcomeSOAPService?wsdl (Fig. 31.8). This URL tells the IDE where to find the web service's WSDL description. [Note: If the GlassFish application server is located on a different computer, replace localhost with the hostname or IP address of that computer.] The IDE uses this WSDL description to generate the client-side artifacts that compose and support the service endpoint interface.

![](img/7bdfb16b216e105fe58410de9f72b932_1348_0.png)

Fig. 31.8 | New Web Service Client dialog.

- 3. For the other options, leave the default settings, then click Finish to create the web service reference and dismiss the New Web Service Client dialog.

In the NetBeans Projects tab, the WelcomeSOAPClient project now contains a Web Service References folder with the WelcomeSOAP web service's service endpoint interface (Fig. 31.9). The service endpoint interface's name is listed as WelcomeSOAPService.
