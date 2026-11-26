

```
#region IMeasurementCalculator Members
    public event EventHandler CalculationComplete;
    public event EventHandler CalculationCancelled;

    public double CalculatedValue { get; set; }

#endregion
```

代码片段 BodyMassIndexCalculator.xaml.cs

此控件的最后一步是实际计算 BMI 并触发 CalculationComplete 事件，以便测量日志页面可以使用 BodyMassIndexCalculator 控件的 CalculatedValue 属性更新所选的测量日志条目。

```
private void BodyMassIndexForm_EditEnded(object sender,
    DataFormEditEndedEventArgs e)
{
    ComboBox units = BodyMassIndexForm.FindNameInContent("Units") as ComboBox;
    TextBox heightText = BodyMassIndexForm.FindNameInContent("HeightText") as TextBox;
    TextBox weightText = BodyMassIndexForm.FindNameInContent("WeightText") as TextBox;

    if (e.EditAction == DataFormEditAction.Cancel & CalculationCancelled != null)
        CalculationCancelled(this, null);
    else
    {
        // Calculate the approx body mass index formula is kg / m2
        // convert lbs to kg and ft to m if necessary first
        double weightValue = Convert.ToDouble(weightText.Text);
        double heightValue = Convert.ToDouble(heightText.Text);

        if (units.SelectedItem as ComboBoxItem).Content.ToString() ==
            "Standard (lbs, in)")
        {
            heightValue *= 0.305;
            weightValue *= 0.454;
        }

        // Body Mass Index is usually represented as an integer so
        // cast the result
        CalculatedValue = (int)(weightValue / Math.Pow(heightValue, 2));

        if (CalculationComplete != null)
            CalculationComplete(this, null);
    }
}
```

代码片段 BodyMassIndexCalculator.xaml.cs

完成此步骤后，您将拥有一种简便的方式来协助用户计算其 BodyMassIndex 值，而无需强制他们离开网站。图 7-6 展示了 BodyMassIndex 计算器的实际运行情况。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_332_0.png)

图 7-6

## 摘要

好了，终于完成了！您现在已完成所有三个主要的数据录入屏幕。FitnessTrackerPlus 终于真正开始像一个更加精美的业务应用程序了。您已了解如何使用一些较新的控件，例如 DomainDataSource、GlobalCalendar 和 DataForm。您已了解如何使用新的 WCF RIA 服务和元数据功能，为生成的 LINQ to SQL 实体提供带有客户端验证的 CRUD 操作。您还了解了如何通过使用静态 Activator 类和基于接口的编程，为健身计算器创建基本插件系统。现在，所有必需的数据录入屏幕均已完成，是时候返回并完成那个仪表板屏幕了，因为您现在有实际数据可供使用。

## 未竟之事

### 完成仪表板页面

在所有数据录入页面完成后，是时候将注意力重新转回到欢迎已登录应用程序的用户的仪表板页面了。此时，在登录应用程序后，用户会看到一个包含多个摘要控件的仪表板页面，但这些控件目前背后没有任何功能。当然，网站公告是可用的，但页面的其余部分对用户没有任何价值。

有人可能会认为，这些摘要页面本应在原始仪表板实现期间完成，但我认为，在您创建出实际允许创建日志条目的页面之前，很难为控件添加任何真正的功能。本章将引导您完成每个摘要控件的创建，并以拍摄网站主页的截图作为结尾，该主页目前仍是空白。在本章中，您将了解如何从 WCF RIA Services 平台公开自定义类型，即使它们未使用 LINQ to SQL 代码生成器生成。您还将了解 Silverlight 的一些重要新增功能，例如 Silverlight 工具包中提供的新图表功能。

最后，由于本章标题为“未竟之事”，您将向日志页面添加一项重要的业务应用功能——打印。自 Silverlight 首次发布以来，最受欢迎的功能莫过于一种不依赖默认浏览器打印功能的打印功能。现在，借助 Silverlight 4，开发人员终于拥有一个作为运行时一部分的简单打印接口。在本章中，您将了解将此新打印功能添加到食物、运动和测量日志页面是多么容易，以便用户可以打印各种 DataGrid 控件中的数据。由于您已经为这些 DataGrid 控件开发并附加了右键上下文菜单，因此添加打印选项也不应该太困难。

## 问题

一旦用户登录 FitnessTrackerPlus，他们首先看到的是仪表板页面。从仪表板页面，用户需要访问网站公告以及当天已记录条目的摘要信息。大多数网站都提供某种仪表板功能，包括基本摘要信息以及图表控件，以改善页面的外观和感觉，并快速向用户提供重要数据点的可视化概览。此前，您为食物、运动和 MeasurementSummary 控件创建了占位符控件。现在，所有日志页面均已完全功能，是时候梳理摘要控件的一些细节了。

页面上的每个摘要控件都应让用户快速了解在三个健身领域中当前每日进度的情况。实现此目标的最佳方法之一是使用图表。在早期版本的 Silverlight 中，您不得不求助于可能昂贵的第三方图表库和组件。现在，借助 Silverlight 工具包的最新版本，您可以使用完全免费且功能强大的图表解决方案。您应该找到一种方法，将一些可用图表融入到营养和 ExerciseSummary 控件中。至于测量摘要控件，您可能提供的最有用的信息是用户的最后记录测量值以及最新的图像。由于此控件空间有限，您可以专注于显示适用于所有用户的标准测量的最后记录条目。挑战在于，您需要编写适当的 LINQ 查询来检索每个标准测量的最后记录测量值。您还需要考虑某些测量可能没有记录值的情况。

本章需要解决的另一个问题，可能是您面临的最简单的问题，具体取决于您同时按下 Alt 和 Print Screen 键的能力。即使是艺术细胞最欠缺的开发人员，也应该能毫无问题地截取屏幕截图。所需要的只是在其中一个日志页面上输入一些数据，然后使用好老的 Microsoft 画图工具。

在第 3 章中，您为屏幕截图创建了一个占位符，因此在获取截图后，应将其放置在那里。请记住，当用户到达主登录页面时，此屏幕截图将是他们首先看到的内容。虽然这听起来可能不公平，但大多数互联网用户都会以封面（在此例中为网站）来评判一本书，如果屏幕截图不能很好地代表网站，那么大多数用户会立即离开并寻找您的竞争对手。任何人都可以截取屏幕截图，但您必须确保是正确的截图。尽管这项任务看起来平凡且不重要，但它对于确保您的登录页面看起来专业且经过深思熟虑至关重要。

最后，为确保应用程序具有类似于传统业务应用程序的功能，您还需要为各日志页面中的所有 DataGrid 控件添加打印支持。用户应能够右键单击任何 DataGrid 并选择“打印条目”选项，以获取其食物、运动和测量日志条目的打印副本。

## 设计

本章的“设计”部分分为三个主要领域——每个需要创建的摘要控件各一个。再次，我将使用相同的设计和解决方案公式，将组件分解为关于用户界面、数据库，

