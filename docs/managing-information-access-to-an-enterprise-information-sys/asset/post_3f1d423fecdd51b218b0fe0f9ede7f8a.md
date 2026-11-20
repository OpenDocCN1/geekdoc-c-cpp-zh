
Go to the Implementation tab for the InvokeIMService activity to configure the operation and to create variables. From the drop-down select the partner link, port type, and operation. In our example, we selected the InvokeTrader operation provided by the TraderEIS partner link.

To create variables that contain the input and output data for the service, click New to the right of Request and Response, respectively. Name the variables, for example EISServiceInput and EISServiceOutput. Figure 9-22 depicts the resulting BPEL process.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_292_0.png)

### Figure 9-22 J2C IMS service specification

To set the variables during process execution, code fragments have to be added to the Java snippets. Go to the Implementation tab of the Java snippets to enter code. Example 9-1 shows the code for the AssignIMSRequest snippet.

### Example 9-1 Code for the AssignIMSRequest Java snippet

```
int inSize = new INBUFFERFormatHandler().getSize();
InvokeTradersSPRequestMessage its = getProcessInput();
InvokeTraderRequestMessage itr = getEISServiceInput();

INBUFFER in = new INBUFFER();
in.setIn_zz((short) 0);
in.setIn_ll((short) inSize);
in.setin_trcd("TRADERB1");
in.setRequest_type("Buy/Sell");
in.setUpdate_buy_sell("1");
in.setUserid(its.getRequest().getStockOrderB0().getAccount());
in.setNo_of_shares_dec((short)its.getRequest().
getStockOrderB0().getQuantity());
in.setCompany_name(its.getRequest().getStockOrderB0().getStock());

itr.setINBUFFER(in);
setEISServiceInput(itr);
```

Example 9-2 shows the code for the AssignIMSResponse snippet.

### Example 9-2 Code for the AssignIMSResult Java snippet

```
InvokeTradersResponseMessage itr = getProcessOutput();
InvokeTraderResponseMessage itrs = getEISServiceOutput();

StockOrderConfirmation confirmation = new StockOrderConfirmation();
StockOrderB0 sbo = new StockOrderB0();
confirmation.setMessage("Transaction completed");
sbo.setAccount(itrs.getOUTBUFFERPart().getUserid());
sbo.setQuantity((int) itrs.getOUTBUFFERPart().getNo_of_shares_dec());
sbo.setStock(itrs.getOUTBUFFERPart().getCompany_name());

itr.setProcessOutput(confirmation);
setProcessOutput(itr);
```

You can test the process at this stage.

- 1. Right-click the BPEL process in the Service view and select Enterprise Services -> Generate Deploy Code.
- 2. Accept the defaults and click OK.

WebSphere Studio Application Developer Integration Edition creates all artifacts required to run the BPEL process, including an EJB and an Enterprise Application module. You might have to add Java snippets to the other two branches, because BPEL validation can fail if empty switch cases are detected.

Add the Enterprise Application to a WebSphere Business Integration Server Foundation test server, publish applications, and start the server. You can start the business process by using the business process Web client. Refer to the WebSphere Studio Application Developer Integration Edition help for more details on how to test business processes.

## Invoking the EIS component service using EJB binding

Because the Trader EIS component consists of EJBs, the BPEL process is able to call the EJBs directly using the EJB binding. EJB service descriptions can be created with the Service Creation Wizard by selecting File -> New -> Service built from.

We have created a service description that includes the EJB binding for the TraderIntegration session bean of The Trader EIS component. The EJB service description, for example TraderIntegrationEJBService.wsdl, has to be dropped on the BPEL editor to create a partner link. The EJB-based service is called from an Invoke activity that needs to be configured as described in the previous section. Also, variables for inbound and outbound data need to be created.

Because the Trader EIS component accepts business objects, setting outbound data objects and inbound objects is easier. Instead of coding the data transformation in Java snippets, we can now use Assign activities. Assign activities are available from the palette of the BPEL editor.

Assign activities do not contain Java code. They are configured in the Implementation tab of their Attributes view. Data mapping is supported in the editor by specifying the variable that provides the data in the left column. The variable that has to be initialized is selected in the right column. The Assign activity does not support transformation between data types. Data types of the structures selected in both columns must match. Figure 9-23 on page 280 depicts the data mapping editor for the AssignEISRequest activity.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_295_0.png)

### Figure 9-23 Mapping of process variables using an Assign activity

## Invoking the EIS component service using JMS

In case a remote EIS component has to be called from the BPEL process, JMS is used to communicate with the EIS component that is located close to the back-end system. The Trader EIS component provides a sender bean that can be used by a client to send requests. Also, an MDB is provided to process the reply messages from the EIS component in the client.

To configure an Invoke activity to call the sender bean, you have to create a service description for the sender bean. We again selected the EJB binding to call the sender bean from the BPEL process. First, you have to drop the service description of the sender bean on the process to create a BPEL partner link. Then, you add an Invoke activity to the process. In the implementation tab of the Invoke activity, specify the port type and operation of that partner link, and create input and output variables. You can use assign activities to set these variables.

The sender bean sends a message to the EIS components and returns. To receive the reply from the EIS component in the BPEL process, the MDB that receives the message has to forward it to the BPEL process. The BPEL specification provides a specific construct, the Pick activity, to receive and process confirmation messages from external services and systems.

To add a Pick activity to the process:

- 1. Select the Pick icon from the palette of the BPEL editor and drop it on the process.

The Pick activity is similar to a Switch node because it provides multiple onMessage branches for different messages that may arrive. In our case, we only need one branch.

- 2. Highlight the Pick node and select the Add onMessage icon that appears in the top-right of the node.
- 3. Specify the name in the Description tab of the BPEL editor, for example receiveEISReply. Figure 9-24 depicts the resulting BPEL process.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_296_0.png)

### Figure 9-24 Integration of the EIS component into the BPEL system process using JMS

- 4. For the Invoke activity, specify the partner link, port type, and operation in the Implementation tab of the Attributes view. Figure 9-25 on page 282 shows the selected operation and the created input and output variables for the SendEISRequest activity.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_297_0.png)

### Figure 9-25 Invoke activity specification for calling the JMS sender bean

- 5. Set up the input variable for the sender bean invocation using an Assign activity. Figure 9-26 shows the mapping of the process input variable to the input for the sender bean call.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_297_1.png)

### Figure 9-26 Mapping of the sender bean input variable

Introducing a Pick activity means that the process must stop until the reply message is received. You specify that a process is interruptible and long-running in the Server tab of the Attributes view for the process. Make sure to select the process by highlighting the icon with the process name on the top of the BPEL editor panel. Go to the Server tab and checkmark the Process is long-running option, as depicted in Figure 9-27 on page 283.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_298_0.png)

### Figure 9-27 Setting the long-running option for the process

The BPEL process receives the messages that gets processed in the branches of a Pick node by a method call at the process interface, meaning that you also have to define a specific operation at the interface. Later the MDB that receives the reply message from the EIS component calls this message.

To define a specific operation at the interface:

- 1. Open the WSDL interface definition for the process. In our example the name of the file is TraderSPInterface.wsdl.
- 2. Go to the Port Types section and highlight the port type already defined, for example TraderSPInterface.
- 3. Right-click and select Add Child → operation. Enter the name of the operation, for example ReceiveEISReply, and click OK.
- 4. Specify an input part for the operation by right-clicking the operation and selecting Add Child → Input.
- 5. Set the message type for the part. In our example, we can reuse the response message that we have already defined (invokeTraderResponse). This is the reply message that the EIS component sends back to the MDB. Figure 9-28 on page 284 shows the extended process interface definition.
