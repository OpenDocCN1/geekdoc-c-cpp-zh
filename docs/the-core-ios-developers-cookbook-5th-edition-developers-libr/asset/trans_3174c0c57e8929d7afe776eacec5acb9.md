
## 编写自定义分组表格

如果按字母分区的列表表格是 iPhone 表格世界里的 M. C. 埃舍尔，每个分区块都精确地嵌入列表中其他分区所提供的负空间，那么独立的分组表格就是马克·夏加尔。每一部分都绘制成自由形式、手工制作的艺术品。

一旦掌握了诀窍，用代码实现本章到目前为止你看到的所有表格都相对容易。完善分组表格编码（开发者通常称之为偏好设置表格，因为设置应用程序中使用的是这类表格）仍然是一种幻觉。

用代码构建分组表格完全在于拼贴——逐块手工打造外观。用代码创建这样的呈现涉及大量细节工作。

## 创建分组偏好设置表格

就为偏好设置表格布局一个新的 UITableViewController 而言，没有什么特别之处。你分配它。你使用分组表格样式初始化它。差不多就到此为止。真正带来挑战的是数据源和委托方法。以下是需要定义的方法：

-   numberOfSectionsInTableView:——所有偏好设置表格都包含项目组。每个组在视觉上包含在一个边到边的白色背景中，与包含它的表格的灰色背景形成对比。以整数形式返回你将定义的分组数量。

-   tableView:titleForHeaderInSection:——在此可选方法中添加每个分区的标题。返回一个包含所请求分区名称的 NSString。

-   tableView:numberOfRowsInSection:——每个分区可以包含任意数量的单元格。让此方法返回一个整数，表示该组的行数（即单元格数）。

-   tableView:heightForRowAtIndexPath:——使用灵活行高的表格在计算强度方面成本更高。如果你需要使用可变高度，请实现此可选方法来指定这些高度。按分区和按行返回值。

-   tableView:cellForRowAtIndexPath:——这是你在本章中一直看到的标准的按行获取单元格方法。其独特之处在于实现。你可能会希望为每种单元格类型创建不同种类的可重用单元格（具有不同的重用标签），而不是使用一种单元格。确保你仔细管理重用队列，并尽可能多地使用 IB 集成元素。

-   tableView:didSelectRowAtIndexPath:——在此可选委托方法中，你根据所选单元格类型，为单元格选择提供针对具体情况的响应。

### 注意

Google Code 上的开源 llamasettings 项目（http://llamasettings.googlecode.com）可以从用于 iPhone 设置捆绑包的属性列表自动生成分组表格。它允许你将设置引入应用程序，而无需迫使你的用户离开应用。该项目可以免费添加到商业 iOS SDK 应用程序中，无需许可费。

## 示例：构建多轮表格

有时你希望用户从长列表或多个列表中同时选择。这正是 UIPickerView 实例真正擅长的地方。UIPickerView 对象生成提供独立滚动“轮”的表格，如图 9-10 所示。用户与一个或多个轮交互以构建他们的选择。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_423_0.png)

图 9-10 UIPickerView 实例使用户能够从独立滚动的轮中进行选择。

这些表格尽管表面上类似于标准 UITableView 实例，但使用不同的数据和委托协议：

-   不存在 UIPickerViewController 类。UIPickerView 实例充当其他视图的子视图。它们并不打算成为应用程序视图的核心焦点。你可以将 UIPickerView 实例放置在另一个视图上。

-   选择器视图使用数字，而不是对象。组件（即轮）按数字索引，而不是按 NSIndexPath 实例索引。它比 UITableView 更非正式。

你可以通过数据源提供标题字符串或视图。选择器视图可以处理这两种方式。

## 创建 UIPickerView

创建选择器时，不要忘记指定委托和数据源。如果没有这种支持，你无法向视图添加数据、定义其功能或响应选择更改。你的主视图控制器应实现 UIPickerViewDelegate 和 UIPickerViewDataSource 协议。

## 数据源和委托方法

至少要让你的 UIPickerView 正常运行，需要实现三个关键的数据源方法。这些方法如下：

-   numberOfComponentsInPickerView:——以整数形式返回列数。

-   pickerView:numberOfRowsInComponent:——以整数形式返回每个轮的最大行数。行数不需要相同。你可以让一个轮有很多行，另一个轮只有很少的行。

-   pickerView:titleForRow:forComponent: 或 pickerView:viewForRow:forComponent:reusingView:——这些方法指定用于标记给定组件上某一行的文本或视图。

除了这些数据源方法之外，你可能还想提供一个额外的委托方法。此方法响应用户的轮选择：

-   pickerView:didSelectRow:inComponent:——在此方法中添加任何应用程序特定的行为。如果需要，你可以查询 pickerView，以返回视图中任意轮的 selectedRowInComponent:。

## 在选择器中使用视图

选择器视图使用基本的视图重用方案，缓存提供给它的视图以供可能重用。当 pickerView:viewForRow:forComponent:reusingView: 方法的最后一个参数不为 nil 时，你可以通过更新其设置或内容来重用传入的视图。检查该视图，只有在未提供视图时才分配一个新视图。

高度不需要与实际视图匹配。实现 pickerView:rowHeightForComponent: 以设置每个组件使用的行高。示例 9-8 使用 120 点的行高，为每个图像提供充足空间，并为选择器看起来是连续的而不是有起点和终点的错觉奠定基础。

注意组件数量很高：100 万。这个高数字的原因在于希望模拟真实的列。通常，选择器视图有第一个元素和最后一个元素，它们就在那里结束。此示例采用另一种方法，提出疑问：“如果组件是实际的圆柱体，最后一个元素与第一个元素相连，会怎样？”为了模拟这一点，此示例中的选择器使用的组件数量远高于任何用户能够访问的数量。它通过调用 selectRow:inComponent:animated: 将选择器初始化到该数字的中间。每个组件“行”处显示的图像由实际报告的行和要显示的单个元素数量取模得出（在本例中为 % 4）。尽管代码知道选择器实际上每个轮有 100 万行，但用户体验提供的是一个只有四行的圆柱轮。

### 注意

传统上，选择器显示在与引用内容不同的视图中。例如，当用户点击日期字段时，日期选择器通常会在新视图中呈现。在 iOS 7 中，Apple 的应用程序开始将选择器嵌入应用程序内容中，包括表格中。Apple 的人机界面指南（HIG）现在指出，选择器应与内容内联，无需用户导航到不同视图。这在 iOS 7 日历应用程序中清晰可见。

## 示例 9-8 创建重复圆柱的错觉

```
- (NSInteger)numberOfComponentsInPickerView:
    (UIPickerView *)pickerView
{
    return 3; // three columns
}

- (NSInteger)pickerView:(UIPickerView *)pickerView
    numberOfRowsInComponent:(NSInteger)component
{
    return 1000000; // arbitrary and large
}

- (CGFloat)pickerView:(UIPickerView *)pickerView
    rowHeightForComponent:(NSInteger)component
{
    return 120.0f;
}

- (UIView *)pickerView:(UIPickerView *)pickerView
```
