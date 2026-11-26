
并强制 WCF 服务在创建时使用该工厂。清单 2-15 显示了带有此实现所需的额外 ServiceHostFactory 的 WCF 服务。

### 清单 2-15: ExerciseService.svc.cs: (位于 WCFServiceCallAlternateMethod 项目中)

```
using System;
using System.ServiceModel;
using System.ServiceModel.Activation;
using System.Collections.Generic;

namespace WCFServiceCallAlternateMethod.Web.Services
{
    [ServiceContract(Namespace = "")]
    [AspNetCompatibilityRequirements(RequirementsMode =
    AspNetCompatibilityRequirementsMode.Allowed)]
    public class ExerciseService
    {
        [OperationContract]
        public List<Exercise> GetAllExercises()
        {
            // Return an in-memory database of exercises

            return new List<Exercise>()
            {
                new Exercise(1.1,"Barbell Bench Press"),
                new Exercise(2.1,"Treadmill"),
                new Exercise(3.2,"Jogging 5 Miles"),
                new Exercise(4.2,"Baseball Practice")
            };
        }

        public class ExerciseServiceHostFactory: ServiceHostFactory
        {
            protected override ServiceHost CreateServiceHost(Type serviceType,
            Uri[] baseAddresses)
            {
                // Multiple Uri values declared, first one is for production,
                // second is for local debugging

                Uri uriServiceAddress = new
                Uri("http://FitnessTrackerPlus/services/exerciseservice.svc");
                Uri uriServiceAddress = new
                Uri("http://localhost:1049/services/exerciseservice.svc");

                ServiceHost webServiceHost = new ServiceHost(serviceType,
                webServiceAddress);
                return webServiceHost;
            }
        }
    }
}
```

运行前面的示例时，请务必将端口号更改为本地开发 Web 服务器正在使用的端口，否则将找不到该服务。新异常会从抛出异常的确切位置开始新的堆栈跟踪，使其看起来就像错误实际上是从这里产生的一样。

除了创建自定义 `ServiceHostFactory` 类之外，您还需要更改 .svc 文件，以便在创建服务实例时使用此工厂，如清单 2-16 所示。

### 清单 2-16: ExerciseService.svc (位于 WCFServiceCallAlternateMethod 项目中)

```
<%@ ServiceHost Language="C#" Debug="true"
Service="Microsoft.Samples.WCFServiceCallAlternateMethod
.Web.Services.ExerciseService"
Factory="Microsoft.Samples.WCFServiceCallAlternateMethod
.Web.Services.ExerciseServiceHostFactory" %>
```

成功构建服务后，可以从 Silverlight 项目添加对其的引用。必须像前面的 ASMX 示例中所做的那样异步调用 WCF 服务。在实际创建服务客户端对象时，我向构造函数添加了一个参数。在本地计算机上实现应用程序时，在项目中添加服务引用会在 ServiceReference.ClientConfig 文件中创建一个指向 localhost Web 服务器的终结点。实际部署 WCF 服务时，该终结点不再有效。与其添加多个服务引用或在调试时尝试协调实时版本和本地版本，不如直接在服务客户端的构造函数中传递要创建的终结点名称。

在服务的实时版本和本地版本之间切换的一种简单方法是将绑定字符串传递给 ExerciseServiceClient 的构造函数。此备用构造函数接受一个字符串，指向 ServiceReference.ClientConfig 文件中应使用的绑定。以下代码演示了此技术，其中静态 Globals 类保存两个绑定字符串值。

```
ExerciseServiceClient client =
new ExerciseServiceClient(Globals.ExerciseServiceBinding);

client.GetAllExercisesCompleted += new
EventHandler<GetAllExercisesCompletedEventArgs>(client_GetAllExercisesCompleted);
client.GetAllExercisesAsync();
```

位于 WCFServiceCallAlternateMethod 项目中的代码片段 MainPage.xaml.cs

Globals 类通过使用条件编译语句自动处理实时绑定和本地绑定之间的切换。清单 2-17 显示了 Globals 类。

### 清单 2-17: Globals.cs (位于 WCFServiceCallAlternateMethod 项目中)

```
namespace WCFServiceCallAlternateMethod
{
    public static class Globals
    {
        #if DEBUG
        public static readonly string ExerciseServiceBinding =
            "*ExerciseServiceDebug*";
        #else
        public static readonly string ExerciseServiceBinding =
            "*ExerciseServiceLive*";
        #endif
    }
}
```

解决前面多个主机名错误的第二个选项是利用 .NET 3.5 中名为 baseAddressPrefixFilters 的新功能。向 Web 项目添加启用 Silverlight 的 WCF 服务时，会对 web.config 文件的 <system.serviceModel> 配置区域进行更改。在 serviceHostingEnvironment 部分中，可以指定希望 WCF 服务绑定到哪个主机名。在以下代码中，已向 web.config 文件添加了一个 baseAddressPrefixFilters 部分，用于强制服务绑定到 http://FitnessTrackerPlus。

```
<serviceHostingEnvironment aspNetCompatibilityEnabled="true">
    <baseAddressPrefixFilters>
        <add prefix="http://localhost:1121/Services*" />
        <!-- add prefix="http://FitnessTrackerPlus/Services*" -->
    </baseAddressPrefixFilters>
</serviceHostingEnvironment>
```

只需简单地使用 baseAddressPrefixFilter，即可根据是在本地运行还是在生产服务器上运行，快速为服务设置适当的主机名。这消除了对自定义 ServiceHostFactory 实现的需求。

## ADO.NET 数据服务

业务逻辑层的另一种可能性是使用新的 ADO.NET 数据服务框架。此新框架提供了一种简单的方法来创建面向客户端层的基于 REST 的 Web 服务。这些新服务围绕 WCF 中现有的基于 REST 的功能提供了一个包装器，为您提供了一种用于在业务对象层访问数据的基于 REST 的协议。您可以将这些服务与现有业务对象一起使用，也可以通过包装从 LINQ to SQL 或 Entity Framework 等 ORM 技术创建的实体来使用。如前面概述的基于 WCF 的解决方案，将需要为 WCF 服务中的每个业务对象自行实现 CRUD 操作。如果要支持一些其他常见的业务线功能（例如数据分页），则需要额外的自定义逻辑。ADO.NET 数据服务以最小的编码工作量添加了对此功能的支持。

要在新项目中开始使用 ADO.NET 数据服务，首先需要使用新的 ADO.NET 数据服务模板向 ASP.NET 项目添加 Web 服务，如图 2-18 所示。

在此示例中，您将新服务命名为 FitnessTrackerPlusService。现在，项目中会留下一个 FitnessTrackerPlus.svc 文件，如果您右键单击该文件并选择“查看代码”选项，将看到清单 2-18 中的代码。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_82_0.png)

### 图 2-18

### 清单 2-18: FitnessTrackerPlus.svc.cs (位于 ADODataServicesSample 项目中)

```
using System;
using System.Collections.Generic;
using System.Data.Services;
using System.Data.Services.Common;
using System.Linq;
using System.ServiceModel.Web;
using System.Web;

namespace ADODataServicesSample.Web
{
    public class FitnessTrackerPlus : DataService< /* TODO: put your data source class name here */ >
    {
        // This method is called only once to initialize service-wide
        // policies.
        public static void InitializeService(DataServiceConfiguration config)
        {

```
