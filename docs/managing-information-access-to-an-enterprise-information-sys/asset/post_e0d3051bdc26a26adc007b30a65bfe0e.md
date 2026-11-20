
The back-end node is a Windows 2000 system where the following products are installed:

- DB2 Version 8.1
- WebSphere MQ Version 5.3 with the CSD 07
- WebSphere Business Integration Adapter Framework 2.4.0
- WebSphere Business Integration Adapter for JDBC 2.4.0

The business integration node is a Windows 2000 system where WebSphere Business Integration Server Foundation Version 5.1.1 is installed.

## 4.5 Deployment

There are no particular cautions or special steps that are needed for the software installation and configuration of the systems in our sample.

To get an assured delivery between the Internet Trading System and Stock Broker, we set up a WebSphere MQ channel between the queue manager on those systems.

You can find more details about the z/OS system in the IBM Redbook WebSphere for z/OS V5 Connectivity Handbook, SG24-7064. Our sample used the same z/OS environment as that redbook.

## Development example

This part describes the development of key functions that are part of the EIS integration sample that we used in this redbook.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_110_0.png)

## Using J2EE Connector Architecture

This chapter gives an overview of the J2EE Connector Architecture. It explains how a J2EE Resource Adapter can participate in EIS integration scenarios. This chapter also describes how to use a J2C resource adapter for the CICS in our scenario. It explains what quality of service can be associated with using this solution and how to implement it.

## 5.1 J2EE Connector Architecture overview

The J2EE Connector Architecture (JCA) defines a set of standards about how a resource adapter provides connectivity to an EIS and how the system contracts with an application server.

The set of contracts between the resource adapter and the application server provides services to the resource adapter and maintains a pluggable mechanism when running in the application server.

There are currently two versions of the JCA specification. The JCA 1.0 specification only includes outbound communication and does not include life cycle management and work management. The JCA 1.5 specification includes inbound communication and the following system contracts:

- **Transaction management**
    Involves the coordination of the application servers transaction manager and the EIS transaction resource managers to provide transactional functionality through the resource adapter.

- **Connection management**
    Involves connection pooling and the framework for creating and managing physical connections to the EIS.

- **Life cycle management**
    Involves the start up and shut down functions of the resource adapter, and provides timely and consistent contracts for these procedures.

- **Work management**
    Allows the resource adapter to schedule and submit work tasks with the application server. These work tasks can facilitate processes that involve monitoring tasks.

- **Security**
    Provides the resource adapter with features to enable security using application server mechanisms.

Components that want to access information from the EIS can do so in two ways. They can use the Common Client Interface (CCI) to make requests on the EIS, which is referred to as an outbound communication. The component can also allow the EIS to make inbound calls that send information from the EIS to the component.

The CCI provides an API that the resource adapter can implement and extend, which allows for clients to make remote function calls on the EIS. A client component gets a connection to the EIS using a connection factory.

The client uses an interaction to execute functions on the EIS. The interaction modes involves how the request is handled by the resource adapter and is specified on the InteractionSpec by stating one of the following:

- **SYNC_SEND**
    The execution only sends an input to the EIS via the resource adapter. No output is expected.

- **SYNC_RECEIVE**
    The execution receives a synchronous output record from the EIS.

- **SYNC_SEND_RECEIVE**
    The execution sends an input to the EIS, and a synchronous output record is expected.

The EIS can also make calls into the application component using Enterprise JavaBeans (EJB) that are deployed on the application server. Inbound communication is only available when the adapter is running in a J2EE application server.

## 5.2 EIS integration using J2C

This section describes how to use a J2C resource adapter in various integration schemes. EIS-based integration typically involves a J2C resource adapter that is running in managed mode to take advantage of the application servers quality of service functionality.

As mentioned earlier, a resource adapter can expose its outbound functionality through CCI. This functionality can directly interact with the EIS. The EIS connectivity framework provides a facade into the EIS via the resource adapter, which provides de-coupling between the service provided by the J2C resource adapter and application services.

The JCA 1.5 specification stipulates how inbound communication can be accomplished using EJB. EJB enables the EIS to make calls to the application component when events occur in the EIS system.

## 5.2.1 J2C outbound integration pattern

The outbound integration pattern involves an application component that is running on an application server or stand-alone Java application, which executes requests on the J2C resource adapter that interacts with the EIS.

There are two basic patterns when running on an application server, one involves straight calls and the other involves exposing the resource adapter as a service.

### Common Client Interface invocation

The patterns when interacting from within an application server use an EJB to make calls on the resource adapter through CCI calls. The EJB can then be exposed as an Enterprise Application Integration framework within the managed application space, or it can used directly. Developing a framework gains flexibility and potentially eases integration with other parts of the application.

Example 5-1 shows the sample code which makes a call on a resource adapter.

```
Example 5-1 Sample CCI call to an EIS
ConnectionFactory cicsFactory = ServiceLocator.getConnectionFactory("eis/CICS");
Connection comm = cicsFactory.getConnection();
InteractionSpec spec = new ECIInteractionSpec();
spec.setCommareaLength(commAreaLength);
spec.setPName("TRDR");
spec.setFunctionName("TRADERBL");
Interaction interaction = comm.createInteraction(spec);
interaction.execute(spec, requestRecord, responseRecord);
```

### Enterprise Application Integration framework

The Enterprise Application Integration (EAI) framework is the implementation of a system process of the EIS component model that is described in the following sections:

- 2.2.2, "Architecture options" on page 30
- 2.2.5, "Conceptual architecture" on page 37
- 2.2.6, "Logical architecture" on page 47

The EIS system process uses a session bean implementation. The EIS features are a Java implementation of existing functions in the EIS.

The EAI framework interacts with the EIS through the resource adapter and is exposed as features that the session bean uses. This interaction creates flexibility and de-coupling of the EIS features that are used when integrating. It allows for the quick reuse of existing features (for example, GetCompanyList that is used to retrieve a list of companies in the system). The EAI framework gives developers an clearly defined infrastructure on how they should add new features and extend the EIS access.

### Service invocation

The resource adapter exposed as a service can be used in several different ways. It can be used within the Business Process Container as a partner link. It can also be used in conjunction with the Web Services Gateway, providing for some routing and flexibility.

When the resource adapter is exposed as a service within the Business Process Container, the clients make use of the Web Service Invocation Framework (WSIF) to make requests using the binding type that was specified when the service was deployed.

WSIF provides an abstract model that invokes Web services through a set of APIs regardless of how the service is implemented and where it can be found.

WSIF is composed of these features:

- An API, which provides binding independent access of a Web service through the use of an abstract model of the service.
- WSIF providers, which implement support for different transports and encodings through the use of the dynamic port factory.
- Utilities such as format handlers, which support the functionality that is provided by the WSIF providers and the API.

There are several binding types, including EJB, JMS, SOAP, and J2C. The WSIF J2C binding extension provides for an easy mapping of ports, operations, and messages to the resource adapters connection, interaction, and records. The connector bindings extension allows the resource adapter WSDL to specify the InteractionSpec values in a way that is understandable. A formal binding specifies what message style and encodings are used, when mapping the data to its native format. For example, IBM CICS Resource Adapter, which uses COBOL copybook, has an encoding value of ibmcobol.

The client looks up the port, where the resource adapter service is located and uses the WSIFPort to create an operation that specifies the operation name as well as input and output message types. It then creates an input object and sets the parts of the message. Finally, the client executes the operation.

After the adapter service is created using the WSIF J2C binding extension, it can then be wrapped into a service using one of the following bindings for easy access within the application server.

- EJB binding
    Exposes the functionality as a EJB call into the resource adapter service.
