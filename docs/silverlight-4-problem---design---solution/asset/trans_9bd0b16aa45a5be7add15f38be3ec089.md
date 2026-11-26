

## 公共日记设置

在创建实际的公共日记页面之前，您的首要任务是创建一个设置页面，允许用户配置应在公共日记中共享哪些信息（如果有的话）。设计规定，用户可以选择共享其食物、锻炼和测量日志条目，以及任何上传的测量图像。用户还可以启用或禁用评论，当然，还可以启用或禁用公共日记的整体共享。

## 用户界面

设置页面的用户界面并不十分复杂。不过，在开始之前，您首先需要对 NavigationMenu 控件和 App.xaml 文件进行一些修改。菜单中目前没有公共日记的条目，因此您应先使用以下 XAML 代码将其添加到现有的 NavigationMenu 控件中：

```
<toolkit:AccordionItem Tag="#JournalSettings">
    <toolkit:AccordionItem.Header>
        <StackPanel Style="{StaticResource NavigationMenuItemHeaderPanelStyle}">
            <Image Style="{StaticResource NavigationMenuItemImageStyle}" />
            <TextBlock Text="Public Journal" Style="{StaticResource NavigationMenuItemTextStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Header>
    <toolkit:AccordionItem.Content>
        <StackPanel Style="{StaticResource NavigationMenuItemContentPanelStyle}">
            <HyperlinkButton x:Name="JournalSettingsLink" Content="Journal Settings" Tag="#JournalSettings" Style="{StaticResource NavigationMenuItemLinkStyle}" />
            <HyperlinkButton x:Name="ViewJournalLink" Content="View Journal" Tag="#ViewJournal" Style="{StaticResource NavigationMenuItemLinkStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Content>
</toolkit:AccordionItem>
```

您在现有的 Accordion 控件中已有多个 AccordionItem 条目，因此可以将新条目添加到列表中的任何位置。完成此操作后，您需要将以下条目添加到 App.xaml 中定义的 UriMapper，以便在单击 #JournalSettings AccordionItem 时，导航框架会导航到正确的 URL：

```
<uri:UriMapping Uri="JournalSettings"
    MappedUri="/Views/Journal/JournalSettings.xaml" />
```

解决了这些问题后，您现在可以创建设置页面本身了。要开始，您应在 Silverlight 项目的当前 Views 目录下创建一个名为 Journal 的新目录。接下来，只需右键单击并向新创建的 Journal 文件夹添加一个名为 JournalSettings.xaml 的新 Page 控件。创建控件后，您需要创建一个显示所有公共日记设置的用户界面。如“设计”部分所示，您将把所有设置添加到现有的 Profile 对象中。鉴于此，您可以轻松创建多个 TextBox 控件，并将它们绑定到新的公共日记 Profile 属性。清单 9-1 显示了公共日记设置用户界面所需的 XAML：

## 清单 9-1：Journal Settings.xaml

![](img/48bd489c833bd759ce4dd6ba5f9656fe_380_0.png)

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Journal_JournalSettings"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:shell="clr-namespace:Microsoft.Phone.Shell;assembly=Microsoft.Phone"
    xmlns:Controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    Title="FitnessTrackerPlus - Public Journal Settings">
    <navigation:Page.Resources>
        <Style x:Key="JournalSettingsHeaderStyle" BasedOn="{StaticResource HeaderTextStyle}" TargetType="TextBlock">
            <Setter Property="Text" Value="Public Journal Settings" />
        </Style>
        <Style x:Key="JournalSettingsTextPanelStyle" TargetType="StackPanel">
            <Setter Property="Margin" Value="10,10" />
            <Setter Property="HorizontalAlignment" Value="Center" />
            <Setter Property="MaxWidth" Value="600" />
        </Style>
        <Style x:Key="AboutTextStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
        </Style>
        <Style x:Key="JournalSettingsTextStyle" TargetType="TextBlock">
            <Setter Property="HorizontalAlignment" Value="Right" />
            <Setter Property="Margin" Value="0,10,0,0" />
            <Setter Property="Width" Value="120" />
        </Style>
        <Style x:Key="AboutTextBoxStyle" TargetType="TextBox">
            <Setter Property="HorizontalAlignment" Value="Right" />
            <Setter Property="Margin" Value="10,10,0,0" />
            <Setter Property="Width" Value="400" />
        </Style>
        <Style x:Key="JournalSettingsCheckBoxStyle" TargetType="CheckBox">
            <Setter Property="Margin" Value="0,10" />
        </Style>
        <Style x:Key="JournalSettingsButtonStyle" TargetType="Button">
            <Setter Property="HorizontalAlignment" Value="Right" />
            <Setter Property="Margin" Value="0,10" />
        </Style>
    </navigation:Page.Resources>
    <StackPanel x:Name="JournalSettingsPanel" Style="{StaticResource JournalSettingsTextPanelStyle}">
        <TextBlock Text="{StaticResource AboutTextStackPanelStyle}">
        <TextBlock Text="About Me:" Style="{StaticResource JournalSettingsTextStyle}" />
        <TextBox x:Name="AboutText" Text="{Binding Path=AboutText}" Style="{StaticResource AboutTextBoxStyle}" />
        <CheckBox x:Name="ShareJournal" Content="Share Journal:" IsChecked="{Binding Path=ShareJournal}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="ShareFoods" Content="Share Foods:"
            IsChecked="{Binding Path=ShareFoods}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="ShareExercises" Content="Share Exercises:"
            IsChecked="{Binding Path=ShareExercises}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="ShareMeasurements" Content="Share Measurements:"
            IsChecked="{Binding Path=ShareMeasurements}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="ShareImages" Content="Share Images:"
            IsChecked="{Binding Path=ShareImages}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="EnableComments" Content="Enable Comments:"
            IsChecked="{Binding Path=EnableComments}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="SaveChanges" Content="Save Changes"
            Style="{StaticResource JournalSettingsButtonStyle}" />
    </StackPanel>
</navigation:Page>
```

此代码清单非常简单明了，实际上与您在本书前面创建的 AccountSettings 控件非常相似。每个控件只是绑定到用户配置文件中的相应属性。其意图是代码隐藏文件负责在 JournalSettingsPanel 本身上设置 DataContext 属性，而所有 TextBox 和 CheckBox 控件只需继承数据。完成此操作后，您将得到一个简单且用户友好的界面，如图 9-2 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_381_0.png)

## 数据库

虽然您在本书前面创建了配置文件表，但目前只有一个名为 current_theme 的配置文件属性列。要扩展现有的 Profile 对象以处理公共日记设置，您需要添加其他列，如图 9-3 所示的数据库图所示。

您还希望确保在 user_id 字段和 users 表之间添加外键关系。这将把任何插入的评论与正确用户的公共日记关联起来。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_382_0.png)

### 图 9-3

## 数据访问

您需要对数据访问层进行更改，以匹配您刚才对数据库中配置文件表所做的更改。您已经为 Profile 对象构建了所需的 LINQ to SQL 类，但它们目前没有处理公共日记设置所需的其他属性。LINQ to SQL 稍有不足的一个方面是刷新现有 DBML 文件以反映数据库更改。没有内置机制来与数据库同步。您可以选择手动将属性添加到图中的表中，但我通常更喜欢从设计器中完全手动删除该项，然后添加一个包含数据库中更新字段的新副本，以确保万无一失。如果您对先前创建的 Users.dbml 文件执行此操作，您现在将得到如图 9-4 所示的 LINQ to SQL 类。

完成此任务后，只需重新生成 ASP.NET 项目，LINQ to SQL 代码生成器就会创建一个带有所需公共日记属性的 Profile 实体类。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_382_1.png)

### 图 9-4

## 业务逻辑

为了支持公共日记设置的存储和检索，您需要在业务逻辑层执行几项任务。“设计”部分要求您将所需属性添加到现有的 Profile 类中。您已经处理了数据库方面，但您在本书开头创建的自定义 Profile 提供程序目前不支持这些其他属性。要添加该支持，您首先要修改 ASP.NET 项目中的自定义 Profile 提供程序来处理它们。这需要修改 GetPropertyValues 和 SetPropertyValues 两个方法。以下代码显示了 GetPropertyValues 方法的更新版本，在 switch 语句中添加了对所有新公共日记设置属性的支持。

```
public override SettingsPropertyValueCollection
GetPropertyValues(SettingsContext context,
SettingsPropertyCollection properties)
{
    SettingsPropertyValueCollection valueCollection = new
        SettingsPropertyValueCollection();

    try
    {
```

