

```
<StackPanel Style="{StaticResource CalendarPanelStyle}">
    <toolkit:GlobalCalendar x:Name="Calendar" Style="{StaticResource CalendarStyle}"/>
    <toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
        <fitnesstrackerplus_calendar:ValidFoodLogDateSelector>
            <fitnesstrackerplus_calendar:ValidFoodLogDateSelector.ValidLogDateStyle>
                <Style BasedOn="{StaticResource BasicDayButtonStyle}"
                       TargetType="toolkit_primitives:GlobalCalendarDayButton">
                    <Setter Property="Background"
                            Value="#FFFFFF9999" />
                </Style>
            </fitnesstrackerplus_calendar:ValidFoodLogDateSelector.ValidLogDateStyle>
            <fitnesstrackerplus_calendar:ValidFoodLogDateSelector.InvalidLogDateStyle>
                <Style BasedOn="{StaticResource BasicDayButtonStyle}"
                       TargetType="toolkit_primitives:GlobalCalendarDayButton">
                    <Setter Property="Background"
                            Value="#FFFFFFFF" />
                </Style>
            </fitnesstrackerplus_calendar:ValidFoodLogDateSelector.InvalidLogDateStyle>
        </fitnesstrackerplus_calendar:ValidFoodLogDateSelector>
    </toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
    <Grid x:Name="AdArea" Style="{StaticResource AdAreaStyle}" />
</StackPanel>
```

代码片段 LogFood.xaml 位于 FitnessTrackerPlus_AdSense 项目中

- 3. 你需要确保当用户导航到页面时 google_ads DIV 元素可见，当用户离开页面时再次隐藏。以下代码重写了 OnNavigatedTo 和 OnNavigatedFrom 方法，利用 HtmlPage 对象访问 DIV 元素。与公共日记页实现类似，显示样式属性通过 SetStyleAttribute 方法进行切换。

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    LoadFoodLog();
    // Display any advertisements
    HtmlElement ads = HtmlPage.Document.GetElementById("google_ads");
    ads.SetStyleAttribute("display", "");
}
protected override void OnNavigatedFrom(NavigationEventArgs e)
{
    base.OnNavigatedFrom(e);
    // Hide any advertisements
    HtmlElement ads = HtmlPage.Document.GetElementById("google_ads");
    ads.SetStyleAttribute("display", "none");
}
```

代码片段 FoodLog.xaml.cs 位于 FitnessTrackerPlus_AdSense 项目中

- 4. 添加一个方法来处理广告的定位，使其覆盖在占位符 Grid 控件之上。以下代码展示了 PositionAds 方法，该方法使用你之前使用过的相同技术，以确保 HTML 注释被定位到正确的位置。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_456_0.png)

```
private void PositionAds()
{
    if (ActualHeight > 0 && ActualWidth > 0)
    {
        UIElement root = Application.Current.RootVisual as UIElement;
        GeneralTransform gt = AdArea.TransformToVisual(root);
        Point pos = gt.Transform(new Point(0, 0));
        HtmlElement ads = HtmlPage.Document.GetElementById("google_ads");
        ads.SetStyleAttribute("top", pos.Y.ToString() + "px");
        ads.SetStyleAttribute("left", pos.X.ToString() + "px");
        ads.SetStyleAttribute("width",
            AdArea.ActualWidth.ToString() + "px");
        ads.SetStyleAttribute("height",
            AdArea.ActualHeight.ToString() + "px");
    }
}
```

代码片段 FoodLog.xaml.cs 位于 FitnessTrackerPlus_AdSense 项目中

- 5. 确保在使用 ScrollViewer 控件时广告始终定位正确。你可以通过在 ScrollViewer 触发 LayoutUpdated 事件时调用 PositionAds 方法来实现这一点。你可以在页面的 Loaded 事件中使用以下代码行来做到这一点。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_456_1.png)

```
Globals.MainScroll.LayoutUpdated += (se, ev) => { PositionAds(); };
```

代码片段 FoodLog.xaml.cs 位于 FitnessTrackerPlus_AdSense 项目中

- 6. 由于你显示的是一个相当长的广告横幅，你可能希望确保 DockPanel 控件的 MinHeight 属性设置为足够大的值，以保证整个广告在页面上可见；如果用户尚未向日志中添加任何食物，广告会截断屏幕，因为它是一个 HTML DIV 元素，而不属于 Silverlight 插件的一部分。

完成所有这些步骤后，你应该能够轻松地将类似代码应用到运动和测量日志页面，以确保当用户导航到这些页面时也会显示 Google 广告。此时，运行应用程序并导航到食物日志应显示类似图 11-6 的屏幕，尽管你看到的广告无疑与这里显示的不同。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_457_0.png)

## PayPal

与其试图通过按点击付费广告来产生收入，你可能会决定简单地向用户收取经常性的月费以获得网站访问权限，这样会更好。如设计部分所讨论，你确实有选择完全自行处理信用卡处理的选项，但对于 FitnessTrackerPlus，你将使用 PayPal 提供的开发者 API。

目前，PayPal 为你的网站提供多种不同的解决方案。最突出的两种是 Website Payments Standard 和 Website Payments Pro：

- Website Payments Standard：PayPal 提供的基本产品，这是在你自己的解决方案中最简单易用的一种。标准产品通常涉及登录你的 PayPal 账户，并根据你要销售的产品创建自定义支付按钮。按钮生成后，你只需将代码粘贴到你的网页上——类似于 AdSense，你正在使用生成的代码。完成后，用户将看到 PayPal 支付标志，当他们点击按钮时，将被重定向到支付处理页面。
- Website Payments Pro：这要复杂得多，因为它提供了一个完整的 SDK，你可以使用它将支付功能直接集成到你的网站中。这意味着你的用户永远不会离开你的网站，而是被重定向到 PayPal 来处理支付。

对于 FitnessTrackerPlus，出于几个原因，你将使用 Standard 产品。SDK 的 Standard 版本具有更优惠的成本。PayPal 为 Pro 版本收取月费，在撰写本文时，如果你每月销售额低于 3,000 美元，则必须每月支付 30 美元才能访问 SDK 的 Pro 版本。当你刚开始时，不太可能有超过 600 个付费用户加入该网站。Standard 版本没有月费。但是，你需要支付交易费，该费用因你的销售量而异。费用通常在 3% 左右，考虑到 PayPal 承担了存储和处理信用卡信息的所有额外风险，5 美元的 3% 并不算差。

## 开始使用 Website Payments Standard

要开始使用 PayPal，请确保你已经设置好经过验证的 PayPal 账户。如果你在过去几年中在 eBay 上花过时间，可能已经这样做了。如果没有，只需访问 http://www.paypal.com 注册一个新账户。

创建账户时，考虑将其更改为商业账户。PayPal 商业账户没有额外费用，但如果你要销售月度订阅，你确实会获得一些有助于更好地管理订阅的好功能。注册商业账户也有助于让你网站的会员显得更专业。如果你决定创建商业账户，还需要额外的一步；你需要通过将账户与主要信用卡关联来进行账户验证。大多数个人 PayPal 账户关联的是支票账户，但当你切换到商业账户时，你必须提供一个主要信用卡，以便 PayPal 在需要向客户退款时使用。一旦你成功注册了商业账户，就可以开始收款并创建要在页面上显示的订阅按钮。

不过，在这样做之前，请确保你的集成实际上可以在不使用真钱的情况下正常工作。Website Payments Standard 和 Website Payments Pro 用户都可以注册开发者账户，以及他们的主账户。开发者账户让你可以使用 PayPal 提供的最佳功能之一——沙箱，这是一个用于测试你网站与 PayPal 集成的绝佳工具。沙箱本质上是真实 PayPal 网站的完整复制，每笔交易都使用测试数据。不会有真钱交易，但功能与真实 PayPal 网站完全相同。这样你就可以测试各种场景，看看什么有效、什么无效，而无需使用真钱或真实信用卡信息来测试代码。在大多数情况下，如果你的解决方案在沙箱中工作正常，你可以指望它在真实网站上也能正常工作；你唯一需要做的更改就是将 PayPal 代码从 Sandbox URL 指向真实的实时 URL。

要开始使用沙箱，你应该执行以下操作：

- 1. 访问 http://developer.paypal.com 上的主沙箱网站。
- 2. 单击注册按钮，填写注册表单中的必填字段。
- 3. 检查你的电子邮件，查找验证链接。
- 4. 单击链接以激活你的新开发者账户。
- 5. 登录沙箱网站，你将看到如图 11-7 所示的屏幕。从此处，你可以访问多个链接，指向各种测试工具、测试账户和测试电子邮件。

