

## 业务逻辑

就像你为 FoodSummary 控件所做的那样，你需要修改 ExerciseService，其中包括添加一个返回摘要信息的方法和一个用于保存各种摘要数据的类。在此情况下，你应该创建一个名为 GetDailyExerciseSummary 的方法，它将检索已添加到运动日志的当前运动列表。一旦检索到日志条目列表，该方法既需要计算消耗的总卡路里数，也需要使用单个运动列表及其每个运动消耗的卡路里数来填充 DailyExerciseSummary 对象。

## 用户界面代码隐藏

ExerciseSummary 控件将实现 ISummaryControl 接口，因此将在 RefreshSummary 方法中执行大部分计算逻辑。在此方法中，你首先需要从 ExerciseService 检索摘要数据，然后使用这些数据来填充 TextBlock 控件和水平条形图。你应该能够将检索方法的结果绑定到控件本身的 DataContext 属性，并在 TextBlock 控件中使用绑定表达式来显示数据。

## 测量摘要

MeasurementSummary 控件将向用户展示其最新测量值的快速概览。该控件仅负责显示所有用户可用的标准测量值列表，以及这些测量值的最新记录值。除了标准测量值列表外，还将显示最后记录的用户图像。该控件上不会有任何图表，因为其主要目的只是提供用户最新测量值的快速摘要。

## 用户界面

MeasurementSummary 控件的用户界面将由一组设置了绑定表达式的 TextBlock 控件组成，用于显示测量值。再次假设，已从业务逻辑层检索到 DailyMeasurementSummary 对象，并且其属性可用于数据绑定。与之前的摘要控件一样，TextBlock 控件只会占用整体用户界面的一部分。与 TextBlock 控件并排的是用户最近更新的图像。如果用户未上传任何图像，则将显示默认的“图像不可用”图像来替代。由于没有其他图表控件，这将是一个相当简单的用户界面。

## 数据库，数据访问

开发 MeasurementSummary 控件不需要新的数据库表或 LINQ to SQL 类。就像你对待之前的摘要控件一样，你将使用之前在本书中创建的 MeasurementService 中可用的现有数据库表和生成的 LINQ to SQL 类。

## 业务逻辑

MeasurementSummary 控件的业务逻辑层遵循之前摘要控件的路径。再次，你需要创建一个名为 DailyMeasurementSummary 的额外业务对象，并且还必须向 MeasurementService 类添加一个检索此每日摘要的 ServiceOperation。最难的部分是找出必要的适当 LINQ 语句，以确保仅为每个标准测量值返回最近记录的值。如你在解决方案中将看到的，LINQ 语法支持广泛的选项，如果它有针对传统 T-SQL 的语句，那么很可能有一个相关的 LINQ 选项来模仿该行为。

## 用户界面代码隐藏

MeasurementSummary 控件的用户界面代码隐藏应该相当简单。与其他摘要控件一样，这个控件也将实现 ISummaryControl 接口，并且所有逻辑都将在 RefreshSummary 方法中执行。你在这里需要做的就是调用 MeasurementService 的 GetDailyMeasurementSummary 方法，并将返回的 DailyMeasurementSummary 对象绑定到整体 MeasurementSummary 控件的 DataContext 属性。这确保所有标准测量 TextBlock 控件显示正确信息。最后，你需要从 DailyMeasurementSummary 对象中提取最新图像 URL，并确保 Image 控件的 Source 属性相应设置。不要忘记包含你在上一章中看到的附加代码，以防止 Silverlight 缓存图像，因为用户完全有可能会在测量日志中上传新图像，然后返回此仪表板期望看到新图像；如果没有该附加代码，用户只会看到之前下载的图像。

## 打印支持

本章最后要关注的领域是回头更新右键上下文菜单，以包含各种 DataGrid 控件的打印支持。“解决方案”部分向你展示，Silverlight 中的打印非常简单，不需要太多代码。基本上，编程接口允许你将在 XAML 中声明的几乎任何 UIElement 或控件直接发送到打印机。截至目前，除了直接将所需控件发送到打印机之外，没有太多格式选项，但你可以做一些基本的事情，例如将内容拉伸以适应纸张上的可用空间。在本章中，你将看到如何专门为食物日志页面添加打印支持。由于打印要求涵盖运动和测量日志页面，你可以轻松参考可用示例代码来查看那些实现，它们实际上与食物日志页面的实现差别不大。

## 解决方案

在本章的解决方案中，你将完成仪表板页面上三个摘要控件的实现，并为现有的 DataGrid 控件添加打印支持。此外，你最终将截取数据输入过程的屏幕截图，并将其放置在 FitnessTrackerPlus 主启动页面上。在转向下一个主要功能（即公共日志）之前，你需要将所有这些细节处理完毕。该解决方案包括如何使用 Silverlight Toolkit 的 Chart 控件的详细信息，以及如何从 DomainService 类中公开自定义实体，即使它们不是使用 LINQ to SQL 代码生成器生成的。使用 Chart 控件时，你将看到使用自定义控件模板自定义图表外观是多么容易。在此情况下，你将创建一个控件模板，重新定位图例和标题区域，以更好地适应各个摘要控件中的可用屏幕区域。

## 食物摘要

首先要处理的控件是 FoodSummary 控件。该控件的设计要求使用一些 TextBlock 控件来显示消耗的总卡路里以及几种重要营养素的总量。最后，饼图将显示用户制作的所有单独食物条目，以及与这些食物相关的各种卡路里计数。每个饼图切片将代表添加到当前食物日志的食物项；当用户将鼠标悬停在给定饼图切片上时，与该食物相关的总卡路里将出现。

## 用户界面

为了在摘要控件可用空间中同时提供 TextBlock 字段和饼图，你需要一个容器来承载这两个组件，并为两个可视元素分配适当的空间。你可以使用 Orientation 属性设置为 Horizontal 的 StackPanel 来对齐 TextBlock 控件和饼图，使其填满控件上的可用空间。缺点是，你无法很好地控制分配给饼图与 TextBlock 控件的空间比例。你将不得不通过在两个元素上设置 Alignment 和 Margin 属性的混乱组合来获得所需的外观。相反，你应该使用 Grid 控件，它以这种方式分割可用区域：包含 TextBlock 控件的列仅使用正确显示所需的空间；而包含 Chart 控件的列则占用摘要控件中所有剩余的可用空间。当你需要固定宽度列和需要占用所有剩余可用空间的列相结合时，Grid 控件非常有用。以下 XAML 代码显示了将承载 TextBlock 和 Chart 控件的 FoodSummary 控件容器。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_341_0.png)

```
<Border Style="{StaticResource SummaryBorderStyle}">
  <StackPanel Style="{StaticResource SummaryStackPanelStyle}">
    <Border Style="{StaticResource SummaryHeaderBorderStyle}">
      <TextBlock Style="{StaticResource FoodSummaryHeaderTextStyle}" />
    </Border>
    <Grid>
      <Grid.RowDefinitions>
        <RowDefinition />
      </Grid.RowDefinitions>
      <Grid.ColumnDefinitions>
        <Grid.ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
      </Grid.ColumnDefinitions>
    <StackPanel Grid.Column="0" Style="{StaticResource
```

