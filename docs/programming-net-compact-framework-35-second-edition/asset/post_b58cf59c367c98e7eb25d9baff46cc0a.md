
One other transport might interest you: the Mail Transport, which ships with the .NET Compact Framework. For Windows Mobile devices that are connected to an Exchange Server, the e-mail transport provides a way to build either client-server or peer-to-peer topologies. We exclude that transport from the accompanying table because there is no corresponding entry in the predefined system bindings.

We have covered two of the three items needed to establish connections: an address and the binding. The address indicates where to find a service and the binding provides details on formatting and transporting message data. The third remaining item, the contract, spells out the supported programmatic details. These details include the available method calls (service contracts), the layout of data structures that are passed (data contracts), and how exceptions are to be handled (fault contracts). The .NET Compact Framework does support service contracts and data contracts, but it does not support fault contracts.

In code, contracts are defined using managed-code attributes. Available methods are defined by applying two attributes, ServiceContract and OperationContract, to an interface and the interface methods. The layout of passed data structures is defined by applying two other attributes, DataContract and DataMember, to a data structure definition and the individual data members contained therein. Like most programming keywords, those that apply to WCF contracts are best understood in the context of actual code (see Listing 10.1).

### TABLE 10.2: System Bindings and .NET Compact Framework Support

| System Binding | Description | .NET Compact Framework Supported |
|---|---|---|
| basicHttpBinding | HTTP for transport and text/XML for message encoding. Suitable for communicating with ASMX-based Web services | Yes |
| mexHttpBinding | Metadata exchange bindings, suitable for enabling discovery of a service's additional endpoints | No |
| wsHttpBinding | HTTPS secure interoperable binding | No |
| netTcpBinding | Secure, reliable binding using TCP for message delivery and binary message encoding | No |
| netMsmqBinding | Queued binding suitable for communicating between WCF-enabled applications | No |

### LISTING 10.1: An Interface Marked with WCF Attributes

```
[ServiceContract]
public interface IProvider
{
    [OperationContract]
    string[] GetAllProviderCodes();

    [OperationContract]
    string GetProviderName(string strProviderCode);

    [OperationContract]
    Rate GetProviderRate(string strProviderCode, DateTime dtWhen);
}
```

Listing 10.1 shows code taken from the WCF service sample that appears later in this chapter. In the example, the IProvider interface has been decorated with the appropriate service contract attributes so that the marked methods are available to clients. A WCF service is defined in terms of methods from a specific interface. The use of interfaces maps well to the ideas around a service contract, which describe the basic syntax of the service contract without including a specific implementation. As shown in the example, an interface is marked with the ServiceContract attribute. Within such an interface, methods are marked with the OperationContract attribute—and at least one method must be so marked. This opt-in approach means you can hide methods that are defined in an interface but that you decide not to expose in a specific WCF service.

Data contracts are defined in a manner similar to the way service contracts are defined, as shown in Listing 10.2. The DataContract attribute identifies a class (or structure) that contains one or more data elements. As with service contracts, data contracts also use an opt-in approach, as data elements without the DataMember attribute are excluded from the wire format. Those that have the attribute, on the other hand, are included when an instance of the structure is included as either an input parameter or a return value.

### LISTING 10.2: A Data Structure Marked with WCF Attributes

```
[DataContract]
public class Rate
{
    [DataMember] public Single BaseRate;
    [DataMember] public Int32 OveruseThreshold;
    [DataMember] public Single OveruseRate;
}
```

Describing the service contracts and the data contracts for a WCF service is straightforward. Service contracts involve defining an interface; an interface that contains the specific methods that the service is to provide. You must then write the code to implement the interface definitions, giving substance to the promises made by the various contracts.

There is more to creating a WCF service than defining contracts. We will return to that subject, once we have summarized some of the limitations that you need to understand about WCF support in the .NET Compact Framework. As we already stated, one of the main limitations in WCF support in the .NET Compact Framework is that you cannot implement WCF services. In other words, this client platform supports only clientlike actions. You must deploy WCF services on desktop and server systems, and call those services from your Windows Mobile device. Let us look at the details of some other limitations.

### 10.1.2 WCF in the .NET Compact Framework

As we stated elsewhere in this book, among the strengths of the Microsoft strategy with regard to Windows Mobile (and Windows Embedded CE) is how desktop technologies are leveraged in the context of mobile and embedded platforms. Given the limitations on system resources, the mobile and embedded systems typically provide a subset of what is found in the desktop. The same is true of WCF.

A general rule in a resource-constrained environment is that if there are two or more ways to do something, all but one is eliminated. In the case of WCF support in the .NET Compact Framework, this “eliminate all but one” rule can be seen in the set of predefined system bindings that are present. While the full .NET Framework supports more than a dozen, the .NET Compact Framework supports one: basicHttpBinding.

Calls made to WCF services map directly to the way that regular method calls are made: Calls are synchronous with parameters going in and return values coming out. WCF in the .NET Framework enables enhancements to this basic call/return model, including support for asynchronous calls and one-way calls. But the .NET Compact Framework supports neither of these two enhanced calling patterns.

And finally, fault contracts are not supported in the .NET Compact Framework. Fault contracts enable exception handling to pass over the WCF wire from service to client. This means that WCF services that may have Windows Mobile clients cannot allow unhandled exceptions.

This concludes this brief introduction to the basic concepts of WCF. With these concepts in mind, we now turn our attention to adding WCF support to Windows Mobile applications. In the sections that follow, we show the steps to implementing a WCF service and the steps for accessing such a service from a .NET Compact Framework program running on a Windows Mobile device.

## 10.2 Creating a WCF Service

Most WCF code will probably be deployed in a client/server topology, although there is nothing about WCF itself to prevent other topologies including token-passing ring, peer-to-peer, or N-tier. The server side of the equation is referred to as a WCF service. As is common with server-side software, the startup of a server program must occur chronologically before the startup of a client; once started, the server sits and waits for client connections.

The .NET Compact Framework does not support the creation of WCF services. Among other missing elements is the ServiceHost class, which enables a process to host a WCF service. For this reason, we build our WCF service using the .NET Framework 3.5. Once built, our WCF service can run on a desktop (or server) version of Microsoft Windows. Any computer suitable for hosting a Windows Mobile development system is also suitable for hosting a WCF service.

### 10.2.1 Generating the Code

In Visual Studio 2008 you can create a WCF service with a few mouse clicks. The service has both a service contract and a data contract. The resulting code provides a straightforward example to help you learn to define your own WCF contracts. To create a WCF service, follow these steps in Visual Studio 2008.

- 1. Summon the New Project Wizard (File | New | Project).
- 2. In the “Project type” window, expand your favorite language (e.g., C#) and click WCF.
- 3. In the “Installed templates” window, select WCF Service Library.
- 4. Provide a name for the library and click OK.
