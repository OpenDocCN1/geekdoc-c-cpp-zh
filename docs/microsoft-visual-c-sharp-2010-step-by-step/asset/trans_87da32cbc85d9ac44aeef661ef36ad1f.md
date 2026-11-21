

{
int ID = Int32.Parse(productID);

SqlConnectionStringBuilder builder =
    new SqlConnectionStringBuilder();
builder.DataSource = @".\\SQLEXPRESS";
builder.InitialCatalog = "Northwind";
builder.IntegratedSecurity = true;
builder.PersistSecurityInfo = true;
new DataContext(builder.ConnectionString);

Product product = (from p in ProductsContext.GetTable<Product>()
                   where p.ProductID == ID
                   select p).First();

return product;
}

产品 ID 作为字符串传递给方法，因此第一条语句将其转换为整数并将结果存储在变量 ID 中。然后代码创建一个连接到 Northwind 数据库的 DataContext 对象。LINQ 查询检索所有具有与 ID 变量中的值匹配的产品 ID 的行。最多应只有一个匹配的产品。通常，您必须遍历 LINQ to SQL 查询的结果以逐个获取每一行，但如果只有一行，则可以使用 First 扩展方法立即检索数据。查询检索的 Product 对象作为方法的结果返回。

下一步是配置 REST Web 服务，以提供 ProductDetailsContract 程序集用于连接数据库的连接字符串，然后指定客户端应用程序可用于与 Web 服务通信的协议和终结点。

## 配置 Web 服务

- 1. 在“解决方案资源管理器”中，双击 Web.config 文件以在“代码和文本编辑器”窗口中显示它。
- 2. 将下一行所示的粗体 <services> 元素及其子元素添加到 <system.serviceModel> 元素中，位于 <behaviors> 元素之前。同时，将也以粗体显示的 <endpointBehaviors> 元素作为 <behaviors> 元素的子元素添加。请注意，必须使用 ProductDetailsContracts 命名空间完全限定提供服务协定的接口名称。

```
<?xml version="1.0"?>
<configuration>
<system.web>
<compilation debug="false" targetFramework="4.0" />
</system.web>
<system.serviceModel>
<services>
<service name="ProductDetails">
    <endpoint address="" binding="webHttpBinding"
        contract="ProductDetailsContracts.IProductDetails"
        behaviorConfiguration="WebBehavior"/>
</service>
</services>
<behaviors>
    <endpointBehaviors>
        <behavior name="WebBehavior">
            <webHttp/>
        </behavior>
    </endpointBehaviors>
    <serviceBehaviors>
        <behavior>
            <!-- To avoid disclosing metadata information, set the value below
            to false and remove the metadata endpoint above before deployment -->
            <serviceMetadata httpGetEnabled="true"/>
            <!-- To receive exception details in faults for debugging purposes, set the value below to true. Set to false before deployment
            to disclosing exception information -->
            <serviceDebug includeExceptionDetailInFaults="false"/>
        </behavior>
    </serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

此 Web 服务使用与 ProductInformation Web 服务不同的绑定——webHttpBinding。webHttpBinding 绑定和 WebBehavior 行为指示 Web 服务期望请求按照 REST 样式发送，在 URL 中编码，并且应将响应消息作为纯 XML (POX) 返回。

- 3. 在“解决方案资源管理器”中，双击 Service.svc 文件以在“代码和文本编辑器”窗口中显示它。更新 Service 和 CodeBehind 元素以引用 ProductDetails.cs 文件中的 ProductsDetails 类，如下面粗体所示：

```
<%@ ServiceHost Language="C#" Debug="true" Service="ProductDetails" CodeBehind="~/App_Code/ProductDetails.cs" %>
```

- 4. 在“生成”菜单上，单击“生成网站”。
- 5. 在“解决方案资源管理器”中，右键单击 Service.svc，然后单击“在浏览器中查看”。

Internet Explorer 将显示 ProductDetails 服务的页面。

- 6. 在地址栏中，指定以下 URL 并按 Enter：

```
http://localhost:4600/ProductDetailsService/Service.svc/products/5
```

此 URL 调用 ProductDetails Web 服务中的 GetProduct 方法并指定产品 5。GetProduct 方法从 Northwind 数据库获取产品 5 的数据，并将信息作为 Product 对象返回，序列化为 XML。Internet Explorer 应显示此产品的 XML 表示形式。

![](img/463ad6792591f4a313df4fe3bda5f9d3_741_0.png)

- 7. 关闭 Internet Explorer。

## 使用 ProductDetails REST Web 服务

您已经看到，可以通过在 Web 浏览器中指定适当的 URL 来非常轻松地调用 REST Web 服务。要从应用程序调用 REST Web 服务中的方法，可以构建一个代理类，类似于连接到 SOAP Web 服务的客户端应用程序所使用的代理类。如前所述，Visual Studio 不提供可为 REST Web 服务生成代理类的功能。幸运的是，手动创建一个简单的 REST 代理类并不困难；您可以使用 SOAP 代理类所用的相同泛型 ClientBase 类。

在最后的练习中，您将返回到 ProductClient 应用程序，并添加功能以调用 REST Web 服务中的 GetProduct 方法。

## 从客户端应用程序调用 REST Web 服务

- 1. 返回用于为 REST Web 服务创建服务协定的 Visual Studio 或 Visual C# Express 实例。
- 2. 在“文档”文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 29\\ProductClient 文件夹中打开 ProductClient 解决方案。这是本章前面用于测试 SOAP Web 服务的客户端应用程序。

- 3. 在“项目”菜单上，单击“添加引用”。在“添加引用”对话框中，单击“浏览”选项卡。在工具栏中，单击两次“上一级”按钮，浏览到 ProductDetailsContracts\ProductDetailsContracts\bin\Debug 文件夹，选择 ProductDetailsContracts 程序集，然后单击“确定”。

- 4. 在“项目”菜单上，再次单击“添加引用”。在“添加引用”对话框中，单击“.NET”选项卡。选择 System.Data.Linq 程序集，然后单击“确定”。

- 5. 在“项目”菜单上，单击“添加类”。在“添加新项 - ProductClient”对话框中，在中间窗格中单击“类”模板。在“名称”文本框中，键入 ProductClientProxy.cs，然后单击“添加”。

- 6. 在显示 ProductClientProxy.cs 文件的“代码和文本编辑器”窗口中，将以下 using 语句添加到文件顶部的列表中：

```
using System.ServiceModel;
using ProductDetails.Contracts;
```

- 7. 修改 ProductClientProxy 类的定义，使其继承自泛型 ClientBase 类并实现 IProductDetails 接口。将 IProductDetails 接口指定为 ClientBase 类的类型参数。ProductClientProxy 类应如下面的代码示例所示：

```
class ProductClientProxy : ClientBase<IProductDetails>, IProductDetails
{
}
```

- 8. 将下一行所示的粗体 GetProduct 方法添加到 ProductClientProxy 类中。此方法遵循与本章前面所示的 SOAP 代理相同的模式；它将请求从客户端转发到通信通道。

```
class ProductClientProxy : ClientBase<IProductDetails>, IProductDetails
{
    public Product GetProduct(string productID)
    {
        return this.Channel.GetProduct(productID);
    }
}
```

- 9. 在“设计视图”窗口中显示 ProductClient.xaml 文件。
- 10. 双击“获取产品”按钮，为该按钮生成 getProduct_Click 事件处理程序方法。
- 11. 在“代码和文本编辑器”窗口中，将以下 using 语句添加到 ProductClient.xaml.cs 文件顶部的列表中：

```
using ProductDetails.Contracts;
```

- 12. 在 getProduct_Click 方法中，添加下面粗体所示的代码：

```
private void getProduct_Click(object sender, RoutedEventArgs e)
{
    ProductClientProxy proxy = new ProductClientProxy();
    try
    {
        Product product = proxy.GetProduct(productID.Text);
        productName.Content = product.ProductName;
        supplierID.Content = product.SupplierID.Value;
        categoryID.Content = product.CategoryID.Value;
        quantityPerUnit.Content = product.QuantityPerUnit;
        unitPrice.Content = String.Format("{0:C}", product.UnitPrice.Value);
        unitsInStock.Content = product.UnitsInStock.Value;
        unitsOnOrder.Content = product.UnitsOnOrder.Value;
        reorderLevel.Content = product.ReorderLevel.Value;
        discontinued.IsChecked = product.Discontinued;
    }
    catch (Exception ex)
    {
        MessageBox.Show("Error fetching product details: " + ex.Message,
            "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
    finally
    {
        if (proxy.State == CommunicationState.Faulted)
        {
            proxy.Abort();
        }
        else
        {
            proxy.Close();
        }
    }
}
```

此代码创建 ProductClientProxy 类的实例，并使用它来调用 REST Web 服务中的 GetProduct 方法。返回的 Product 对象中的数据将显示在窗体上的标签中。

- 13. 在“解决方案资源管理器”中，双击 app.config 文件。这是应用程序的配置文件。它是在您在前面的练习中创建 SOAP Web 服务代理时自动生成的。它包含一个 <system.serviceModel> 元素，用于描述 SOAP Web 服务的终结点，包括应用程序应连接到的 URL。

- 14. 找到 <client> 元素，并将此处粗体所示的 <endpoint> 元素添加到现有 <endpoint> 部分上方：

```
<client>
    <endpoint address="http://localhost:4600/ProductDetailsService/Service.svc"
        binding="webHttpBinding" contract="ProductDetailsContracts.IProductDetails"
        behaviorConfiguration="WebBehavior">
</endpoint>
```

