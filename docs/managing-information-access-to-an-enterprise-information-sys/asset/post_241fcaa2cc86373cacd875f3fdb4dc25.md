
Business objects are developed, and the adapter is configured to connect to a specific instance of the EIS. The adapter is then deployed, and its service and operations are exposed within an integration broker or client, which then makes calls on the underlying EIS.

## 8.2.1 Adapter request processing interaction pattern

With request processing, the integration broker and clients send requests that use a business object to the adapter through the adapter framework. The adapter parses the incoming business object and makes the request specified on the EIS using application-specific metadata and the business object content. The adapter then returns the results, if any, of the call. WebSphere Business Integration Adapters typically perform create, update, delete, and retrieve functions using the verb attribute within a business object. Adapters can also execute business processes in an underlying EIS (for example, to calculate an order schedule).

Within the interaction pattern for request processing within WebSphere Business Integration Server Foundation, the BPEL process makes a request through JMS on the adapter. Figure 8-1 shows the components view for this interaction style.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_217_0.png)

Figure 8-1 Request interaction pattern components view

The adapter can process requests from a business process in two ways:

- The BPEL process can send a synchronous request to the adapter, where the process sends a request to the adapter and waits for a response. This process is also referred to as the Hub Request interaction pattern, where the hub in this case is the executing business process. The names of the port types in the adapter service WSDL files reflect this pattern in their naming convention.
- The BPEL process can also invoke an asynchronous request on the adapter, where the process sends a request to the adapter without waiting for a response. This process is referred to as the Hub One Way interaction pattern.

The WebSphere Business Integration Adapter is created as a WebSphere Application Server project within the WebSphere Business Integration tool set and is configured to access the EIS with the appropriate business objects. The project is then exported with a JMS binding service, which exposes the operations and business objects available for the adapter. The adapter service is then incorporated into a BPEL process, which makes WSIF calls to the adapter through the configured WebSphere MQ queue connection factory and queues.

The adapter retrieves the request, processes the business object by parsing and analyzing application specific metadata, then executes the operation on the underlying EIS. The result is then parsed and transformed into a business object and sent to the business process.

## 8.2.2 Adapter event notification interaction pattern

With event notification, the adapter sends a message to the integration broker or client, signifying that a data change or process activity has happened in the EIS.

There are several different mechanisms for event propagation from an EIS to the integration broker. The mechanism relies on the capabilities of the EIS. Mechanisms for event propagation include a registering for events, a service callback system, polling an event data store, and using triggering scripts.

Most EIS vendors do not provide any event notification mechanism. The WebSphere Business Integration Adapters need to develop or include an appropriate notifying device to capture and express these events.

Adapters typically use an event store located within the EIS. This event store is populated using a triggering mechanism that is specific to the EIS component. The events are then retrieved from the event store and propagated to the integration broker or client.

The interaction pattern for event notification within WebSphere Business Integration Server Foundation involves the adapter invoking a BPEL service after an event has happened in the EIS. Figure 8-2 on page 204 shows the components involved in an event notification interaction.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_219_0.png)

Figure 8-2 Event notification interaction components view

The adapter can send event notifications in two ways to the business process.

- The adapter can send a synchronous event delivery, where the adapter sends a message to the processes and expects a response. This process is also referred to as the Agent Request interaction pattern. The names of the port types in the adapter service WSDL files reflect this pattern naming convention.
- The adapter can also do an asynchronous event delivery, where the adapter sends a message to the business process and does not wait for a response. This process is referred to as the Agent Delivery interaction pattern.

In both scenarios an MDB is used to listen for events on the queue configured for event delivery. The adapter polls for events in the EIS then retrieves the events and places them on the appropriate delivery queue. The event messages are retrieved from the queues and sent to the business process.

## 8.2.3 Adapter object discovery

The adapter's object discovery agent (ODA) introspects metadata information from the EIS by either analyzing the application's data store, business processes, and components or by using a metadata introspection API.

The adapter ODA is written using the object discovery agent development kit (ODK). It provides a set of APIs that allows for tight integration with the WebSphere Business Integration Business Object Designer Tool. The ODK also provides guidance to developers on how to develop an ODA.

The ODA generally creates ready-to-use business objects, with application-specific metadata already in place. There is little to no customization required on the developer's part at design time. In conjunction with the Business Object Designer, the ODA can allow batch business object creation and special filtering, providing for an easier development path to integrate to the underlying EIS.

## 8.3 Adapter-based integration building block

The WebSphere Business Integration Adapter integration building block involves the adapter exposed as a service in the Business Process Container of WebSphere Business Integration Server Foundation. Then a request processing call is exposed as a service to the Stock Analysis business process.

### 8.3.1 Scenario problem statement

The buy shares scenario requires stock information, which is stored in an external EIS. The EIS has the information that is required. The WebSphere Business Integration Adapter for JDBC provides for the retrieval of this information from the database of the EIS.

### 8.3.2 System architecture

The WebSphere Business Integration Adapter for JDBC resides on the machine where the database repository is located. The system analysis business processes makes a request to stock information through the system process. The context information that is passed within the request allows the system process to route the message to the appropriate provider. The stock analysis business process and the system process are both running in WebSphere Business Integration Server Foundation on a separate machine and making calls on the adapter through its exposed service process.

See Chapter 3, “Scenario overview and design” on page 65 for the system design view.

### 8.3.3 Components of the building block

The components of the adapter integration building block include:

- WebSphere Business Integration Adapter Framework
- The BPEL process, which wraps the adapter service
- The adapter service, which exposes the adapter's stock retrieval operation
- The business object, which is used to represent the stock data
- The critical business process, which uses this service.

## 8.4 The buy shares scenario

During the buy shares scenario, after the Stock Analysis service validates the stock request, a system process makes a request to retrieve the stock information. The stock information is retrieved from the database repository for the trading system to use in a risk and profile evaluation.

## 8.5 Developing the adapter-based EIS service

The artifacts required to build this solution are the WebSphere Business Integration Adapter for JDBC and the Adapter Framework. The WebSphere Business Integration System Manager 4.2.2 is used to create the WebSphere Application Server project and the adapter business objects. Business Process Choreographer is used to create the business process which wraps this service. DB2, WebSphere Business Integration Server Foundation, and WebSphere MQ 5.3 are also used.

Details of the software artifacts and the versions that we used are:

- WebSphere Business Integration Adapter for JDBC Version 2.5.0
- WebSphere Business Integration Adapter Framework Version 2.4.0
- WebSphere Business Integration Tools
  - WebSphere Business Integration System Manager Version 4.2.2 installed with the Adapter Framework
  - WebSphere Business Integration Connector Configurator Version 4.2.2
  - WebSphere Business Integration Business Object Designer Version 4.2.2
- WebSphere Studio Application Developer Integration Edition Version 5.1.1
- WebSphere Business Integration Server Foundation Version 5.1
- WebSphere MQ 5.3 CSD07
- IBM DB2 Universal Database™ Version 8.1.0.36

There are several steps involved in developing the service:

- 1. Installing and configuring DB2.
- 2. Configuring WebSphere MQ.
- 3. Creating the business objects using the JDBC ODA.
- 4. Building and exporting the adapter project.
- 5. Exposing the adapter as a service.
- 6. Creating and configuring the integrated test environment (ITE).
