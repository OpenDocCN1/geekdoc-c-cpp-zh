

SignupComplete 页面。在以下代码中，事务 ID 以及所有用户帐户详细信息均从查询字符串中提取，并使用适当信息调用 ValidatePayPal 方法。如果请求成功验证，则创建用户帐户。当帐户创建步骤完成后，将调用 CreateUserCallback 方法，只要此步骤中未发生错误，就会显示“登录”按钮；否则，将显示失败消息。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_476_0.png)

```csharp
private UserInformationContext context = new UserInformationContext();
private UserInformation newUser = new UserInformation();
private readonly string identityToken = "* YOUR IDENTITY TOKEN GOES HERE*";

protected override void OnNavigatedTo(NavigationEventArgs e)
{
    if (NavigationContext.QueryString.Count > 0)
    {
        // Custom user registration fields are in the cm query string variable
        string userData = NavigationContext.QueryString["cm"];
        string[] values = userData.Split(',');

        // Save the user information values
        newUser.email_address = values[0];
        newUser.password = values[1];
        newUser.security_question = values[2];
        newUser.security_answer = values[3];

        // Validate that the request came from Paypal and is valid
        // Transaction id is in the tx query string variable
        string validatePayPal =
        String.Format("https://www.sandbox.paypal.com/cgi-bin/webscr?tx=0&at=1&cmd=_notify-synch", NavigationContext.QueryString["tx"], identityToken);

        context.ValidatePayPal(validatePayPal, (ValidateComplete) =>
        {
            if (ValidateComplete.HasError)
            {
                if (ValidateComplete.Value)
                {
                    context.CreateUser(newUser.email_address,
                    newUser.password, newUser.email_address, newUser.security_question,
                    newUser.security_answer, CreateUserCallback, newUser);
                }
                else
                {
                    FailureText.Visibility = Visibility.Visible;
                    Login.Visibility = Visibility.Collapsed;
                }
            }
            else
            {
                FailureText.Visibility = Visibility.Visible;
                Login.Visibility = Visibility.Collapsed;
            }
        });
    }
}
} }, null);
}
private void CreateUserCallback(InvokeOperation<UserInformation> result)
{
    if (!result.HasError)
    {
        FailureText.Visibility = Visibility.Collapsed;
        Login.Visibility = Visibility.Visible;
    }
    else
    {
        FailureText.Visibility = Visibility.Visible;
        Login.Visibility = Visibility.Collapsed;
    }
}
```

代码片段 SignupComplete.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

此过程所需的最后一步是处理“登录”单击事件并自动将用户登录到网站。请记住，您之前已对 MainPage 代码隐藏文件进行了修改，以侦听 SignupComplete 事件。现在，您需要将原始 Signup 页面中的 SignupComplete 事件代码移动到 SignupComplete 页面。执行此操作后，当单击“登录”按钮时，您需要触发该事件。在以下代码中，这是在 SignupComplete 类的 Loaded 事件中处理的。

```csharp
public SignupComplete()
{
    InitializeComponent();
    Loaded += (s, e) =>
    {
        Login.Click += (se, ev) =>
        {
            if (SignupCompleted != null)
            SignupCompleted(this, new SignupEventArgs(newUser));
        };
    };
}
```

代码片段 SignupComplete.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

最后，您需要修改 MainSiteFrame_Navigated 事件处理程序，将 NavigationEventArgs 变量强制转换为 SignupComplete 类的实例，而不是 Signup 页面类。以下代码显示了此最终修改。

```csharp
private void MainSiteFrame_Navigated(object sender, NavigationEventArgs e)
{
    if (e.Uri.OriginalString.Contains("SignupComplete"))
    {
        FitnessTrackerPlus.Views.SignupComplete signupComplete = e.Content as
FitnessTrackerPlus.Views.SignupComplete;

signupComplete.SignupCompleted += (s, ev) =>
{
    WebContext.Current.Authentication.Login(new
    LoginParameters(ev.NewUser.email_address, ev.NewUser.password),
    (LoginCompleteCallback) =>
    {
        GetUserInformation();
    }, null);
});
}
```

代码片段 MainPage.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

将所有这些内容整合在一起后，您应该能够运行应用程序并使用 PayPal 沙箱帐户创建新用户。要真正测试此功能，您必须将解决方案部署到实时服务器，因为 PayPal 自动返回和支付数据传输功能无法针对本地 Visual Studio Web 服务器工作。虽然 FitnessTrackerPlus 部署的内容留待下一章介绍，但让我们假设您已部署它，并逐步了解用户注册流程。

- 1. 导航到图 11-17 显示的新 Signup 页面。请注意，新的 PayPal 订阅按钮正在显示。
- 2. 通过跳过几个必填字段并单击 Subscribe 按钮来测试验证。提交不会被重定向到 PayPal 支付页面，而是被取消，您将看到类似图 11-18 所示的验证错误。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_478_0.png)

## 图 11-17

![](img/48bd489c833bd759ce4dd6ba5f9656fe_479_0.png)

## 图 11-18

- 3. 在所有必填字段中输入信息并单击 PayPal 按钮。您将被重定向到图 11-19 所示的 PayPal 支付页面。
- 4. 使用您之前创建的买方测试帐户登录 PayPal 沙箱帐户。但是，在此之前，请确保您已使用主沙箱登录名登录到沙箱网站；否则，测试买方和卖方帐户登录将不可用。只有在使用主凭据登录到沙箱网站后，这些登录才处于活动状态。随后，您将看到图 11-20 所示的支付审核页面。
- 5. 单击 Pay 按钮。随后，您将被重定向回 FitnessTrackerPlus SignupComplete 页面，并看到图 11-21 所示的 SignupComplete 页面。
- 6. 单击 Login 按钮。您将被带到仪表板页面。

## Nick Lercenski's Test Store

### 输入付款信息

PayPal 为您的商家 Nick Lercenski's Test Store 安全处理付款。要继续，请输入以下所需信息。[了解有关 PayPal 的更多信息]

| 订阅对象 | 条款 | 金额 |
| :--- | :--- | :--- |
| FitnessTracker 订阅 | 每月 $9.98 美元 | $9.98 美元 |

PayPal 结账
使用 PayPal 快速付款。免费且私密：商家永远不会看到您的财务信息。
电子邮件：buyer_1256661133_per...
密码：*******
[忘记您的密码或电子邮件？]
没有 PayPal 帐户？使用您的信用卡或银行帐户（如可用）。
[登录]

## 图 11-19

## Nick Lercenski's Test Store

### 审核您的付款

| 订阅对象 | 条款 | 金额 |
| :--- | :--- | :--- |
| FitnessTracker 订阅 | 按月服务。随时可取消。生效日期 2008 年 10 月 8 日 | $9.98 美元 |

查看以下信息。如果需要更改帐户详细信息，请单击编辑账单信息以了解有关您的政策和付款方式的更多信息。

#### 账单信息

名：Nick
姓：Lercenski's Test Store
电子邮件地址：buyer_1256661133_per...

#### 付款方式

即时转账 - 来自 Chase Checkcard 银行账户...1956 的 $0.00 美元
添加银行账户以使用即时转账。
信用卡 - 使用信用卡付款。如果您使用信用卡，则授权 PayPal 扣除上述金额。
如果您现在不想付款，请关闭此浏览器窗口。
[支付] [取消]

## 图 11-20

