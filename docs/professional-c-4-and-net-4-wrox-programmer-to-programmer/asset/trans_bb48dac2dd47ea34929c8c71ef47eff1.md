

![](img/70ec1e507fa16a933b9a183760a019c9_1778_0.png)

## 图 55-3

从此处可以使用“添加引用”按钮添加引用。不过，首先需要将 Web 引用名称的默认条目从 localhost 改为 myWebService。现在按下“添加引用”按钮，会将 myWebService 添加到解决方案资源管理器中项目的 App_WebReferences 文件夹。如果在解决方案资源管理器窗口中查看此文件夹，可以看到文件 Service.disco、Service.discomap 和 Service.wsdl 已添加到项目中。

Web 引用名称 myWebService 也是你需要引用的命名空间，以便使用为你创建的代理类。将以下语句添加到 Default.aspx.cs 中的代码：
using myWebService;

现在可以在类中使用该服务，而无需完全限定其名称。

通过在设计视图中双击按钮并添加以下代码，为窗体上的按钮添加事件处理程序：

```csharp
protected void triggerButton_Click(object sender, EventArgs e)
{
    Service.myService = new Service();
    resultLabel.Text = myService.CanWeFixIt();
}
```

运行应用程序并单击按钮，将在浏览器窗口中显示 CanWeFixIt() 的结果。

> 请注意，如果你使用的是 ASP.NET 开发服务器（即，你的 Web 应用程序托管在本地文件系统上，而不是 IIS），可能会收到 401: Unauthorized 错误。这是因为该服务器默认配置为要求 NTLM 身份验证。要解决此问题，可以取消选中 PCSWebService1 属性页的启动选项页面上的 NTLM 身份验证复选框来禁用此设置，或者在调用 Web 服务方法时传递默认凭据。后一种选项需要以下代码：
> myService.Credentials = System.Net.CredentialCache.DefaultCredentials;

此 Web 服务以后可能会更改，但使用此方法，你可以直接在服务器资源管理器中右键单击 App_WebReference 文件夹并选择“更新 Web/服务引用”。这将为你生成一个新的代理类供使用。

另外，Web 服务以后可能会移动，例如在部署时。如果查看客户端应用程序的 web.config，将看到以下内容：

```
<appSettings>
    <add key="myWebService.Service"
         value="http://localhost:53679/PCSWebService1/Service.asmx" />
</appSettings>
```

代码片段 PCSWebClient1\web.config

此设置配置 Web 请求将发送到的位置，因此必须确保它与 Web 服务位置匹配，或者如果你更喜欢，可以使用其他方式记录此信息。

## 扩展事件预订示例 Web

既然你了解了创建和使用 Web 服务的基础知识，就可以将所学知识应用到扩展第 40 章“核心 ASP.NET”和第 41 章“ASP.NET 功能”中的会议室预订应用程序上。具体来说，你将从应用程序中提取数据库访问方面，并将其放入 Web 服务中。此 Web 服务有两个方法：

- GetData()，返回包含 PCSDemoSite 数据库中所有三个表的 DataSet 对象。
- AddEvent()，添加一个事件并返回受影响的行数，以便客户端应用程序可以检查是否已进行更改。

此外，你将在设计 Web 服务时考虑降低负载。具体来说，你将在 Web 服务应用程序的应用程序级别存储一个包含会议室预订数据的 DataSet。这意味着多次请求数据不需要额外的数据库请求。此应用程序级 DataSet 对象中的数据仅在向数据库添加新数据时才会刷新。这意味着通过其他方式（例如手动编辑）对数据库所做的更改不会反映在 DataSet 中。不过，只要你知道你的 Web 服务是唯一具有数据直接访问权限的应用程序，就无需担心。

## 事件预订 Web 服务

在 Visual Studio 的 C:\ProCSharp\Chapter55 目录中创建一个新的 Web 服务项目，并将其命名为 PCSWebService2。首先要做的是将第 41 章代码中 PCSDemoSite 的数据库文件 (MeetingRoomBooker.mdf) 复制到 Web 服务的 App_Data 目录中。接下来，需要为项目添加 Global.asax 文件，然后修改其 Application_Start() 事件处理程序中的代码。你希望将 MeetingRoomBooker 数据库中的所有数据加载到数据集中并存储。这主要涉及你已经见过的代码，因为将数据库加载到 DataSet 中是你已经做过的事情。你还将使用存储在 web.config 中的连接字符串，就像在前面章节中看到的那样。web.config 文件的代码如下（连接字符串应放在单行上）：

```
<?xml version="1.0" ?>
<configuration>
    <connectionStrings>
        <add name="MRBConnectionString"
             connectionString="Data Source=.\SQLEXPRESS;Integrated Security=True;AttachDBFilename=|DataDirectory|\MeetingRoomBooker.mdf; User Instance=True"
             providerName="System.Data.SqlClient" />
    </connectionStrings>
</configuration>
```

代码片段 PCSWebService2\web.config

Global.asax 中 Application_Start() 事件处理程序的代码如下：

```
void Application_Start(Object sender, EventArgs e)
{
    System.Data.DataSet ds;
    System.Data.SqlClient.SqlConnection sqlConnection1;
    System.Data.SqlClient.SqlDataAdapter daAttendees;
    System.Data.SqlClient.SqlDataAdapter daRooms;
    System.Data.SqlClient.SqlDataAdapter daEvents;

    using (sqlConnection1 = new System.Data.SqlClient.SqlConnection())
    {
        sqlConnection1.ConnectionString =
            ConfigurationManager.ConnectionStrings["MRBConnectionString"]
            .ConnectionString;

        sqlConnection1.Open();

        ds = new System.Data.DataSet();
        daAttendees = new System.Data.SqlClient.SqlDataAdapter(
            "SELECT * FROM Attendees", sqlConnection1);
        daRooms = new System.Data.SqlClient.SqlDataAdapter(
            "SELECT * FROM Rooms", sqlConnection1);
        daEvents = new System.Data.SqlClient.SqlDataAdapter(
            "SELECT * FROM Events", sqlConnection1);

        daAttendees.Fill(ds, "Attendees");
        daRooms.Fill(ds, "Rooms");
        daEvents.Fill(ds, "Events");
    }

    Application["ds"] = ds;
}
```

代码片段 PCSWebService2\Global.asax

此处需要注意的重要代码在最后一行。Application 对象（与 Session 对象一样）具有一个名称-值对集合，可用于存储数据。在这里，你在 Application 存储中创建一个名为 ds 的名称，它采用包含数据库中 Attendees、Rooms 和 Events 表的 ds 的序列化值。此值随时可供 Web 服务的所有实例访问。

此技术对于只读数据非常有用，因为多个线程可以访问它，从而减少数据库的负载。但是请注意，Events 表可能会更改，发生这种情况时，你需要更新应用程序级别的 DataSet 类。你将在稍后查看此内容。

接下来，你可以将默认的 Service 服务替换为名为 MRBService 的新服务。为此，删除现有的 Service.asmx 和 Service.cs 文件，并向项目添加名为 MRBService 的新 Web 服务（确保选中将代码放在单独文件中的选项）。然后，可以在 MRBService.cs 中向服务添加 GetData() 方法：

```
[WebMethod]
public DataSet GetData()
{
    return (DataSet)Application["ds"];
}
```

代码片段 PCSWebService2\App_Code\MRBService.cs

这使用与 Application_Load() 相同的语法来访问存储的 DataSet，只需将其强制转换为正确的类型并返回即可。

请注意，为了使此功能正常工作，并为你将要添加的其他 Web 方法简化操作，可以添加以下 using 语句：

```
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Services;
```

AddEvent() 方法稍微复杂一些。从概念上讲，你需要执行以下操作：

- 1. 从客户端接受事件数据
- 2. 使用此数据创建 SQL INSERT 命令
- 3. 连接到数据库并执行 SQL 语句
- 4. 如果添加成功，则刷新 Application["da"] 中的数据
- 5. 向客户端返回成功或失败通知（如果需要，客户端将刷新其 DataSet）

从顶部开始，你将以正确的数据类型接受所有字段：

```
[WebMethod]
public int AddEvent(string eventName, int eventRoom,
string eventAttendees, DateTime eventDate)
{
 ...
}
```

接下来，你将声明数据库访问所需的对象，连接到数据库并执行查询，所有这些都使用与 PCSDemoSite 中类似的代码（记住，这里需要连接字符串，从 web.config 中获取）：

```
[WebMethod]
public int AddEvent(string eventName, int eventRoom,
string eventAttendees, DateTime eventDate)
{
 System.Data.SqlClient.SqlCommand sqlCommand1;
 System.Data.SqlClient.SqlDataAdapter daEvents;
 DataSet da;

 using (sqlConnection1 = new System.Data.SqlClient.SqlConnection())
 {
 sqlConnection1.ConnectionString =
 ConfigurationManager.ConnectionStrings["WRMCConnectionString"]
 .ConnectionString;

 System.Data.SqlClient.SqlCommand insertCommand =
 new System.Data.SqlClient.SqlCommand();
 insertCommand.CommandText = "INSERT INTO RoomBookings "
 + "(EventName, EventRoom, EventAttendees, "
 + "@EventDate)", sqlConnection1);
 insertCommand.Parameters.Add("@Name", SqlDbType.VarChar, 255).Value
 = eventName;
 insertCommand.Parameters.Add("@Room", SqlDbType.Int, 4).Value
 = eventRoom;
 insertCommand.Parameters.Add("@Attendeelist", SqlDbType.Text, 16).Value
 = eventAttendees;
 insertCommand.Parameters.Add("@EventDate", SqlDbType.DateTime, 8).Value
 = eventDate;

 sqlConnection1.Open();
 }
```

