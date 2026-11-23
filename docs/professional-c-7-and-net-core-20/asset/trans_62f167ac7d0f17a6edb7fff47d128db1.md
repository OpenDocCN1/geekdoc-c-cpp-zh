

了解应用生命周期后，你已经看到为 Windows 应用编写特殊代码以考虑电池消耗的必要性。下一节将讨论应用之间的数据共享，这在手机平台上也可用。

## 共享数据

当你的应用能够与其他应用交互时，它会变得更加有用。在 Windows 10 中，应用可以使用拖放来共享数据，即使是与桌面应用程序之间也是如此。在 Windows 应用之间，还可以使用共享协议来共享数据。

使用共享协议时，一个应用（共享源）可以以多种不同的格式共享数据——例如文本、HTML、图像或自定义数据——用户可以选择接受该数据格式的应用作为共享目标。Windows 通过使用在安装时与应用注册的协议来查找支持相应数据格式的应用。

### 共享源

共享时首先要考虑的是确定以何种格式共享哪些数据。可以共享简单文本、富文本、HTML 和图像，也可以共享自定义类型。当然，所有这些类型都必须被其他应用程序（即共享目标）所知晓和使用。共享自定义类型只能与了解该类型且作为该类型共享目标的其他应用程序进行。示例应用程序以文本格式提供共享数据，并以 HTML 格式提供书籍列表。

要以 HTML 格式提供书籍信息，你需要定义一个简单的 Book 类（代码文件 SharingData/ShareSource/Models/Book.cs）：

```
public class Book
{
    public string Title { get; set; }
    public string Publisher { get; set; }
}
```

Book 对象列表由 BooksRepository 类的 GetSampleBooks 方法返回（代码文件 SharingData/ShareSource/Models/BooksRepository.cs）：

```
public class BooksRepository
{
    public IEnumerable<Book> GetSampleBooks() =>
        new List<Book>()
        {
            new Book
            {
                Title = "Professional C# 6 and .NET Core 2",
                Publisher = "Wrox Press"
            },
            new Book
            {
                Title = "Professional C# 6 and .NET Core 1.0",
                Publisher = "Wrox Press"
            }
        };
}
```

要将 Book 对象列表转换为 HTML，扩展方法 ToHtml 借助 LINQ to XML 返回一个 HTML 表（代码文件 SharingData/ShareSource/Utilities/BookExtensions.cs）：

```
public static class BookExtensions
{
    public static string ToHtml(this IEnumerable<Book> books) =>
        new XElement("table",
        new XElement("thead",
        new XElement("tr",
            new XElement("td", "Title"),
            new XElement("td", "Publisher"))),
        books.Select(b => new XElement("tr",
            new XElement("td", b.Title),
            new XElement("td", b.Publisher))).ToString();
}
```

> 注意 LINQ to XML 在附加章节 2 中介绍。

在 MainPage 中，你定义了一个 Button，用户可以通过它启动共享，以及一个 TextBox 控件供用户输入要共享的文本数据（代码文件 SharingData/ShareSource/MainPage.xaml）：

```
<RelativePanel Margin="24">
    <Button x:Name="ShareDataButton" Content="Share Data"
        Click="{x:Bind DataSharing.ShowShareUI, Mode=OneTime}" Margin="12" />
    <TextBlock Name="Feedback" RightTap="FeedbackRightTapped"
        Text="{x:Bind FeedbackText, Mode=OneWay}" Margin="12" />
    <TextBlock x:Bind SimpleText, Mode=TwoWay />
</RelativePanel>
```

在代码隐藏文件中，DataSharing 属性返回 ShareDataViewModel，其中实现了所有重要的共享功能（代码文件 SharingData/ShareSource/MainPage.xaml.cs）：

```
public ShareDataViewModel DataSharing { get; } = new ShareDataViewModel();
```

ShareDataViewModel 定义了 SimpleText 属性，该属性由 XML 文件绑定以输入要共享的简单文本。对于共享，事件处理程序方法 ShareDataRequested 被分配给 DataTransferManager 的 DataRequested 事件。当用户请求共享数据时，会触发此事件（代码文件 SharingData/ShareSource/ViewModels/ShareDataViewModel.cs）：

```
public class ShareDataViewModel
{
    public ShareDataViewModel()
    {
        DataTransferManager.GetForCurrentView().DataRequested +=
            ShareDataRequested;
    }

    public string SimpleText { get; set; } = string.Empty;
    // ...
}
```

触发事件时，会调用 OnShareDataRequested 方法。该方法将 DataTransferManager 作为第一个参数，DataRequestedEventArgs 作为第二个参数。在共享数据时，需要填充由 args.Request.Data 引用的 DataPackage。你可以使用 Title、Description 和 Thumbnail 属性向用户界面提供信息。要共享的数据必须使用 SetXxx 方法之一进行传递。示例代码共享简单文本和 HTML 代码，因此使用了 SetText 和 SetHtmlFormat 方法。HtmlFormatHelper 类有助于创建共享所需的周围 HTML 代码。书籍的 HTML 代码是使用前面所示的扩展方法 ToHtml 创建的（代码文件 SharingData/ShareSource/ViewModels/ShareDataViewModel.cs）：

```
private void ShareDataRequested(DataTransferManager sender,
    DataRequestedEventArgs args)
{
    var books = new BooksRepository().GetSampleBooks();
    Uri baseUri = new Uri("ms-appx:///");
    DataPackage package = args.Request.Data;
    package.Properties.Title = "Sample data";
    package.Properties.Description = "Sample for sharing data";
    package.Properties.Thumbnail = RandomAccessStreamReference.CreateFromUri(
        new Uri(baseUri, "Assets/Square44x44Logo.png"));
    package.SetText(SimpleText);
    package.SetHtmlFormat(HtmlFormatHelper.CreateHtmlFormat(books.ToHtml()));
}
```

如果你需要在共享操作完成时获取信息——例如，从源应用程序中删除数据——DataPackage 类会触发 OperationCompleted 和 Destroyed 事件。

> 注意 除了提供文本或 HTML 代码之外，SetBitmap、SetRtf 和 SetUri 等其他方法还可以提供其他数据格式。

> 注意 如果你需要在 ShareDataRequested 方法中使用异步方法来构建共享数据，则需要使用延迟来在数据可用时获取信息。这与本章前面所示的页面挂起机制类似。使用 DataRequestedEventArgs 类型的 Request 属性，你可以调用 GetDeferral 方法。该方法返回类型为 DataRequestedDeferral 的延迟。使用此对象，你可以在数据准备就绪时调用 Complete 方法。

最后，需要显示共享用户界面。这使用户能够选择目标应用：

```
public void ShowShareUI()
{
    DataTransferManager.ShowShareUI();
}
```

图 36-3 显示了调用 DataTransferManager 的 ShowShareUI 方法后的用户界面。根据所提供的数据格式和已安装的应用，会显示相应的应用供选择。从 Windows 10 秋季创意者更新（版本 16299）开始，你不仅能看到应用，还能看到一些联系人。当你选择一个联系人时，可以直接与该联系人共享数据，使用你们双方都用来通信的应用。

![](img/f39ef1cbdb002552be11a83e02969baf_1321_0.png)

### FIGURE 36-3

如果你选择邮件应用，将传递 HTML 信息。图 36-4 显示了该应用中接收到的数据。

![](img/f39ef1cbdb002552be11a83e02969baf_1322_0.png)

### FIGURE 36-4

注意 共享数据最初是使用 Windows 8 的魅力栏设计的。用户需要从右侧滑入才能访问共享功能。许多用户找不到此功能。在 Windows 10 中，你需要明确提供一个可见控件（例如按钮），用户可以通过它启动共享。

### 共享目标

现在让我们看看共享的接收方。如果应用程序需要从共享源接收信息，则需要将其声明为共享目标。图 36-5 显示了 Visual Studio 中的清单设计器的声明页面，你可以在其中定义共享目标。在这里，你添加共享目标声明，该声明必须至少包含一种数据格式。可能的数据格式包括文本、URI、位图、HTML、存储项或 RTF。你还可以通过添加相应的文件扩展名来指定应支持哪些文件类型。

