```
// WebMethod that returns welcome message
@WebMethod( operationName = "welcome" )
public String welcome( @WebParam( name = "name" ) String name ) {
    return "Welcome to JAX-WS web services with SOAP, " + name + "!";
} // end method welcome
} // end class WelcomeSOAP
```

Fig. 31.1 | Web service that returns a welcome message via SOAP. (Part 2 of 2.)

# Annotation import Declarations

Lines 5–7 import the annotations used in this example. By default, each new web service class created with the JAX-WS APIs is a POJO (plain old Java object), so you do **not** need to extend a class or implement an interface to create a web service.

# @WebService Annotation

Line 9 contains a **@WebService** annotation (imported at line 5) which indicates that class WelcomeSOAP implements a web service. The annotation is followed by parentheses that may contain optional annotation attributes. The optional **name** attribute specifies the name of the service endpoint interface class that will be generated for the client. A service endpoint interface (SEI) class (sometimes called a proxy class) is used to interact with the web service—a client application consumes the web service by invoking methods on the service endpoint interface object. The optional **serviceName** attribute specifies the service name, which is also the name of the class that the client uses to obtain a service endpoint interface object. If the serviceName attribute is not specified, the web service's name is assumed to be the Java class name followed by the word Service. NetBeans places the @WebService annotation at the beginning of each new web service class you create. You can then add the name and serviceName properties in the parentheses following the annotation.

When you deploy a web application containing a class that uses the @WebService annotation, the server (GlassFish in our case) recognizes that the class implements a web service and creates all the **server-side artifacts** that support the web service—that is, the framework that allows the web service to wait for client requests and respond to those requests once it's deployed on an application server. Some popular open-source application servers that support Java web services include GlassFish (glassfish.dev.java.net), Apache Tomcat (tomcat.apache.org) and JBoss Application Server (www.jboss.com/products/platforms/application).

# WelcomeSOAP Service's welcome Method

The WelcomeSOAP service has only one method, welcome (lines 13–17), which takes the user's name as a String and returns a String containing a welcome message. This method is tagged with the **@WebMethod** annotation to indicate that it can be called remotely. Any methods that are not tagged with @WebMethod are **not** accessible to clients that consume the web service. Such methods are typically utility methods within the web service class. The @WebMethod annotation uses the **operationName** attribute to specify the method name that is exposed to the web service's client. If the operationName is not specified, it's set to the actual Java method's name.