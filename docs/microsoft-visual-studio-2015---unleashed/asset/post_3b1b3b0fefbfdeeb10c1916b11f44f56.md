
that you have a baseline understanding of these before trying to understand the key concepts related to WCF service applications:

## Note

It is not imperative that you understand all these terms to work with WCF. However, it can be helpful to have a cursory understanding when you are creating and configuring these services.

- **WCF service**—A WCF service is a set of logic that you expose to multiple clients as a service. A service might have one or more service operations (think methods). A WCF service is exposed to clients through one or more endpoints that you define. Each endpoint has a binding and behaviors (see the “Endpoint” entry in this list). In this way, you can create a single service and configure it to work efficiently with multiple clients (such as HTTP, TCP, and named pipes).

- **WCF client**—A WCF client is an application that Visual Studio generates to call a WCF service. You can create a WCF client by adding a service reference to a client application. The client application is the actual application that consumes the results of the WCF service. Think of the WCF client as the go-between or proxy that helps connect your client code to the WCF service.

- **Host**—A host is a process that runs (or hosts) the WCF service. This process controls the lifetime of the service. It’s similar to the way ASP.NET provides a host for web services. You can write your own service host or allow a service to be self-hosted.

- **Contract**—Contracts define your WCF services. This is essentially the public contract you guarantee between your service and any clients. There is a service contract that defines the content of the service (such as its operations). There is also an operation contract for each service operation. This contract indicates the parameters and return type of the service operation. There are also message, data, and fault contracts.

- **Endpoint**—Endpoints are configured for each service operation. An endpoint is where messages for your service are sent and received. Each endpoint defines both an address and binding for communicating with a service. For example, you might have one endpoint that works with SOAP over HTTP. You might have another endpoint for the same service that enables the service to work with MSMQ. In this way, you can add and configure endpoints to your service independently of actually coding the service. This ensures that your service can be configured to work efficiently with both existing and new clients.

- **Address**—An address is a unique URI for a given service. The address is used by calling clients to locate the service. The URI also defines the protocol that is required to reach the address, such as HTTP or TCP. Each endpoint you define for your service can have its own address.

- **Behaviors**—A behavior defines the way an entire service, a specific endpoint, or a specific service operation behaves. You can define behaviors for such things as security credentials and service throttling.

- Binding, binding element, and channel—Endpoints have bindings that define the way the endpoint communicates. A binding includes information about transport, encoding, and security. For example, you can configure an endpoint’s binding to work with the HTTP transport encoded as text.

- A binding is made up of binding elements. Each element represents a single portion of the binding. You might, for example, have a binding element for the encoding and another for the transport. Binding elements and their configuration are implemented as channels. The binding elements are stacked together to create this channel. In this way, the channel represents the actual implementation of the binding.

Visual Studio provides various tools that make building WCF services easier. If you know that you intend to host your WCF service inside a website under IIS, you can actually add a WCF service to a website using the item templates. However, if you want to host outside of IIS or to decide on hosting at a different time, you can create a WCF project. In either case, you then define your service contract (as an interface). Next, you implement the service contract. Finally, you configure communication endpoints for the service. After your service is complete, you pick a hosting model and deploy it accordingly. Clients can then access the service. Let’s take a look at each of these steps.

## The WCF Project Template

You can use Visual Studio to create a WCF service project in much the same way as you define other projects (File, New, Project). From the Add New Project dialog box, you can select the WCF node under either C# or Visual Basic. This enables you to choose a WCF service project template. Figure 19.17 shows this dialog box.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_969_0.png)

FIGURE 19.17 Use the WCF project templates to define your WCF service application.

Notice that there are a few WCF service templates from which to choose. These templates enable you to create WCF services based on your specific needs. There is a template for working with Windows workflow called WCF Workflow Service Application. The Syndication Service Library enables you to create a syndication service like an RSS feed. The template, WCF Service Library, enables you to create a basic WCF service and then deploy it to a host at a later time. (See “Hosting and Deploying a WCF Service,” later in this chapter.) The final template, WCF Service Application, creates an ASP.NET website and a WCF service. This template provides a default host for the service (IIS). We use this template in the example.

### Note
You can also create an ASP.NET web project and add WCF services to it. In that case, your host for the service has been determined by the website definition (and callers communicate with your service using IIS and ASP.NET).

## WCF Service Application Files

The actual WCF Service Application project that is created through the Visual Studio template contains an interface for defining your service contract (IService1.cs), a file that represents the URI of your service (Service1.svc), and a related class file for implementing the service code (Service1.svc.cs). The project template also includes a Web.config file for configuring the service and the appropriate .NET references. Figure 19.18 shows a new project based on the template. Note that the default filenames have been changed from Service1.svc and IService1.cs to CustomerProfile.svc and ICustomerProfile.cs. The generated code for the start of the ICustomerProfile interface is depicted in the code window.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_971_0.png)

FIGURE 19.18 The WCF Service Application creates a service that can be hosted as a website.

The service interface class (shown as `ICustomerProfile.cs` in the figure) is an interface you use to define your service contract. A contract includes the service operations and the data contract. Having the interface split into a separate file helps abstract all the WCF attributes and contract items away from your actual service logic.

The class is defined as a WCF service through the use of the `ServiceContract` attribute at the top of the class. In addition, the service operations (or service methods) are indicated as such through the `OperationContract` attribute applied to the method (`GetData`).

The actual service class (listed in the Solution Explorer as `CustomerProfile.svc.cs`) implements the service interface as follows.

Click here to view code image

```
namespace CustomerServices
{
    public class CustomerProfile : ICustomerProfile
    {
        ...
    }
}
```

You place your application logic for the service inside the class that implements the service interface. You might decide to actually put business code here, or you might choose to call out to another library that contains the actual implementation code. Let's look at an example.

## Creating a WCF Service

This section illustrates creating an actual WCF service with Visual Studio 2015. We will develop an implementation for a WCF customer profile service. This example is similar to the Web API service example created earlier to allow comparison between the two methods for developing services. The following steps outline the process of exposing this functionality as a WCF service:

- 1. Start by creating a new WCF Service Application project. Name the project CustomerServices.

- 2. Use Solution Explorer to rename the interface and service files to ICustomerProfile.cs and CustomerProfile.svc, respectively.

Note that the service also contains a markup file (not shown in Solution Explorer). You will need to right-click the service, CustomerProfile.svc, in Solution Explorer and choose View Markup. Here you need to change the Service attribute to point to your actual service name. Figure 19.19 shows an example.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_972_0.png)

FIGURE 19.19 Change the markup in the .svc class after renaming.

- 3. Add a class to the project to represent the customer. (Consider this the model class for the customer, as you saw in the Web API example.) Name the class Customer.cs.

- 4. Define the Customer class as shown in Listing 19.14. Notice that this class uses the attribute DataContract to indicate that the class represents a WCF service data contract. Each property of the class must also be marked as DataMember.

## LISTING 19.14 The Customer Class to Represent Our Data Model

Click here to view code image

```
using System.Runtime.Serialization;

namespace CustomerServices
{
    [DataContract]
    public class Customer
    {
```
