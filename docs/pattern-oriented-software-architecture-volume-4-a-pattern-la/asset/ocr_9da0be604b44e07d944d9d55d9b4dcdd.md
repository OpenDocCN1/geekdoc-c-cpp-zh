# Encapsulated Implementation **

When developing a LAYERS (185) architecture, an application's DOMAIN OBJECTS (208), a BRIDGE (436) arrangement, or generally when designing components for a component-based system ... ... a significant decision involves the realization of component implementations against component interfaces.

A component offers its services through interfaces that define its usage protocols, published functionality, and quality of service properties. However, an interface is only a promise: a component must provide fulfillment. Thus a component implementation is often subjected to assumptions, considerations, and constraints that cannot be exposed through its interface.

Regardless of the contract defined by a component's interface, its realization is exposed to constraints and requirements that are of little interest to component users, but are crucial in fulfilling the contract. For example, the component may need to be prepared for distributed deployment without decreasing its performance and throughput properties. Or, depending on its concrete usage and deployment scenarios, different algorithms, additional functionality, or additional quality properties may be required, such as different tax calculation algorithms, a user-specific business activity, or stronger security measures. Finally, almost all components are subject to evolution; their implementation can change over time. Nevertheless, clients should be shielded from all these aspects—they are only interested in the contract, not in how it is fulfilled.

Therefore:

Ensure that all component implementation details remain hidden behind its interfaces to shield clients from representation choices that may change during the lifetime of an application, or are dependent on the component's specific deployment.

![](bbox=[0.155, 0.805, 0.895, 0.905])