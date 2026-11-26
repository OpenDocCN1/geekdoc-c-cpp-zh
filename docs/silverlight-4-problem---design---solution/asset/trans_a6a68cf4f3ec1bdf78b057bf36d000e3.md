

开始使用 Entity Framework 与使用 LINQ to SQL 非常相似：

- 1. 创建一个新的 Silverlight 应用程序项目，并从主 ASP.NET Web 项目中，使用 ADO.NET 实体数据模型模板向项目添加新项，如图 2-13 所示。将出现实体数据模型向导，要求您选择从数据库生成或创建新的空模型。本示例从数据库生成。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_69_0.png)

图 2-13

- 2. 选择数据库连接信息，并决定连接字符串是否应存储在 web.config 文件中。图 2-14 和 2-15 概述了这两个步骤。在此情况下，直接连接到项目 App_Data 文件夹中位于的 FitnessTrackerPlus.mdf 文件。将向您显示选择要包含在数据模型中的数据库对象的选项，如图 2-16 所示。

实体数据模型向导
选择模型内容
模型应包含什么？
从数据库生成
空模型
从数据库生成模型。在编译项目时，将从模型生成类。此向导不指定要在模型中包含的数据库连接和数据库对象。
< 上一页 下一页 > 完成 取消

图 2-14

实体数据模型向导
选择您的数据连接
您的应用程序应使用哪个数据连接来连接到数据库？
FitnessTrackerPlus.mdf ... 新建连接...
此连接字符串似乎包含连接到数据库所需的敏感数据（例如，密码）。在连接字符串中存储敏感数据可能存在安全风险。您要继续吗？
是，在连接字符串中包含敏感数据。
否，从连接字符串中排除敏感数据。它不会在我的应用程序代码中设置。
实体连接字符串：
metadata=res://*/FitnessTrackerPlus.csdl|res://*/FitnessTrackerPlus.ssdl|res://*/FitnessTrackerPlus.msl;provider=System.Data.SqlClient;provider connection string="Data Source=.\\SQLEXPRESS;AttachDbFilename=|DataDirectory|\\FitnessTrackerPlus.mdf;Integrated Security=True;User Instance=True"
在 Web.Config 中保存实体连接设置为：
FitnessTrackerPlusEntities
< 上一页 下一页 > 完成 取消

图 2-15

![](img/48bd489c833bd759ce4dd6ba5f9656fe_71_0.png)

图 2-16

- 3. 您可以展开表树项，并从数据库中的任何现有表中进行选择。对于本示例，您只有一个名为 foods 的表，因此请选中该表选项。

- 4. 单击完成。Visual Studio 将创建一个新的 FitnessTrackerPlus.edmx 文件，其中包含您在上一步中选择的表。图 2-17 显示了添加了 foods 表的设计器视图。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_71_1.png)

图 2-17

对已定义实体执行基于 CRUD 的操作与使用 LINQ to SQL 非常相似。在使用 Silverlight 等断开连接的环境（例如 Web 服务）中工作时，您需要在保存更改之前附加正在更新或删除的实体。清单 2-4 显示了一个使用“启用 Silverlight 的 WCF 服务”模板创建的非常基础的 WCF Web 服务，该服务支持使用 Entity Framework 进行数据检索、更新、创建和删除。

清单 2-9: FoodService.svc.cs (位于 EntityFrameworkSample 项目)

```
using System;
using System.Linq;
using System.Runtime.Serialization;
using System.ServiceModel;
using System.ServiceModel.Activation;
using System.Collections.Generic;

namespace EntityFrameworkSample.Web
{
    [ServiceContract(Namespace = "")]
    [AspNetCompatibilityRequirements(RequirementsMode =
AspNetCompatibilityRequirementsMode.Allowed)]
    public class FoodService
    {
        FitnessTrackerPlusEntities model = new
        FitnessTrackerPlusEntities();

        [OperationContract]
        public List<Food> GetAllFoods()
        {
            return model.foods.ToList();
        }

        [OperationContract]
        public void UpdateFood(food customfood, int calories)
        {
            model.AttachTo("foods", customfood);
            customfood.calories = calories;
            model.SaveChanges();
        }

        [OperationContract]
        public void CreateFood(food customfood)
        {
            model.AddTofoods(customfood);
        }

        [OperationContract]
        public void DeleteFood(food customfood)
        {
            model.AttachTo("foods", customfood);
            model.DeleteObject(customfood);
        }
    }
}
```

下一节将介绍一些更详细的示例，展示 Entity Framework 的元素，包括新的 ADO.NET 数据服务。这些数据服务充当 Entity Framework 之上的附加层，以在 WCF Web 服务之上提供完整的业务逻辑框架。

Entity Framework 是一个非常庞大的框架，它致力于让您作为程序员，针对概念模型执行数据访问工作，而无需担心底层数据库架构和技术的具体细节。我无法在本书中涵盖使用 Entity Framework 的所有细节，并且网上一直存在关于 Entity Framework 是否比 LINQ to SQL 更好的 ORM 技术的广泛争论。显然，如果您需要支持除 SQL Server 以外的任何数据库，那么答案很明确。但是，如果您只担心支持 SQL Server，那么答案并不那么非黑即白。在本章的“解决方案”部分，我为 FitnessTrackerPlus 应用程序做出了技术选择，并描述了背后的理由。

> 如果您有兴趣深入了解这两种技术，不妨阅读由 Wrox Press 出版的 Professional ADO.NET 3.5 with LINQ and the Entity Framework。本书对两种框架都有更深入的信息，包括超出本书范围的主题。
>
> 新异常会从您抛出的确切位置开始新的堆栈跟踪，使其看起来就像错误实际上源自此处一样。

借助 Entity Framework 的最新增强功能，微软似乎正在努力为开发人员简化决策，但他们尚未放弃对 LINQ to SQL 的支持，甚至在其新的 WCF RIA Services 平台中为其添加了完整支持，因此这场争论似乎短期内不会结束。目前，您需要在确定将在自己的项目中使用哪个数据访问层或 ORM 技术之前，先审查数据库架构的样子以及已做出的数据库平台选择。当然，如果一切都失败了，您始终可以使用传统的 ADO.NET 对象，例如 DataReaders、存储过程和其他 .NET 2.0 数据访问概念。

## 业务逻辑层

在设计逻辑层的业务逻辑层时，您可供选择的技术多种多样。您可以选择使用传统的 ASMX Web 服务、WCF Web 服务、ADO.NET 数据服务，甚至是 WCF RIA Services 来编写业务层，WCF RIA Services 是 .NET 业务逻辑技术栈中的最新成员。无论使用何种技术来创建业务层，您都必须对该层进行异步调用。Silverlight 不支持对 Web 服务进行同步调用。这引入了一些新的设计挑战，迫使您在依赖依赖的 Web 服务调用时保持谨慎。让我们来看看如何从 Silverlight 应用程序中利用每种技术。

## ASMX Web 服务

如果过去编写过传统的基于 ASP.NET 的网站，那么您可能曾经需要与基于 ASMX 的 Web 服务进行交互。在 ASP.NET 中，对这些 Web 服务的调用本质上是同步的，使用它们只需在项目中向服务添加 Web 引用即可。Visual Studio 使此过程相对轻松，并创建一个处理实际进行 Web 服务调用所需所有样板代码的代理类。但是，在 Silverlight 中使用这些服务比在传统的 ASP.NET 代码隐藏页面中要复杂一些。在 Silverlight 项目中，Web 引用已更改为服务引用，对服务的调用不再可以同步进行。清单 2-10 演示了一个名为 ExerciseService 的简单 Web 服务，它向调用者返回可用练习列表。紧随其后的是清单 2-11，它突出显示了 Web 服务中使用的 Exercise 业务对象。

```
LISTING 2-10: ExerciseService.asmx.cs (located in the ASMXWebServiceCall project)

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Services;

namespace ASMXWebServiceCall.Web.Services
{
    // <summary>
    // Summary description for ExerciseService
    // </summary>
    [WebService(Namespace = "http://www.fitnessrackerplus.com/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET
    // AJAX, uncomment the following line.
    // [System.Web.Script.Services.ScriptService]
    public class ExerciseService : System.Web.Services.WebService
    {
        [WebMethod]
        public List<Exercise> GetAllExercises()
        {
            return new List<Exercise>()
            {
                new Exercise(1,1,"Barbell Bench Press"),
                new Exercise(2,1,"Treadmill"),
                new Exercise(3,2,"Jogging 5 Miles"),
                new Exercise(4,2,"Baseball Practice")
            };
        }
    }
}
```

