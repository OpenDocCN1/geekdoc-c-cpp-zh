
“隐式”单一部分和行索引足以标识每个单元格。当使用分组时，UITableView 使用 Section 和 Row 来标识每个单元格（NSIndexPath 的两个属性），因此二维数组类型的结构效果更好。

![](img/8b5a616556444d23bb432b7d662a9d57_145_0.png)

图 6-5

清单 6-2 包含一个使用 LINQ 创建符合 Section-Row 层次结构的 SortedDictionary 的 UITableViewSource 实现示例，从而轻松显示分组：

- 在 MyTableViewSource 的构造函数中，Element 对象列表被转换为两级层次结构：
  - 首先，它使用 Distinct LINQ 查询和 Sort() 方法提取每个组的条件，以创建每个 Element 首字母的数组。这将创建部分标题列表，用于填充索引栏，并在下一步中帮助将 Element 分组。
  - 然后，它遍历 Element 以创建一个 SortedDictionary，其中键是起始字母的整数位置，元素是要在该组中显示的 Element 对象集合。

结果是两个集合，可以使用整数参数轻松引用部分号和行号。

- NumberOfSections: 要显示的组数。
- TitleForHeader: 组的显示名称，在此情况下为字母表中的一个字母。
- RowsInSection: 返回指定组中的项目数。
- RowSelected: 之前的简单示例仅检查 indexPath.Row 来确定触摸了哪个单元格。现在您的单元格已分组，您还需要检查 indexPath.Section 值。
- GetCell: 与 RowSelected 方法类似，您现在需要检查 IndexPath 的 Row 和 Section 属性。

### 清单 6-2: 分组数据表 (Tables03\Main.cs)

```csharp
private class MyTableViewSource : UITableViewSource
{
    private AppDelegate app;
    private List<string> sectionTitles;
    private SortedDictionary<string, List<Element>> sectionElements
        = new SortedDictionary<string, List<Element>>();

    public MyTableViewSource (AppDelegate appDelegate, List<Element> list)
    {
        sectionTitles = (from c in list
                         select c.StartsWith).Distinct().ToList();
        sectionTitles.Sort();

        foreach (var c in list)
        {
            // 'group' elements together into alphabet
            // int sectionNum = sectionTitles.IndexOf(c.StartsWith);
            if (sectionElements.ContainsKey(sectionNum))
                sectionElements[sectionNum].Add(c);
            else
                sectionElements.Add(sectionNum, new List<Element> (c));
        }

        app = appDelegate;
    }

    public override int NumberOfSections (UITableView tableView)
    {
        // ie. 26 if you were using the English alphabet
        return sectionTitles.Count;
    }

    public override string TitleForHeader (UITableView tableView, int section)
    {
        // ie. "A", "B", "C", etc if you were using the alphabet,
        // but could also be a word/heading
        return sectionTitles[section];
    }

    public override int RowsInSection (UITableView tableview, int section)
    {
        return sectionElements[section].Count;
    }

    public override void RowSelected (UITableView tableView, NSIndexPath indexPath)
    {
        Element display = sectionElements[indexPath.Section][indexPath.Row];
        app.ShowAlert ("RowSelected", "You selected " + display.Name);
    }

    public override UITableViewCell GetCell (UITableView tableView, NSIndexPath indexPath)
    {
        UITableViewCell cell = tableView.DequeueReusableCell ("mycell");
        if (cell == null)
        {
            cell = new UITableViewCell (UITableViewCellStyle.Value2, "mycell");
        }

        Element display = sectionElements[indexPath.Section][indexPath.Row];
        cell.TextLabel.Text = display.Symbol;
        cell.DetailTextLabel.Text = display.Name;

        return cell;
    }
}
```

## 添加索引

添加索引（表格右侧的字母列表，可让您直接跳转到表格的任何部分）与实现一个方法一样简单，用于描述每个部分应显示哪些值：SectionIndexTitles。您有责任确保此数组中的元素数量与数据中的组数相同。

```csharp
public override string[] SectionIndexTitles (UITableView tableView)
{
    // for the right-vertical index: preferably only one character
    // i.e. "A", "B", "C", etc. if you were using the alphabet
    return sectionTitles.ToArray();
}
```

在 iPhone 尺寸的设备上，索引的垂直空间有限，因此请仔细选择索引策略——索引最常用于显示字母表（例如在“联系人”和“iPod”应用程序中）。项目太少会显得稀疏且用户不熟悉；项目太多则会拥挤且无法使用。图 6-6 显示了带有和不带索引的表格——使用索引可以更轻松地快速滚动到“Z”。

![](img/8b5a616556444d23bb432b7d662a9d57_147_0.png)

> 要显示内置应用程序在其索引中使用的搜索放大镜，请将 “(search)” 作为 SectionIndexTitles 数组的一个元素返回。这相当于在 Objective-C 中使用常量 UITableViewIndexSearch。

## 分组表格样式

在 Interface Builder 中放置 UITableView 时，它默认为之前示例中显示的 Plain 样式。还有另一种样式——Grouped——它在分组元素之间提供了更直观的关联。Grouped 样式可用于长列表，但也常用于显示包含短列表的表格（这些列表可能包含不相关的信息，例如在“设置”应用程序中）。

由于表格的样式在其初始化期间设置，因此 Style 属性为只读，无法在 FinishedLaunching 中更改。除非您在代码中创建 UITableView（超出了本章的范围），否则应在设计窗口时在 Interface Builder 中选择样式（如图 6-7 所示）。

![](img/8b5a616556444d23bb432b7d662a9d57_148_0.png)

图 6-7

UITableView 还允许在每个部分的末尾显示页脚。它可以在 Plain 和 Grouped 样式中添加，尽管与 Grouped 表格搭配效果更好。您可以使用委托类中的另一个方法轻松向表格添加页脚：TitleForFooter。

```csharp
public override string TitleForFooter (UITableView tableView, int section)
{
    int count = sectionElements[section].Count;
    return String.Format("{0} elements start with {1}*",
        count, sectionTitles[section]);
}
```

分组表格通常不用于字母分组，而更多用于显示较小的数据集或表格用于显示表单的情况。《iPhone 人机界面指南》指出，您不应与分组表格样式一起使用索引（即实现 SectionIndexTitles）。

## 自定义单元格布局

除了图 6-4 中显示的四个内置单元格布局之外，还有许多其他示例（内置和第三方）的表格具有更复杂的单元格布局。这些布局可以通过创建自定义 UITableViewCell 并在 Interface Builder 中设计，然后在 UITableViewSource.GetCell 方法中动态加载。这需要仔细使用 Interface Builder 以确保您的 XIB 正确设置为通过 MonoTouch 访问。

要构建带有自定义单元格的表格，请使用 MonoDevelop 创建一个名为 Tables04 的新 iPhone 窗口式项目，并将全屏 UITableView 添加到 MainWindow.xib 中（或在本章的代码下载中查找）。在 MonoDevelop 中，右键单击项目，选择“添加新文件”，选择“视图界面定义”，并将其命名为 MyTableViewCell.xib。

在 Interface Builder 中执行以下步骤，部分步骤如图 6-8 所示：

- 1. 从 XIB 中删除默认的 UITableView —— 需要一个更具体的视图类。
- 2. 从对象库中将一个 UITableViewCell 拖入 MyTableViewCell.xib。打开它，并从对象库中拖入四个 UILabelCells；根据需要定位和格式化它们。
  - 在标识检查器中将类设置为 MyTableViewCell（与文件名匹配）。
  - 在属性检查器中将标识符设置为 MyCellIdentifier。这是在 DequeueReusableCell() 中引用的重用标识符。
  - 在类库中选择 MyTableViewCell 并为每个标签创建出口（Number、Symbol、Name、Family）。
  - 在连接检查器中将出口“连接”到四个标签。
- 3. 对文件所有者进行以下更改：
  - 在标识检查器中将类设置为 MyTableViewController。
  - 在库中从类列表选择 MyTableViewController 并添加一个名为 Cell 的出口。
  - 在连接检查器中将 Cell 出口“连接”到 MyTableViewCell。

![](img/8b5a616556444d23bb432b7d662a9d57_149_0.png)

图 6-8
