

![](img/48bd489c833bd759ce4dd6ba5f9656fe_192_0.png)

图 4-9

可在 Wrox.com 上下载

## 清单 4-9: Dashboard.xaml.cs (位于 FitnessTrackerPlus 项目中)

```
using System;
using System.Windows.Controls;
using System.Windows.Navigation;
using FitnessTrackerPlus.Web.Data;

namespace FitnessTrackerPlus.Views.Dashboard
{
    public partial class FitnessDashboard : Page
    {
        public FitnessDashboard()
        {
            InitializeComponent();
        }
    }

    #region Control Event Handlers

    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
        Announcements.LoadAnnouncements();
        FoodSummary.LoadFoodSummary();
        ExerciseSummary.LoadExerciseSummary();
        MeasurementSummary.LoadMeasurementSummary();

        UserName.Text = String.Format("Welcome {0}",
        Globals.CurrentUser.email_address);
        CurrentDate.Text = DateTime.Now.ToLongDateString();

    #endregion
    }
}
```

## 账户设置

还记得不久前我吹嘘只需少量代码就能做到这一步吗？你可能以为这会轻而易举。好吧，现在你将迎来本章的第一个真正挑战。“设计”部分要求用户能够修改现有的账户设置，例如电子邮件地址、密码、安全问题和安全答案。你可能会认为，在这里使用在用户注册时效果很好的 DataForm 控件是个完美的选择。正如老话说的——如果好得令人难以置信，那在本例中，它确实如此。

你可能认为这个功能很简单，只需获取 Globals 类中存储的 UserInformation 对象并将其传递给 DataForm。让 DataForm 完成所有工作，实现一个 UpdateUser 方法，然后就万事大吉了。不幸的是，事情并非如此简单；虽然这种方法用于更新电子邮件地址和安全问题效果很好，但当用户更新当前密码或安全答案时，一切都会付诸东流。你有任何想法知道为什么这可能不是个好主意吗？好吧，我给你一个快速提示——思考一下从 UserInformationService 检索后，UserInformation 对象中密码和安全答案的值可能是什么样子。如果你猜到这些变量的值是加密的，恭喜你——你没赢到什么，但至少我知道你上一章听讲了。由于这些值是加密的，你不能只是将 UserInformation 对象绑定到 DataForm 并像在用户注册屏幕上那样使用生成的表单；对于账户设置页面，你需要提前多做一些工作。好消息是，你仍然可以轻松使用在 UserInformation 对象上创建的验证元数据，因此客户端验证仍然可以同样轻松地工作。让我们看看这一切将如何工作。

### 用户界面

对于用户界面，你现在知道不能只使用 DataForm，当然那是最简单的解决方案。因此，你需要手动创建一个数据输入表单，提供电子邮件地址、密码、安全问题和安全答案字段。可以对电子邮件地址和安全问题使用常规 TextBox 控件，但对于密码、确认密码和安全答案字段，应使用 PasswordBox 控件。清单 4-10 显示了账户设置页面的 XAML 代码。

## 清单 4-10: AccountSettings.xaml (位于 FitnessTrackerPlus 项目中)

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Dashboard.AccountSettings"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:nav="clr-namespace:System.Windows.Controls.Navigation;assembly=System.Windows.Controls.Navigation"
    xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
    xmlns:data="clr-namespace:System.Windows.Controls.Data;assembly=System.Windows.Controls.Data.DataForm"
    xmlns:fitnesstrackerplus="clr-namespace:FitnessTrackerPlus.Controls"
    Title="FitnessTrackerPlus Account Settings">
    <navigation:Page.Resources>
    <Style x:Key="AccountSettingsHeaderStyle" BasedOn="{StaticResource HeaderTextStyle}" TargetType="TextBlock">
    <Setter Property="Text" Value="Account Settings" />
    </Style>
    <Style x:Key="AccountSettingsBorderStyle" TargetType="Border">
    <Setter Property="BorderBrush" Value="#FF000000" />
    <Setter Property="BorderThickness" Value="5" />
    <Setter Property="CornerRadius" Value="5" />
    <Setter Property="Width" Value="400" />
    <Setter Property="HorizontalAlignment" Value="Center" />
    </Style>
    <Style x:Key="AccountSettingsContainerPanelStyle" TargetType="StackPanel">
    <Setter Property="HorizontalAlignment" Value="Center" />
    </Style>
    <Style x:Key="AccountSettingsStackPanelStyle" TargetType="StackPanel">
    <Setter Property="Orientation" Value="Horizontal" />
    </Style>
    <Style x:Key="AccountSettingsTextStyle" TargetType="TextBlock">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="10, 10, 0, 0" />
    <Setter Property="Width" Value="120" />
    <Setter Property="FontWeight" Value="Bold" />
    </Style>
    <Style x:Key="AccountSettingsTextBoxStyle" TargetType="TextBox">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="10,10,0,0" />
    <Setter Property="Width" Value="200" />
    </Style>
    <Style x:Key="AccountSettingsPasswordBoxStyle" TargetType="PasswordBox">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="10,10,0,0" />
    <Setter Property="Width" Value="200" />
    </Style>
    <Style x:Key="AccountSettingsButtonStyle" TargetType="Button">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="0,10" />
    </Style>
    </navigation:Page.Resources>
```

### 清单 4-10（续）

```
<StackPanel>
    <TextBlock Style="{StaticResource AccountSettingsHeaderStyle}" />
    <Border Style="{StaticResource AccountSettingsBorderStyle}">
        <StackPanel x:Name="AccountSettingsPanel"
            Style="{StaticResource AccountSettingsContainerPanelStyle}">
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Email Address." Style="{StaticResource AccountSettingsTextBoxStyle}" />
            <TextBox x:Name="Email" Text="{Binding email_address}" Style="{StaticResource AccountSettingsTextBoxStyle}" />
            </StackPanel>
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsStackPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Password:" Style="{StaticResource AccountSettingsTextStyle}" />
            <PasswordBox x:Name="Password" Style="{StaticResource AccountSettingsPasswordBoxStyle}" />
            </StackPanel>
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsStackPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Confirm Password:" Style="{StaticResource AccountSettingsTextStyle}" />
            <PasswordBox x:Name="ConfirmPassword" Style="{StaticResource AccountSettingsPasswordBoxStyle}" />
            </StackPanel>
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsStackPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Security Question:" Style="{StaticResource AccountSettingsTextStyle}" />
            <TextBox x:Name="SecurityQuestion" Text="{Binding security_question}" Style="{StaticResource AccountSettingsTextBoxStyle}" />
            </StackPanel>
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsStackPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Security Answer:" Style="{StaticResource AccountSettingsTextStyle}" />
            <PasswordBox x:Name="SecurityAnswer" Style="{StaticResource AccountSettingsPasswordBoxStyle}" />
            </StackPanel>
            <Button Content="Save Changes" x:Name="SaveChanges" Style="{StaticResource AccountSettingsButtonStyle}" />
            </StackPanel>
        </Border>
    </StackPanel>
</navigation:Page>
```

尽管你不会使用 DataForm 控件，但仍可以在本页面上使用数据绑定。注意电子邮件和安全问题字段如何绑定到 email_address 和 security_answer。通过在父控件上设置 DataContext 属性，这两个字段上仍将有双向绑定生效。你不想绑定到密码、确认

