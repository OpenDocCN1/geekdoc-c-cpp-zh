# Dynamic Invocation Interface *

When specifying a REFLECTION (197) architecture, the root functionality of an EXTENSION INTERFACE (284), a METHODS FOR STATES (469) arrangement, or a CONTAINER (488) ...

... we may need to allow access to the functionality of a component without knowing or using any of its statically typed interfaces.

♦♦♦♦

A component may need to support calls of its methods outside the declared and enumerated protocol of an explicit interface. Such openness is needed when clients have to invoke additional capabilities on the component that cannot necessarily be known by the component's client in advance.

A component may be loaded dynamically into a framework environment, such as a user-interface component in a client, a business-logic component on a server, or a set of test cases in an automated testing tool. The loaded component can support a variety of methods suitable for its task, but not specifically relevant to its calling framework—except that the framework must be aware of the methods and be able to forward events or translate calls to them.

In principle, the features exported by the component may be unbounded, such as the many possible names of test cases a component may offer. Alternatively, features may form a coherent model, but not one for which a generic framework would be specialized. For example, user-interface controls can choose to support only a handful of the events and properties picked up by a GUI framework. An EXPLICIT INTERFACE (281) can capture the specific detail of what is offered, but not necessarily in a way that such dynamic clients can use. An INTROSPECTIVE INTERFACE supports querying of methods, but not necessarily in a way that allows calling by dynamic clients.

Therefore:

Introduce an invocation interface for the component that allows clients to compose calls on the component dynamically. Methods are identified at runtime by strings, and arguments are passed