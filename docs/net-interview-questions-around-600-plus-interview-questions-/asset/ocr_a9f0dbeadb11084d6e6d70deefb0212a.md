# (A) What is Service Oriented architecture?

“Services” are components which expose well defined interfaces and these interfaces communicate through XML messages. Using SOA you can build workflow, which uses interfaces of these components. SOA is typically useful when you are crossing heterogeneous technical boundaries, organizations, domain etc.

In .NET SOA technically uses Web services to communicate with each service which is crossing boundaries. You can look SOA which sits on top of web services and provides a workflow.

SOA uses service components which operate in their own domain boundary. Let us note some points of service :

+   - They are independent components and operate in their own boundary and own technology.
+   - They have well defined interfaces which use XML and WSDL to describe themselves.
+   - Services have URL where anyone can find them and clients can bind to these URL to avail for the service.
+   - Services have very loosely coupled architecture. In order to communicate to service you only have to know the WSDL. Your client can then generate proxy from the WSDL of the service.

![](bbox=[0.05, 0.43, 0.95, 0.83])

Figure : 8.5 SOA basic architecture

Above figure describes a broader picture of what service oriented architecture will look like. The basic fundamental of SOA is a web service. In above diagram you can see there are two services available. One is the “Credit Card” service and other is “Address Check” web service. Both these