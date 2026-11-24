

![](img/5c938370611bc26a999128688b854a97_438_0.png)

图 21.6 新建 iOS 项目 iPhone_1

在 Xcode 窗口左上角（状态窗口之前），有一个下拉菜单，可让你选择运行应用程序的位置。因为我们不是开发直接在 iPhone 上运行的应用程序，所以你希望 SDK 设置为与 iPhone 模拟器一起运行。从下拉菜单中选择 iPhone Retina（4 英寸 64 位）模拟器，如图 21.7 所示。如果你想在较小的屏幕尺寸上测试应用程序，例如 iPhone 4 的 3.5 英寸屏幕，可以在此处选择。对于本练习，我们将只针对 4 英寸屏幕。

![](img/5c938370611bc26a999128688b854a97_439_0.png)

图 21.7 选择 iPhone 模拟器

## 输入你的代码

现在我们准备好修改一些项目文件了。请注意，为你创建了一个名为 `CMAppDelegate` 的类。你创建的每个新 iOS 应用程序都会创建一个 _应用程序委托_ 子类。通常，在这个类中包含控制应用程序执行的方法。这包括应用程序启动时、进入和离开后台时、系统告知其内存使用过多时以及终止时该做什么。本章中的两个示例都不会对这个类进行任何更改。

还为你创建了第二个类，名为 `CMViewController`。如你所见，Xcode 在相应的 `.h` 和 `.m` 文件中为你创建了接口和实现部分。视图控制器负责管理 iPhone 显示器上一个或多个“视图”的显示。本应用程序中只有一个视图，如图 21.1 所示。应用程序呈现许多不同的视图，因此拥有多个视图控制器来管理它们，这并不罕见。

因此，我们的视图控制器类将负责处理按下标记为 1 的按钮的事件。我们将在那里定义一个方法来响应该动作，当它在 iPhone 窗口中发生时，在我们的示例中，即按下按钮。你很快就会看到如何建立该事件与特定方法执行之间的连接。

你的对象还可以具有实例变量，其值对应于 iPhone 窗口中的某个控件，例如标签上的名称或可编辑文本框中显示的文本。这些被称为 _出口_，你将看到如何将实例变量连接到 iPhone 窗口中的实际控件（出口）。

对于我们的第一个应用程序，我们需要一个响应按下标记为 1 的按钮动作的方法。我们还需要一个出口变量，它包含（除其他信息外）要在 iPhone 窗口顶部创建的标签中显示的文本。

编辑文件 CMViewController.h 以添加名为 display 的新 UILabel 属性，并声明名为 click1 的操作方法来响应按钮的按下。你的接口文件应如程序 21.1 所示。（文件头部自动插入的注释行在此不显示。）

## 程序 21.1 CMViewController.h

单击此处查看代码图像

```
#import <UIKit/UIKit.h>

@interface CMViewController : UIViewController

@property (strong, nonatomic) IBOutlet UILabel *display;

- (IBAction) click1;

@end
```

请注意，iPhone 应用程序导入头文件 <UIKit/UIKit.h>。该头文件反过来导入其他 UIKit 头文件，类似于 Foundation.h 头文件导入你需要的其他头文件，例如 NSString.h 和 NSObject.h。

你添加了一个属于 UILabel 类的名为 display 的属性。这将是一个出口属性，它将连接到一个标签。当你设置此属性的文本字段时，它会更新窗口中标签的相应文本。为 UILabel 类定义的其他方法允许你设置和检索标签的各种属性，例如其颜色、行数和文本大小。

随着你深入了解 iOS 编程，你会想在接口中使用其他类，我们在此不予描述。其中一些类的名称能让你了解其用途：UITextField、UIFont、UIView、UITableView、UIImageView、UIImage、UISlider 和 UIButton。

display 属性是一个出口，在属性声明中，请注意使用 IBOutlet 标识符。IBOutlet 在 UIKit 头文件 UINibDeclarations.h 中实际上被 #define 为空。（也就是说，它在源文件中被预处理器字面替换为空。）然而，它是必需的，因为 Xcode 在读取你的头文件时会查找 IBOutlet，以确定哪些变量可以用作出口，并可以连接到接口中的相应 UI 元素。

click1 方法被定义为返回 IBAction 类型的值。（这在 UINibDeclarations.h 头文件中被定义为 void。）与 IBOutlet 类似，Xcode 在检查你的头文件时使用此标识符来识别可以用作操作的方法，即可以响应在用户界面编辑器中布置的控件激活时发生的事件的方法。

现在是时候修改你类的相应 CMViewController.m 实现文件了。在这里，你将为 `display` 属性合成访问器方法。
现在编辑你的实现文件，添加 `@synthesize` 指令和 `click1` 方法定义，如程序 21.1 所示。（请注意，Xcode 在你的实现文件中添加了一些“存根”方法，我们不会对其进行修改。）

## 程序 21.1 CMViewController.m

单击此处查看代码图像

```
#import "CMViewController.h"

@interface CMViewController ()

@end

@implementation CMViewController

@synthesize display;

- (IBAction) click1
{
    display.text = @"1";
}

- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.
}

- (void)didReceiveMemoryWarning
{
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

@end
```

请注意，Xcode 为你的类添加了一个类扩展，你可以使用它来定义私有方法和属性：

@interface ViewController ()

@end

私有方法是仅在类的实现部分内使用的方法。（第 11 章“类别和协议”介绍了类扩展。）

`click1` 方法通过设置 `UILabel` 的 `text` 属性，将出口变量 `display` 设置为字符串 `1`。在将按钮按下连接到此方法的调用后，它可以执行将 `1` 放入 iPhone 窗口显示区的所需操作。要建立连接，你现在必须学习如何使用 Xcode 内置的界面设计工具。

## 设计界面

在图 21.4 和 Xcode 主窗口中，请注意一个名为 Main.storyboard 的文件。故事板文件包含有关程序用户界面的信息，包括其窗口、按钮、标签、选项卡栏、文本字段等信息。它还可以描述程序执行过程中采取的操作所要进行的过渡信息（例如，如果有人按下选项卡栏上的第一个选项卡按钮会发生什么）。在过去，iOS 开发者传统上使用 XIB（或历史上称为 NIB）文件来设计用户界面。这仍然可以做，但故事板是 Xcode 创建的默认文件，并且比使用 XIB 文件更强大。

当然，你还没有用户界面！那是下一步。

从左侧窗格中选择 Main.storyboard 文件。这将使界面设计工具出现，如图 21.8 所示。右侧窗格显示 iPhone 的主窗口，默认情况下它是空的并且带有灰色背景。

![](img/5c938370611bc26a999128688b854a97_442_0.png)

图 21.8 UI 设计窗格

## 注意

此处描绘的窗口是针对 iPhone 5 提供的更长屏幕。如果你想编写也支持 iPhone 4（或更早型号）的应用程序，请考虑窗口的布局以适应较小的屏幕长度。

从“查看”菜单中选择“实用工具”，然后选择“显示属性检查器”。你的窗口应如图 21.9 所示以其显示格式之一出现。

![](img/5c938370611bc26a999128688b854a97_443_0.png)

图 21.9 查看实用工具窗格

（如果你想尝试将屏幕与图示匹配，请查看编辑器和视图栏中选定的各种选项。此图显示了最右上角窗格中的属性检查器和最右下角窗格中的对象库，处于图标视图模式。我们还折叠了“视图控制器场景”，即第二个最左侧窗格，以节省空间。）

我们要做的第一件事是将 iPhone 的窗口设置为浅灰色。为此，首先单击中间窗格中 iPhone 窗口内部。

如果你向下查看检查器窗格的“视图”部分，你会看到一个名为背景的属性。单击背景旁边白色填充矩形内部以调出颜色选择器

