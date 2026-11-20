
so that the messages do not need to be confirmed immediately and a fault tolerant message to handle system failures.

By using components and system processes, the Place Order Service critical business process does not need to be aware of how the request is made to the broker. The Send Order Request could be implemented as a service call to the Submit Order using a JMS binding to keep the asynchronous feature required by the Place Order Service.

## Stock Analysis Service

The Stock Analysis Service in this scenario is a BPEL process which makes requests for stock data to a stock quote provider. There is a mechanism to provide for multiple providers.

Figure 3-14 shows the Stock Analysis Service process.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_97_0.png)

Figure 3-14 Stock analysis system

The Stock Analysis Service process provides the business functionality for validation, the stock information retrieval, and auditing. It uses the Get Stock Data system process to retrieve the results from a stock quote provider. The system Get Stock Data process places the request through the Web Services Gateway, which provides routing and forwarding to the appropriate service provider. This solution has a single service provider setup, which is a system process that exposes the WebSphere Business Integration Adapter for JDBC as a service. The WebSphere Business Integration Adapter for JDBC retrieves the stock quote information from the repository database.

The Web Services Gateway provides the resiliency and interchangeability that is required by the business and technology requirements mentioned in sections “Business requirements” on page 69 and “Technology requirements” on page 70.

You can find details of the features that the Web Services Gateway provides at: http://www-106.ibm.com/developerworks/webservices/library/ws-routing/

Also, refer to the IBM Redbook Patterns: Implementing an SOA Using An Enterprise Service Bus, SG24-6346.

Now that you understand the major components of the system, we architect the scenarios so that they can be established as components, allowing for reuse and flexibility. The most important components are the logical components are the EIS connectivity services. The J2C EIS component service connects to the CICS and IMS systems, and the WebSphere Business Integration Adapter component service allows for the quick plugable reuse of various adapters.

This architecture keeps the EIS features separate from the business process functionality. In our scenario, and in the future, this architecture can be used to adapt to a changing environment and business needs.

The technology used in the proof points, JMS to JCA to SOAP, are used to achieve certain business requirements and to provide the functionality required for a service-oriented solution.

## 3.4 System description

This section gives an overview of the systems that are involved in our scenario and their components, including where the components can be located and the role that they play in the system.

### 3.4.1 System overview

This section discusses briefly the overview of the system, its components, the environment topology, and how they interact.

Figure 3-15 shows the overall system.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_99_0.png)

Figure 3-15 System Overview

The system that encompasses the total scenario involves two internal systems and one external system for the Buy Shares scenario.

The internal systems incorporate both the Internet Trading System and the business process for ITSO Trading Firm. These processes involve two J2EE applications that run on WebSphere Business Integration Server Foundation, one functioning as the main business process for the Internet Trading System, and the other for the Stock Broker. The Stock Broker is in a remote location on the WAN.

The internal business process also communicates with a CICS system that has some trader information that the system uses to process incoming requests. This CICS system is hosted on a z/OS® operating environment.

The external system is exposed via a Web service that retrieves stock analysis and quote information from a repository stored in a relational database. The information is retrieved from the database using the WebSphere Business Integration Adapter for JDBC. The service link between the adapter and the business process is done through JMS calls to the adapter framework. The external adapter service and stock quote service is running in an instance of the WebSphere Business Integration Server Foundation application server.

For more information about the configuration, deployment, and domain structure see Chapter 4, “Environment” on page 87 and the chapters in Part 2, “Development example” on page 93

## Environment

This chapter describes the setup of the environment that we used to implement our proof of concept. It discusses the basic infrastructure and provides an overview of the back-end subsystem of our environment.

### 4.1 Development environment

To develop our proof of concept, we used the following products:

- WebSphere Studio Application Developer Integration Edition Version 5.1.1. It supports the development of BPEL processes and JCA services.
- WebSphere Business Integration System Manager Version 4.2.2. It supports the development of WebSphere Business Integration Adapter services.
- WebSphere Business Integration Modeler Version 5.1. It is the business analyst tool to model the high-level process.
- Rational® XDE™ 2003 to support the requirement analysis and the design phases.

### 4.2 CICS system and connectors

The Internet Trading system is composed of two nodes, the business integration node and the back-end node, as shown in Figure 4-1. The EIS is a CICS Transaction Server for z/OS Version 2.2.

The CICS Transaction Gateway is a set of client and server software components that incorporate the facilities of the CICS Universal Client, which allow a Java application to invoke services in a CICS region.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_103_0.png)

Figure 4-1 Software components of the Internet Trading system

The back-end node is a z/OS system where the following products are installed:

- CICS Version 2.2
- CICS Transaction Gateway Version 5.1

The business integration node is a Windows® 2000 system where the following products are installed:

- WebSphere Business Integration Server Foundation Version 5.1.1
- The JCA Resource Adapter that comes with CICS Transaction Gateway Version 5.1
- WebSphere MQ Version 5.3 with the CSD 07

### 4.3 IMS system and connectors

The Stock Broker system is composed of two nodes, the business integration node and the back-end node, as shown in Figure 4-2. The EIS is IMS Version 8 for z/OS.

IMS Connect is a TCP/IP server that enables TCP/IP clients to exchange messages with IMS Open Transaction Manager Access (OTMA). This server provides communication links between TCP/IP clients and IMS (data stores). It supports multiple TCP/IP clients that access multiple datastore resources. To protect information that is transferred through TCP/IP, IMS Connect provides Secure Sockets Layer (SSL) support to protect and secure the information. IMS Connector for Java is the JCA-compliant resource adapter, and it is a component of IMS Connect.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_104_0.png)

Figure 4-2 Software components of Stock Broker

The back-end node is a z/OS system where the following products are installed:

- IMS Version 8
- IMS Connect Version 2.1 with PTF UQ82140

The business integration node is a Windows 2000 system where the following products are installed:

- WebSphere Business Integration Server Foundation Version 5.1.1
- The JCA Resource Adapter that comes with IMS Connect Version 2.1
- WebSphere MQ Version 5.3 with the CSD 07

### 4.4 DB2®

We also provide an example of connectivity through the WebSphere Business Integration Adapter for JDBC. In our lab, we used IBM DB2 as example of an EIS. You can find details about the implementation in Chapter 8, “Integration using WebSphere Business Integration Adapters” on page 199.

In our example, there is no particular reason to use a WebSphere Business Integration Adapter to access at the DB2. We have done so to give a complete view on the connectivity capability of the WebSphere Business Integration platform. Chapter 8, “Integration using WebSphere Business Integration Adapters” on page 199 shows how to use the WebSphere Business Integration Adapter to interact with DB2. From the developer point of view, DB2 can be replaced with any EIS that is supported by the WebSphere Business Integration Adapters, without changing anything in the operation.

The Stock Analysis system is composed of two nodes, the business integration node and the back-end node, as shown in Figure 4-3.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_105_0.png)

Figure 4-3 Software components of the stock analysis system
