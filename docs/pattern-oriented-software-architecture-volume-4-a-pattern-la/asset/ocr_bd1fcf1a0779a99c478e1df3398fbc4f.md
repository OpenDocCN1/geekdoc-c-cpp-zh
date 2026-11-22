# Object Adapter **

When realizing Layers (185), Domain Object (208), Broker (237), Microkernel (194), Proxy (290) Encapsulated Implementation (313), Bridge (436), Chain of Responsibility (440), or Container (488) ...

... we may need to address the mismatch between the provided interface of an existing component and the interface required by clients.

Applications can benefit from reusing existing code. An existing class, however, does not always provide the interface that its clients expect, but instead might provide too much, too little, or in the wrong style.

Using the original class interface directly may be simple, but is often problematic because clients are coupled tightly to a particular implementation and interface. Interface changes can affect all clients, which is an unnecessary side-effect arising from reuse. In addition, the original interface may not reflect the intended usage scenarios of the application, which requires either extra glue code or bending the usage code towards the existing interface. The former option would pollute the clients with (duplicated) infrastructure code, which is tedious and error-prone to maintain, and also does not contribute to realizing their main responsibilities. The latter option could result in client domain models that are suboptimal from the perspective of the application using the component. Since reusing existing code should ideally be a means to an end and not an end in itself, reused code should offer an interface that allows clients to use it in new contexts on their own terms.

Therefore:

Introduce a separate adapter between the component and its clients that converts the provided interface of the component into the interface that the clients expect, and vice versa.

![](bbox=[0.08, 0.76, 0.85, 0.88])