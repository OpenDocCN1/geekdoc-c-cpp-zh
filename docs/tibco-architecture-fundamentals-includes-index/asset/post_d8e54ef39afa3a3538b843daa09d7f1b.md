
- Java
- C++
- Spring
- WebApp
- An SCA composite

In addition to these possibilities, TIBCO Business Studio™ allows components to be created without specifying the implementation type to allow flexibility during the formative stages of designs. Designers can thus sketch an initial design structure and postpone the decision about the actual technology that will be used to implement the functionality.

### Services

In order to make the functionality of the AccountBalanceManager component accessible, we need to add a service to the component (Figure 6-3). In ActiveMatrix Service Bus, a service is an interface (portType) defined in a WSDL file. Placing the service icon on the boundary of the component associates the service with the component.

![](img/a5bd06048ef97205a9f6cf516fba3841_83_0.png)

Figure 6-3: Component with Service

![](img/a5bd06048ef97205a9f6cf516fba3841_84_0.png)

Figure 6-4: Composite with Promoted Service

A composite service is said to be promoted, meaning that it is visible outside the composite, as opposed to the component service that is only visible within the composite. Note that in order to wire the composite service to the component service in ActiveMatrix, both services must be associated with the same WSDL portType.

When a composite with a promoted service is deployed in ActiveMatrix Service Bus, the service becomes bound to an endpoint. This makes it available as a web service and thus accessible to the ConsumerAccountApplication or any other external service consumer.

### References

In our example, the AccountBalanceManager makes use of some functionality provided by the DataManager through the DataManagementService. In SCA when a component makes reference to a service, you add an icon indicating the reference to the component (Figure 6-5). In ActiveMatrix Service Bus this reference is associated with the WSDL portType that defines the service interface.

The icon indicates that a reference is being made but does not indicate where the service itself is located. In ActiveMatrix Service Bus it is an error to have a component reference without wiring it to something—hence the error indication in the figure. One way of resolving the reference is to promote the reference as in Figure 6-6. With this

![](img/a5bd06048ef97205a9f6cf516fba3841_85_0.png)

Figure 6-5: Component with Reference

![](img/a5bd06048ef97205a9f6cf516fba3841_85_1.png)

Figure 6-6: Promoted Reference

approach, when the composite is either deployed or incorporated into a larger composite, the promoted reference is wired.

### Component Type

The services and references associated with a component, together with the component's parameters, define the component type. The component type fully defines the component from an external perspective, including the means by which other components can interact with it (the services and references) and the means by which it can be configured (the parameters). Any implementation that conforms to this type specification is an acceptable implementation.

### Implementation Type

An implementation type defines the type of technology used to implement a component. SCA allows you to choose from a wide range of implementation types. The implementation types supported in TIBCO ActiveMatrix Service Grid and Service Bus are described in Chapter 9. Be careful not to confuse the component type with the implementation type—they are two different concepts!

### Complex Composites

The alternative to using a promoted reference is putting the referenced service and the component providing it into the same composite as the reference and wiring the two together (Figure 6-7).

Composites can also be used as components in other composites. Figure 6-8 shows the full example as a single composite comprised of two other composites: one containing the ConsumerAccountApplication and the other containing the BalanceManager and DataManager.

![](img/a5bd06048ef97205a9f6cf516fba3841_86_0.png)

Figure 6-7: Composite Containing a Referenced Service

![](img/a5bd06048ef97205a9f6cf516fba3841_87_0.png)

Figure 6-8: Composite of Composites

### Summary

The service-component architecture standards establish, among other things, a graphical notation for describing architecture patterns. TIBCO Business Studio, provided as part of the TIBCO ActiveMatrix Service Bus, uses this graphical notation as one of its design interfaces.

SCA defines a design in terms of components, services, references, and composites. Components comprise the functional elements of a design and may be of different types. Services are interfaces exposed by components, and components access external services via references. Each service and reference is characterized by a WSDL portType that defines the service interface. A component’s services and references, along with its parameters, define its component type. The implementation type of a component indicates the type of technology chosen to implement the component.

SCA assembles components, services, and references into composites. Within a composite, services and references may be wired together. Services and references may also be promoted to the composite, making them accessible from outside the composite. Composites themselves may be used as components in forming other composites.

## Part II

### TIBCO Product Architecture

## The TIBCO Product Suite

The TIBCO product suite is very broad and comprehensive (Figure 7-1). As such, it is impossible to cover the entire product suite in any practically sized volume. So where do you start when it comes to TIBCO and architecture?

The answer to this question begins with the realization that most solutions built with TIBCO products are distributed systems. These systems involve many different types of components, only some of which are TIBCO products.

By their very nature, distributed systems require components to interact with one another—to connect, interact, and coordinate. Interaction and coordination provide the conceptual focus for TIBCO Architecture Fundamentals. They determine the products and design patterns that will be discussed in this book.

Interaction requires communications, and the two most prevalent communications mechanisms being employed today are the Hypertext Transport Protocol (HTTP) and the Java Messaging Service (JMS). Components using HTTP talk directly to one another over the network, and this protocol is amply documented elsewhere. On the other hand, components using JMS for communications require a messaging server. This book discusses the TIBCO Enterprise Messaging Service (EMS), which provides JMS capabilities and much more besides.

![](img/a5bd06048ef97205a9f6cf516fba3841_91_0.png)

Figure 7-1: Overview of the TIBCO Product Suite

Service-oriented architecture (SOA) is an architecture style followed in many modern designs. At the core of a modern TIBCO-based SOA design lie TIBCO ActiveMatrix® Service Bus, TIBCO ActiveMatrix® Service Grid, and TIBCO ActiveMatrix® BusinessWorks™. Augmenting these products is a series of TIBCO ActiveMatrix adapters that facilitate interactions with non-TIBCO components. These products are the primary focus of this book and will be discussed in some detail.

Beyond basic interactions, solutions tend to grow in different directions: composite applications and services, business process management, and business optimization. Each of these areas will be the subject of a specialized follow-on book addressing that particular area:

- *Architecting Composite Applications and Services with TIBCO
- *Architecting BPM Solutions with TIBCO
- *Architecting Complex Event Processing Solutions with TIBCO
