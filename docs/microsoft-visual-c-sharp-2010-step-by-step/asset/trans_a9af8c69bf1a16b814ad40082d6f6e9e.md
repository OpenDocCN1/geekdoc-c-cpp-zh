

System.ServiceModel 和 System.ServiceModel.Web 命名空间包含 WCF 用于定义服务及其操作的类。WCF 使用 System.Runtime.Serialization 命名空间中的类将对象转换为可通过网络传输的数据流（这一过程称为序列化），并将从网络接收到的数据流转换回对象（反序列化）。本章后面你将了解 WCF 如何序列化和反序列化对象。

IProductInformation 文件的主要内容是 IService 接口和一个名为 CompositeType 的类。IService 接口带有 ServiceContract 特性，而 CompositeType 类带有 DataContract 特性。由于 WCF 服务的结构，你可以采用“契约优先”方法进行开发。在执行契约优先开发时，你定义服务将实现的接口（即契约），然后构建符合这些契约的服务。这不是一种新技术，你在本书中已多次看到这种策略的示例。采用契约优先开发的要点在于，你可以专注于服务的设计。如果有必要，可以在进行过多开发之前快速审查设计，以确保其不引入对特定硬件或软件的依赖；请记住，在许多情况下，客户端应用程序可能并非使用 WCF 构建，甚至可能未运行在 Windows 上。

ServiceContract 特性将接口标记为定义将由实现 Web 服务的类公开为 Web 方法的方法。方法本身带有 OperationContract 特性。Visual Studio 2010 提供的工具使用这些特性来帮助为服务生成相应的 WSDL 文档。接口中未标记 OperationContract 特性的任何方法都不会包含在 WSDL 文档中，因此无法由使用 Web 服务的客户端应用程序访问。

如果 Web 方法接受参数或返回值，则这些参数和值的数据必须转换为可通过网络传输的格式，然后再转换回对象——这就是前面提到的序列化和反序列化过程。各种 Web 服务标准定义了用于指定简单数据类型（例如数字和字符串）的序列化格式的机制，这些格式作为 Web 服务 WSDL 描述的一部分。不过，你也可以基于类和结构定义自己的复杂数据类型。如果在 Web 服务中使用这些类型，则必须提供如何序列化和反序列化它们的信息。如果查看 IService 接口中 GetDataUsingDataContract 方法的定义，可以看到它期望一个 CompositeType 类型的参数。CompositeType 类带有 DataContract 特性，该特性指定该类必须定义一种可作为 SOAP 请求或响应消息一部分以 XML 流形式序列化和反序列化的类型。要包含在通过网络发送的序列化流中的每个成员都必须带有 DataMember 特性。

- 9. 双击 ProductInformation.cs 文件以在“代码和文本编辑器”窗口中显示它。

此文件包含一个名为 Service 的类，该类实现 IService 接口并提供该接口定义的 GetData 和 GetDataUsingDataContract 方法。此类即 Web 服务。当客户端应用程序调用此 Web 服务中的 Web 方法时，它会生成一个 SOAP 请求消息并将其发送到托管 Web 服务的 Web 服务器。Web 服务器创建此类的实例并运行相应的方法。当方法完成时，Web 服务器构建一个 SOAP 响应消息并将其发送回客户端应用程序。

- 10. 双击 Service.svc 文件以在“代码和文本编辑器”窗口中显示它。

这是 Web 服务的服务文件；宿主环境（在此情况下为 IIS）使用它来确定在从客户端应用程序接收到请求时应加载哪个类。

@ServiceHost 指令的 Service 属性指定 Web 服务类的名称，CodeBehind 属性指定此类源代码的位置。

> 提示 如果不想将 WCF 服务的源代码部署到 Web 服务器，可以改为提供已编译的程序集。然后可以使用 @Assembly 指令指定此程序集的名称和位置。有关详细信息，请在 Visual Studio 2010 提供的文档中搜索“@ Assembly”。

现在你已了解 WCF 服务的结构，可以定义指定 ProductInformation Web 服务服务契约的接口，然后创建实现此服务契约的类。

## 为 ProductInformation Web 服务定义契约

- 1. 在“代码和文本编辑器”窗口中显示 IProductInformation.cs 文件。

- 2. 在定义 IService 接口的代码行中，双击名称 IService 将其突出显示。在“重构”菜单上，单击“重命名”。在“重命名”对话框中，在“新名称”文本框中键入 IProductInformation，取消选择“预览引用更改”复选框，然后单击“确定”。

此操作将接口名称从 IService 更改为 IProductInformation，并将项目中所有文件中对 IService 的所有引用更改为 IProductInformation。“代码和文本编辑器”窗口中定义接口的行应如下所示：

```
public interface IProductInformation
{
    ...
}
```

- 3. 在 `IProductInformation` 接口中，删除 `GetData` 和 `GetDataUsingDataContract` 方法的定义，并用接下来以粗体显示的 `HowMuchWillItCost` 方法替换它们。确保在 Web 方法中保留 `OperationContract` 特性。

```
[ServiceContract]
public interface IProductInformation
{
    [OperationContract]
    decimal HowMuchWillItCost(int productID, int howMany);
}
```

`HowMuchWillItCost` 方法接受产品 ID 和数量，并返回一个十进制值，指定该数量的费用。

- 4. 从 `IProductInformation.cs` 文件中删除 `CompositeType` 类（包括 `DataContract` 特性）。该文件应仅包含 `IProductInformation` 接口的定义。

下一阶段是定义 `ProductInformation` 类，该类实现 `IProductInformation` 接口。此类中的 `HowMuchWillItCost` 方法将通过执行简单的 ADO.NET 查询从数据库中检索产品价格。

> 注意 本章中构建的 Web 服务需要访问 Northwind 数据库。如果尚未创建，可以按照第 25 章“查询数据库中的信息”中的“创建数据库”部分的步骤创建此数据库。

## 实现 `IProductInformation` 接口

- 1. 在 **“代码和文本编辑器”** 窗口中显示 `ProductInformation.cs` 文件的代码。

- 2. 将以下 `using` 语句添加到文件顶部的列表中：

```
using System.Data;
using System.Data.SqlClient;
```

你应当回想第 25 章的内容，这些命名空间包含访问 Microsoft SQL Server 数据库并查询数据所需的类型。

- 3. 在定义 `Service` 类的代码行中，双击名称 `Service` 将其突出显示。在 **“重构”** 菜单上，单击 **“重命名”**。在 **“重命名”** 对话框中，在 **“新名称”** 文本框中键入 **ProductInformation**，然后单击 **“确定”**。

与上一练习一样，此操作将类名称从 `Service` 更改为 `ProductInformation`，并将项目中所有文件中对 `Service` 的所有引用更改为 `ProductInformation`。“代码和文本编辑器”窗口中定义类的行应如下所示：

```
public class ProductInformation : IProductInformation
{
    ...
}
```

- 4. 从 ProductInformation 类中删除 GetData 和 GetDataUsingDataContract 方法。

- 5. 将 HowMuchWillItCost 方法添加到 ProductInformation 类中，如下所示（以粗体显示）：

```
public class ProductInformation : IProductInformation
{
    public decimal HowMuchWillItCost(int productID, int howMany)
    {
        SqlConnection dataConnection = new SqlConnection();
        decimal totalCost = 0;
        try
        {
            SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
            builder.DataSource = @"\\SQLEXPRESS";
            builder.InitialCatalog = "Northwind";
            builder.IntegratedSecurity = true;
            dataConnection.ConnectionString = builder.ConnectionString;
            dataConnection.Open();

            SqlCommand dataCommand = new SqlCommand();
            dataCommand.Connection = dataConnection;
            dataCommand.CommandType = CommandType.Text;
            dataCommand.CommandText = "SELECT UnitPrice FROM Products WHERE ProductID = @ProductID";

            SqlParameter productIDParameter = new SqlParameter("@ProductID", SqlDbType.Int);
            productIDParameter.Value = productID;
            dataCommand.Parameters.Add(productIDParameter);

            decimal? price = dataCommand.ExecuteScalar() as decimal?;
            if (price.HasValue)
            {
                totalCost = price.Value * howMany;
            }
        }
        finally
        {
            dataConnection.Close();
        }
        return totalCost;
    }
}

