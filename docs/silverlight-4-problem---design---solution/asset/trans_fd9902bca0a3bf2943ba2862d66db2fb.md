

![](img/48bd489c833bd759ce4dd6ba5f9656fe_471_0.png)

图 11-14

![](img/48bd489c833bd759ce4dd6ba5f9656fe_471_1.png)

图 11-15

## 支付数据传输

此时，您已将 PayPal 配置为将用户返回到自定义返回页面，以便您知道支付流程何时完成。当访问此页面时，您应该能够创建用户帐户，但有一个小问题。您不再能访问注册页面中的任何用户注册字段值。没有这些信息，您如何创建新帐户呢？好吧，当 PayPal 将用户重定向回自动返回页面时，它会附带一个包含所有交易详细信息的查询字符串。此功能称为支付数据传输，可以在同一网站支付偏好设置页面上轻松启用。图 11-16 显示此选项已为沙箱卖家帐户启用。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_472_0.png)

图 11-16

这些交易详细信息中包含了原始支付按钮上名为 custom 的隐藏 `<input>` 标签中放置的任何值。这意味着，如果您在表单提交前将用户注册字段的值注入到 `<input>` 标签中，这些相同的值将可从 SignupComplete 页面的查询字符串中访问。要访问 `<input>` 标签，您需要添加一个 id 属性。以下代码显示了更新后的 PayPal 支付按钮代码，其中自定义 `<input>` 标签已修改为包含名为 custom_paypal_field 的 id 属性。

```html
<div id="paypal_area" style="position:absolute;top:0px;left:0px;display:none">
<form name="paypal_form"
action="https://www.sandbox.paypal.com/cgi-bin/webscr" method="post">
<input type="hidden" name="cmd" value="_s-xclick" />
<input type="hidden" name="hosted_button_id" value="YOUR BUTTON ID GOES HERE">
<input id="custom_paypal_field" type="hidden" name="custom" value="" />
<input onclick="return validateSignup();" type="image"
src="https://www.sandbox.paypal.com/en_US/i/btn/btn_subscribeCC_LG.gif" border="0"
name="submit" alt="PayPal - The safer, easier way to pay online!">
<img alt="" border="0"
src="https://www.sandbox.paypal.com/en_US/i/scr/pixel.gif" width="1" height="1" />
</form>
</div>
```

代码片段 FitnessTrackerPlus.aspx 位于 FitnessTrackerPlus_PayPal 项目中

为确保您接收到用户注册值，需要确保它们被注入到此隐藏 `<input>` 标签中。因为单击按钮时会调用 ValidateForm 方法，所以这是修改 `<input>` 标签值的绝佳位置。以下代码显示了更新后的 `ValidateForm` 方法，该方法已修改为将用户注册值的逗号分隔字符串注入到 `custom_paypal_field` 标签中。

```csharp
[ScriptMember]
public bool ValidateForm()
{
    if (UserRegistration.ValidateItem())
    {
        HtmlElement custom_input =
        HtmlPage.Document.GetElementById("custom_paypal_field");
        custom_input.SetProperty("value", String.Format("{0}, {1}, {2}, {3}",
        newUser.email_address, newUser.password, newUser.security_question,
        newUser.security_answer));
        return true;
    }
    else
    {
        MessageBox.Show("Please ensure that you have filled out all of the required fields correctly.",
        "FitnessTrackerPlus Signup", MessageBoxButton.OK);
        return false;
    }
}
```

代码片段 Signup.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

做出此更改后，当用户被重定向到 SignupComplete 页面时，所有用户注册变量现在都可从查询字符串中访问。说到这一点——现在是创建此页面的好时机。您可以在 Views 文件夹中添加一个名为 SignupComplete 的新页面。如前所述，此页面的唯一要求是让用户知道支付已完成，且支付详情将通过电子邮件发送到其帐户。不幸的是，由于此要求，您将无法像以前那样自动登录用户并将其带到仪表板页面。用户需要在继续之前能够阅读所需信息。不过，您可以向用户显示一个登录按钮，将其带到仪表板。您不需要让他们再次输入电子邮件地址和密码信息，因为这些信息可以轻松从查询字符串中提取。清单 11-2 显示了 SignupComplete 页面的 XAML 代码。

### 清单 11-2：SignupComplete.xaml

```xml
<navigation:Page x:Class="FitnessTrackerPlus.Views.SignupComplete"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:navigation="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation">
<navigation:Page.Resources>
    <Style x:Key="RegistrationCompleteStyle" TargetType="TextBlock">
        <Setter Property="FontSize" Value="16" />
        <Setter Property="Margin" Value="0,0,0,5" />
        <Setter Property="TextAlignment" Value="Center" />
        <Setter Property="Visibility" Value="Collapsed" />
    </Style>
    <Style x:Key="LoginButtonStyle" TargetType="Button">
        <Setter Property="Margin" Value="0,0,0,5" />
        <Setter Property="Visibility" Value="Collapsed" />
    </Style>
</navigation:Page.Resources>
<StackPanel>
    <TextBlock Text="Congratulations you have successfully joined FitnessTrackerPlus, please click the Login button below to proceed to your journal." Style="{StaticResource RegistrationCompleteStyle}" />
    <TextBlock Text="Your payment has been processed and details will be sent to your email account shortly." Style="{StaticResource RegistrationCompleteStyle}" />
    <TextBlock x:Name="LoginButton" Content="Login Now" Style="{StaticResource LoginButtonStyle}" />
    <TextBlock x:Name="FailureText" Text="An error occurred while creating your account, please contact support for further help." Style="{StaticResource RegistrationCompleteStyle}" />
</StackPanel>
</navigation:Page>
```

您可能已注意到，在清单 11-2 中，登录按钮和 FailureText TextBlock 控件的 Visibility 属性均设置为 Collapsed。只有在帐户创建操作无错误完成时，您才希望登录按钮可见；否则，您需要让用户知道帐户未创建，因此将改为显示 FailureText。无论如何，您仍然需要显示 PayPal 要求的文本。

在此页面的代码隐藏文件中，在使用查询字符串中的信息创建新用户帐户之前，您需要退后一步，问自己以下问题。我如何知道此页面请求及其附带的查询字符串信息确实来自 PayPal？我如何知道它是由于用户填写用户注册表单而产生的？您不能只是信任这是事实，因为没有什么能阻止黑客发现 SignupPage 的 URL，并可能使用黑客字符串变量创建新帐户。作为支付数据传输机制的一部分，PayPal 还要求您验证其在查询字符串中包含的信息。这涉及将事务 ID 和名为身份令牌的其他字段发布回 PayPal，以便它可以检查是否为有效交易。事务 ID 可作为查询字符串参数之一使用，但身份令牌实际上是 PayPal 在您启用支付数据传输功能时为您生成的硬编码值，如前面所示的图 11-16。

您需要复制此值，并将其作为私有变量存储在 SignupComplete 页面中，如以下代码所示。请记住，您的身份令牌将与示例代码不同，因此您应始终将示例代码中的 PayPal 值替换为您自己生成的值。

```csharp
private readonly string IdentityToken = "7c7d4c-rcbvb9q6injfgQd9m9Xkclw9h3tgD_PgNXTX41uWlIkF0D65$";
```

> 代码片段 SignupComplete.aspx.cs 位于 FitnessTrackerPlus.PayPal 项目中

与 PayPal 验证交易涉及一个简单的 HTTP POST 操作，但尽管从 Silverlight 客户端直接执行此操作可能很诱人，但这行不通。事实上，任何此类尝试都只会导致 SecurityException。这是因为 PayPal 未实现跨域策略文件，且 Silverlight 客户端只有在目标服务器上存在此类策略时，才能对主域外进行调用。这并不意味着无法进行验证；它只是意味着您需要从托管在 FitnessTrackerPlus.com 上的 Web 服务中发出 POST 调用。在此示例中，由于此操作与创建新用户帐户相关，您可以在 UserInformationService 类中添加一个标记有 [Invoke] 特性的新方法。我们将此方法命名为 ValidatePayPal，该方法的实现将简单地使用 HttpWebRequest 对象将所需的验证字符串发布到 PayPal。PayPal 通过检查发布的字符串来验证请求，如果指定了有效的事务 ID 和身份令牌，PayPal 将返回一条“SUCCESS”消息。以下代码显示了已添加到 UserInformationService 类的 ValidatePayPal 方法。

```csharp
[Invoke]
public bool ValidatePayPal(string validationString)
{
    HttpWebRequest request = HttpWebRequest.Create(validationString) as HttpWebRequest;
    HttpWebResponse response = request.GetResponse() as HttpWebResponse;
    if (response.StatusCode == HttpStatusCode.OK)
    {
        Stream stream = response.GetResponseStream();
        StreamReader reader = new StreamReader(stream, Encoding.GetEncoding("UTF-8"));
        string result = reader.ReadLine();
        if (result == "SUCCESS")
        return true;
    }
    return false;
}
```

> 代码片段 UserInformationService.cs 位于 FitnessTrackerPlus.PayPal 项目中

该实现非常简单，从 ASP.NET 后端轻松实现。发布字符串后，您只需读取响应的第一行。如果找到“SUCCESS”消息，则可以确信请求是合法的且交易信息有效。

现在剩下的唯一事情是实际解析查询字符串，并使用事务 ID 和身份令牌验证请求。您应该在 OnNavigatedTo 事件处理程序中执行此操作。

