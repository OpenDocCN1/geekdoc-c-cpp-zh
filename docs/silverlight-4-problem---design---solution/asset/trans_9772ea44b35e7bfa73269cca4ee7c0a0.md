

## Code snippet PublicJournal.xaml.cs

```csharp
ActivityLogGrid.Visibility = Visibility.Collapsed;
}
if (settings.share_measurements)
{
    measurementContext.LoadMeasurementLogEntry>(measurementContext.
    GetMeasurementLogEntriesQuery(settings.user_id, Calendar.SelectedDate.Value));
}
else
MeasurementLogGrid.Visibility = Visibility.Collapsed;
if (settings.share_images)
{
    measurementContext.LoadMeasurementImage>(measurementContext.
    GetMeasurementImageQuery(settings.user_id, Calendar.SelectedDate.Value),
    LoadBehavior.RefreshCurrent, (ImageLoaded) =>
    {
    if (!ImageLoaded.HasError)
    {
    BitmapImage updatedImage = null;
    MeasurementImage currentImage =
    ImageLoaded.Entities.FirstOrDefault<MeasurementImage>();
    if (currentImage != null)
    {
    #if DEBUG
    updatedImage = new BitmapImage(new
    Uri(String.Format("http://localhost:52490/UploadedImages/{0}",
    ImageLoaded.Entities.First<MeasurementImage>().UriKind.Absolute));
    #else
    updatedImage = new BitmapImage(new
    Uri(String.Format("http://fitnesstrackerplus.com/UploadedImages/{0}",
    finalFileName), UriKind.Absolute));
    #endif
    // This is necessary to ensure that Silverlight
    // refreshes the image even though the file name
    // remains the same
    updatedImage.CreateOptions =
    BitmapCreateOptions.IgnoreImageCache;
    CurrentImage.Source = updatedImage;
    }
    else
    CurrentImage.Source = new BitmapImage(new
    Uri("/Images/image_unavailable.png", UriKind.Relative));
    }, null));
    CurrentImage.Visibility = Visibility.Visible;
}
}
else
    CurrentImage.Visibility = Visibility.Collapsed;
    if (settings.enable_comments)
    {
        HtmlPage.Document.GetElementById("comment_area").
            SetStyleAttribute("display", "");
        HtmlPage.Document.GetElementById("comment_editor").
            SetStyleAttribute("display", "");
        LoadComments();
        CommentForm.Visibility = Visibility.Visible;
    }
    else
    {
        HtmlPage.Document.GetElementById("comment_area").
            SetStyleAttribute("display", "none");
        HtmlPage.Document.GetElementById("comment_editor").
            SetStyleAttribute("display", "none");
        CommentForm.Visibility = Visibility.Collapsed;
        AboutText.Text = settings.about_text;
    }
}
```

此方法中需要特别注意的一个方面是使用 `HtmlPage` 类来切换 `comment_area` 和 `comment_editor` DIV 元素的显示。此前我提到过，Silverlight 可以轻松访问承载插件的页面的 DOM。使用此功能所需的类位于 `System.Windows.Browser` 命名空间中。提供对 DOM 访问的类是 `HtmlPage` 类。在这个类中，你会发现一系列来自 Silverlight 代码隐藏页面的有用方法，可以直接操作 DOM 对象。在这种情况下，你首先需要检查该用户的公共日记页面是否启用了评论功能。如果启用，则需要使 FitnessTrackerPlus.aspx 页面上的 DIV 元素可见。在以下代码片段中，请注意如何使用 `Document` 实例的 `GetElementById` 和 `SetStyleAttribute` 方法来访问并使 `comment_area` 和 `comment_editor` DIV 元素可见。

使这两个 DIV 元素都可见后，下一项任务是加载与此公共日记关联的任何评论，并为从数据库中检索到的每条评论创建单独的 DIV 元素。在以下代码中请注意，在实际创建任何评论之前，你需要清除 `comment_area` 的 `innerHTML` 属性。这可以防止在从数据库重新加载评论时，`comment_area` DIV 中出现重复评论。

## Code snippet PublicJournal.xaml.cs

```csharp
private void LoadComments()
{
    journalContext.Load<JournalComment>(journalContext.
    GetJournalCommentsQuery(settings.user_id), LoadBehavior.RefreshCurrent,
    (CommentsLoaded) =>
    {
    if (!CommentsLoaded.HasError)
    {
        HtmlPage.Document.GetElementById("comment_area").
        SetProperty("innerHTML", "");
    }
    foreach (JournalComment comment in CommentsLoaded.Entities)
        CreateComment(comment);
    }, null);
}
```

为评论创建每个单独的 DIV 元素再次需要 HtmlPage 类。设计要求每条评论由三个独立的 DIV 元素组成——一个用于标题，一个用于评论文本，一个用于页脚。标题 div 基本上是以超链接形式发布评论的访问者姓名。该超链接会在新浏览器窗口中打开评论表单中发布的网站。由于网站字段被视为可选，如果网站字段为空，则必须提供一个无功能的链接。下一个 DIV 元素包含发布到数据库的实际 HTML。作为安全预防措施，在发布 HTML 时，你使用了 `HttpUtility.Encode` 方法对原始 HTML 进行了编码。你还将 Editor 控件设置为禁用 JavaScript 代码的发布，因此在这方面应该没问题。不过，在将内容设置到 `comment_text` DIV 之前，你需要使用 `HttpUtility.Decode` 方法。以下代码展示了 `CreateComment` 方法的完整实现，该方法将每组评论 DIV 元素追加到主 `comment_area`：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_404_0.png)

## Code snippet PublicJournal.xaml.cs

```csharp
private void CreateComment(JournalComment comment)
{
    string headerText = "";
    StringBuilder builder = new StringBuilder();
    if (String.IsNullOrEmpty(comment.website))
        headerText = String.Format("Posted By: <a href=\"#\">{0}</a>",
        comment_name);
    else
    {
        if (comment.website.IndexOf("http://") == 0)
            headerText = String.Format("Posted By: <a href=\"{0}\" target=\"_blank\">{1}</a>", comment.website, comment_name);
        else
            headerText = String.Format("Posted By: <a href=\"http://{0}\" target=\"_blank\">{1}</a>", comment.website, comment_name);
    }
    HtmlElement headerDiv = HtmlPage.Document.CreateElement("div");
    HtmlElement commentDiv = HtmlPage.Document.CreateElement("div");
    HtmlElement footerDiv = HtmlPage.Document.CreateElement("div");
    headerDiv.CssClass = "comment_header";
    commentDiv.CssClass = "comment_text";
    footerDiv.CssClass = "comment_footer";
    headerDiv.SetProperty("innerHTML", headerText);
    commentDiv.SetProperty("innerHTML", HttpUtility.HtmlDecode(comment.comment));
    footerDiv.SetProperty("innerHTML", String.Format("Posted on {0}",
        comment.entry_date.ToShortDateString()));
    HtmlElement comment_area = HtmlPage.Document.GetElementById("comment_area");
    comment_area.AppendChild(headerDiv);
    comment_area.AppendChild(commentDiv);
    comment_area.AppendChild(footerDiv);
    CommentArea.Width = Convert.ToInt32(HtmlPage.Document.GetElementById("comment_area").
        GetProperty("offsetWidth"));
    CommentArea.Height = Convert.ToInt32(HtmlPage.Document.GetElementById("comment_area").
        GetProperty("offsetHeight"));
}
```

## Code snippet PublicJournal.aspx.cs

在方法末尾，请注意 Silverlight CommentArea Grid 控件如何调整其自身的宽度和高度属性，以匹配 `comment_area` DIV 元素的总大小。这是通过检索 `offsetWidth` 和 `offsetHeight` 属性来实现的。你调整 CommentArea Grid 控件的大小，因为尽管 `comment_area` DIV 元素会随着追加到其中的每个子元素而增长，但 Silverlight 插件的大小将保持不变。DOM 中 DIV 元素大小的变化不会自动增加 Silverlight 页面的大小。这对于少量评论有效，但很快评论就会流出页面，访问者无法看到它们。不要忘记，尽管评论看起来是嵌入在 Silverlight 页面中的，但它们实际上只是叠加在插件之上，不会影响 Silverlight 页面本身的大小。通过随着 DIV 元素本身一起增长 CommentArea Grid 的大小，你确保 Silverlight 页面的总大小继续增长，并且父级 ScrollViewer 控件会扩展以包含所有可用评论。

本章的最后一项任务是将 HTML 评论保存到数据库。评论输入表单要求访问者至少提供姓名和消息。访问者还可以输入可选的网站（如果愿意）。通过使用基于 AJAX 的 Editor 控件，访问者可以轻松创建基于 HTML 的评论。当用户单击 Submit 按钮时，你首先会创建一个新的 `JournalComment` 对象，并设置 `name`、`website`、`user_id` 和 `entry_date` 字段。然后，你需要从 Editor 控件中获取 HTML 数据。

为此，你需要在主 FitnessTrackerPlus.aspx 页面上调用一些 JavaScript。Editor 控件的好处在于，你可以通过 JavaScript 使用一些客户端

