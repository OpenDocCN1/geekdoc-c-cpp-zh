

![](img/463ad6792591f4a313df4fe3bda5f9d3_729_0.png)

该表单使用户能够指定产品 ID，并从 Northwind 数据库中检索产品详细信息。（您将在后续练习中使用 REST Web 服务实现此功能。）用户还可以提供数量，并检索购买该数量产品的价格。目前，表单上的按钮均无任何操作。在以下步骤中，您将添加必要的代码来调用 ProductInformation Web 服务的 HowMuchWillItCost 方法以获取成本，然后显示它。

## 在客户端应用程序中添加调用 Web 服务的代码

- 1. 在“项目”菜单上，单击“添加服务引用”。

“添加服务引用”对话框打开。在此对话框中，您可以浏览 Web 服务并查看它们提供的 Web 方法。

- 2. 在“地址”文本框中，键入 http://localhost:4500/ProductInformationService/Service.svc，然后单击“启动”。

ProductInformation 服务出现在“服务”框中。

- 3. 展开 ProductInformation 服务，然后单击出现的 IProductInformation 接口。在“操作”列表框中，验证操作 HowMuchWillItCost 是否出现，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_730_0.png)

- 4. 将“命名空间”文本框中的值更改为 ProductInformationService，然后单击“确定”。

“解决方案资源管理器”中将出现一个名为“服务引用”的新文件夹。该文件夹包含一个名为 ProductInformationService 的项。

- 5. 单击“解决方案资源管理器”工具栏上的“显示所有文件”按钮。展开 ProductInformationService 文件夹，然后展开 Reference.svcmap 文件夹。双击 Reference.cs 文件，并在“代码和文本编辑器”窗口中查看其内容。

此文件包含多个类和接口，其中包括一个名为 ProductInformationClient 的类，位于名为 ProductClient.ProductInformationService 的命名空间中。ProductInformationClient 类是 Visual Studio 2010 根据 ProductInformation Web 服务的 WSDL 描述生成的代理类。它包含多个构造函数，以及一个名为 HowMuchWillItCost 的方法。以下代码显示了此文件的一些亮点，并进行了格式化以使其稍微更易于阅读：

```
namespace ProductClient.ProductInformationService {
...
[System.ServiceModel.ServiceContractAttribute(...)]
public interface IProductInformation {
[System.ServiceModel.OperationContractAttribute(...)]
decimal HowMuchWillItCost(int productID, int howMany);
...
public partial class ProductInformationClient :
    System.ServiceModel.ClientBase<ProductInformation>.ProductInformationService.
    IProductInformation,
    ProductInformationService.IProductInformation {
    public ProductInformationClient() {
    }
    public ProductInformationClient(string endpointConfigurationName) :
        base(endpointConfigurationName) {
    }
    public ProductInformationClient(string endpointConfigurationName, string
        remoteAddress) :
        base(endpointConfigurationName, remoteAddress) {
    }
    public ProductInformationClient(string endpointConfigurationName,
        System.ServiceModel.EndpointAddress remoteAddress) :
        base(endpointConfigurationName, remoteAddress) {
    }
    public ProductInformationClient(System.ServiceModel.Channels.Binding binding,
        System.ServiceModel.EndpointAddress remoteAddress) :
        base(binding, remoteAddress) {
    }
    public decimal HowMuchWillItCost(int productID, int howMany) {
        return base.Channel.HowMuchWillItCost(productID, howMany);
    }
}
```

IProductInformation 接口与您在 Web 服务中定义的接口类似，只不过某些属性指定了其他参数。（这些参数的用途超出了本章的范围）ProductInformation 类实现此接口，并从泛型 ClientBase 类继承。System.ServiceModel 命名空间中的 ClientBase 类提供了客户端应用程序与 Web 服务通信所需的基本通信功能。类型参数指定类实现的接口。ClientBase 类提供 Channel 属性，该属性封装到 Web 服务的 HTTP 连接。ProductInformationClient 类的各种构造函数配置通道，以将其连接到 Web 服务正在侦听的终结点。

客户端应用程序可以实例化 ProductInformationClient 类，指定要连接的终结点，然后调用 HowMuchWillItCost 方法。发生这种情况时，底层 ClientBase 类中的通道会将作为参数提供的信息封装到 SOAP 消息中，并将其传输到 Web 服务。当 Web 服务回复时，返回的信息会从 SOAP 响应中解包，并传回客户端应用程序。这样一来，客户端应用程序调用 Web 服务中的方法的方式，与调用本地方法完全相同。

> 注意 您可能已经注意到，该接口标记为 ServiceContractAttribute，而不仅仅是 ServiceContract，操作标记为 OperationContractAttribute，而不仅仅是 OperationContract。实际上，所有属性的名称都带有 Attribute 后缀。C# 编译器识别此命名约定，因此允许您在自己的代码中省略 Attribute 后缀。

- 6. 在“设计视图”窗口中显示 ProductClient.xaml 表单。双击“计算成本”按钮，为该按钮生成 calcCost_Click 事件处理程序方法。

- 7. 在“代码和文本编辑器”窗口中，将以下 using 语句添加到 ProductClient.xaml.cs 文件顶部的列表中：

```
using ProductClient.ProductInformationService;
using System.ServiceModel;
```

- 8. 在 calcCost_Click 方法中，添加以下以粗体显示的代码：

```
private void calcCost_Click(object sender, RoutedEventArgs e)
{
    ProductInformationClient proxy = new ProductInformationClient();
}
```

此语句创建 ProductInformationClient 类的一个实例，您的代码将使用该实例来调用 HowMuchWillItCost Web 方法。

- 9. 将接下来以粗体显示的代码添加到 calcCost_Click 方法中。此代码从表单的“数量”文本框中提取产品 ID 和所需数量，使用代理对象执行 HowMuchWillItCost Web 方法，然后在 totalCost 标签中显示结果。

```
private void calcCost_Click(object sender, RoutedEventArgs e)
{
    ProductInformationClient proxy = new ProductInformationClient();
    try
    {
        int prodID = Int32.Parse(productID.Text);
        int numberRequired = Int32.Parse(howMany.Text);
        decimal cost = proxy.HowMuchWillItCost(prodID, numberRequired);
        totalCost.Content = String.Format("{0:C}", cost);
    }
    catch (Exception ex)
    {
        MessageBox.Show("Error obtaining cost: " + ex.Message,
            "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
finally
{
    if (proxy.State == CommunicationState.Faulted)
        proxy.Abort();
    else
        proxy.Close();
}
```

您可能知道网络有多么不可预测，这一点在互联网上更是如此。try/catch 块可确保客户端应用程序捕获可能发生的任何网络异常。此外，用户可能不会在表单的 ProductID 文本框中输入有效的整数。try/catch 块也会处理此异常。

finally 块会检查代理对象的状态。如果 Web 服务中发生异常（例如，用户提供了不存在的产品 ID），则代理将处于 Faulted 状态。在这种情况下，finally 块会调用代理的 Abort 方法以确认异常并关闭连接；否则，它会调用 Close 方法。Abort 和 Close 方法都会关闭与 Web 服务的通信通道，并释放与此 ProductInformationClient 对象实例关联的资源。

## 测试应用程序

- 1. 在“调试”菜单上，单击“启动但不调试”。
- 2. 当“产品详细信息”表单出现时，在“产品 ID”文本框中键入 3，在“数量”文本框中键入 5，然后单击“计算成本”。

客户端实例化代理并构建包含产品 ID 的 SOAP 请求后，会有短暂延迟，随后代理将请求发送到 Web 服务。Web 服务反序列化 SOAP 请求以提取产品 ID，从数据库中读取产品的单价，计算总成本，将其作为 XML 包装在 SOAP 响应消息中，然后将此响应消息发送回代理。代理反序列化 XML 数据，然后将其传递给 calcCost_Click 方法中的代码。产品 3 的 5 个单位的成本将显示在表单上（50 货币单位）。

> **提示** 如果收到带有消息“Error obtaining cost: There was no endpoint listening at http://localhost:4500/ProductInformationService/Service.svc that could accept the message.”的异常，则开发服务器可能已停止运行。（如果闲置一段时间，它将关闭。）要重新启动它，请切换到 ProductInformation Web 服务的 Visual Studio 2010 实例，在“解决方案资源管理器”中右键单击 Service.svc，然后单击“在浏览器中查看”。当 Internet Explorer 出现时将其关闭。

