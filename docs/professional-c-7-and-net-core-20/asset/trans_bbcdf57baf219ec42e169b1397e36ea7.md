

## 使用共享项目

使用带有 API 契约的相同二进制文件仅适用于通用 Windows 平台。如果您需要共享代码（例如，在带有 WPF 的 Windows 桌面应用程序与 UWP 应用之间，或在 Xamarin.Forms 应用与 UWP 应用之间），则此选项不可用。当您创建无法使用相同二进制文件的这些项目类型时，可以使用 Visual Studio 2017 提供的共享项目模板。

Visual Studio 的共享项目模板创建的项目不会生成二进制文件（不构建程序集）。相反，代码在引用该共享项目的所有项目之间共享。您在引用共享项目的每个项目中编译该代码。

如下面的代码片段所示，当您创建一个类时，该类可以在引用共享项目的所有项目中使用。您甚至可以使用预处理器指令来使用特定于平台的代码。Visual Studio 2017 通用 Windows 应用模板设置了条件编译符号 `WINDOWS_UWP`，因此您可以使用此符号来编写仅针对通用 Windows 平台编译的代码。对于 WPF，您将 `WPF` 添加到 WPF 项目的条件编译符号中；对于 Xamarin，可以将 `XAMARIN` 添加到条件编译符号中。

```
public partial class Demo
{
    public int Id { get; set; }
    public string Title { get; set; }

#if WPF
    public string WPFOnly { get; set; }
#endif
#if WINDOWS_UWP
    public string WindowsAppOnly { get; set; }
#endif
#if XAMARIN
    public string XamarinAppOnly { get; set; }
#endif
}
```

使用 Visual Studio 编辑器编辑共享代码时，您可以在左上角的栏中选择项目名称，当前项目未激活的代码部分会变暗（参见图 34-6）。编辑文件时，IntelliSense 还会为相应选定的项目提供 API。

除了使用预处理器指令外，您还可以在 WPF、UWP 或 Xamarin 项目中维护类的不同部分。这是将类声明为 partial 的一个好理由。

> **注意** C# partial 关键字在第 3 章“对象和类型”中进行了说明。

当您在 WPF 项目中定义相同的类名和命名空间时，可以扩展共享类。也可以使用基类（如果共享项目未定义基类）：

```
public partial class MyBase
{
    // ...
}

public partial class Demo : MyBase
{
    public string WPFTitle => $"WPF[{Title}]";
}
```

![](img/f39ef1cbdb002552be11a83e02969baf_1233_0.png)

图 34-6

## 使用 .NET Standard 库

共享代码还有另一种选择：_.NET Standard 库_。如今，所有实际技术都可以使用 .NET Standard，因此这是一项简单的任务：只需创建一个 .NET Standard 库，即可在不同平台之间共享。您只需注意要使用的 .NET Standard 版本。示例应用程序使用的是 .NET Standard 2.0 库；它可用于面向 .NET build (6229) 的 Windows 应用、Xamarin.iOS 10.14、Xamarin.Android 8.0、Xamarin.Mac 3.8 以及 .NET Framework 4.6.1。

> **注意** 标准库是可移植类库 (PCL) 的替代品，并且使用起来要容易得多。创建 .NET Standard 库在第 19 章“库、程序集、包和 NuGet”中有详细讨论。

使用 .NET Standard 库时，每个新版本都会增加更多 API。API 永远不会被删除。创建 .NET Standard 库后，您可以在项目属性中选择应支持的标准版本（参见图 34-7）。选择后，您只能使用该版本可用的 API。

![](img/f39ef1cbdb002552be11a83e02969baf_1234_0.png)

图 34-7

使用共享项目时，您可以编写仅适用于某一平台的代码。为了将代码与其他平台区分开，您可以使用预处理器语句，仅在针对该平台编译时才编译代码。您无法在 .NET Standard 库中这样做。作为一种实际的解决方法，您可以使用共享库来定义契约代码，并在需要时使用特定于平台的库来实现这些契约。要将特定于平台的库中的代码与使用特定于平台的库的库一起使用，您可以使用依赖注入。具体操作方法是本章中更大示例的一部分，将在“视图模型”部分中介绍。

> **注意** 使用 .NET Standard 库时，可以添加对非标准 .NET 库的引用。只要您不使用所有目标平台上都不可用的 API，就没问题。一旦您使用特定于某个目标平台的 API，其他平台就会出错。您可以在使用特定 API 之前添加运行时检查以避免此问题。使用特定于平台的代码的更清晰解决方案是使用依赖注入，如示例应用程序所示。

## 示例解决方案

示例解决方案包含一个用于显示和编辑图书列表的通用 Windows 平台应用。在第 37 章中，该应用将扩展以用于 iPhone 和 Android。该解决方案使用以下项目：

- BooksApp—一个用于现代应用 UI 的 UWP 应用项目。此应用程序包含使用 XAML 代码编写的应用视图以及服务的特定于平台的实现。
- BooksLib—一个 .NET Standard 库 2.0，包含用于创建、读取和更新图书的模型、视图模型和服务，适用于所有支持 .NET Standard 2.0 的平台。
- Framework—一个 .NET Standard 库 2.0，包含对所有基于 XAML 的应用程序都有用的类。在这里，您可以找到视图模型的基类、INotifyPropertyChanged、ICommand 的实现以及其他有用功能。

应用程序的用户界面将有两个视图：一个用于显示图书列表的视图和一个用于显示图书详细信息的视图。从列表中选择一本书时，将显示详细信息。还可以添加和编辑图书。

BooksLib 和 Framework 库可以被使用 XAML 代码的多个应用程序使用——例如，UWP、WPF 和 Xamarin。Framework 库的构建方式使其可以被不同的应用程序使用，而不仅仅是用于处理图书的应用程序。特定于图书的功能在 BooksLib 中实现。示例应用程序演示了不仅在 UWP 和 Xamarin 之间共享视图模型，还在具有主/详细信息功能需求的不同应用程序之间共享视图模型。视图模型的基类在 Framework 库中实现。

## 模型

让我们开始定义模型，特别是 Book 类型。这是将在 UI 中显示和编辑的类型。为了支持数据绑定，从用户界面更新值的属性需要变更通知实现。BookId 属性仅显示而不更改，因此此属性不需要变更通知。SetProperty 方法由基类 BindableBase 定义（代码文件 BooksLib/Models/Book.cs）：

```
public class Book : BindableBase
{
    public int BookId { get; set; }

    private string _title;
    public string Title
    {
        get => _title;
        set => SetProperty(ref _title, value);
    }

    private string _publisher;
    public string Publisher
    {
        get => _publisher;
        set => SetProperty(ref _publisher, value);
    }

    public override string ToString() => Title;
}
```

## 实现变更通知

XAML 元素的对象源需要依赖属性或 INotifyPropertyChanged 才能在数据绑定中允许变更通知。对于模型类型，实现 INotifyPropertyChanged 是合理的。为了在不同项目中提供可用的实现，该实现是在 Framework 库项目的 BindableBase 类中完成的。BindableBase 类型实现了 INotifyPropertyChanged 接口。为了触发变更通知，派生的 SetProperty 实现是一个泛型方法，用于支持任何属性类型。在触发通知之前，会检查新值是否与当前值不同（代码文件 Framework/BindableBase.cs）：

```
public abstract class BindableBase: INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void OnPropertyChanged(
        [CallerMemberName] string propertyName = null) =>
        PropertyChanged?.Invoke(this,
            new PropertyChangedEventArgs(propertyName));

    protected virtual bool SetProperty<T>(ref T storage, T value,
        [CallerMemberName] string propertyName = null)
    {
        if (EqualityComparer<T>.Default.Equals(storage, value)) return false;

        storage = value;
        OnPropertyChanged(propertyName);

        return true;
    }
}
```

> **注意** 依赖属性在第 33 章中进行了说明。

## 使用存储库模式

接下来，您需要一种检索、更新和删除 Book 对象的方法。您可以使用 EF Core 从数据库读取和写入图书。虽然可以从通用 Windows 平台访问 EF Core，但这通常是后端任务，因此不在本章讨论范围内。要使后端从客户端应用程序可访问，服务器端的首选技术是 Web API。这些主题在第 26 章“Entity Framework Core”和第 32 章“Web API”中介绍。对于客户端应用程序，最好与数据存储独立。为此，定义了存储库设计模式。存储库模式是模型和数据访问层之间的中介器；它可以充当对象的内存集合。它提供了数据访问层的抽象，并允许更轻松的单元测试。

泛型接口 IQueryRepository 定义了按 ID 检索单个项目或检索项目列表的方法（代码文件 BooksLib/Services/IQueryRepository.cs）：

```
public interface IQueryRepository<T, in TKey>
    where T : class
{
    Task<T> GetItemAsync(TKey id);
    Task<IEnumerable<T>> GetItemsAsync();
}
```

