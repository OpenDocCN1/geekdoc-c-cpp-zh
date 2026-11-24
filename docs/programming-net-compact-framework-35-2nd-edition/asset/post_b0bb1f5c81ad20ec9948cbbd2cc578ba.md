
## Service-Oriented Computing

The meaning of *service-oriented computing* depends in large part on the specific vendor you are talking with. For Microsoft, it means "Software plus Service," since the company fully expects that client-oriented computing will continue to be important and that client/server computing enhances it but does not replace it. For IBM, with its focus on consulting services, it means providing a business orientation to everything it offers: hardware, software, and professional services. Web-centric companies (such as Google and Salesforce.com) see service-oriented computing as presaging the end of thick client computing and the eventual dominance of Web-centric systems. Which is right? The market will decide in the long run, and all of us will have to wait to find out.

We believe service-oriented computing is just another step in the evolution of computing. Business computing started in the 1950s with large, centralized systems. The 1960s and 1970s brought minicomputers and the start of decentralization. The personal computers of the 1980s and 1990s brought the pendulum more fully toward a decentralized approach. Along the way, the World Wide Web of the 1990s started the pull toward a more centralized way of doing things. A service-oriented model of computing is not an "either/or" question but rather is about finding a way to have "both/and." There will continue to be decentralized personal systems—witness the success of mobile phones—along with centralized enterprise systems. The world of service-oriented computing is about enabling the ability to tie service producers with service consumers. And that is just what WCF enables.

WCF was designed to overcome some of the shortcomings of earlier technologies. At the same time, WCF was designed to interoperate with earlier technologies to allow a smooth migration into a WCF-enabled world. A WCF client can be built to connect to and interoperate with the remote procedure calling mechanism supported in the Component Object Model (COM) world (including COM+ and DCOM), as well as distributed applications built on .NET Remoting and with ASP.NET Web Services. WCF provides support for some very old technologies, such as native Win32 Named Pipes. WCF also supports very new technologies, including Representational State Transfer (REST). REST extends the standard HTTP protocol to enable data exchange—sometimes called “hypermedia”—using nothing more than URIs. By supporting this wide range of technologies, WCF is a good choice for creating highly interoperable services.

WCF was also built to be extensible. If you do not find what you need in the basic set of services, you can always build your own custom extensions. The Windows Mobile team created one such extension, a set of custom transports for SMTP (the Internet standard for e-mail exchange). This new transport—also known as the Mail Transport—ships with the .NET Compact Framework. It enables the use of e-mail to communicate in a peer-to-peer fashion between two WCF-enabled applications. Before we dig into more of the WCF programming details, we need to explain WCF terminology. There are few new concepts here but rather precise ways of describing the world from the WCF perspective.

### 10.1.1 WCF Terminology

Perhaps the most important WCF term to understand is endpoint. An endpoint provides a destination for a message and is analogous to a telephone handset for voice communication. When a client talks to a service, both the client and the service have an endpoint. To a software developer, the most interesting kinds of messages are those for method calls from a client into a service. And those are the kinds we are going to focus on.

Enabling an endpoint requires three basic parts, which you can remember with the letters ABC. The letter A stands for the address of a service, the letter B stands for binding, and the letter C stands for contract.

An endpoint address is defined using a URL. Table 10.1 has sample URLs for different WCF-compatible transport protocols. Each transport protocol has a unique prefix for the URIs that you use in forming the service address. The .NET Compact Framework supports two of the available transports, as indicated in the rightmost column of Table 10.1.

### TABLE 10.1: Transports and Sample URIs

| Transport Protocol | Sample URIs | .NET Compact Framework Supported |
|---|---|---|
| HTTP | www.paulyao.com/power/rates http://localhost:1108/power/rates | Yes |
| HTTPS | https://www.paulyao.com/folder/Service https://localhost:8080/some/OtherService | Yes |

### TABLE 10.1: Transports and Sample URIs (Continued)

| Transport Protocol | Sample URIs | .NET Compact Framework Supported |
|---|---|---|
| Microsoft Message Queue (MSMQ) | net.msmq://paulyao.com/power/rates net.msmq://10.0.0.200/Still/Other/Service | No |
| Named Pipes | net.pipe://paulyao.com/power/rates net.pipe://10.0.0.101/power/rates | No |
| TCP | net.tcp://www.paulyao.com:8123/power/rates net.tcp://10.0.0.125:8246/power/rates | No |

From the URI, a client can locate the server on a network and the service on the server. But two other details are still needed. One of these, the binding, tells our client system how to communicate with the server system. The third and final item, the contract, provides the details on how our client code can interact with the specific service.

The binding describes all that goes on to pack messages at the client and unpack them correctly at the service (and back again, as needed, for the return trip home). A predefined set of 13 bindings are defined with WCF, with a wide range of settings to help customize the packing and transport. Table 10.2 lists five predefined bindings (for a complete list of the 13 predefined bindings, see the MSDN documentation).

So, what goes into a binding? A binding is like a network stack; in WCF-speak, a binding is a collection of binding elements. The elements are invoked in a precise order, with the transport binding element being at the bottom of the stack. There are several types of binding elements, including ones for transactions, reliability, security, message encoding, and transport. Of the various types, most are optional. Only two types of binding elements are required: a message encoding binding element and a transport binding element.

Of the 13 predefined bindings, the .NET Compact Framework supports only: basicHttpBinding. This predefined binding enables basic Web services over HTTP with a message encoding of text/XML and a transport binding of HTTP. With the Compact Framework, security is supported in the form of an X.509 certificate that must be configured in code.

One other transport might interest you: the Mail Transport, which ships with the .NET Compact Framework. For Windows Mobile devices that are connected to an Exchange Server, the e-mail transport provides a way to build either client/server or peer-to-peer topologies. We exclude that transport from the accompanying table because there is no corresponding entry in the predefined system bindings.

We have covered two of the three items needed to establish connections: an address and the binding. The address indicates where to find a service and the binding provides details on formatting and transporting message data. The third remaining item, the contract, spells out the supported programmable details. These details include the available method calls (service contracts), the layout of data structures that are passed (data contracts), and how exceptions are to be handled (fault contracts). The .NET Compact Framework does support service contracts and data contracts, but it does not support fault contracts.

In code, contracts are defined using managed-code attributes. Available methods are defined by applying two attributes, ServiceContract and OperationContract, to an interface and the interface methods. The layout of passed data structures is defined by applying two other attributes, DataContract and DataMember, to a data structure definition and the

### TABLE 10.2: System Bindings and .NET Compact Framework Support

| System Binding | Description | .NET Compact Framework Supported |
| :--- | :--- | :--- |
| basicHttpBinding | HTTP for transport and text/XML for message encoding. Suitable for communicating with ASMX-based Web services | Yes |
| mexHttpBinding | Metadata exchange bindings, suitable for enabling discovery of a service's additional endpoints | No |
| wsHttpBinding | HTTPS secure interoperable binding | No |
| netTcpBinding | Secure, reliable binding using TCP for message delivery and binary message encoding | No |
| netMsmqBinding | Queued binding suitable for communicating between WCF-enabled applications | No |
