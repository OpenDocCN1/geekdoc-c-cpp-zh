
ASP.NET AJAX 中可用的函数。从 JavaScript 访问标准 ASP.NET 控件一直很麻烦，通常需要在代码隐藏中使用服务器控件的 ClientID 属性动态注册客户端脚本。从一开始，AJAX Control Toolkit 控件就是以客户端编程为目标开发的，因此无需诉诸服务器端脚本注入，你可以直接使用 $find 方法从 JavaScript 访问 Toolkit 中的任何控件。在这种情况下，你需要在主页面上编写几个 JavaScript 方法，一个用于清除 Editor 控件，另一个用于获取在控件中输入的 HTML。以下代码应放在 FitnessTrackerPlus.aspx 页面的顶部：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_406_0.png)

```
<head runat="server">
    <title>FitnessTrackerPlus</title>
    <script language="javascript" type="text/javascript">
        function setEditorContent(content) {
            $find('CommentEditor').set_content(content);
        }
        function getEditorContent() {
            return $find('CommentEditor').get_content();
        }
    </script>
</head>
```

## 代码片段 FitnessTrackerPlus.aspx

如你所见，Editor 控件提供名为 set 和 get_content 的客户端方法，你可以使用它们来访问控件的原始 HTML 内容。从 Silverlight 调用这些方法就像使用 HtmlPage.Window.Invoke 方法一样简单，该方法允许你调用 Silverlight 插件所在页面上存在的任何 JavaScript 方法。在以下 Submit 处理程序的代码中，将调用 getEditorContent 方法，并在将结果发送到数据库之前使用 HtmlEncoder 辅助方法对其进行 HTML 编码。虽然已设置 Editor 控件的 NoScript 选项，但 HTML 编码只是增加了一层安全性。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_406_1.png)

```
private void Submit_Click(object sender, RoutedEventArgs e)
{
    JournalComment comment = new JournalComment();
    comment.name = Name.Text;
    comment.website = Website.Text;
    comment.comment = HttpUtility.HtmlEncode(HtmlPage.Window.
        Invoke("getEditorContent", null) as string);
    comment.user_id = settings.user_id;
    comment.entry_date = DateTime.Now;
    journalContext.JournalComments.Add(comment);
    journalContext.SubmitChanges((CommentSubmitted) =>
    {
        if (CommentSubmitted.HasError)
        {
            LoadComments();
        }
        Name.Text = "";
        Website.Text = "";
        HtmlPage.Window.Invoke("setEditorContent", "");
    }, null);
}
```

*代码片段 PublicJournal.xaml.cs*

## 摘要

本章内容涵盖了方方面面。你学习了如何通过为用户提供其健身日记的公开版本，向 FitnessTrackerPlus 添加一些基本的社交网络组件。得益于导航框架，用户可以使用直接指向公开日记页面的固定 URL 与他人共享其面向公众的日记。你还应该很好地了解如何将 HTML 元素集成到自己的 Silverlight 应用程序中，尽管目前没有原生 HTML 支持。正如你所见，你可以轻松利用此 HTML 覆盖技巧来使用来自 ASP.NET 或其他 AJAX 库的现有 AJAX 服务器端控件。请记住，当将插件的 Windowless 模式设置为 true 时，你会遭受性能损失。将 HTML 集成到自己的 Silverlight 应用程序时，必须权衡 HTML 集成的好处与 Windowless 模式可能带来的性能损失。

延续社交网络主题，下一章将指导你如何与流行的社交网络站点 MySpace 进行集成。这样做，你将为用户提供另一种共享健身信息的选择。如果他们目前不属于像 MySpace 这样的现有社交网络，他们可以使用你刚刚创建的公开日记功能。或者，如果他们更愿意在已经投入时间的社交网络站点上共享健身数据，你也会给他们提供这样做的选项。

## 社交网络

## 使用 Silverlight 开发 MySpace 应用程序

本章介绍了如何将 FitnessTrackerPlus 的数据与流行的社交网络站点 MySpace 集成。FitnessTrackerPlus 的用户目前可以通过你刚刚完成的公开日记页面与他人共享其健身进度。但是，在某些情况下，这些用户已经在另一个社交网络站点上进行了投资。这些用户可能希望只是在另一个现有的社交网络站点上共享他们的健身日记，而不是将朋友和家人送到另一个 URL。目前互联网上有许多不同的社交网络站点，为本书支持每一个站点都不切实际。相反，我将重点介绍可以说是最大的社交网络站点之一——MySpace。尽管本章不可能对整个 MySpace 开发者 API 和 OpenSocial 平台进行彻底的考察，但你将能够逐步了解如何在 Silverlight 中开发 MySpace 应用程序，并在本章结束时为 FitnessTrackerPlus 的用户提供另一种与朋友、家人以及互联网上任何其他人共享其健身进度的选项。

## 问题

上一章创建的公开日记页面为 FitnessTrackerPlus 的用户提供了一个绝佳工具，以便获得他人对其个人健身进度的反馈。它为网站提供了一种类似社交网络的元素，真正鼓励用户与他人在线共享他们的食物、锻炼和测量日志。当然，在当今时代，你不能假设用户一定会抓住机会保持又一个社交网络页面的更新。对于这部分用户，公开日记页面是另一个需要与朋友和家人共享的链接，如果他们想跟上该特定用户的动态的话。这些用户很可能已经在 MySpace、Facebook 或 Twitter 等大型社交网络站点上的一个或所有站点上拥有账户和共享信息。为了让每个人都满意，你应该提供某种与这些站点的集成，允许用户将通常会在其公开日记页面上共享的信息发布到他们选择的社交网络站点。因为 MySpace、Facebook 和 Twitter 拥有如此庞大的用户基础，你会希望在 FitnessTrackerPlus 的第一个版本中专注于与这三个站点中的至少一个进行集成。

在决定支持哪个社交网络站点时，你必须考虑几件事。首先，你需要确定你的集成目标是什么。这些社交网络站点中的大多数都提供某种 API，允许你作为开发者检索成员个人资料信息、好友详细信息和其他项目。在 FitnessTrackerPlus 的例子中，你实际上只是试图模仿公开日记页面上可用的一些行为，以便 FitnessTrackerPlus 的用户有另一种共享其信息的选项。在这种情况下，你可能实际上不需要朋友、视频、状态等信息。你实际上只希望将食物、锻炼和测量日志嵌入到个人资料页面中。这个集成目标应该会让你倾向于选择 Facebook 或 MySpace 这样的站点，而不是 Twitter，因为你可能有大量信息要共享，而 Twitter 限制一定数量的字符。

为这个第一个版本的 Silverlight 做社交网络选择时需要考虑的另一件事是，因为你正在使用 Silverlight，所以你选择的社交网络站点理想情况下应将 Silverlight 支持作为其标准 API 产品的一部分。与支持 Silverlight 的站点集成会容易得多，因为你不一定需要诉诸各种 JavaScript 和 HTML DOM Bridge 技巧来实现此功能。这并不是说应该避免这些事情，只是说如果你能找到一个将这些操作封装为更易于使用的托管代码的 API，你的工作就会轻松得多。

## 设计

本章的“设计”部分从头到尾介绍了如何创建一个将与社交网络站点 MySpace 完全集成的 Silverlight 应用程序。如“问题”部分所述，此功能的目标之一是选择一个在其标准 API 产品中提供对基于 Silverlight 的解决方案支持的社交网络站点。MySpace 已经宣布并提供了一个 Silverlight SDK，使与其 OpenSocial 平台的集成变得轻而易举。凭借 MySpace 应用程序中的官方 Silverlight 支持，选择 MySpace 作为 FitnessTrackerPlus 初始版本的平台是合理的。

## MySpace

曾几何时，MySpace 毫无疑问是 Web 上最大的社交网络站点。它在 Facebook、Twitter 或任何其他主要网站之前突然崭露头角。MySpace 对乐队来说变得非常有用，乐队利用该网站传播音乐片段、新闻和巡演日期。它基本上消灭了单个乐队网站的概念。MySpace 在年轻的互联网人群中继续增长受欢迎程度，很快似乎每个人都有一个要共享的 MySpace 页面。在位居榜首几年后，MySpace 遇到了一些成长的阵痛，但被以超过 5 亿美元的价格收购并非其中之一。MySpace 必须迅速处理的问题之一是迅速涌现的竞争站点。当然，也许最大的竞争对手是 Facebook，仅仅几年内，Facebook 就超越 MySpace 成为领先的社交网络站点。
