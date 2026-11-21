

## 如何编写服务协议接口和数据协议类

要定义 WCF 服务的操作，你需要编写一个服务协议接口。该接口定义了服务类可以实现的属性、方法和事件。

图 23-3 展示了 Category 服务的服务协议接口。首先，这段代码定义了一个名为 ICategoryService 的接口。为了指示该接口定义了一个服务，声明接口的语句使用 ServiceContract 特性进行装饰。

同样，为了指示接口中的某个方法定义了服务的一个操作，声明该方法的语句使用 OperationContract 特性进行装饰。请注意，该接口中的操作要么返回一个名为 Category 的自定义类型，要么将其作为参数接受。

要为 WCF 服务创建自定义类型，你需要创建一个类并使用 DataContract 特性对其进行装饰。然后，使用 DataMember 特性对每个公共属性进行装饰。这样就创建了一个数据协议类，用于描述要与客户端交换的数据。

不过请注意，如果你使用 Entity Framework 来访问数据库，可以使用该框架生成的类作为自定义类型。这样，你就不需要自己创建自定义类或添加 DataContract 或 DataMember 特性：

## ICategoryService 接口

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.Serialization;
using System.ServiceModel;
using System.Text;

namespace Ch23ShoppingCartWCF
{
    [ServiceContract]
    public interface ICategoryService
    {
        [OperationContract]
        List<Category> GetCategories();

        [OperationContract]
        Category GetCategoryById(string id);

        [OperationContract]
        int InsertCategory(Category c);

        [OperationContract]
        int UpdateCategory(Category c);

        [OperationContract]
        int DeleteCategory(Category c);
    }

    [DataContract]
    public class Category
    {
        [DataMember]
        public string CategoryID { get; set; }

        [DataMember]
        public string ShortName { get; set; }

        [DataMember]
        public string LongName { get; set; }
    }
}
```

## 描述

- 要定义服务的操作，你需要使用 ServiceContract 特性编写一个 *服务协议接口*。然后，你可以使用 OperationContract 特性编写一个或多个方法。

- 要定义服务使用的数据，你需要使用 DataContract 特性编写一个 *数据协议类*。然后，你需要编写一个或多个带有 DataMember 特性的属性。如果你使用的是 Entity Framework 生成的类，可以跳过此步骤。

## 如何编写实现接口的服务协议类

一旦有了服务协议接口，你就可以编写实现该接口属性、方法和事件的服务协议类。图 23-4 展示了 CategoryService.svc.cs 文件，这是实现 ICategoryService 接口的服务协议类。

这个 CategoryService 类首先声明了一个名为 data 的私有 CategoryDB 对象，该对象在类的构造方法中初始化。这是将用于与数据库交互的数据访问类，类似于第 17 章中为对象数据源提供方法的数据访问类。为了方便在服务协议类中使用数据访问类，一条 using 语句添加了数据访问类的命名空间。类中的其余方法实现了接口定义的方法。

如上一图中的接口所指定，服务协议类中的 GetCategories 方法会调用数据访问类中的一个方法（GetCategories），该方法返回一组 Category 对象。同样，协议类中的 GetCategoryById 方法会调用数据访问类中的一个方法，根据作为字符串传递给该方法的类别 ID 返回一个 Category 对象。

相比之下，InsertCategory、UpdateCategory 和 DeleteCategory 方法都返回 int 类型。这是因为数据访问类的方法返回操作影响的行数。通过返回此值，这些方法为调用这些方法的客户端提供了一种检查插入、更新和删除操作结果的方式。

在某些情况下，如果发生错误，你可能还希望向客户端返回信息。一种简单的方法是，如果操作失败，则返回一个特定值。在本图中，你可以看到，如果数据访问类的 InsertCategory 方法抛出异常，InsertCategory 方法将返回 -1。虽然这种方法简单，但缺点是客户端需要知道返回值的含义。

向客户端返回错误信息的另一种方法是使用故障协议。要了解更多信息，可以使用 MSDN 文档。

## CategoryService 类

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.Serialization;
using System.ServiceModel;
using System.Text;
using Ch23ShoppingCartWCF.DataAccess;

namespace Ch23ShoppingCartWCF
{
    public class CategoryService : ICategoryService
    {
        CategoryDB data;
        public CategoryService() {
            data = new CategoryDB();
        }

        public List<Category> GetCategories() {
            return data.GetCategories();
        }

        public Category GetCategoryById(string id) {
            return data.GetCategoryById(id);
        }

        public int InsertCategory(Category c) {
            try {
                return data.InsertCategory(c);
            }
            catch {
                return -1;
            }
        }

        public int UpdateCategory(Category c) {
            return data.UpdateCategory(c);
        }

        public int DeleteCategory(Category c) {
            return data.DeleteCategory(c);
        }
    }
}
```

## 描述

- 要实现服务的操作，你需要编写一个实现服务协议接口的 *服务协议类*。

- 服务协议类可以包含不属于服务接口一部分的属性、方法和事件，例如上面的构造方法和 CategoryDB 对象。该对象获取并更新 Halloween 数据库中 Categories 表的数据。

- 服务协议类还可以包含数据验证或错误处理，如上面的 InsertCategory 方法所示。

图 23-4 如何编写实现接口的服务协议类

## 如何查看和测试 WCF 服务

图 23-5 展示了如何测试 WCF 服务。在本图中，双击了 GetCategoryById 方法，并在请求窗格中为 id 参数输入了值“costumes”。在响应窗格中，你可以看到 WCF 服务返回了 Category 类型的值。这是一个使用 DataContract 特性装饰的自定义类型。响应窗格还显示了 Category 类型的各个属性。

虽然服务的响应在响应窗格中已格式化，但你也可以通过单击底部窗格左下角的 XML 选项卡来查看原始的 SOAP 请求和响应。这显示了 WCF 服务所需的 SOAP 格式。

本图还展示了如何在 Web 浏览器的服务页面中查看服务信息。服务页面包含有关如何使用服务的基本信息，包括一些可用于从客户端应用程序消费服务的 C# 和 Visual Basic 代码。你将在下一部分了解更多有关消费服务的信息。

## WCF 测试客户端窗口

![](img/5851b0288f4f8850a77a096ee3768af3_764_0.png)

## 如何测试 WCF 服务

- 首先，将服务的 .svc 文件设置为网站的起始页。然后，单击标准工具栏中的浏览器名称或按 F5。这将导致 Visual Studio 显示服务的 WCF 测试客户端窗口。

- 要测试服务操作，请双击窗口左窗格中的操作，以在窗口右侧显示该操作的选项卡。然后，在选项卡的请求部分中输入操作所需的任何参数，并单击“调用”按钮。如果收到安全警告，请单击“确定”。响应窗格将随后显示操作返回的数据。

- 你可以通过单击 WCF 测试客户端窗口右窗格左下角的 XML 选项卡来查看响应的 XML。

## 如何在浏览器中查看 WCF 服务信息

- 右键单击服务的 .svc 文件并选择“在浏览器中查看”，或打开浏览器并输入测试客户端窗口左窗格顶部（在“我的服务项目”下方）显示的 URL。无论哪种方式，都会显示服务页面。

图 23-5 如何查看和测试 WCF 服务

