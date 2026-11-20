
## 7.6.1 Redbooks from IBM

The Web services topic is widely exposed in many publications of the IBM International Technical Support Organization. The following are summaries of those redbooks mentioned in this chapter:

- Using Web Services for Business Integration, SG24-6583
  - Web services technology and standards
  - Transactions

- Patterns: Service-Oriented Architecture and Web Services, SG24-6303 and Patterns: Implementing an SOA Using an Enterprise Service Bus, SG24-6346
  - The SOA phenomenon: motivations, evolution, and best practices

- z/OS WebSphere Application Server V5 and J2EE 1.3 Security Handbook, SG24-6086
  - Security issues related to EIS integration
  - A brief explanation of the Web Services security

- IBM WebSphere V5.1 Performance, Scalability, and High Availability WebSphere Handbook Series, SG24-6198
  - Scalability and high availability of the WebSphere platform as the host environment for Web services
  - Performance considerations, with details, on how to enable the cache for Web services

- WebSphere Version 5.1 Application Developer 5.1.1 Web Services Handbook, SG24-6891
  - Introduction to WSDL
  - Implementing Enterprise Web Services (JSR 109)
  - Web services invocation framework
  - Web Services Gateway

- WebSphere Version 5 Application Development Handbook, SG24-6993 describes:
  - Web services evolution
  - Service-oriented architecture
  - Web services approach for a SOA

- WebSphere Business Integration Server Foundation V5.1, SG24-6318
  - Describes this product and its implementation of the BPEL engine

- **Patterns: Serial and Parallel Processes for Process Choreography and Workflow, SG24-6306**
  - Describes the flexibility of the BPEL language and implementation

- **Using BPEL Processes in WebSphere Business Integration Server Foundation Business Process Integration and Supply Chain Solutions, SG24-6324**
  - Contains some clear explanations of WebSphere Studio Application Developer Integration Edition V5.1

- **Exploring WebSphere Studio Application Developer Integration Edition V5, SG24-6200**
  - An extensive guide on how the product helps development in a service oriented manner

- **IBM WebSphere V5.0 Security, WebSphere Handbook Series, SG24-6573**
  - Describes security issues in detail

## 7.6.2 Resource on the Web

You can find the following resources on the Web:

- For a discussion on the fundamental characteristics of a Web services architecture and the benefits of this approach
  http://www-106.ibm.com/developerworks/webservices/library/w-ovr/

- For a collection of white papers on Web services and SOA
  http://www-306.ibm.com/software/solutions/webservices/resources.html

- For a discussion on the best practices for performance of the Web services
  http://www-106.ibm.com/developerworks/library/ws-best9/

- For a discussion of the benefits of Web services and SOA, see ROI - The Costs and Benefits of Web Services and Service Oriented Architecture at:
  http://roadmap.cbdforum.com/reports/roi/

- For information about the SOAP cache see WebSphere Dynamic Cache: Improving J2EE application performance at:
  http://www.research.ibm.com/journal/sj/432/bakalova.html

## Integration using WebSphere Business Integration Adapters

This chapter describes how to integrate an EIS system using WebSphere Business Integration Adapters. In particular, it focuses on how to use the JDBC adapter to interact with an EIS running on WebSphere Business Integration Server Foundation.

## 8.1 WebSphere Business Integration Adapters overview

IBM WebSphere Business Integration Adapters provide for integration with an enterprise information system (EIS). In today's world, where enterprises have disparate systems that need to be integrated, the WebSphere Business Integration Adapter suite provides access to information in a heterogeneous environment.

The adapter framework provides a common runtime and API that are used to develop and run the adapters. The adapters are configurable at design time and are metadata driven at runtime, allowing an organization to be responsive and flexible by incorporating new integration processes with very little development.

The WebSphere Business Integration Adapters allow for data exchange and business process integration through the use of integration brokers or integration processes. The integration brokers, such as IBM WebSphere InterChange Server and IBM WebSphere Business Integration Message Broker, provide integration using a hub-and-spoke approach for the adapters, with collaboration and message flows that are available for managing the data integration scenarios. The integration processes are available through the use of Business Process Choreographer and the Business Process Container in the WebSphere Business Integration Server Foundation. The integration processes are created in Business Process Choreographer which then uses the adapters to integrate different business processes with an enterprise.

The WebSphere Business Integration Adapters have a set of features that allow them to provide an on demand e-business with the ability to adapt, scale processes, and rapidly deploy the solution. The adapters are:

- Configurable

The adapters are configurable at design time to connect to different EIS. The adapters can be quickly and easily configured for different integration brokers and quality of service.

- Metadata driven

The adapters are metadata driven, allowing many different integration patterns without changing code or needing any development effort. The presence of application-specific metadata allows the adapter to integrate with different components and services within an EIS without the need to recode or do new development. Using the metadata, the adapter can do context-based processing by prioritizing requests and providing optional quality of service, such as support for long-running processes in conjunction with the EIS.

- Bi-directional

The adapters have the ability to both send information to the EIS and to retrieve events from the EIS. The process of sending information to the EIS is referred to as _request processing_. Processing a request from an integration broker or a client service to perform an operation in the EIS. _Event notification_ is the retrieval of changes and updates in an EIS component and propagating these changes to an integration broker or client service.

- Multi-threaded request processing

Typically, an adapter is multi-threaded during request processing. Thus, the adapter can handle multiple simultaneous requests to perform different operations on the EIS, allowing for scalability and better performance.

There are two distinct type of adapters:

- Application adapters

- Technology adapters

These two types of adapters allow integration with legacy applications, mainframe systems, and different technologies. The application adapters provide for integration through the use of the EIS-specific API. These EIS include SAP; PeopleSoft, i2, JD Edwards, Siebel, and Oracle Applications. The technology adapters provide integration using standard technologies such as JDBC, JMS, and Web services. The technology adapters include JDBC for relational database, JText for text files, and Web services for service integration to WebSphere Business Integration.

For a complete listing of available adapters, see:

http://www.ibm.com/software/integration/wbiadapters

The adapters typically include an object discovery component that allows for metadata introspection and business object creation. Metadata introspection is the process of retrieving information about the data, program objects, or processes in an EIS.

## 8.2 Adapter-based integration

Integration using WebSphere Business Integration Adapters can be accomplished by using an integration broker or a client service to initiate requests or to accept events from the adapter. Through the use of the adapter framework, the broker or client can integrate with different enterprise applications using multiple WebSphere Business Integration Adapters.
