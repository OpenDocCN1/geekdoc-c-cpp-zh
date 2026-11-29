

WebBrowser.Reload();
};
StopButton.Clicked += delegate
{
    WebBrowser.StopLoading();
};

Toolbar01\Main.cs

## UITabBarController

选项卡栏最明显的示例是 iPod 应用程序（如图 4-17 所示），其中包含艺术家、专辑、视频等选项卡。

回顾之前提到的 UIViewController 的 ViewWillAppear 和 ViewWillDisappear 方法——每次用户点按一个选项卡时，当前选项卡的 ViewWillDisappear 方法会被调用，然后所选选项卡的 ViewWillAppear 方法会被调用。当用户在选项卡视图之间导航时，会调用这两个方法，以便你的视图可以响应隐藏和显示。

### 简单选项卡栏

第一个 UITabBarController 示例使用 Interface Builder 构建选项卡及其内容。这是构建用户界面的简便方法，但需要小心，因为每个选项卡的 XIB 文件名都会输入到属性检查器中，因此必须确保它们与实际文件匹配。另一个问题是，Interface Builder 目前不会在设计图面上显示自定义选项卡图像。

代码下载中 TabBar01 的 MonoDevelop 解决方案和 Interface Builder 的 MainWindow.xib 如图 4-18 所示。

![](img/8f0825854326e68f873b72966000c7ec_105_0.png)

图 4-17

![](img/8f0825854326e68f873b72966000c7ec_105_1.png)

图 4-18

创建此项目需要执行以下步骤：

- MainWindow.xib 作为 MonoDevelop 解决方案的一部分创建，并在 Interface Builder 中打开。
- 将一个 UITabBarController（库窗口中橙色圆圈图标）拖放到 MainWindow.xib 窗口上（而不是拖放到“窗口”设计图面上）。这会自动创建图 4-18 所示的选项卡栏和两个选项卡栏项目层次结构。
- 在 MonoDevelop 中，添加两个带控制器的视图界面定义 XIB：MyScrollViewController 和 MyTextViewController。
- 返回 Interface Builder 后，将选项卡连接到新的 XIB 文件。对于每个选项卡：
  - 单击选项卡一次，分别在属性检查器和标识检查器中设置 XIB 名称和类名，如图 4-19 所示。
  - 双击选项卡，在属性检查器中选择其标题和图像。图 4-20 显示了两种不同的选项卡设置。第一个选项卡使用内置标识符，用于设置特定的图像和标题——完整列表如表 4-5 所示。第二个选项卡具有自定义标题和图像——图像文件必须以生成操作：内容添加到 MonoDevelop 解决方案中。该图像不会出现在 Interface Builder 设计图面上，但应用程序运行时会显示。

![](img/8f0825854326e68f873b72966000c7ec_106_0.png)

![](img/8f0825854326e68f873b72966000c7ec_106_1.png)

> 为 UITabBarItems 制作自定义图像可能比较棘手。图像应为 PNG 格式，大小为 30x30 像素。它们不能包含任何颜色或灰度效果——只能使用黑色或不同程度的透明度来创建阴影效果。iPhone OS 会自动在工具栏中将其呈现为黑底蓝图，在“更多”列表中（如果显示）呈现为白底黑图。

一旦选项卡已“连接”到特定的 ViewController，你就可以实现任何想要的行为。本示例使用本章前面介绍的 UIScrollView 和 UITextView 示例代码作为选项卡；图 4-21 显示了结果。

![](img/8f0825854326e68f873b72966000c7ec_107_0.png)

图 4-21

### 表 4-5: UITabBarSystemItem

| 值 | 图像 | 描述 |
|---|---|---|
| More | ... | 省略号样式图标（三个点），通常由系统用于指示还有其他隐藏的选项卡。 |
| Favorites | ★ | 星形图标。 |
| Featured | ✨ | 两个聚光灯，用于 App Store。 |
| Top Rated | ★ | 星形图标（与收藏相同，但文本不同）。 |
| Recents | ⏰ | 时钟图标，用于电话应用。 |
| Contacts | 👤 | 头像图标，用于电话应用。 |
| History | ⏰ | 时钟图标（与最近相同，但文本不同）。 |
| Bookmarks | 📖 | 打开的书本图标。 |
| Search | 🔍 | 放大镜图标，用于 App Store。 |
| Downloads | ![icon] | 圆圈内的向下箭头，用于 iTunes。 |
| Most Recent | ![icon] | 正方形内的加号。 |
| Most Viewed | ![icon] | 三个头像图标。 |

### 可编辑选项卡栏

iPhone 屏幕足够宽，可支持最多五个选项卡，如 iPod 应用程序在图 4-22 中所示。当你向 `UITabBarController` 添加六个或更多选项卡时，它会自动添加“更多”选项卡，并以列表形式显示其余选项。它还可以（可选）添加一个“编辑”按钮，允许用户更改选项卡的顺序。

![](img/8f0825854326e68f873b72966000c7ec_108_0.png)

演示可编辑选项卡栏需要多个视图控制器和相关代码。为了保持示例简单，并引入另一个新概念，未使用任何 Interface Builder 文件。由于缺乏用于定义用户界面的 XIB 文件，类的完整清单显示在清单 4-9 到 4-12 中。

清单 4-9 显示了应用程序的核心——它创建 `UIWindow`、`UITabBarController` 和委托，将选项卡视图添加到窗口，并在屏幕上显示。`UITabBarControllerDelegate`（清单 4-11）也被创建并分配。

### 清单 4-9

```
public class Application
{
    static void Main (string[] args)
    {
        UIApplication.Main (args, "TabBar02", "AppDelegate");
    }
}
[Register ("TabBar02")]
public class TabBar02 : UIApplication {}
[Register ("AppDelegate")]
public partial class AppDelegate : UIApplicationDelegate
{
    UIWindow window;
    MyTabBarController tabBarController;
}

public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    window = new UIWindow (UIScreen.MainScreen.Bounds);
    tabBarController = new MyTabBarController ();
    tabBarController.Delegate = new MyTabBarControllerDelegate ();
    window.AddSubview (tabBarController.View);
    window.MakeKeyAndVisible ();
    return true;
}
// This method is required in iPhoneOS 3.0
public override void OnActivated (UIApplication application)
{
}
```

清单 4-10 显示 UITabBarController 设置六个视图。在本示例中，它们都是显示不同照片的图像视图（为了清晰起见，所有六个的初始化在清单中已隐藏）。方法的后半部分尝试从 NSUserDefaults（在清单 4-10 中设置）提取自定义选项卡顺序，并在显示前重新排序选项卡。有关使用 NSUserDefaults 存储设置的更多信息，请参阅第 8 章。

### 清单 4-10: TabBar02\MyTabBarController.cs

```
public class MyTabBarController : UITabBarController
{

MyImageViewController imgController1,imgController2,imgController3,
    imgController4,imgController5,imgController6;

public MyTabBarController () : base () {}

public override void ViewDidLoad ()
{
    imgController1 = new MyImageViewController ("GoldenGate.jpg");
    imgController1.Title = "Golden Gate";
    imgController1.TabBarItem = new UITabBarItem(UITabBarSystemItem.Bookmarks, 0);
#region imgControllerX repeated 5 more times (repeated code not shown)

    // source array
    var tablist = new UIViewController[]
    {
        imgController1, imgController2, imgController3
        , imgController4, imgController5, imgController6
    };
    // this.ViewControllers = tablist; // if no customization req'd

    // sort the array according to edited preferences
    var tabOrder = new UIViewController[tablist.Length];
    var tabPrefs = NSUserDefaults.StandardUserDefaults.StringArrayForKey
        ("TabPreferences");

if (tabPrefs == null)
{
    tabOrder = tablist; // no sort saved
}
else
{
    for (int i = 0; i < tabPrefs.Length; i++)
    {
        int index = Convert.ToInt32(tabPrefs[i]);
        tabOrder[i] = tablist[index];
    }
}
this.SelectedIndex = 0; // ensures the first icon is 'blue'
this.ViewControllers = tabOrder;
}
```

如果你希望禁用选项卡顺序的编辑（并自动隐藏“编辑”按钮），请传递一个空数组，如下所示：

```
this.CustomizableViewControllers = new UIViewController[]{};
```

或者，你可以仅用 _一些_ `UIViewControllers` 填充该数组，并且仅当选项卡控制器处于编辑模式时，那些控制器才可移动。

清单 4-11 显示了委托的实现，用于跟踪编辑后的选项卡顺序并将其保存到 `NSUserDefaults`。我们使用控制器上的 `Tag` 值作为其数组位置的引用，并将该列表存储为逗号分隔的字符串。你的实现可能有所不同——这只是持久化更改的一种方法。

### 清单 4-11: TabBar02\MyTabBarControllerDelegate.cs

```
public class MyTabBarControllerDelegate : UITabBarControllerDelegate
{
    public MyTabBarControllerDelegate() : base() {}
    public override void FinishedCustomizingViewControllers
    (UITabBarController tabBarController,
    UIViewController[] viewControllers, bool changed)
    {
        if (changed)
        {
            var tabOrderList = new List<string>();
            foreach (var item in viewControllers)
            {
                tabOrderList.Add(item.TabBarItem.Tag.ToString());
            }
            NSArray array = NSArray.FromStrings(tabOrderList.ToArray());
            NSUserDefaults.StandardUserDefaults["TabPreferences"] = array;
        }
    }
}
```

