

### 清单 2-18（续）

```
// TODO: set rules to indicate which entity sets and service
// operations are visible, updatable, etc.
// Examples:
// config.SetEntitySetAccessRule("MyEntitySet",
//     EntitySetRights.AllRead);
// config.SetServiceOperationAccessRule("MyServiceOperation",
//     ServiceOperationRights.All);
config.DataServiceBehavior.MaxProtocolVersion =
    DataServiceProtocolVersion.V2;
}
)
```

如您在清单 2-18 中所见，首先需要创建一个将用作 DataService 类型的数据源类。该类负责实际检索和操作 DataService 公开的数据。大多数情况下，您将使用 LINQ to SQL DataContext，或者使用 Entity Framework 创建的 ObjectContext。就本示例而言，我们直接使用名为 FitnessTrackerPlusContext 的自定义对象上下文。至少，您必须向类中添加几个 IQueryable 类型的公共属性，以便 ADO.NET Data Services 公开它们。清单 2-19 显示了带有 Exercises 和 Foods 属性的基本 FitnessTrackerPlusContext 类，这些属性返回 IQueryable 类型。

### 清单 2-19: FitnessTrackerPlusContext.cs (位于 ADODataServicesSample 项目中)

```
using System.Collections.Generic;
using System.Linq;

namespace ADODataServicesSample.Web
{
    public class FitnessTrackerPlusContext
    {
        private List<Exercise> exercises = new List<Exercise>();
        private List<Food> foods = new List<Food>();

        public FitnessTrackerPlusContext()
        {
            // Create an in-memory database for the Context object
            exercises = new List<Exercise>
            {
                new Exercise(1,1,"Barbell Bench Press"),
                new Exercise(2,1,"Treadmill"),
                new Exercise(3,2,"Jogging 5 Miles"),
                new Exercise(4,2,"Baseball Practice - 2 Hrs")
            };

            foods = new List<Food>
            {
                new Food(1, "Banana"),
                new Food(2, "Chocolate Ice Cream"),
                new Food(3, "Glazed Donut"),
                new Food(4, "Coffee w/Cream & Sugar")
            });
        }

        public IQueryable<Exercise> Exercises
        {
            get { return exercises.AsQueryable<Exercise>(); }
        }

        public IQueryable<Food> Foods
        {
            get { return foods.AsQueryable<Food>(); }
        }
    }
}
```

为服务创建 DataContext 类后，您还需要查看 InitializeService 方法；在那里您将看到需要定义的一些规则。ADO.NET Data Services 要求为上下文对象公开的每个实体定义访问规则。此设置有多种不同的选项可用。所有设置均通过使用提供的 DataServiceConfiguration 对象的 SetEntitySetAccessRule 方法来应用。该方法采用两个参数，第一个是实体集的名称，第二个是应应用于实体集的权限或访问规则。权限可通过 EntitySetRights 枚举获得。表 2-3 涵盖了可使用的访问规则的可能组合。

### 表 2-3: 实体访问权限

| 访问权限 | 说明 |
| :--- | :--- |
| None | 无权访问任何数据 |
| All | 允许基于 CRUD 的完全访问权限 |
| AllRead | 允许完全读取访问权限 |
| AllWrite | 允许完全写入访问权限 |
| ReadSingle | 允许读取单个数据条目 |
| ReadMultiple | 允许读取多个数据条目 |
| WriteAppend | 允许创建条目 |
| WriteReplace | 允许更新条目 |
| WriteMerge | 允许合并条目 |
| WriteDelete | 允许删除现有条目 |

您还可以将一组权限应用于所有可用实体，而不是逐个实体设置。例如，如果您想为 Exercises 和 Foods 实体都授予读取访问权限，而不是在每个单独的实体上设置 AllRead 权限，可以使用以下行：

```
config.SetEntitySetAccessRule("**", EntitySetRights.AllRead);
```

如果您想为所有实体集授予读取和删除权限，可以选择使用 | 运算符在一行中组合权限。

```
config.SetEntitySetAccessRule("**", EntitySetRights.AllRead | EntitySetRights.WriteDelete);
```

回到示例，您希望为 Foods 和 Exercises 属性都授予完全读取访问权限，因此最简单的方法是使用 AllRead 权限设置，它涵盖读取单行和多行。清单 2-20 显示了设置了实体权限并使用自定义 FitnessTrackerPlusContext 的更新后的 DataService 类。

### 清单 2-20: FitnessTrackerPlus.svc.cs (位于 ADODataServicesSample 项目中)

```
using System.Data.Services;
namespace ADODataServicesSample.Web
{
    public class FitnessTrackerPlus : DataService<FitnessTrackerPlusContext>
    {
        public static void InitializeService(IDataServiceConfiguration config)
        {
            config.SetEntitySetAccessRule("**", EntitySetRights.All);
        }
    }
}
```

此时，您可以直接通过浏览器访问服务，甚至可以查询数据。ADO.NET Data Services 框架将特定的 CRUD 样式请求映射到可用的 HTTP 动词。表 2-4 显示了每个 HTTP 动词如何映射到数据服务操作。

| 操作 | 动词 |
|---|---|
| Read | GET |
| Create | POST |
| Update | PUT |
| Delete | DELETE |

在读取操作的情况下，使用 HTTP GET 来检索数据。默认情况下，数据以 ATOM 源形式发送回。例如，如果您想访问 Exercises 集合，可以从浏览器导航到 http://localhost:1044/FitnessTrackerService.svc/Exercises，当然，请将 localhost 替换为您自己的端口号。这会导致所有创建的练习以基于 ATOM 源的形式发送回。数据服务也可以以 JSON 形式发送回数据。

> 如果您尝试在 Internet Explorer 8 中查看输出，则必须禁用 RSS 源功能；否则，您将看到一个标准源形式，其中包含为每个创建的练习对象的条目。

如果关闭 RSS 支持，您将看到数据服务返回的以下 XML：

```
<?xml version="1.0" encoding="utf-8" standalone="yes" ?>
<feed xml:base="http://localhost:1044/FitnessTrackerService.svc/" xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices" xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata" xmlns="http://www.w3.org/2005/Atom">
<title type="text">Exercises</title>
<id>http://localhost:1044/FitnessTrackerService.svc/Exercises</id>
<updated>2009-05-29T03:59:17Z</updated>
<link rel="self" title="Exercises" href="Exercises" />
<entry>
<id>http://localhost:1044/FitnessTrackerService.svc/Exercises(1)</id>
<title type="text"> </title>
<updated>2009-05-29T03:59:17Z</updated>
<author>
<name />
</author>
<link rel="edit" title="Exercise" href="Exercises(1)" />
<category term="DataServicesSample.Web.Exercise" scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme" />
<content type="application/xml">
<m:properties>
<d:ExerciseID m:type="Edm.Int32">1</d:ExerciseID>
<d:UserID m:type="Edm.Int32">1</d:UserID>
<d:ExerciseName>Barbell Bench Press</d:ExerciseName>
</m:properties>
</content>
</entry>
<entry>
<id>http://localhost:1044/FitnessTrackerService.svc/Exercises(2)</id>
<title type="text"> </title>
<updated>2009-05-29T03:59:17Z</updated>
<author>
<name />
</author>
<link rel="edit" title="Exercise" href="Exercises(2)" />
<category term="DataServicesSample.Web.Exercise" scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme" />
<content type="application/xml">
    <m:properties>
        <d:ExerciseID m:type="Edm.Int32">2</d:ExerciseID>
        <d:UserID m:type="Edm.Int32">1</d:UserID>
        <d:ExerciseName>Treadmill</d:ExerciseName>
    </m:properties>
</content>
</entry>
<entry>
    <id>http://localhost:1044/FitnessTrackerService.svc/Exercises(3)</id>
    <title type="text" />
    <updated>2009-05-29T03:59:17Z</updated>
    <author>
        <name />
    </author>
    <link rel="edit" title="Exercise" href="Exercises(3)" />
    <category term="DataServicesSample.Web.Exercise"
    scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/schema" />
    <content type="application/xml">
        <m:properties>
            <d:ExerciseID m:type="Edm.Int32">3</d:ExerciseID>
            <d:UserID m:type="Edm.Int32">1</d:UserID>
            <d:ExerciseName>Jogging 5 Miles</d:ExerciseName>
        </m:properties>
    </content>
</entry>
<entry>
    <id>http://localhost:1044/FitnessTrackerService.svc/Exercises(4)</id>
    <title type="text" />
    <updated>2009-05-29T03:59:17Z</updated>
    <author>
        <name />
    </author>
    <link rel="edit" title="Exercise" href="Exercises(4)" />
    <category term="DataServicesSample.Web.Exercise"
    scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/schema" />
    <content type="application/xml">
        <m:properties>
            <d:ExerciseID m:type="Edm.Int32">4</d:ExerciseID>
            <d:UserID m:type="Edm.Int32">1</d:UserID>
            <d:ExerciseName>Baseball Practice</d:ExerciseName>
        </m:properties>
    </content>
</entry>
</feed>
```

此前已说明，为了使 ADO.NET Data Services 支持读取操作，正在公开的上下文对象属性必须实现 IQueryable 接口。如果您想要扩展权限集以包含对 Foods 和 Exercises 对象的完全 CRUD 功能，则上下文对象还需要实现 IUpdateable 接口。不幸的是，针对自定义业务对象没有此接口的内置实现。事实上，目前只有 Entity Framework 具有此接口的完整实现，该实现支持来自数据服务的更新、删除和创建方法。

