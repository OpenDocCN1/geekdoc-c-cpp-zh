
scenario for the sake of discussing the behavior of the conceptual architecture.) The business process must now integrate with a back-end system again to reserve the stock.

Note that the business process is agnostic towards which back-end system it has to integrate with or which J2C connector is used. It delegates the back-end integration handling to the same EIS system process.

- The EIS system process handles the business process request. It references its configuration source to determine which EIS component must be called. (Configuration data must also include the back-end integration style and the EIS feature class name.) In this scenario, the EIS system process must invoke a remote EIS component.

- The remote EIS component has been defined for this business context, and for this example, the remote EIS component has a JMS adapter. All of the JMS values are defined in the EIS system process configuration.

- EIS system process calls the remote EIS component using the JMS adapter, and the remote EIS component handles the EIS system process.

Using a JMS adapter to invoke the remote EIS component enables the EIS system process to use the benefits of message-based integration:

- Guaranteed message delivery
- Asynchronous messaging

See Chapter 6, “EIS integration using Java Message Service” on page 121 for a detailed discussion about using JMS and message-oriented middleware (MOM) for back-end integration.

> Note: The EIS system process is not aware of any business process rules. Its main function is to facilitate integration into a back-end system, using a local or remote EIS component. See Figure 2-10 on page 47 for a logical view of the EIS component.

### 2.2.6 Logical architecture

The logical architecture view represents a detailed view of the EIS integration architecture, focusing on the EIS process and the EIS component.

### Structural view

Figure 2-10 illustrates the structure for the EIS integration logical architecture.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_62_0.png)

Figure 2-10 EIS integration logical architecture structural view

Three of our architectural layers are referenced in Figure 2-10:

- Process
- Components
- EIS

See Table 2-1 on page 14 for descriptions of the logical architecture layers.

The EIS system process executes in the process layer, and it is exposed as a service, using a services-based architecture style. The EIS system process has a service end-point that exposes the system process as a service or even as an enterprise service. The next sections discuss the two major architecture elements of the structural view.

### EIS system process

The major architectural elements of the EIS system process include:

- EIS system process executes in the process layer
- Exposed as a service, using a services-based architecture and Web services technologies
- Service end-point is layered
  - Interaction layer
    - Request handling
    - Response handling
    - Security
    - Cache
  - Processing layer
    - Implementation layer of the service end-point
    - Implemented using BPEL and Business Process Choreographer
- Processing layer uses business delegate to delegate processing to the EIS system process
- EIS system process has an exception handler to handle any exceptions that either the EIS system process or any of the local or remote EIS components can potentially create. This exception handler must handle:
  - EIS system process faults
  - EIS system process configuration faults
    - If the system process cannot find any configuration data for given business process
    - Invalid configuration data or no configuration data
  - EIS component errors (local and remote)
    - The EIS component can potentially also have J2C connector or JDBC Connection errors
  - General or Catch-All error handling

Suggestion: Using process modeling development tools, such as WebSphere Studio Application Developer Integration Edition Business Process Choreographer, it is possible to invoke a BPEL process directly without creating an additional service end-point.

If you layer your process using a layered service end-point and a business delegate, you build defense into your architecture. Remember, there is defense in layers

Using Web services, you can expose your EIS system process using SOAP/HTTP (or even SOAP/JMS). This structure opens up quite a few opportunities. Now, your .NET applications potentially can call your EIS system process for their back-end system integration requirements!

It makes sense for the service end-point to do request handling and response handling as close as possible to the service end-point, allowing you to throw a fault to any consumers that might not have sent valid requests. You do not want to pass unvalidated requests to your processing layer resulting in unnecessary round-trips.

By using a business delegate between your service end-point and your business process, you can change the implementation of your service without having to re-factor your service interface or potentially the processing layer of your service end-point.

Using the business delegate also enables you to test your business process from a J2SE or a J2EE application client, without calling the service end-point. At the same time, you can test your EIS service end-point without having to run the EIS system process.

### EIS component

The EIS component (which is also exposed as a service, using a services-based architecture style) gets called from the EIS system process, either directly as a local EJB binding, or indirectly if it is remote and has an adapter, such as a JMS adapter that handles the remote EIS component request. (See Table 2-9 on page 39 for an explanation on local versus remote EIS components.)

The EIS component, which is a facade, has the following main components that it uses to handle back-end system integration:

- EIS component

  The component being called by the EIS system process. The EIS component gets the following parameters:

  - Request data object

    The request data object is passed to the feature class. The feature class uses the request data object to create a request byte buffer or to create a SQL Statement.

  - Feature class name

  - Back-end integration style

    The EIS system process references its configuration to get the input parameters for the EIS component. The EIS component uses a business delegate to handle its processing.

- EIS business delegate

  Uses a factory component to create an EIS integration component.

- EIS integration factory

  Creates an implementation of EISIntegration, using an integration-style attribute. For example, let's assume the integration style is JCA-CICS. Then, the factory returns a JCA/CICS instance which is an implementation of EISIntegration.

- EIS integration components

  Use a J2C connector, or a JDBC DataSource to get a connection to a back-end system or database. The integration component creates an instance of the feature class that gets passed to it. Let's assume we need to integrate with a CICS / COBOL transaction in this example. The JCA/CICS component uses a J2C CICS connector (using a CCI ConnectionFactory) to get a Connection and Interaction to get a connection to the back-end system. The feature class to create the request byte buffer and to parse the response from the back-end system.

  Before the JCA/CICS component invokes the connect or call, it first creates an instance of the feature class, passes the request data object to it, and then asks the feature class to create the request and response byte buffers.

  After the J2C connector call is executed, it passes the CICS / COBOL transactions response byte buffer to the same instance of the feature class, and asks the feature class to create a response data object.

  Example 2-4 on page 51 is a sample EIS Integration component, using a J2C CICS connector.
