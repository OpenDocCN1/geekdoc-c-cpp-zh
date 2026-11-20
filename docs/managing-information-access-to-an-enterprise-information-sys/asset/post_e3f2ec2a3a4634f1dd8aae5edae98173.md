
## 5.4.2 Creating the J2C EIS service

The service based on J2C EIS is the IBM CICS J2C resource adapter that is exposed as an EJB service with SOAP bindings. Here are the steps involved in creating this service using WebSphere Studio Application Developer Integration Edition:

- 1. Create a service project for exposing the IBM CICS Resource Adapter.
- 2. Create a service for the COBOL program Get Company List.
- 3. Generate EJB Deploy code with SOAP bindings.
- 4. Test the Get Company List Service.
- 5. Incorporate the service in the system.

### Creating the service project

To create the service project using WebSphere Studio Application Developer Integration Edition:

- 1. Select Window → Preferences → J2EE. Select the radio button, Enable server targeting support.
- 2. Select Window → Open Perspective → Business Integration.
- 3. Select File → New → Service Project.
- 4. For Project name, enter CICSJCJA. Click Finish.
- 5. Right-click the project folder and then choose New → Package to create a package.
- 6. Enter com.itso.cicsjca as the package name. Click Finish.

### Importing CICS resource adapter and COBOL source

To import the resource adapter and the COBOL source for the Get Company List Program:

- 1. Right-click the package and choose Import.
- 2. On the Import-Select panel, select RAR File. Click Next.
- 3. On the Connector Import panel, Click Browse, then navigate and select the resource adapters\ctg510cicseci.rar file.
- 4. For the Connector project, enter cicseciConnector. Figure 5-3 on page 106 shows this step in the wizard.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_121_0.png)

Figure 5-3 CICS ECI resource adapter import

- 5. Click Finish.

- 6. Set the Target server as Integration Server v5.1 by right-clicking the **cicseciConnector** project and selecting **Target Server** → **Modify**.

- 7. To import the COBOL source, right-click the package **com.itso.cicsjca**. Choose **Import**.

- 8. On the Import-Select panel, choose **File system**. Click **Next**.

- 9. Click **Browse**, and navigate to the location of the Traderb1.cp COBOL copybook source as shown in Figure 5-4.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_122_0.png)

Figure 5-4 Import COBOL code

- 10. Select the traderb1.cp file. Leave defaults, and click **Finish**.

### Building the cicseciConnector Service

To build the service:

- 1. Select the com.itso.cicsjca package,
- 2. Click **File** → **New** → **Service Built from**.
- 3. On the New Service panel, choose the CICS ECI service by selecting **CICS ECI**. The service wizard topology diagram illustrates that you are creating the WSDL files for the CICS ECI connector, which is exposed as an EJB service.
- 4. Click **Next** until you reach the Service Bindings panel.

- 5. For Interface file name, enter Traderb1 as shown in Figure 5-5.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_123_0.png)

Figure 5-5 CICS ECI service binding

- 6. Click Finish to generate the service and bindings WSDL. Click Ok on Next Step Information.

- 7. The Traderb1CICSECIBinding opens so that you can specify the binding operation.

### Specifying the binding operation

- 1. Right-click **Traderb1CICSECIBinding** in the bindings box, as shown in Figure 5-6.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_124_0.png)

Figure 5-6 Traderb1CICSECIBinding define operation

- 2. Choose **Generate Binding Content**.

- 3. On the Binding Wizard-Specify Binding Details panel, click **Add**.

- 4. On the New binding operation panel, enter retrieveCompanyList for the Operation name.

- 5. Choose **REQUEST_RESPONSE** as the operation. Click **Next**.

- 6. Enter the following:
- a. TDR in TPName as the name of the CICS Transaction which the Get_Company program runs.
- b. TRADERBL in functionName.

- 7. Click **Next** to proceed to the input and output message panel for this operation.

- 8. Import the input message by clicking **Import**.
- a. On the File Selection Page, navigate to the CICSJCA/com/itso/cicsjca/traderb1.cp source file. Select it as shown in Figure 5-7. Click **Next**.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_125_0.png)

Figure 5-7 Operation - COBOL Import

- b. On the COBOL Import properties panel, choose z/OS for the platform. Here you specify the platform on which the CICS program is running. This changes to the defaults for the z/OS platform. Accept the changes and click **Next**.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_126_0.png)

Figure 5-8 Operation - COBOL Import properties

- c. On the COBOL Importer panel, choose COMMAREA-BUFFER.
- d. For the XSD type name, enter Traderb1Commarea as shown in Figure 5-9 on page 112.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_127_0.png)

Figure 5-9 COBOL -COMMAREA Importer

- e. Click Finish.

- 9. Select the Use the input message for output check box, and click Finish.

- 10. Click Finish on the Binding Wizard panel.

Figure 5-10 shows the view of the bindings, port types, and messages that are used for the retrieveCompanyList operation.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_128_0.png)

Figure 5-10 Operation retrieveCompanyList View

### Generating EJB deployment code

To generate a session bean for the Traderb1CICSECIService:

- 1. Right-click the Traderb1CICSECIService.wsdl file. Choose **Enterprise Services** → **Generate Deploy Code**.
- 2. Click **Next** to proceed to the Inbound Service Files panel.
- 3. Accept the defaults, and click **Next** to proceed to the EJB Inbound Service Files panel shown in Figure 5-11 on page 114.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_129_0.png)

Figure 5-11 Traderb1 EJB Inbound Service

- 4. Click Finish, accepting the defaults for the entries for EJB port, SOAP binding properties, and SOAP port.

### Configuring the Traderb1 EJB JNDI bindings

To configure the connection factory JNDI bindings that will be used by the server:

- 1. Navigate to the J2EE Hierarchy view. Expand the CICSJCAEJB module under the EJB Modules folder. Navigate to Session Beans -> Traderb1Service. Double-click Traderb1Service to open the EJB deployment descriptor for editing.

- 2. Select the References tab. Enter eis/Traderb1Service for the JNDI name in the WebSphere Bindings section as shown in Figure 5-12.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_130_0.png)

Figure 5-12 EJB/JNDI bindings

### Creating and configuring the integrated test environment

In this step, you create the integrated test environment (ITE) for WebSphere Business Integration Server Foundation 5.1.

- 1. Open the servers view, if it is not already opened. Right-click an empty area, and choose New → Server and Server Configuration.

- 2. Expand the WebSphere Version 5.1 folder, select Integration Test Environment, and name the server WBITEST. Click Finish.

Next, add the resource adapter and connection factory to the server configuration to specify to which CICS system you are connecting.

- 1. Double-click WBITEST from the Servers tab to bring up the server configuration.

- 2. Click the J2C tab.

- 3. In the Node Settings section for J2C Resource Adapters, click Add.

- 4. Choose cicseciConnector from the list as shown in Figure 5-13. Click OK.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_131_0.png)

Figure 5-13 Select Imported CICS Resource Adapter

- 5. Configure the Java Authentication and Authorization Service (JAAS) authentication alias to be used by container when creating the connection factory.
- a. Select the Security tab.
- b. In the JAAS Authentication Entries section, click Add.
- c. Enter an Alias as CISAuth. Enter the User ID and Password used to access the CICS system.
- d. Click OK.

- 6. Configure the J2C Connection factory for the resource adapter. Click the J2C tab.

- 7. Select cicseciConnector from the resource adapters.

- 8. In the J2C Connection Factories section, click Add.

- 9. Enter the following:
- a. Name: Traderb1Service
- b. JNDI Name: eis/Traderb1Service. The same name given in the EJB deployment descriptor's ResourceRef tab.
- c. From the drop-down list for the Container-managed authentication alias, select CISAuth.

- 10. Click OK.
