

![](img/8f0825854326e68f873b72966000c7ec_52_0.png)

图 2-6

- 3. 现在，库窗口底部有一个包含四个标签页的列表：继承、定义、出口和动作。目前，你需要选择出口标签页并单击 + 按钮来添加一个新出口。将出口命名为 myButton，然后按 Enter 保存。你可以选择输入类型，也可以将此类型保留为“id”。你应该会看到类似图 2-7 的内容。

- 4. 你可能已经注意到，你尚未告诉出口需要关联哪个按钮。为此，你需要使用检查器（图 2-8 中最右侧的窗口）在 AppDelegate 类的出口与窗口上的实际按钮之间创建连接。首先从主界面生成器窗口（从左数第三个窗口）中选择 AppDelegate。然后，在检查器中选择连接标签页（带有白色箭头的蓝色图标的标签页）。此处会显示你的出口；然后你需要从检查器的出口单击并拖动到窗口上的实际按钮（以创建连接）。图 2-8 演示了此过程。

现在你已创建此连接，出口已设置并可在代码中使用。请参阅本章后面的“使用界面生成器的 Hello World”部分，了解其工作原理。

![](img/8f0825854326e68f873b72966000c7ec_52_1.png)

图 2-7

## 设置动作

动作是在发生某个事件时触发的消息。这个概念与 .NET 中的事件非常相似。MonoTouch 会将这些动作作为触发事件的控件上的强类型分部方法公开。你可以在下一部分中阅读更多相关内容。

动作的设置方式与设置出口类似，即使用库类部分创建新动作，然后将此动作连接到按钮上的方法。

- 1. 就像创建出口时一样，你需要创建一个新动作并为其命名。

- 2. 同样，与创建出口的方式相同，你需要选择动作标签页并单击 + 按钮来添加新动作。为了与示例图片保持一致，你应该将此动作命名为 buttonPressed。界面生成器会自动在方法末尾添加冒号。这用于表示该方法是 Objective-C 方法，但在使用 MonoTouch 时保留它也无害。

- 3. 你应该会注意到，在 AppDelegate 检查器的连接标签页中有一个名为“已接收动作”的新部分，其中包含新动作。将此新动作拖动到按钮上。这次，当你松开时，应该会看到按钮的可用动作列表弹出。图 2-9 显示了示例。

你可能希望与按钮关联的动作是 TouchUpInside 方法。这意味着用户触摸了按钮并松开了它。

![](img/8f0825854326e68f873b72966000c7ec_54_0.png)

图 2-9

在界面生成器中关联动作只需执行这些步骤。请参阅下一部分，了解如何使用此动作。

## 使用界面生成器的 Hello World

现在你已充分了解出口和动作，本部分展示了如何在 MonoTouch 中使用这些出口和动作来做一些简单的事情，例如在有人单击按钮时更改按钮文本。如果你尚未阅读出口和动作部分，我建议你先阅读，因为本部分解释了如何在 MonoTouch 中使用它们。

保存先前创建的 MainWindow.xib 文件后，打开 MainWindow.xib.designer.cs 文件并查看自动生成的内容。你的设计器文件应类似于清单 2-1。

## 清单 2-1: MonoTouch 生成的 AppDelegate 设计器文件

```
[MonoTouch.Foundation.Register("AppDelegate")]
public partial class AppDelegate {

    private MonoTouch.UIKit.UIWindow __mt_window;
    private MonoTouch.UIKit.UIButton __mt_myButton;

    #pragma warning disable 0169
    [MonoTouch.Foundation.Export("buttonPressed:")]
    partial void buttonPressed (MonoTouch.UIKit.UIButton sender);

    [MonoTouch.Foundation.Connect("window")]
    private MonoTouch.UIKit.UIWindow window {
        get {
            this.__mt_window =
                ((MonoTouch.UIKit.UIWindow) (this.GetNativeField("window")));
            return this.__mt_window;
        }
        set {
            this.__mt_window = value;
            this.SetNativeField("window", value);
        }
    }

    [MonoTouch.Foundation.Connect("myButton")]
    private MonoTouch.UIKit.UIButton myButton {
        get {
            this.__mt_myButton =
                ((MonoTouch.UIKit.UIButton) (this.GetNativeField("myButton")));
            return this.__mt_myButton;
        }
        set {
            this.__mt_myButton = value;
            this.SetNativeField("myButton", value);
        }
    }
}
```

从这个设计器文件可以看出，它为 Main.cs 文件中的 AppDelegate 类创建了一个分部类。你还可以看到有一个名为 buttonPressed 的分部方法，它表示你创建的动作。你还有一个名为 myButton 的实例变量，它表示你为按钮创建的出口。

> 不应编辑设计器文件，因为每次在界面生成器中编辑 .xib 时，此文件都会自动生成。

如果你转到 Main.cs 文件（其中包含另一个分部 AppDelegate 类），就可以开始针对 myButton 变量编写代码。由于你知道它是 UIButton 类型，因此可以获得完整的 IntelliSense。因为你是通过界面生成器添加按钮的，所以不需要添加任何额外代码来初始化按钮——这会自动完成。

要捕获按钮被按下的情况，你需要创建一个分部 buttonPressed 方法，并通过运行自己的代码来处理该动作。对于此示例，只需使用 SetTitle 方法将按钮文本更改为 Clicked，其中传入按钮标题和应显示的控件状态——此示例中只需使用 Normal。你的 Main.cs 应类似于清单 2-2。

## 清单 2-2: 使用界面生成器控件

```
// The name AppDelegate is referenced in the MainWindow.xib file.
public partial class AppDelegate : UIApplicationDelegate
{
    public override bool FinishedLaunching (UIApplication app,
        NSDictionary options)
    {
        // If you have defined a view, add it here:
        // window.AddSubview (navigationController.View);

        window.MakeKeyAndVisible ();

        return true;
    }

    partial void buttonPressed (UIButton sender)
    {
        myButton.SetTitle("Clicked", UIControlState.Normal);
    }

    // This method is required in iPhoneOS 3.0
    public override void OnActivated (UIApplication application)
    {
    }
}
```

要运行代码，可以单击 MonoDevelop 中的齿轮图标（如图 2-10 所示）。键盘快捷键爱好者可以使用 Alt+Cmd+Enter 执行相同操作。这将编译你的应用程序，自动打开 iPhone 模拟器，将应用程序安装到模拟器中，并启动你的应用程序。

如果一切顺利，你应该会看到类似图 2-11 的屏幕。单击按钮时，文本应更改为 Clicked，应用程序最终将类似图 2-12。

![](img/8f0825854326e68f873b72966000c7ec_57_0.png)

图 2-11

![](img/8f0825854326e68f873b72966000c7ec_57_1.png)

图 2-12

## 代码中的 Hello World

由于使用界面生成器开发完全是可选的，本部分展示了如何使用代码构建与前一部分相同的应用程序。

首先，你再次创建一个新的 iPhone 窗口式项目。这会自动创建 MainWindow.xib 和设计器文件，但这次你不会使用它们。相反，你将在 FinishedLaunching 方法中编写所有代码。

> 如果 FinishedLaunching 方法在 10 秒内未返回，iPhone OS 会终止你的应用程序。管理此问题的最佳方法是创建一个作为主窗口子视图的新视图，并将要在此视图中执行的任何任务添加进去，而不是直接在 FinishedLaunching 方法中添加。由于这是一个简单示例，这不会有影响。

