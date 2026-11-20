

## 5.4.2 创建 J2C EIS 服务

基于 J2C EIS 的服务是作为带有 SOAP 绑定的 EJB 服务公开的 IBM CICS J2C 资源适配器。以下是使用 WebSphere Studio Application Developer Integration Edition 创建此服务的步骤：

- 1. 创建用于公开 IBM CICS 资源适配器的服务项目。
- 2. 为 COBOL 程序 Get Company List 创建服务。
- 3. 生成带有 SOAP 绑定的 EJB 部署代码。
- 4. 测试 Get Company List 服务。
- 5. 将服务纳入系统。

### 创建服务项目

要使用 WebSphere Studio Application Developer Integration Edition 创建服务项目：

- 1. 选择 Window → Preferences → J2EE。选择单选按钮，启用服务器定向支持。
- 2. 选择 Window → Open Perspective → Business Integration。
- 3. 选择 File → New → Service Project。
- 4. 对于项目名称，输入 CICSJCJA。单击 Finish。
- 5. 右键单击项目文件夹，然后选择 New → Package 创建包。
- 6. 输入 com.itso.cicsjca 作为包名称。单击 Finish。

### 导入 CICS 资源适配器和 COBOL 源代码

要导入 Get Company List 程序的资源适配器和 COBOL 源代码：

- 1. 右键单击包并选择 Import。
- 2. 在 Import-Select 面板上，选择 RAR File。单击 Next。
- 3. 在 Connector Import 面板上，单击 Browse，然后导航并选择 resource adapters\ctg510cicseci.rar 文件。
- 4. 对于连接器项目，输入 cicseciConnector。第 106 页的图 5-3 显示了向导中的此步骤。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_121_0.png)

图 5-3 CICS ECI 资源适配器导入

- 5. 单击 Finish。

- 6. 通过右键单击 **cicseciConnector** 项目并选择 **Target Server** → **Modify**，将目标服务器设置为 Integration Server v5.1。

- 7. 要导入 COBOL 源代码，请右键单击包 **com.itso.cicsjca**，然后选择 **Import**。

- 8. 在 Import-Select 面板上，选择 **File system**。单击 **Next**。

- 9. 单击 **Browse**，并导航到 Traderb1.cp COBOL 副本本源的位置，如图 5-4 所示。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_122_0.png)

图 5-4 导入 COBOL 代码

- 10. 选择 traderb1.cp 文件。保留默认值，然后单击 **Finish**。

### 构建 cicseciConnector 服务

要构建服务：

- 1. 选择 com.itso.cicsjca 包，
- 2. 单击 **File** → **New** → **Service Built from**。
- 3. 在 New Service 面板上，通过选择 **CICS ECI** 选择 CICS ECI 服务。服务向导拓扑图说明您正在为 CICS ECI 连接器创建 WSDL 文件，该连接器作为 EJB 服务公开。
- 4. 单击 **Next**，直到到达 Service Bindings 面板。

- 5. 对于接口文件名，输入 Traderb1，如图 5-5 所示。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_123_0.png)

图 5-5 CICS ECI 服务绑定

- 6. 单击 Finish 生成服务和绑定 WSDL。在 Next Step Information 上单击 Ok。

- 7. Traderb1CICSECIBinding 将打开，以便您可以指定绑定操作。

### 指定绑定操作

- 1. 右键单击绑定框中的 **Traderb1CICSECIBinding**，如图 5-6 所示。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_124_0.png)

图 5-6 Traderb1CICSECIBinding 定义操作

- 2. 选择 **Generate Binding Content**。

- 3. 在 Binding Wizard-Specify Binding Details 面板上，单击 **Add**。

- 4. 在 New binding operation 面板上，为操作名称输入 retrieveCompanyList。

- 5. 选择 **REQUEST_RESPONSE** 作为操作。单击 **Next**。

- 6. 输入以下内容：
- a. 在 TPName 中输入 TDR 作为运行 Get_Company 程序的 CICS 事务的名称。
- b. 在 functionName 中输入 TRADERBL。

- 7. 单击 **Next** 以继续到此操作的输入和输出消息面板。

- 8. 通过单击 **Import** 导入输入消息。
- a. 在 File Selection Page 上，导航到 CICSJCA/com/itso/cicsjca/traderb1.cp 源文件。如图 5-7 所示选择它。单击 **Next**。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_125_0.png)

图 5-7 操作 - COBOL 导入

- b. 在 COBOL Import properties 面板上，为平台选择 z/OS。在此您指定 CICS 程序运行的平台。这将更改为 z/OS 平台的默认值。接受更改并单击 **Next**。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_126_0.png)

图 5-8 操作 - COBOL 导入属性

- c. 在 COBOL Importer 面板上，选择 COMMAREA-BUFFER。
- d. 对于 XSD 类型名称，输入 Traderb1Commarea，如第 112 页的图 5-9 所示。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_127_0.png)

图 5-9 COBOL -COMMAREA 导入器

- e. 单击 Finish。

- 9. 选择 Use the input message for output 复选框，然后单击 Finish。

- 10. 在 Binding Wizard 面板上单击 Finish。

图 5-10 显示了用于 retrieveCompanyList 操作的绑定、端口类型和消息的视图。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_128_0.png)

图 5-10 操作 retrieveCompanyList 视图

### 生成 EJB 部署代码

要为 Traderb1CICSECIService 生成会话 bean：

- 1. 右键单击 Traderb1CICSECIService.wsdl 文件。选择 **Enterprise Services** → **Generate Deploy Code**。
- 2. 单击 **Next** 以继续到 Inbound Service Files 面板。
- 3. 接受默认值，并单击 **Next** 以继续到第 114 页图 5-11 所示的 EJB Inbound Service Files 面板。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_129_0.png)

图 5-11 Traderb1 EJB 入站服务

- 4. 单击 Finish，接受 EJB 端口、SOAP 绑定属性和 SOAP 端口条目的默认值。

### 配置 Traderb1 EJB JNDI 绑定

要配置服务器将使用的连接工厂 JNDI 绑定：

- 1. 导航到 J2EE Hierarchy 视图。展开 EJB Modules 文件夹下的 CICSJCAEJB 模块。导航到 Session Beans -> Traderb1Service。双击 Traderb1Service 以打开 EJB 部署描述符进行编辑。

- 2. 选择 References 选项卡。在 WebSphere Bindings 部分中，为 JNDI 名称输入 eis/Traderb1Service，如图 5-12 所示。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_130_0.png)

图 5-12 EJB/JNDI 绑定

### 创建和配置集成测试环境

在此步骤中，您将为 WebSphere Business Integration Server Foundation 5.1 创建集成测试环境 (ITE)。

- 1. 打开 servers 视图（如果尚未打开）。右键单击空白区域，然后选择 New → Server and Server Configuration。

- 2. 展开 WebSphere Version 5.1 文件夹，选择 Integration Test Environment，并将服务器命名为 WBITEST。单击 Finish。

接下来，将资源适配器和连接工厂添加到服务器配置中，以指定您正在连接到哪个 CICS 系统。

- 1. 从 Servers 选项卡双击 WBITEST 以打开服务器配置。

- 2. 单击 J2C 选项卡。

- 3. 在 J2C Resource Adapters 的 Node Settings 部分中，单击 Add。

- 4. 从列表中选择 cicseciConnector，如图 5-13 所示。单击 OK。

![](img/5b2c9dea5bc3d31d7583d88aca94b088_131_0.png)

图 5-13 选择导入的 CICS 资源适配器

- 5. 配置容器在创建连接工厂时将使用的 Java Authentication and Authorization Service (JAAS) 身份验证别名。
- a. 选择 Security 选项卡。
- b. 在 JAAS Authentication Entries 部分中，单击 Add。
- c. 输入别名为 CISAuth。输入用于访问 CICS 系统的用户 ID 和密码。
- d. 单击 OK。

- 6. 为资源适配器配置 J2C 连接工厂。单击 J2C 选项卡。

- 7. 从资源适配器中选择 cicseciConnector。

- 8. 在 J2C Connection Factories 部分中，单击 Add。

- 9. 输入以下内容：
- a. 名称：Traderb1Service
- b. JNDI 名称：eis/Traderb1Service。与 EJB 部署描述符的 ResourceRef 选项卡中给出的名称相同。
- c. 从容器管理的身份验证别名下拉列表中，选择 CISAuth。

- 10. 单击 OK。

