# 5.2.2 J2C inbound integration pattern

For inbound communication the EIS component can make calls on session beans, entity beans, and Message Driven Beans (MDB). This event notification or asynchronous messaging is defined in the message inflow contract.

The message inflow contract defines how a resource adapter communicates with interested parties to events happening in the EIS. Each interested party is a MessageEndPoint. The application server loads the MessageEndPoints into the MessageEndPointFactory and registers each of them with the resource adapter through using the message inflow contract.

Figure 5-1 illustrates the contract.

![](bbox=[0.263, 0.33, 0.782, 0.585])

The application server uses the activation specification which was configured by the resource adapter. The application server calls the endpointActivation() method on the resource adapter, which should enable the resource adapter to send messages to the application component represented by the endpoint. The MessageEndPoint implements a MessageListener interface which the resource adapter specifies through the ActivationSpec. Using the method(s) of the MessageListener interface the resource adapter notifies the MessageEndPoint about events in the EIS.

The resource adapter then serves as a conduit between the application component (MessageEndPoint) and the EIS. The resource adapter can monitor the EIS for activity using with work management contract to schedule work with the WorkManager. The resource adapter can also register with the EIS if such an event notification registration system exists within the EIS. In this case there is