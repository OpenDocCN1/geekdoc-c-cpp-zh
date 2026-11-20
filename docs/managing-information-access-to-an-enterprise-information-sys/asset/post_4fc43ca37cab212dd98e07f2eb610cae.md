
![](img/5b2c9dea5bc3d31d7583d88aca94b088_299_0.png)

Figure 9-28 Trader system process interface including the receiveEISReply operation

The operation has now to be selected in the onMessage branch that we introduced earlier. Highlight the branch in the BPEL editor and go to the Implementation tab. From the drop-down menu, select the process partner link and the operation that we defined in the previous steps. A new process variable is not required in our example. Because we have selected for the same message type as for the process output, we can select the process output variable from the drop-down to the right of the Request.

In a BPEL process engine, typically, a number of process instances of a specific type are active in parallel. They are either running or they are suspended because they are waiting for a message to arrive. The process engine has to select the right process instance, if a message is received from a client that called the receive operation at the process interface. BPEL supports the correlation of message and process instance by correlation sets. A correlation set can contain a number of attributes of messages that are sent by service invocations and that are received at the process interface.

## To create a correlation set:

- 1. Click the plus sign (+) to the right of Correlation Sets in the BPEL editor.
- 2. Rename the correlation set (for example, ReceiveEISReply). You define the attributes that are contained in the correlation set in the Properties tab of the Attributes view. In our example, we only use the Account attribute of the StockOrderBO to correlate the reply message that is sent by the EIS component and the process instance.
- 3. Click New in the Properties tab to create a new property.
- 4. In the Create Message Property window enter the name (for example, account). Select the Built-in Type option and select xsd:String, because the Account attribute is a String.

Aliases describe the mapping of the property to message parts that have to be used for correlation. To create aliases:

- 1. Click New. Select the WSDL file in which the messages are defined (for example, the process interface definition TraderSPInterface.wsdl).
- 2. Select the message and part and click OK. Figure 9-29 shows the Create Property Alias wizard.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_300_0.png)

Figure 9-29 Create property alias wizard

Figure 9-30 on page 286 depicts the completed property definition for the correlation set that we have defined in the sample process.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_301_0.png)

Figure 9-30 Create message property wizard

The final step is to configure the Receive and Pick activities to use the correlation set.

- 1. Highlight the Receive activity of the process and go to the Correlation tab in the Attributes view of the BPEL editor.
- 2. Click Add to add a correlation set. Because you have defined only one correlation set, you do not have to select the correlation set to add.
- 3. The Direction column indicates whether the message is sent or received. For the Receive activity, select the Receive setting.
- 4. The Initiation column indicates whether the activity initializes the properties of the correlation set. For the Receive activity, select Yes. Figure 9-31 shows the settings for the Receive activity.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_301_1.png)

Figure 9-31 Correlation settings for the Receive activity

- 5. Define the correlation settings for onMessage branches of the Pick activity. Set initialization to No. Figure 9-32 shows the settings for the receiveEISReply branch of the Pick activity.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_302_0.png)

Figure 9-32 Correlation settings for the Pick activity

- 6. The reply message from the EIS component has to be forwarded to the process by calling the appropriate operation at the process interface. We have instrumented the MDB that receives the EIS reply with code to call the process. Example 9-3 shows that code.

## Example 9-3 Calling the receive operation at the process interface

```
public void onMessage(javax.jms.Message msg) {
StockOrderConfirmation confirmation;
try {
ObjectMessage m = (ObjectMessage) msg;
confirmation = (StockOrderConfirmation) m.getObject();
TraderSPInterfaceProxy tpco = new TraderSPInterfaceProxy();
tpco.receiveEISReply(confirmation);
} catch (JMSException e) {
e.printStackTrace();
} catch (WSIFException e) {
e.printStackTrace();
}
}
```

- 7. Deploy the process by selecting Enterprise Services → Generate Deploy Code, JMS bindings for the process interface are generated. You can generate the TraderSPInterfaceProxy class from these service descriptions.

- 8. Copy the XML schema definitions for the data types and the process WSDL files to the project containing the MDB. In our example, the following files have been selected:
  - StockOrderBO.xsd, StockOrderConfirmation.xsd, StockOrderRequest.xsd
  - TraderSPInterface.wsdl
  - TraderSystemProcess_TraderSPInterface_JMS.wsdl

- 9. Generate the TraderSPInterfaceProxy class by right-clicking the process interface, TraderSystemProcess_TraderSPInterface_JMS.wsdl, and selecting **Enterprise Services** → **Generate Service Proxy**.

- 10. Create a proxy object of type Client stub and select all operations that are defined in the WSDL interface description.

## 9.3.3 Deploying BPEL processes

When WebSphere Studio Application Developer Integration Edition generates deploy code, an EJB module including the BPEL process and a number of other artifacts is created. The EJB module is added to an Enterprise Application archive. To run and debug the BPEL process, you must install this Enterprise Application archive on a WebSphere Business Integration Server Foundation test server.

You can configure a test server in WebSphere Studio Application Developer Integration Edition from the server perspective.

- 1. In the Server Configuration view, right-click and select **New → Server and Server Configuration**.

- 2. Enter a name for the server and select **Integration Test Environment** as the server type.

- 3. Add the Enterprise Application, including the BPEL process, to the server by right-clicking the server and selecting **Add and remove projects**.

- 4. Deploy the applications to the server by selecting **Publish**.

To run the BPEL process in the test environment of WebSphere Studio Application Developer Integration Edition, no specific configuration of the server is required. If you deploy interruptible, long-running processes, select **Create tables and data sources** before you start the server. For long-running processes, entity beans are needed that require definition and setup of database tables and the configuration of a DataSource. You can create process instances using the business process Web client. Start the client by selecting **Launch Business Process Web Client**.

If you wish to deploy and run the processes using a standalone WebSphere Business Integration Server Foundation installation, configuration and setup of the process engine is required.

## 9.4 Qualities of service for business processes

This section focuses on non-functional requirements. Non-functional requirements such as security and high-availability have been described for the BPEL implementation from IBM in various white papers and Redbooks. The following sections address two other important requirements: transaction support and usability of technology and tools.

## 9.4.1 Transaction support

In 9.1.3, "Deploying and running business processes" on page 246, we introduce the transactional support in the BPEL process engine of WebSphere Business Integration Server Foundation. BPEL business processes are atomic transactions if the process is short-running and non-interruptible. In this case, service invocations are part of the global process transactions. If services support transactions, for example EJB invocations and J2C-based services, technical rollback using the XA protocol is performed in case of failures.

If BPEL processes are long-running and interruptible, the process consists of a series of single transactions, typically including one service invocation. For long-running processes there is no transactional context spanning the whole business process. Instead, WebSphere Business Integration Server Foundation introduces the notion of compensation to undo activities in case of failures.

Compensation requires that services functions can be undone. For instance, a log record that was created in a database in the beginning of process execution can be deleted later if service invocation of another function fails. An e-mail that was sent to confirm a client's order cannot be withdrawn and deleted in case later in the process it is detected that the order item is out of stock. A possible undo action would be to send another e-mail informing the customer that the item is no longer available.

Compensations is initiated if faults occur in a business process. Faults are indicated by an exception that is thrown by an activity or another business process that are invoked in the process. Exceptions have to be specified in the WSDL service description of the service or business process. To introduce compensation in a BPEL process the following tasks have to be performed:

- Add exceptions to the WSDL description of the operations that are used to invoke the service or business process.
- Add fault handlers for activities and business processes to catch or rethrow exceptions.
- Enable compensation for the business process by setting the Compensation Sphere attribute to Required.
- Select undo operations for activities that have to be invoked if compensation is performed.
