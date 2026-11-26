

## 用户界面

对于网站公告控件的用户界面，您需要使用自定义的 ListBox 控件。自定义 ListBox 控件涉及重写 ItemsPanel 和 ItemContainerStyle。ItemsPanel 将由垂直方向的 StackPanel 组成。这将是保存所有 ListBox 项的主容器。ItemContainerStyle 将由水平 StackPanel 组成，其中包含用于公告日期的 TextBlock 和包含公告标题文本的 HyperlinkButton。清单 4-13 显示了 Announcements 控件所需的 XAML 代码。

```
LISTING 4-13: Announcements.xaml (located in the FitnessTrackerPlus project)

<UserControl x:Class="FitnessTrackerPlus.Views.Dashboard.Announcements"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
    xmlns:converters="clr-namespace:FitnessTrackerPlus.Converters"
    <UserControl.Resources>
        <converters:AnnouncementDateConverter
        x:Key="AnnouncementDateConverter" />
        <Style x:Key="AnnouncementDateStyle" TargetType="TextBlock">
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="AnnouncementLinkStyle" TargetType="HyperlinkButton">
            <Setter Property="VerticalAlignment" Value="Top" />
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="AnnouncementListStyle" TargetType="ListBox">
            <Setter Property="BorderThickness" Value="0" />
            <Setter Property="Background" Value="Transparent" />
            <Setter Property="Margin" Value="10,0,0,0" />
            <Setter Property="MinHeight" Value="150" />
            <Setter Property="ScrollViewer.HorizontalScrollBarVisibility"
                Value="Hidden" />
        </Style>
        <Style x:Key="AnnouncementHeaderTextStyle" BasedOn="{StaticResource
        SummaryHeaderTextStyle}" TargetType="TextBlock">
            <Setter Property="Text" Value="Announcements" />
        </Style>
        <Style x:Key="AnnouncementListItemsPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Vertical" />
        </Style>
        <Style x:Key="AnnouncementListItemPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
        </Style>
    </UserControl.Resources>
    <Border Style="{StaticResource SummaryBorderStyle}">
        <StackPanel Style="{StaticResource SummaryStackPanelStyle}">
            <Border Style="{StaticResource SummaryHeaderBorderStyle}">
                <TextBlock Style="{StaticResource
                    AnnouncementHeaderTextStyle}" />
            </Border>
            <ListBox x:Name="AnnouncementsList" Style="{StaticResource
                AnnouncementListStyle}">
                <ListBox.ItemsPanel>
                <ItemsPanelTemplate>
                <StackPanel Style="{StaticResource
                AnnouncementListItemsPanelStyle}" />
                </ItemsPanelTemplate>
                </ListBox.ItemsPanel>
                <ListBox.ItemContainerStyle>
                <Style TargetType="ListBoxItem">
                <Setter Property="Template">
                <Setter.Value>
                <ControlTemplate TargetType="ListBoxItem">
                <StackPanel>
                <ContentPresenter TargetType="ListBoxItem"/>
                </StackPanel>
                </ControlTemplate>
                </Setter.Value>
                </Setter>
                </Style>
                </ListBox.ItemContainerStyle>
                Style="{StaticResource AnnouncementListItemPanelStyle}" />
                Style="{StaticResource AnnouncementDateStyle}" Text="{Binding
                Path=created_date,
                StringFormat="MM-dd-yy" />
                Style="{StaticResource AnnouncementLinkStyle}" Content="{Binding Path=title}"
                Click="Announcement_Click" />
                </StackPanel>
                </ControlTemplate>
                </Setter.Value>
                </Setter>
                </Style>
                </ListBox.ItemContainerStyle>
            </ListBox>
        </Border>
    </Border>
</UserControl>
```

通常情况下，我几乎总是倾向于在代码隐藏文件中挂钩事件处理程序。我不喜欢在 XAML 中放置事件处理程序声明；我坚定地站在认为设计元素应仅位于 XAML 文件中的阵营。然而，在 ListBox 的 ItemContainerStyle 中，您被迫打破这一规则，直接在 XAML 文件中为 HyperlinkButton 挂钩事件处理程序。代码中另一个需要注意的元素是其在 TextBlock 控件上使用新的 StringFormat 属性。此新属性已添加到 Silverlight 4 中，以取代仅为格式化数据绑定控件中需要显示的文本而创建特殊转换器类的繁琐做法。例如，在前面的 XAML 代码中，您希望显示公告日期的短日期格式。在早期版本的 Silverlight 中，这将要求您创建一个新类来实现 IValueConverter 接口，仅为了格式化日期。现在，您只需使用 StringFormat 属性即可完成同样的事情，但要容易得多。

## 数据库

对于网站公告功能，您需要根据设计创建一个新的数据库表。数据库中不会与其他表有关系，因此这是一个相当简单的表设计。图 4-12 显示了您需要生成的公告表的数据库图。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_210_0.png)

## 数据访问

对于数据访问，您需要向项目添加一个新的 LINQ to SQL 类文件。接下来，在创建类时必须选择公告表，然后将文件命名为 Announcements.dbml。您需要拖过的唯一表是公告表。再次，LINQ to SQL 完成了大部分工作。为遵循本项目一直遵循的 LINQ to SQL 命名约定，您还需要将类重命名为 Announcement。图 4-13 显示了 LINQ to SQL 类设计。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_210_1.png)

## 业务逻辑

网站公告功能需要一些额外的业务逻辑，以便为 Silverlight 客户端提供检索网站公告的功能。为此，您需要向项目添加一个新的域服务并将其命名为 AnnouncementService。在服务创建向导中（如图 4-14 所示），请务必选择 AnnouncementsDataContext，并选择“启用客户端访问”和“为元数据生成关联类”选项。本章您不会编辑公告元数据，但启用此选项后，您就不必担心稍后再返回添加该功能。目前，您可以通过使用 SQL Server Express Management Studio 向公告表添加条目来手动创建网站公告。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_210_2.png)

向导创建 AnnouncementService 后，目前您只需修改 GetAnnouncements 方法。如以下代码所示，该方法已修改为仅返回 created_date 在过去 30 天内的公告。

```
public IQueryable<Announcement> GetAnnouncements()
{
    // Only return announcements from the last thirty days
    return this.Context.Announcements.Where(e => e.created_date.Date <=
    DateTime.Now.Date && e.created_date.Date >= DateTime.Now.Date.Subtract(new
    TimeSpan(30, 0, 0, 0)));
}
```

## 用户界面代码隐藏

代码隐藏文件中首先要处理的是使用公告加载自定义 ListBox。这应在页面的 Loaded 事件处理程序中完成，方法是使用 AnnouncementContext 对象。请记住，从 AnnouncementContext 加载数据是一个异步过程，因此您应在实际进行加载数据的调用之前设置 Loaded 事件处理程序，如以下代码所示。

```
Loaded += (s, e) =>
{
    AnnouncementsList.ItemsSource = context.Announcements;
    LoadOperation<Announcement> operation =
        context.Load<Announcement>(context.GetAnnouncementsQuery()));
};
```

位于 FitnessTrackerPlus 项目中的代码片段 Announcements.xaml.cs

接下来，您需要处理公告的显示。您希望发生的情况是：当包含公告标题的 HyperlinkButton 被单击时，将创建并显示一个新的 ChildWindow 控件，其 Content 属性设置为公告对象的 content 属性。

ChildWindow 控件具有一个可接受任何对象的 Title 属性，因此您不必局限于通用文本属性。您希望公告标题突出显示，因此可以创建一个新的 TextBlock，并在显示公告标题时将 Title 属性设置为使用该 TextBlock。在以下代码中，Announcement 对象是从被单击的 HyperlinkButton 的 DataContext 属性中提取的。接下来，创建一个 TextBlock 控件并将其格式化为包含实际的 Announcement 内容。最后，将 ChildWindow 控件的 Content 属性设置为该 TextBlock，并调用 Show 方法以实际显示模态 ChildWindow。ChildWindow 控件包含其自身的 Close 图标，因此当用户读完公告后，您无需添加任何代码来处理关闭窗口。

```
private void Announcement_Click(object sender, RoutedEventArgs e)
{
    Announcement announcement = ((sender as HyperlinkButton).DataContext) as
        Announcement;

    ChildWindow window = new ChildWindow();
    TextBlock announcementText = new TextBlock();

    if (announcement != null)
    {
        announcementText.MaxWidth = 400;
        announcementText.TextWrapping = TextWrapping.Wrap;
        announcementText.Text = announcement.Content;
        announcementText.Margin = new Thickness(0, 10, 0, 10);

        TextBlock title = new TextBlock();
        title.FontWeight = FontWeights.Bold;
}
```

