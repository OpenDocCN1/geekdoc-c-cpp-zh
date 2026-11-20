
In the scenario (described in Chapter 3, “Scenario overview and design” on page 65), we introduced Web services technology because the relationship between the bank and the stock analyst firm is changeable partnership and cannot justify the implementation of a private communication infrastructure. The bank wants to provide a new service that prevents its customers from buying stocks that fluctuate wildly in value. To give impartial advice, the bank relies on an external information service that is provided by a specialized stock analyst firm.

As in our scenario, there are several situations that have similar conditions and requirements:

- The business does not justify a private network.
- There is a need to exchange information with a remote partner.
- The service request does not have a side effect on the remote system (basic inquiry).
- The service request triggers a remote transaction; however, that transaction can be isolated by a local one.
- There is a need for quick implementation.

Web services technology can provide answers to each of these requirements.

### 7.2.2 Expose the EIS

In almost all organizations, it is common to find a great variety of software platforms provided by different software vendors. In addition to mainframe solutions, there are many vertical solutions for ERP, eCommerce, Office Automation, CRM, and so on. There is also horizontal application technology for client and server computing such as J2EE application servers and Microsoft.Net. Niche technology (for example PHP, Perl, Python, and Borland Delphi) can also be used.

To make this different software work together, there are two options:

- Create an ad-hoc point-to-point translator.
- Modify all the components to speak a common language.

The first option leads potentially to the implementation of (n-1) translators. The second option, in the worst case, leads to the implementation of n translators. In the recent years, many software vendors have provided Web services implementation. The choice to use the Web services as a common language is one of the least expensive and most viable options.

Many legacy EIS solutions do not offer Web services interfaces, or if they do offer an interface, it often lacks in terms of features. So, we suggest that you wrap legacy systems with business integration middleware. The business integration middleware can interact with the legacy system through a native protocol and can expose selected services through Web service paradigms.

The benefits of this type of solution are that it is:

- Exposes only a subset of services.
- Lets the Web services platform evolve smoothly — detached from the legacy system.
- Adds another layer and increases the EIS isolation, giving you more control of security constraints.

Legacy interfaces are often unsuited to be used by new applications. So, it is a good idea to wrap these interfaces with a logic that transforms and aggregates the information.

Figure 7-2 outlines a possible architecture that exposes the EIS with a Web services interface. In addition to the EIS, there is an adapter for the protocol translation.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_186_0.png)

We can expose the EIS in two ways:

- SOAP enabler

The back-end service is exposed as is. This option needs only a configuration task.

- Business Process Choreographer

The back-end service is adapted to the new needs. Here, we have a re-engineering task to develop a process that exposes a new interface. This process can handle data transformation and compose some legacy services to give a more complete service.

The two ways can coexist. In general, we have many legacy services and in many cases one solution is not better than the other. These different ways to provide the service are transparent to the client, who sees only the service interface as described by WSDL.

In our integration scenario, we developed three different clients:

- J2EE Web application

This application can use the legacy service without the SOAP mediation. This solution does not break the service-oriented architecture, because the legacy service can be exposed as an enterprise service with bindings such as EJB, JCA, or JMS. The client can even be deployed on the same application server that hosts the connector.

- J2EE client

Although a J2EE client can use the traditional RMI/IIOP protocol, the Web service approach has some benefits. The SOAP protocol is often easier to configure with firewalls than IIOP. The service model promotes separation between the service provider and the consumer. Finally, if you have different types of clients, it is simpler to run and test one interface.

- Other SOAP client

In today's computing environment, almost all programming languages have a SOAP API. So, we can have access to our EIS virtually everywhere in the enterprise.

## 7.3 Service-oriented architecture

To better comprehend Web services technology, we need to understand its place in the more general service oriented architecture (SOA). This section describes the technology stack that supports the SOA. For a detailed description of SOA, see 7.6, “Further information” on page 195.

Figure 7-3 on page 173 describes briefly the layers of the SOA abstraction.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_188_0.png)

Figure 7-3 SOA stack

The *Transport* is the foundation layer for the Web services programming stack. All Web services must be available over some network. The network is often based on HTTP protocol, but other kinds of network protocols, such as the Internet Inter-ORB Protocol (IIOP) or the message-oriented middleware (MOM), such as WebSphere MQ, are also used.

On top of the Transport layer is a *Messaging* layer that facilitates communications between Web services and their clients. The Messaging layer usually is based on SOAP. SOAP is a simple request-response protocol that is based on XML, which defines how to invoke the operations of a service.

The *Description* layer is simple but covers a key role. It describes the service details to the clients. WSDL takes the form of XML documents for the programming interface and for the location of Web services. Publication of a service is really any action by the service provider that makes the WSDL document available to a potential service requester. Sending the WSDL (or a URL pointer to the WSDL) as an e-mail to a developer is considered to be publishing. Publishing is also advertising the WSDL in a UDDI registry that can be thought of as a reachable collector of WSDL. The UDDI registry acts as a service search engine. The UDDI registry can be useful internally as a reference for many developers, or it can be exposed externally to facilitate partner integration.

The next layer is *Quality of Service*. To be viable for e-business, Web services must possess the same characteristics that business applications in an enterprise must possess, including reliability, availability, manageability, security, and so on. All these qualities are discussed in 7.5, “Quality of service for Web services” on page 180.

The topmost layer in the stack is the _Business Process_ layer (also known as Service Orchestration). This layer is implemented using Business Process Execution Language for Web Services (BPEL4WS or BPEL for short). It adds the capability to compose many services into a workflow to deliver a new complex business service. Although it is logically positioned as the last layer, it is independent of the Quality of Service layer. So, we can run a BPEL process even without security, reliability, coordination, and transaction.

## 7.4 Using Web services to integrate EIS

This section shows how to make the EIS accessible through the Web services technology using a build to integrate approach. We used WebSphere Studio Application Developer Integration Edition to make the EIS accessible with a Web service interface.

### 7.4.1 WebSphere Studio Application Developer Integration Edition

WebSphere Studio Application Developer Integration Edition V5.1.1, at its core, provides easy-to-use tools for creating reusable services out of a variety of back-end systems and for choreographing the interactions between those services using BPEL4WS.

WebSphere Studio Application Developer Integration Edition provides a toolbox for discovering, creating, and publishing Web services that are created from JavaBeans, DADX files, Enterprise JavaBeans, and URLs. You can also use Web services tools to create a skeleton JavaBean and a sample application from a WSDL document.

A Web service can be implemented from:

- An existing application (bottom-up), transforming an existing application into a Web service that includes the generation of service wrappers to expose the business functionality.
- An existing service definition (top-down), generating a new application skeleton from a service definition (WSDL).

WebSphere Studio Application Developer Integration Edition extends the Web service capabilities of WebSphere Studio Application Developer with a more service-oriented approach.
