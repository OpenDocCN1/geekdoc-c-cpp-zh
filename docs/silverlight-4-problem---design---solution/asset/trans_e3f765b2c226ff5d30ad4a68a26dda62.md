

以下代码显示了您需要创建的 PublicJournalSettings 类：

```
[EnableClientAccess()]
public class PublicJournalSettings
{
    [Key]
    public string user_name { get; set; }
    public string about_text { get; set; }
    public int user_id { get; set; }

    public bool share_foods { get; set; }
    public bool share_exercises { get; set; }
    public bool share_measurements { get; set; }
    public bool share_images { get; set; }
    public bool enable_comments { get; set; }
}
```

代码片段 JournalService.cs

拥有用于保存公共日历属性的简单类后，您可以向 JournalService 添加一个方法，该方法返回正在查询的公共日历页面的公共日历设置。在以下代码片段中，自定义 MembershipProvider 首先用于检索 UserInformation 对象的实例，该对象仅使用从客户端传递并在从查询字符串中提取后的 user_name 参数。

```
public PublicJournalSettings GetPublicJournalSettings(string user_name)
{
    // Check the profile for the selected user and see if they have enabled
    // sharing of their public journal

    FitnessTrackerPlus.Web.Providers.MembershipProvider provider =
        MembershipProvider as FitnessTrackerPlus.Web.Providers.MembershipProvider;
    UserInformation user = provider.GetUserByUserName(user_name) as
        UserInformation;

    if (user.Profiles[0].share_journal)
    {
        return new PublicJournalSettings
        {
            user_name = user.username,
            user_id = user.id,
            share_foods = user.Profiles[0].share_foods,
            share_exercises = user.Profiles[0].share_exercises,
            share_measurements = user.Profiles[0].share_measurements,
            share_images = user.Profiles[0].share_images,
            enable_comments = user.Profiles[0].enable_comments,
            about_text = user.Profiles[0].about_text
        };
    }

    return null;
}
```

代码片段 JournalService.cs

请注意，一旦您拥有有效的 UserInformation 对象，就可以直接访问 Profiles 集合。在此示例中，由于您不为每个用户支持多个配置文件，因此只需使用集合中的第一个 Profile。如果出于某种原因用户决定根本不共享其日历，则将返回一个 null PublicJournalSettings 对象。然后，公共日历页面的代码隐藏可以在请求的公共日历没有可用设置时将用户重定向回 FitnessTrackerPlus 主页。

此 DomainService 中需要的唯一其他操作是支持检索和创建与公共日历关联的任何评论。预期是代码隐藏将首先调用 GetPublicJournalSettings 方法，此时不仅可以访问所有设置，还可以访问正在查询的公共日历的 _user_id。出于此原因，在实际检索评论时，您可以使用 user_id 而不是 user_name。以下代码显示了 GetJournalComments 方法，该方法检索与特定用户公共日历关联的所有评论，以及 InsertJournalComment，它只是简单地在数据库中创建一个新评论：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_396_0.png)

```
public IQueryable<JournalComment> GetJournalComments(int user_id)
{
    return this.Context.JournalComments.Where(e => e.user_id == user_id).OrderByDescending(e => e.entry_date);
}

public void InsertJournalComment(JournalComment journalComment)
{
    this.Context.JournalComments.InsertOnSubmit(journalComment);
}
```

代码片段 JournalService.cs

## 用户界面代码隐藏

此时，您应该已具备处理公共日历代码隐藏页面所需的一切。这里有大量工作要做，该页面可能会迅速变得非常复杂，因此在深入代码之前，让我们快速查看一下需要完成的各项工作以及应该执行的顺序：

- 为访问公共日历页面提供唯一 URL。
- 将评论 DIV 元素直接定位在关联的 Silverlight 占位符控件上方。
- 访客到达页面时加载公共日历设置。
- 确定应向访客显示哪些数据（如果有）。
- 加载并显示与日历关联的任何 HTML 评论。
- 处理日历日期选择，以便访客可以查看先前记录的条目。
- 捕获并提交访客发布的任何 HTML 评论。

此前您已为公共日历页面创建了用户界面，但目前背后没有真正的功能。您也没有实际访问该页面的方法，因此列表中的第一项工作是提供访客可用来访问公共日历页面的唯一 URL。Silverlight 导航框架为这个问题提供了完美的解决方案。通过将简单的查询字符串变量与 App.xaml 文件中设置的 URI 映射方案相结合，您可以为用户提供其公共日历页面的唯一 URL，该 URL 可以加书签并直接访问。目标是设置 http://www.fitnessrackerplus.com/#Journals/username 格式的 URL。为此，您只需将以下内容添加到 UriMapper 声明中：

```
<uri:UriMapping Uri="Journals/{username}" MappedUri="/Views/Journal/PublicJournal.xaml?user={username}" />
```

如您所见，任何以“Journals/username”结尾的 URL 都将映射到 PublicJournal.xaml 页面。映射的 URL 还包含名为 user 的查询字符串变量，其中包含要加载的公共日历页面的用户名。建立此映射后，任何给定用户的公共日历页面的完整 URL 变为 http://www.fitnessrackerplus.com/FitnessTrackerPlus.aspx#Journals/username。这仍然有点冗长，但在 Silverlight 中，URL 中仍然需要 # 字符。如果您有兴趣为用户提供更易于记忆的 URL，可以将此概念进一步扩展，添加 ASP.NET URL 重写功能，该功能采用 http://www.fitnessrackerplus.com/username 等更简单的格式。此重写功能负责将简单 URL 映射到 Silverlight 所需的 URL。由于 Silverlight 版本的 URL 可以加书签且是唯一的，因此对于 FitnessTrackerPlus 的第一个版本来说已足够。如果任何用户开始表达对更短 URL 的需求，您始终可以在未来版本中添加此额外的 ASP.NET 步骤来满足他们的需求。

在创建用户界面时，您添加了一些占位符控件，这些控件将用作在 .ASPX 页面上定位评论 DIV 元素的参考点。您应该有一个用于评论区域本身的 DIV，以及一个用于保存 AJAX 控件工具包中 Editor 控件的 DIV。在公共日历页面上，您有一个名为 CommentArea 的 Grid 控件，它将充当 CommentArea DIV 的参考点。您还有一个名为 Comment 的 TextBox 控件，它将用作 comment_editor DIV 的参考点。如果此时仅使这两个 DIV 元素可见，您会发现它们都出现在屏幕左上角的插件上方。当然，这并不特别有用，因此您需要添加一个方法，该方法负责将这些 DIV 元素的大小和位置直接调整到其占位符对应物上方。

在添加此方法之前，请考虑，该方法不仅需要在首次加载页面时调用，还需要在用户使用 ScrollViewer 控件的任何时候调用。当用户滚动时，该方法会移动占位符控件的位置，但覆盖的 DIV 元素不会自动保持同步。因此，每当页面滚动时都需要调用此方法。最佳位置是在 ScrollViewer 控件的 LayoutUpdated 事件中。此前您已将 ScrollViewer 控件添加到静态 Globals 类，因此您应该可以访问它及其事件。将事件处理程序连接到定位评论控件只需一行代码：

```
Globals.MainScroll.LayoutUpdated += (se, ev) => { PositionCommentControls(); };
```

