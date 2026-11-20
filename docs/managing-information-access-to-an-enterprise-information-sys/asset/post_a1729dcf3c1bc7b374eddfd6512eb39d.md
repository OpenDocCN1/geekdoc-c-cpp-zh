
Example 8-3 shows the changes made to the start script.

### Example 8-3 JDBC Start Script Variables

```
set JDBCDRIVERPATH="C:\Program Files\IBM\SQLLIB\java\db2java.zip"
set JDBCDRIVERLIB="C:\Program Files\IBM\SQLLIB\bin"
%CWJAVA% = .... -Djava.library.path=%MQ_LIB%;%JDBCDRIVERLIB%
```

- 6. Save the file by pressing Ctrl+S.

> Note: For WebSphere Business Integration Adapter for JDBC Version 2.6.0 or later, you can use the LIBPATH variable in the script to set the JDBCDRIVERLIB. You should use this variable instead of creating a new one for this feature and property.

## 8.5.4 Building and exporting the adapter project

In this step, you update the WebSphere Application Server project with the connector and the business object integration component libraries. Then, you export the project as a service with a JMS binding, to be incorporated in a service project in WebSphere Studio Application Developer Integration Edition.

First, you update the JDBCAdapter WebSphere Application Server project by importing the ICL components.

- 1. Right-click the JDBCAdapter WebSphere Application Server project and click Update Project. Select JDBCAdapter from the connectors folder and the STOCKINFO business object.

Figure 8-10 on page 218 shows the update of WebSphere Application Server project with selected components.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_233_0.png)

### Figure 8-10 Update application server project using ICL project

- 2. Click Finish to update the project.

The WebSphere Application Server project now has all the business objects and connectors included.

Figure 8-11 on page 219 is a view of the system manager after this step. The WebSphere Application Server project now shows the business objects and the connector configuration.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_234_0.png)

### Figure 8-11 The JDBCAdapter WebSphere Application Server project updated

- 3. You now deploy the JDBCAdapter project as a WebSphere Application Server project to create the service WSDL and bindings and to define the business object in a XML schema document (XSD).

Figure 8-12 shows the deploy WebSphere Application Server project wizard.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_235_0.png)

### Figure 8-12 Deploy JDBCAdapter WebSphere Application Server project

- 4. Right-click the **JDBCAdapter** folder in the WebSphere Application Server project. Click **Deploy WAS Project**. Ensure that the JDBCAdapter connector and the STOCKINFO business object are shown. Click **Next**.

**Note:** The connector configuration shows only supported business objects. If no business objects appear or if not all the business objects appear, you need to add them. You can open the configuration, using the WebSphere Business Integration Connector Configurator, by double-clicking the JDBC adapter in the connectors folder. Then navigate to the supported business objects tab and add the business object. Only business objects saved in the ICL project will appear.

- 5. Select **Export to a Directory**. Choose a folder to place the project in by clicking the **Browse** button. Click **Finish**.

The project is created producing four artifacts:

- - A WSDL document for the adapter service, the specific business objects and its operations
- - A JMS binding WSDL for use in sending messages to the adapter
- - A JMS binding service WSDL
- - The XSD for the STOCKINFO business object

## 8.5.5 Exposing the adapter as a service

In this step, you import the adapter JDBC project into a new service project. You configure this project and expose it as a service to the adapter using an EJB binding.

### Creating the service project

First, create the JDBC adapter service project and import the adapter files.

- 1. Click File->New -> Service Project.
- 2. Enter JDBCAdapter as the project name, as shown in Figure 8-13.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_236_0.png)

### Figure 8-13 New JDBC adapter service

- 3. Click Finish to create the project.

### Importing adapter artifacts

To import the adapter artifacts:

- 1. Right-click the project and click Import. Choose the File system as the import source and click Next.

- 2. Browse to the location where the WebSphere Application Server project was exported (Figure 8-14). Select all files in the folder and click Finish.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_237_0.png)

### Creating the adapter service BPEL process

Next, create a BPEL process that retrieves the stock quote analysis information using the Hub Request integration pattern.

### Creating a new BPEL process

Create the BPEL process which represents the stock information adapter service:

- 1. Right-click the JDBCAdapter service project. Click New → Business process. Figure 8-15 shows the new business process wizard.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_238_0.png)

### Figure 8-15 New JDBC Adapter BPEL Process

- 2. Enter the package name (com.itso.wbia.jdbc) and file name (StockQuoteInfo).

- 3. Click Finish.

### Wrapping the JMS service in an EJB service

The scenario requires that the request be synchronous and that the results be returned promptly. We use a microflow for this process. The adapter service was exported as JMS, which simulates a synchronous implementation by requiring a send message on the request queue and waiting on a reply on the response queue. We wrapped this JMS service in an EJB service to enable the microflow to execute in a single transaction.

First, you generate the deploy code with an EJB binding.

- 1. Right-click the JDBCAdapterJMSService.wsdl file found in the JDBCAdapter service project. Click Enterprise Services → Generate Deploy Code (Figure 8-16).

![](img/5b2c9dea5bc3d31d7583d88aca94b088_239_0.png)

### Figure 8-16 EJB service generate deploy code

- 2. Choose STOCKINFOHubRequestBindingPort as the Port Name for the Hub Request integration pattern, as shown in Figure 8-16.

You create a new port and binding using an EJB binding type to deploy the service using a session bean.

- 3. Click Next to go to the Inbound Services Files page.

- 4. Enter the package name com.itso.wbia.jdbc for the EJB project. Click Finish.

### Customizing the BPEL process

Open the StockQuoteInfo.bpel file by double-clicking it. Then, follow the steps in the sections that follow.

### Adding input and output variables for the JDBC Adapter

Next, you add the input and output variables to be used when sending the request to the adapter.

- 1. Click the plus sign on the Variables box in the editor to add a variable (Figure 8-17). Name the variable QuoteInput.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_240_0.png)

### Figure 8-17 QuoteInput variable

- 2. Repeat the previous step and add a variable called QuoteOutput (Figure 8-18 on page 226).

![](img/5b2c9dea5bc3d31d7583d88aca94b088_241_0.png)

### Figure 8-18 QuoteOutput variable

- 3. Select **QuoteInput** in the variables box. In the Message tab, we use the JDBCConnector.wsdl file to map it to the STOCK INFO Request message type.

- 4. Select **Message**, and then click **Browse**. Navigate to the JDBC Adapter project and select the JDBCAdapter.wsdl file. Then select **STOCK INFO Request** from the drop-down list.

- 5. Select **QuoteOutput** in the variables box. In the Message tab, we use the JDBCConnector.wsdl file to map it to the STOCKINFOResponse message type.

- 6. Select **Message**, then click **Browse**. Navigate to the JDBCAdapter project and select the JDBCAdapter.wsdl file. Then select **STOCKINFOResponse** from the drop-down list. The result is shown in Figure 8-18.

- 7. Press Ctrl+S to save the BPEL process.

### Creating the data transformation snippet for InputVariable

You need to create a Java Snippet activity by clicking on the Java snippet icon and then clicking on the StockInfo Flow canvas, just between the Receive and Reply activities.

- 1. Enter **Assign StockInfo** as the Display Name. (The name will be automatically set without the spaces.) Use the transaction links to have the Receive flow to the Assign StockInfo then to the Reply.
