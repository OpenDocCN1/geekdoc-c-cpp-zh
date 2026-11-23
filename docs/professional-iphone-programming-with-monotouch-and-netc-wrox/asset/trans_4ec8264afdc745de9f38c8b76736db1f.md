

在 Interface Builder 中保存 XIB 并返回到 MonoDevelop 后，`designer.cs` 文件包含两个部分类定义：`MyTableViewController` 应该具有一个 `cell` 属性，而 `MyTableCellView` 包含四个标签。`designer.cs` 永远不应编辑；但是，请注意 MonoTouch 为每个类添加了以下有用注释：

```
// Base type probably should be MonoTouch.UIKit.UIViewController or subclass
[MonoTouch.Foundation.Register("*MyTableViewController*")]
public partial class MyTableViewController {
```

和

```
// Base type probably should be MonoTouch.UIKit.UITableViewCell or subclass
[MonoTouch.Foundation.Register("*MyTableViewCell*")]
public partial class MyTableViewCell {
```

这些生成的注释为如何完成类定义提供了指导。清单 6-3 显示了你需要完成部分类的代码，分别继承自 `UITableViewController` 和 `UITableViewCell`。你还需要为私有定义的出口添加四个公共属性，以及从 XIB 加载 `MyTableViewCell` 所需的两个构造函数（最重要的是它们调用基类构造函数）。

LISTING 6-3: Tables04.MyTableViewCell.xib.cs

```
public partial class MyTableViewCell : UITableViewCell
{
    // The IntPtr and NSCoder constructors are required for controllers that need
    // to be able to be created from a xib rather than from managed code
    public MyTableViewCell (IntPtr handle) : base(handle)
    {
        Initialize ();
    }
    [Export("initWithCoder:")]
    public MyTableViewCell (NSCoder coder) : base(coder)
    {
        Initialize ();
    }
    void Initialize ()
    {
    }
    public string ElementNumber
    {
        get { return Name.Text; }
        set { Name.Text = value; }
    }
    #region Other properties: ElementSymbol, ElementNumber, ElementFamily
}
```

要完成实现，`Main.cs` 中只需要进行少量小修改。AppDelegate 需要一个用于通过 Interface Builder“创建”的 `UITableViewController` 的字段

```
MyTableViewController myTVC = new MyTableViewController();
```

并且 GetCell 方法使用该字段通过 LoadNib() 加载 XIB。在这种情况下，控制器实际上并未连接到表，其唯一目的是从 XIB 加载其 MyCell 属性。

```
public override UITableViewCell GetCell
    (UITableView tableView, NSIndexPath indexPath)
{
    UITableViewCell cell = tableView.DequeueReusableCell
        ("MyCellIdentifier"); // set in XIB

    MyTableViewCell mycell = null;
    if (cell == null)
    {
        // no re-usable cell found, load new object (from XIB file)
        NSBundle.MainBundle.LoadNib("MyTableViewCell", app.myTVC, null);
        mycell = app.myTVC.MyCell;
        app.myTVC.MyCell = null;
    }
    else
    {
        mycell = (MyTableViewCell)cell;
    }

    // now we have a cell, set the display properties
    Element display = sectionElements[indexPath.Section][indexPath.Row];
    mycell.ElementName = display.Name;
    mycell.ElementSymbol = display.Symbol;
    mycell.ElementNumber = display.Number;
    mycell.ElementFamily = display.Family;

    return mycell;
}
```

带有自定义单元格的完成表格如图 6-9 所示。

![](img/8b5a616556444d23bb432b7d662a9d57_151_0.png)

图 6-9

## 使用表格进行导航

许多 iPhone OS 应用程序使用表格来浏览层次结构数据，例如 iPod 艺术家列表，它会带你进入专辑列表，然后是歌曲列表。本章之前的示例中，UITableView 是窗口的唯一视图。要使用表格进行导航，你需要引入一个新类 — UINavigationController — 它管理一组作为子视图的 UITableView，根据需要显示和隐藏它们。图 6-10 显示了两级表格导航，最终导向一个作为“详细视图”使用的静态表。

![](img/8b5a616556444d23bb432b7d662a9d57_152_0.png)

### 使用 UINavigationController

此示例使用一个小列表以保持简单 — 本章前面示例中的七种颜色。你从三个颜色组列表开始，钻取到颜色子集，然后显示“颜色详细信息”视图。

要创建示例表格导航，请创建一个名为 Tables05 的新 MonoDevelop “iPhone 导航应用程序”（你可以在本章的下载中找到它）。

新解决方案将已包含一些所需的类，如图 6-11 所示。

MainWindow.xib 已经包含 UINavigationController、UINavigationBar、一个名为 RootViewController 的类以及 UINavigationItem，如图 6-12 所示。这些类在 Interface Builder 中都不需要任何更改 — 如果你单击导航控制器，设计器将显示窗口顶部的导航栏以及带有消息“已从‘RootViewController’加载”的内容区域（如图 6-12 所示）。

![](img/8b5a616556444d23bb432b7d662a9d57_153_0.png)

图 6-11

![](img/8b5a616556444d23bb432b7d662a9d57_153_1.png)

图 6-12

图 6-12 还显示，如果你单击 App Delegate，连接检查器中已定义两个出口：window 和 navigationController。这两个对象在 FinishedLaunching 中已被引用，允许窗口引用导航控制器，并且 — 如果你现在启动/调试应用程序 — 显示一个空表。

```
public override bool FinishedLaunching
    (UIApplication app, NSDictionary options)
{
    window.AddSubview (navigationController.View);
    window.MakeKeyAndVisible ();
    return true;
}
```

要使第一个表格视图正常工作，你需要“完成”模板提供的 RootViewController。Interface Builder 中不需要编辑任何内容 — RootViewController.xib 已经包含一个 UITableView — 但你需要提供 UITableViewSource 实现，以便它有数据可显示。代码如清单 6-4 所示，应该非常熟悉。唯一的新代码是 Title = "Colors";，它出现在屏幕顶部的导航栏中。

LISTING 6-4: Tables05/RootViewController.xib.cs

```
partial class RootViewController : UITableViewController
{
    // constructor required to create class
    public RootViewController (IntPtr handle) : base (handle) { }

    public override void ViewDidLoad ()
    {
        Title = "Colors"; // appears at top of screen
        colors = new List<MyColor> ()
        {
            new MyColor(Name="Red", Hex="#FF0000", Group="Primary"),
            // etc...

        };
        groups = (from c in colors
                  select c.Group).Distinct().ToList();
        this.TableView.Source = new DataSource (this, groups);
    }

    private List<MyColor> colors;
    private List<string> groups;

    class DataSource : UITableViewSource
    {
        RootViewController controller;
        List<string> rows;

        public DataSource (RootViewController controller, List<string> data)
        {
            this.controller = controller;

            rows = data;
        }

        public override int RowsInSection (UITableView tableview, int section)
        {
            return rows.Count;
        }

        public override UITableViewCell GetCell
        (UITableView tableView, MonoTouch.Foundation.NSIndexPath indexPath)
        {
            string cellIdentifier = "Cell";
            var cell = tableView.DequeueReusableCell (cellIdentifier);
            if (cell == null)
            {
                cell = new UITableViewCell
                (UITableViewCellStyle.Default, cellIdentifier);
            }

            cell.TextLabel.Text = rows[indexPath.Row];
            return cell;
        }
        // TODO: Add RowSelected method after creating 2nd level
    }
}
```

应用程序现在将在表中显示颜色组列表，但请注意，在 RowSelected 方法应该存在的地方有一个 // TODO: 占位符。首先，你需要创建导航层次结构的下一级。

### 实现第二级导航

在 MonoDevelop 中选择添加新文件，并选择“带控制器的视图接口定义”以添加 ColorsTableViewController。然后双击在 Interface Builder 中打开它。

- 从 XIB 中删除 UITableView。
- 从对象库中将 UITableView 拖入 XIB。
- 将 File's Owner 的 view 出口连接到 UITableView。请注意 File's Owner 已经是 ColorsTableViewController 类型。

关闭 Interface Builder，在 MonoDevelop 中打开 ColorsTableViewController.xib.cs，以便你完成通过将 Interface Builder XIB 文件配对而创建的部分类。完整的类应该与清单 6-4 非常相似，使用清单 6-5 中显示的构造函数替换构造函数和 ViewDidLoad 方法。

LISTING 6-5: Tables05/ColorsTableViewController.xib.cs

```
public partial class ColorsTableViewController : UITableViewController
{ // constructors: base reference XIB filename to load from
  public ColorsTableViewController() : base("ColorsTableViewController", null) {}
  public ColorsTableViewController (List<MyColor> data, string key) :
    base("ColorsTableViewController", null) { // find the colors that match the group key
    colors = (from c in data
              where c.Group == key
              select c).ToList();
    this.TableView.Source = new DataSource (this, colors);
  }
  private List<MyColor> colors;
} // TODO: insert DataSource from Listing 6-4 (without RowSelected)
```

既然你有了要显示的表，请在清单 6-4 的 RootViewController.xib.cs 中实现此 RowSelected 方法。当选择一行时，你会创建新 ColorsTableViewController 的实例，并将其传递数据引用（controller.colors）和所选行的值（rows[indexPath.Row]），以便它可以显示正确的数据子集。它还设置 Title 属性，该属性显示在表格的导航区域中，然后调用 PushViewController，这会告诉 UINavigationController 将该视图放在“堆栈顶部”并显示它。

// Listing 6-4 RootViewController.xib.cs
public override void RowSelected
(UITableView tableView, MonoTouch.Foundation.NSIndexPath indexPath)
{
  var colorsViewController = new ColorsTableViewController
  (controller.colors, rows[indexPath.Row]);
  colorsViewController.Title = rows[indexPath.Row];
  controller.NavigationController.PushViewController

