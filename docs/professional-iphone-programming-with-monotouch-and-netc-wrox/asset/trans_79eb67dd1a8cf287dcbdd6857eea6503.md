

UITableView 提供的另一种“行选择”类型是 DetailDisclosureButton，最常见于电话应用程序。此用户界面元素具有特殊含义：它表示触摸单元格的主体部分可以执行一个操作（例如，发起电话呼叫），而触摸蓝色圆圈箭头则执行不同的操作（例如，打开联系人详细信息）。要使用此功能，请在 GetCell 方法中设置单元格的 Accessory 属性。

```
cell.Accessory = UITableViewCellAccessory.DetailDisclosureButton;
```

并在 UITableViewSource 子类中实现此方法：

```
public override void AccessoryButtonTapped
(UITableView tableView, NSIndexPath indexPath)
{
    app.Alert ("AccessoryButton", "You tapped "+indexPath.Row);
}
```

图 6-3 展示了 RowSelected 和 AccessoryButtonTapped 方法的实际效果——触摸行会调用 RowSelected，触摸 DetailDisclosureButton 会调用 AccessoryButtonTapped，因此你可以响应行的两个不同操作。

![](img/8b5a616556444d23bb432b7d662a9d57_141_0.png)

FIGURE 6-3

除了特殊的 DetailDisclosureButton 之外，如表 6-1 所示，cell.Accessory 还有另外两个可能的值，每个值在 iPhone 人机界面指南中都有特定用途。

TABLE 6-1: UITableViewCellAccessory 选项

| 类型 | 说明 |
| :--- | :--- |
| None | 默认值 — 不显示任何附件。此单元格要么是只读数据，要么响应触摸。 |
| Checkmark | 用于指示表格中的单选或多选。不要使用蓝色选中状态——它仅旨在作为单元格已被触摸的可视指示器。 |
| Disclosure | 简单的灰色 > 箭头，通常用于指示触摸此单元格会导致某种导航。 |
| DetailDisclosure | 带有小白色 > 箭头的蓝色圆圈，表示触摸此附件的行为与触摸单元格其余部分有 *不同行为*。 |

## 更改单元格布局

如果无法在每个单元格中包含一些额外文本或图像，表格将相当乏味。有四种预定义布局可用（参见表 6-2），内置应用程序使用这些布局。

TABLE 6-2: UITableViewCellStyle 选项

| 样式 | 说明 |
| :--- | :--- |
| Default | 显示单个黑色 TextLabel 和文本左侧的可选图像。不支持 DetailTextLabel。此样式用于 iPod 应用程序。 |
| Subtitle | 显示两个左对齐字段：TextLabel 使用较大的黑色文本；DetailTextLabel 使用较小的灰色文本。可选地在两个标签左侧添加图像。此样式用于 iPod 应用程序。 |
| Value1 | TextLabel 比 Default 更小，右对齐且为蓝色。DetailTextLabel 左对齐且为黑色。不支持图像。此样式用于联系人列表。 |
| Value2 | TextLabel 为左对齐黑色文本。DetailTextLabel 为右对齐蓝色文本。不支持图像。此样式用于设置应用程序。 |

> 使用这些样式时，请勿尝试设置不支持的属性（例如，Default 不支持 DetailTextLabel；Value1 不支持 ImageView），因为这会导致 null 引用异常。

本章代码下载文件夹 Tables02 包含七张 PNG 图像（每种颜色一张），并且 Color 类中添加了一个额外的 Hex 属性来演示不同的样式。在 GetCell 方法中更改每个 UITableViewCell 的实例化，以使用不同的样式，如下所示：

```
var cell = new UITableViewCell (UITableViewCellStyle.Subtitle,
                                "mycell");
MyColor display = sectionColors[indexPath.Section][indexPath.Row];
cell.TextLabel.Text = displayName;
cell.DetailTextLabel.Text = display.Hex;
cell.ImageView.Image = UIImage.FromFile(display.Name + ".png");
```

图 6-4 展示了使用上述代码的四种不同单元格样式选项，以及内置应用程序中每种样式的示例。

![](img/8b5a616556444d23bb432b7d662a9d57_143_0.png)

FIGURE 6-4

内置视图的视觉样式（如文本字体大小和颜色）也可以在 GetCell 中更改，如下所示：

```
cell.DetailTextLabel.Font = UIFont.SystemFontOfSize(20);
cell.DetailTextLabel.TextColor = new UIColor(0, 0, 255, 255); //blue
```

## 呈现分组数据

像前面示例中使用的七种颜色这样的短列表易于导航且不太可能导致性能问题。但是，当您需要显示数十、数百或数千行（例如，iPod 应用程序中的歌曲列表）时，需要编写更多代码以确保您的应用程序响应迅速并遵循 iPhone 人机界面指南。为解决这些问题，您需要：

- 在表格中实现可重用的单元格对象
- 使用分组和可能的索引来使表格更易于导航

每当有新行滚动到视图中时，就会调用 GetCell 方法，因此清单 6-1 中显示的代码会为每个进入视图的行返回一个新的 UITableViewCell 对象。在 iPhone 尺寸屏幕上，使用默认布局和单元格大小的表格仅显示大约 10 行，但如果不重用单元格对象，滚动非常长的列表时可能会创建数百（或数千）个对象——您的应用程序将变慢并可能耗尽内存。

iPhone OS 为这个问题提供了一个巧妙的解决方案，类似于 .NET/WPF 开发者熟悉的 VirtualizingStackPanel。当一行移出屏幕时，该行的视图对象会被放入重用队列中，UITableView 提供一个方法在创建新对象之前先在此队列中查找对象。下面的代码展示了使用此方法的改进版 GetCell 方法：

```
public override UITableViewCell GetCell
(UITableView tableView, NSIndexPath indexPath)
{
    UITableViewCell cell = tableView.DequeueReusableCell("mycell");
    if (cell == null)
    {
        // none to re-use, create a new object
        cell = new UITableViewCell (UITableViewCellStyle.Value1,"mycell");
    }
    Element display = sectionElements[indexPath.Section][indexPath.Row];
    cell.TextLabel.Text = display.Symbol;
    return cell;
}
```

DequeueReusableCell 方法会询问表格是否有任何可重用的闲置 UITableViewCell 对象，如果没有可用对象则返回 null。在这种情况下，您的代码会创建一个新的 UITableViewCell 对象并在方法末尾返回它（如果滚出屏幕，最终会放回队列中）。

"mycell" 参数用于区分可以互换重用的单元格布局。由于此示例只有一个单元格布局，您将相同的字符串传递给 UITableViewCell 构造函数和 DequeueReusableCell。Messages 应用程序使用表格显示每个对话，带有灰色和绿色的“气泡”单元格，这些单元格需要不同的标识符，因为当您需要灰色单元格时，显然无法重用绿色单元格。在这种情况下，您可能会先检查 indexPath 的内容以确定所需的单元格类型，并可能使用 "greycell" 或 "greencell" 标识符出队或实例化不同的 UITableViewCell 实现。您选择的实际字符串并不重要；重要的是不同的单元格布局具有不同的标识符。

为了演示 DequeueReusableCell 和分组/索引，接下来的几个示例使用一个 Elements 集合（此处太长，无法重印），该集合包含在本章的代码下载中（文件夹 Tables03）。集合的初始化如下所示：

```
elements = new List<Element>(){
    new Element(Name="hydrogen", Number="1", Symbol="H", Family="Hydrogen"),
    new Element(Name="helium", Number="2", Symbol="He", Family="Noble gas"),
    // etc...
}
```

在大多数情况下，您在表格中呈现的数据将是像此 Elements 列表这样的单一扁平结构。使用 UITableView 的分组功能需要您重新组织数据，以便您的 UITableViewSource 委托可以告诉表格要显示多少个组以及每个组中有多少个项目。

图 6-5 展示了用于普通表格和分组表格的数据结构之间的差异。对于前面的示例，简单的数组足以显示表格，因为有一个

