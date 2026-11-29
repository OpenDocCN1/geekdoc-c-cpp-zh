
## SUMMARY

In this chapter, you learned about how the focus of software development is shifting from technical problems to the user experience (UX). The key to building applications with a modern UX is to bring together the developer with the designer — the Designer with capital “D,” who is not just good with graphics tools, but is able to design a usable, productive, and enjoyable UI for the customer’s problem at hand.

Silverlight and WPF are two technologies that can bring the worlds of the designer and developer closer, through the power of XAML, layout, data binding, styling, templating, media, and the Expression Blend and Visual Studio 2010 tools.

Chapter 9 takes a closer look at Windows Communication Foundation (WCF).

## Windows Communication Foundation (WCF)

Based on the Service Oriented Architecture (SOA), Windows Communication Foundation (WCF) is a framework used to design applications with the capability to inter-communicate. WCF was initially named “Indigo,” and was introduced as part of .NET Framework 3.0 in 2006. According to MSDN (http://msdn.microsoft.com/en-us/library/ms735119.aspx), “Windows Communication Foundation (WCF) is Microsoft’s unified programming model for building service-oriented applications. It enables developers to build secure, reliable, transacted solutions that integrate across platforms and interoperate with existing investments.”

SOA is an architectural paradigm where you have a collection of loosely coupled and extensible services, with each service having the capability to be modified independently of one another in such a way that the integration of the services remains intact. WCF is a framework from Microsoft that facilitates designing and developing SOA applications within the managed environment.

This chapter takes a look at how WCF fits into the greater .NET toolset, as well as the basics of SOA using WCF. In this chapter, you will learn how to implement a WCF service using Visual Studio 2010.

Before digging into the details, let’s do a quick review of WCF in comparison to ASMX Web Services.

## WCF VERSUS ASMX WEB SERVICES

One of the most common descriptions of WCF is to say that it is a web service. Although you can use WCF to create web services that match the traditional model of web services, there are a lot more possibilities with WCF.

It is important to consider the way that WCF and ASMX Web Services are related, because both are currently supported in the .NET development stack. A common analogy is used to describe the overall differences between WCF and ASMX Web Services is to metaphorically consider them as an aircraft. ASMX Web Services are the Cessna of services, with a simple configuration interface, and a limited number of options. They are something easy for anyone to grasp and understand. On the other hand, WCF Services are like commercial jets. They have a lot more options, configuration settings, switches, and knobs available, but with that comes a steeper learning curve and time investment.

WCF will not necessarily replace ASMX Web Services because of the simple setup process to configure ASMX Web Services. But, when looking at more robust or secure communications between applications, WCF will become the solution of choice.

## A QUICK LOOK AT SOA

SOA is a very popular architectural paradigm that enables an excellent integration of loosely coupled distributed applications and services over a network. Web services and similar application services are an example of SOA implementations. Service-oriented designs will typically be characterized by providing the following:

- Platform independence
- Loose coupling
- Location transparency and reduced cost of maintenance
- Support for seamless updates over time
- Easier maintenance and seamless deployment

When implementing a solution using SOA, the resulting solution will contain the following elements:

- Service
- Service provider
- Service consumer(s)
- Service registry
- Service contract
- Service proxy
- Service lease
- Message
- Service description
- Advertising and discovery

Let's take a look at each of these in a bit more detail.

### Service

A service may be defined as an implementation of a stateless, well-defined, self-contained, independent business functionality that has the capability of accepting one or multiple requests and returning one or multiple responses using a well-defined, standard interface. A service is independent of the technology on which it is implemented; so the interface to the service should be platform-independent. A service should also have the capability to be dynamically discovered and called at run-time.

### Service Provider

The service provider is a network-addressable entity that provides the service. This would typically be the hosted Internet/intranet location that is hosting the specific service solution for the consumer(s).

### Service Consumer(s)

The service consumer is the entity that consumes (or uses) the services provided by the service provider by locating the service in the service registry, binding to the service, and then executing the service methods. It is very common for multiple service consumers to be within a specific service-oriented application.

An example of this would be individual workstation clients that consume web services data provided through a single service provider.

### Service Registry

The service registry is a network-based repository of published services. This registry is used by the service consumers at run-time to locate a service and bind to it.

The advantages of using a service registry include the following:

- Scalability
- Loose coupling
- Hot updates
- Dynamic service lookup

Using a service registry rather than hard-coding service provider locations allows for a more dynamic service environment, widespread service distribution, and redundancy.

### Service Contract

The service contract is a specification that denotes how the service consumer will interact with the service provider for a particular service. A service contract defines the various types of communications, message formats, and input/output data specifications for all interactions.

### Service Proxy

The service proxy is a reference to the service at the service consumer’s end. It is provided by the service provider to facilitate the service method calls.

### Service Lease

The service lease is a predefined duration that denotes the lifetime of a service. This implies a time after which the service will no longer be valid. Note that, as and when this time period elapses, the service consumer should request the service registry to grant a fresh, new service lease so that the service consumer can regain access to the service and execute the service methods.

### Message

Service providers and service consumers communicate through the use of messages. So, messages are the medium of communication between service providers (that is, the providers of the services) and service consumers (that is, the consumers of the services). Note that such messages are in predefined XML format.

The service contract(s) discussed previously are used to define the specific formats of the individual messages transferred between the client and server.

### Service Description

The service description is a specification that contains the necessary information to invoke a service. Such information may include the parameters, the constraints, and the policies that define how the service should be invoked.

This is a more detailed overview of the actual service contract that defines all interactions. Typically, this would be in the form of a published document or specification that shows example service communications and provides information for easy discovery. A common example here would be something similar to the “Test” page that .NET automatically generates for ASMX Web Services.

### Advertising and Discovery

Advertising and discovery are two of the most essential properties in SOA. While the former relates to the capability of a service to publish its description so as to be located by the service consumers, the latter relates to the capability of the service consumers to discover the published services from the service registry, and then invoke them as needed.

## BUILDING BLOCKS OF THE WCF ARCHITECTURE

As mentioned, WCF is a framework from Microsoft used to design and implement applications that can have the capability to inter-communicate. Unification of the existing .NET technologies, support for cross-platform interoperability, security, service-oriented development, and reliability are some of the key advantages of designing applications using WCF. WCF runs on top of .NET’s
