

## 图 6.35：GetFloorPrime 方法调用返回的 SOAP 消息

![](img/bf92d391bea708e23aaa0fb3cdafba5b_366_0.png)

## 清单 6.24：DataSupplier Web 服务类

```
using System;
using System.Collections;
using System.ComponentModel;
using System.Data;
using System.Diagnostics;
using System.Web;
using System.Web.Services;

namespace WSService
{
    /// <summary>
    /// Summary description for DataSupplier
    /// </summary>
    public class DataSupplier : System.Web.Services.WebService
    {
        public DataSupplier()
        {
            //CODEGEN: This call is required
            // by the ASP.NET Web Services
            // InitializeComponent();
        }

        #region Component Designer generated code
        [WebMethod] public DataSet GetNorthwindData()
        {
            return Global.dsetDB;
        }
        }
    }
```

创建数据集的代码位于 Web 服务的全局区域 Global.asax 中。它使用我们已经介绍过的 ADO.NET 类，包括 System.Data 和 System.Data.SqlClient，来创建数据集并将 Northwind 数据库中的 Categories 和 Products 表加载到数据集中。大部分代码是通过将 Server Explorer 窗口中的两个表拖放到 Global.asax 设计器中生成的。清单 6.25 显示了 .asax 页面的代码。

## 清单 6.25：Global.asax Web 服务页面

```
using System;
using System.Data;
using System.Data.SqlClient;
using System.Collections;
using System.ComponentModel;
using System.Web;
using System.Web.SessionState;

namespace WSService
{
    // <summary>
    // Summary description for Global
    // </summary>
    public class Global : System.Web.HttpApplication
    {
        // <summary>
        // Required designer variable
        // </summary>
        private System.ComponentModel.IContainer components = null;

        public Global()
        {
            InitializeComponent();
        }

        internal System.Data.SqlClient.SqlDataAdapter daptCategories;
        internal System.Data.SqlClient.SqlCommand sqlSelectCommand1;
        internal System.Data.SqlClient.SqlConnection connNorthwind;
        internal System.Data.SqlClient.SqlCommand sqlSelectCommand2;
        internal System.Data.SqlClient.SqlDataAdapter daptProducts;

        public static DataSet dsetDB;

        protected void Application_Start(Object sender,
            EventArgs e)
        {

dsetDB = new DataSet();
LoadDataSet(dsetDB);
}

protected void Session_Start(Object sender, EventArgs e)
{
}

protected void Application_BeginRequest(Object sender,
EventArgs e)
{
}

protected void Application_EndRequest(Object sender,
EventArgs e)
{
}

protected void Application_AuthenticateRequest(
Object sender,
EventArgs e)
{
}

protected void Application_Error(Object sender,
EventArgs e)
{
}

protected void Session_End(Object sender, EventArgs e)
{
}

protected void Application_End(Object sender, EventArgs e)
{
}

private void LoadDataSet( DataSet dsetDB)
{
daptCategories.Fill(dsetDB, "Categories");
daptProducts.Fill(dsetDB, "Products");
dsetDB.Relations.Add(
"FKProdCat",
dsetDB.Tables["Categories"].Columns["CategoryID"],
dsetDB.Tables["Products"].Columns["CategoryID"],
true);
}
#region Web Form Designer generated code
}
}
```

我们通过在浏览器中查看该服务来测试它，就像测试前一个服务一样。这样做非常容易，因为 DataSupplier 服务的唯一方法不需要参数。该方法返回一个数据集。更准确地说，它返回数据集的 SOAP 消息表示形式，这与 DataSet.WriteXml 生成的 XML 持久化格式相同。

图 6.36 显示了我们测试调用 GetNorthwindData 方法的输出。从滚动条滑块的大小可以看出，这是大量的字节——远多于 SQL Server 自己的格式，后者由 SqlClient 实体以及我们在第 8 章中遇到的同步类使用。

图 6.36 让您了解 XML 的两个缺点。它冗长且不安全。实际上，不安全的是传输层。XML 的安全性不亚于 HTML，我们中的大多数人都允许通过该协议传输信用卡信息。关键是使用安全的传输协议，即 HTTPS（安全套接层）而不是 HTTP。HTTPS 不会解决冗长问题，但会解决安全问题。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_369_0.png)

## 图 6.36：数据集的 SOAP 消息表示形式

Web 服务有巨大的优势。它们提供的平台独立性、将 Internet 用作传输机制、遵循不断发展的标准、存在独立的标准委员会，以及客户端程序开发的简便性，都为使用 Web 服务提供了有力的论据，尤其是当客户端在安全网络环境中请求少量数据时。

## 6.5.3 Web 服务客户端应用程序

为了说明在 Visual Studio .NET 中开发 Web 服务客户端程序的简便性，我们为两个 Web 服务开发了一个客户端应用程序。该应用程序包含两个窗体，一个用于调用 Primes 服务，另一个用于调用 DataSupplier 服务，如图 6.37 和 6.38 所示。

我们打开一个新的智能设备应用程序，添加两个窗体，并在上面放置控件。我们已准备好开始编写代码。

但是，编写代码最好有 IntelliSense 帮助，这意味着在编码时可以使用类定义。编译器也需要这些定义，因为它必须在编译期间执行类型检查。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_370_0.png)

## 图 6.37：使用 Primes 服务

![](img/bf92d391bea708e23aaa0fb3cdafba5b_371_0.png)

## 图 6.38：使用 DataSupplier 服务

编译。获取这些类定义的地方是 .aspx 页面生成的 WSDL。就像浏览器充分利用 WSDL 为我们提供测试环境一样，Visual Studio .NET 使用 WSDL 为我们提供开发环境。在本书中，我们一直通过设置对程序集的引用来获取类信息。现在，我们将通过设置对 .asmx 页面的引用来获取类信息。无论哪种方式，我们都是在设置对提供类接口定义信息的对象的引用。

在解决方案资源管理器窗口中，我们右键单击“引用”，然后从上下文菜单中选择“添加引用”，得到图 6.39 所示的对话框。

我们输入 Web 服务页面的 URL，如图所示，然后单击“添加引用”按钮，生成一个引用条目。我们希望重命名引用，这通常是一种良好的做法。请将引用名称视为 Web 服务类的命名空间名称，因为在编写代码时，引用名称将是命名空间名称。也就是说，您创建一个新的 ReferenceName.ClassName 对象来访问该 Web 服务类的属性和方法。在我们的示例中，我们将引用名称更改为 Primes，如图 6.40 所示。

然后我们为 WSserver 站点上的另一个 Web 服务页面重复此过程，将其命名为 DataSupplier。

这使得编写代码非常简单。对于我们的第一个窗体（即使用 Primes 类的窗体），我们创建 Primes 对象的实例，然后调用其 GetFloorPrime 方法。输入值从文本框中获取，返回值在标签中显示。清单 6.26 提供了代码；图 6.30 显示了结果。

## 添加 Web 引用

导航到 Web 服务 (URL) 或网站，然后单击“添加引用”以添加该 URL 处找到的可用 Web 服务。

http://192.168.1.100:8080/PrimeService/prime.asmx

## Primes

支持以下操作。有关正式定义，请查看服务说明。

- GetHttpPrime

此 Web 服务使用 http://tempuri.org/ 作为其默认命名空间。

建议：在 XML Web 服务公开之前更改默认命名空间。

每个 XML Web 服务都需要一个唯一的命名空间，以便客户端应用程序能够将其与 Web 上的其他服务区分开来。http://tempuri.org/ 可用于正在开发的 XML Web 服务，但已发布的 XML Web 服务应使用更永久的命名空间。

您的 XML Web 服务应由您控制的命名空间标识。例如，您可以使用公司的 Internet 域名。

### 此 URL 处找到的 Web 服务：

- 找到 1 个服务：Primes

Web 引用名称：WebReference

添加引用

取消

帮助

