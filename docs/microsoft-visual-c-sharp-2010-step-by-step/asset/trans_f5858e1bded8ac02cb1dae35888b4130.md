

![](img/463ad6792591f4a313df4fe3bda5f9d3_601_0.png)

- 10. 单击“完成”。

实体数据模型向导基于 Suppliers 和 Products 表生成名为 Supplier 和 Product 的实体类，并为表中的每个列提供属性字段，如下图所示。数据模型还定义了导航属性，用于关联这两个实体并维护它们之间的关系。在此示例中，单个 Supplier 实体可以关联多个 Product 实体。

![](img/463ad6792591f4a313df4fe3bda5f9d3_601_1.png)

可以通过选择实体类并在“属性”窗口中更改属性值来修改实体类的属性。还可以使用窗口底部出现的“映射详细信息”窗格来选择和编辑实体类中出现的字段。这就是如何将实体中的逻辑属性映射到表中的物理列。

> 重要 此练习假设您使用的是数据库中为 Suppliers 和 Products 表生成的默认实体类，因此请勿更改任何内容！

- 11. 在“解决方案资源管理器”中，展开 Northwind.edmx 文件夹，然后双击 Northwind.designer.cs。

> 提示 如果“解决方案资源管理器”不可见，在“视图”菜单上单击“解决方案资源管理器”。

实体数据模型向导生成的代码出现在“代码和文本编辑器”窗口中。如果展开“上下文”区域，将看到它包含一个名为 NorthwindEntities 的类，该类派生自 ObjectContext 类。在 Entity Framework 中，ObjectContext 类的作用类似于 LINQ to SQL 中的 DataContext 类，可用于连接到数据库。NorthwindEntities 类扩展了 ObjectContext 类，添加了用于连接到 Northwind 数据库以及填充 Supplier 和 Product 实体的逻辑（就像 LINQ to SQL 中的自定义 DataContext 类一样）。

在创建两个实体类之前指定的连接信息保存在应用程序配置文件中。将连接字符串存储在配置文件中，使您无需重新生成应用程序即可修改连接字符串；只需编辑应用程序配置文件即可。如果您预计将来可能需要移动或重命名数据库，或从使用本地开发数据库切换到使用具有相同表集的生产数据库，您会发现这很有用。

两个实体类的代码位于文件的“实体”区域中。这些实体类比您在第 25 章中手动创建的类稍微复杂一些，但一般原理相似。额外的复杂性源于实体类间接实现了 INotifyPropertyChanging 和 INotifyPropertyChanged 接口，以及用于关联相关实体的导航属性。INotifyPropertyChanging 和 INotifyPropertyChanged 接口定义了实体类在其属性值更改时引发的事件。WPF 库中的各种用户界面控件订阅这些事件，以检测数据的任何更改并确保 WPF 窗体上显示的信息是最新的。

> 注意 实体类继承自 System.Data.Objects.DataClasses.EntityObject 类，而该类又继承自 System.Data.Objects.DataClasses.StructuralObject 类。StructuralObject 类实现了 INotifyPropertyChanging 和 INotifyPropertyChanged 接口。

## 使用应用程序配置文件

应用程序配置文件提供了一种有用的机制，使用户无需重新生成应用程序本身即可修改应用程序使用的某些资源。用于连接到数据库的连接字符串就是此类资源的一个示例。

使用实体数据模型向导生成实体类时，会向项目中添加一个名为 App.config 的新文件。这是应用程序配置文件的源文件，并在“解决方案资源管理器”窗口中显示。可以通过双击它来查看 App.config 文件的内容。您会发现它是一个 XML 文件，如下所示（文本已重新格式化以适应打印页面）：

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
<connectionStrings>
<add name="NorthwindEntities" connectionString="metadata=res://*/Northwind.csdl|res://*/Northwind.ssdl|res://*/Northwind.msl;provider=System.Data.SqlClient;provider connection string="Data Source=.\SQLEXPRESS;Initial Catalog=Northwind;Integrated Security=True;MultipleActiveResultSets=True;" providerName="System.Data.EntityClient" />
</connectionStrings>
</configuration>
```

连接字符串保存在文件的 <connectionStrings> 元素中。该字符串包含一组 property=value 形式的元素。元素之间由分号字符分隔。关键属性是 Data Source、Initial Catalog 和 Integrated Security 元素，您应该从之前的练习中认识它们。

生成应用程序时，C# 编译器会将 app.config 文件复制到存放编译代码的文件夹，并将其重命名为 application.exe.config，其中 application 是应用程序的名称。当应用程序连接到数据库时，应从配置文件中读取连接字符串值，而不是使用 C# 代码中硬编码的值。您将在本章后面使用生成的实体类时了解如何执行此操作。

应随应用程序的可执行代码一起部署应用程序配置文件（application.exe.config 文件）。如果需要连接到其他数据库，可以使用文本编辑器修改 <connectionStrings> 元素的 <connectionString> 属性来编辑配置文件。应用程序运行时，将自动使用新值。

请注意，应采取措施保护应用程序配置文件，防止用户进行不当更改。

既然已为应用程序创建了实体模型，现在可以生成用户界面，以显示通过数据绑定检索的信息。

## 为 Suppliers 应用程序创建用户界面

- 1. 在“解决方案资源管理器”中，右键单击 MainWindow.xaml 文件，单击“重命名”，并将文件重命名为 SupplierInfo.xaml。

- 2. 双击 App.xaml 文件以在“设计视图”窗口中显示它。在 XAML 窗格中，将 StartupUri 元素更改为“SupplierInfo.xaml”，如下一行所示（以粗体显示）：

```
<Application x:Class="Suppliers.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    StartupUri="SupplierInfo.xaml">
    </Application>
```

- 3. 在“解决方案资源管理器”中，双击 SupplierInfo.xaml 文件以在“设计视图”窗口中显示它。在 XAML 窗格中，如以下代码片段中以粗体显示，将 x:Class 元素的值更改为“Suppliers.SupplierInfo”，将 Title 设置为“Supplier Information”，将 Height 设置为“362”，并将 Width 设置为“614”：

```
<Window x:Class="Suppliers.SupplierInfo"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Supplier Information" Height="362" Width="614">
    ...
</Window>
```

- 4. 在“代码和文本编辑器”窗口中显示 SupplierInfo.xaml.cs 文件。将 MainWindow 类的名称更改为 SupplierInfo，并更改构造函数的名称，如下一行所示（以粗体显示）：

```
public partial class SupplierInfo : Window
{
    public SupplierInfo()
    {
        InitializeComponent();
    }
}
```

- 5. 在“解决方案资源管理器”中，双击 SupplierInfo.xaml 文件以在“设计视图”窗口中显示它。从工具箱的“常用 WPF 控件”部分向窗体添加 ComboBox 控件和 Button 控件。（可将它们放置在窗体上的任何位置。）从工具箱的“所有 WPF 控件”部分向窗体添加 ListView 控件。

- 6. 使用“属性”窗口，将这些控件的属性设置为下表中指定的值。

