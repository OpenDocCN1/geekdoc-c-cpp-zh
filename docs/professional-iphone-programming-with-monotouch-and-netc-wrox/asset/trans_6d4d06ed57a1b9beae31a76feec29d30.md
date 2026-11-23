

![](img/8b5a616556444d23bb432b7d662a9d57_52_0.png)

FIGURE 2-6

- 3. 库窗口底部现在列出了四个选项卡：Inheritance、Definitions、Outlets 和 Actions。目前，你需要选择 Outlets 选项卡并单击 + 按钮来添加新的出口。将出口命名为 myButton 并按 Enter 保存。你可以选择输入类型，也可以将此类型保留为 “id”。你应该会看到类似图 2-7 的内容。

- 4. 你可能已经注意到，你尚未告诉你的出口需要关联哪个按钮。为此，你使用检查器（图 2-8 中最右侧的窗口）在 AppDelegate 类的出口与窗口上的实际按钮之间创建连接。首先从主 Interface Builder 窗口（从左数第三个窗口）中选择 AppDelegate。然后，在检查器中选择 Connections 选项卡（带有白色箭头的蓝色图标的选项卡）。你的出口将在此显示；然后你需要从检查器的出口单击并拖动（以创建连接）到窗口上的实际按钮。图 2-8 展示了此过程。

现在你已创建此连接，出口已设置并可在代码中使用。参见本章后面的“使用 Interface Builder 的 Hello World”部分，了解其工作原理。

![](img/8b5a616556444d23bb432b7d662a9d57_52_1.png)

FIGURE 2-7

![](img/8b5a616556444d23bb432b7d662a9d57_53_0.png)

FIGURE 2-8

## 设置动作

当发生某个事件时，_动作_ 就是发出的一条消息。这与 .NET 中的事件概念非常相似。MonoTouch 所做的是将这些动作作为强类型分部方法从触发事件的控件中公开。你可以在下一部分中阅读更多相关内容。

动作的设置方式与出口的设置类似，即使用库类部分创建新动作，然后将此动作连接到按钮上的方法。

- 1. 就像创建出口时所做的那样，你创建一个新动作并为其命名。
- 2. 同样，以与出口相同的方式操作，你选择 Actions 选项卡并单击 + 按钮来添加新动作。你应该将此动作命名为 buttonPressed 以与示例图片保持一致。Interface Builder 会自动在方法末尾添加一个冒号。这用于表示该方法是 Objective-C 中的方法，但在使用 MonoTouch 时保留它也无害。
- 3. 你应该会在 AppDelegate 检查器 Connections 选项卡中注意到一个名为 Received Actions 的新部分，其中包含新动作。将此新动作单击并拖动到按钮上。这次，当你释放时，你应该会注意到按钮上弹出一个可用动作列表。有关示例，请参见图 2-9。

你可能希望与按钮关联的动作是 TouchUpInside 方法。这意味着用户触摸了按钮并刚刚松开。

![](img/8b5a616556444d23bb432b7d662a9d57_54_0.png)

FIGURE 2-9

在 Interface Builder 中关联动作只需这些步骤。参见下一部分，了解如何使用此动作。

## 使用 Interface Builder 的 Hello World

现在你已很好地了解出口和动作的相关内容，本部分展示了如何在 MonoTouch 中使用这些出口和动作来做一些简单的事情，例如当有人单击按钮时更改按钮文本。如果你未阅读出口和动作部分，我建议你先阅读，因为本部分解释了如何在 MonoTouch 中使用它们。

一旦你保存了先前创建的 MainWindow.xib 文件，打开 MainWindow.xib.designer.cs 文件并查看自动创建的内容。你的设计器文件应类似于清单 2-1。

### 清单 2-4: MonoTouch 生成的 AppDelegate 设计器文件

```
[MonoTouch.Foundation.Register("AppDelegate")]
public partial class AppDelegate {
	private MonoTouch.UIKit.UIWindow __mt_window;
	private MonoTouch.UIKit.UIButton __mt_myButton;
	#pragma warning disable 0169
	[MonoTouch.Foundation.Export("buttonPressed:")]
	partial void buttonPressed (MonoTouch.UIKit.UIButton sender);
	[MonoTouch.Foundation.Connect ("window")]
	private MonoTouch.UIKit.UIWindow window {
		get {
			this.__mt_window =
				((MonoTouch.UIKit.UIWindow)(this.GetNativeField("window")));
			return this.__mt_window;
		}
		set {
			this.__mt_window = value;
			this.SetNativeField("window", value);
		}
	}
	[MonoTouch.Foundation.Connect ("myButton")]
	private MonoTouch.UIKit.UIButton myButton {
		get {
			this.__mt_myButton =
				((MonoTouch.UIKit.UIButton)(this.GetNativeField("myButton")));
			return this.__mt_myButton;
		}
		set {
			this.__mt_myButton = value;
			this.SetNativeField("myButton", value);
		}
	}
}
```

> 不应编辑设计器文件，因为每次在 Interface Builder 中编辑 .xib 时，此文件都会自动生成。

从这个设计器文件可以看出，它创建了一个分部类，与 Main.cs 文件中的 AppDelegate 类配合使用。你还可以看到有一个名为 buttonPressed 的分部方法，它表示你创建的动作。你还有一个名为 myButton 的实例变量，它表示你为按钮创建的出口。

如果你转到 Main.cs 文件中另一个分部 AppDelegate 类所在的位置，就可以开始针对 myButton 变量编写代码。由于你知道它是 UIButton 类型，因此可以获得完整的 IntelliSense。因为你是通过 Interface Builder 添加按钮的，所以不需要添加任何额外代码来初始化按钮——这会自动完成。

要捕获按钮被按下的事实，你需要创建一个分部 buttonPressed 方法，并通过运行自己的代码来处理该动作。对于此示例，只需使用 SetTitle 方法将按钮文本更改为 Clicked，其中传入按钮标题和应显示的控件状态——此示例中只需使用 Normal。你的 Main.cs 应最终类似于清单 2-2。

### 清单 2-2: 使用 Interface Builder 控件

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
    }
    return true;
}

partial void buttonPressed (UIButton sender)
{
    myButton.SetTitle("Clicked", UIControlState.Normal);
}

// This method is required in iPhone OS 3.0
public override void OnActivated (UIApplication application)
{
}
}
```

要运行代码，你可以单击 MonoDevelop 中的齿轮图标（如图 2-10 所示）。键盘快捷键爱好者可以使用 Alt+Cmd+Enter 执行相同操作。这将编译你的应用程序，自动打开 iPhone 模拟器，将你的应用程序安装到模拟器中，并启动你的应用程序。

![](img/8b5a616556444d23bb432b7d662a9d57_56_0.png)

如果一切顺利，你应该会看到类似图 2-11 的屏幕。当你单击按钮时，文本应更改为 Clicked，应用程序最终将类似图 2-12 的样子。

![](img/8b5a616556444d23bb432b7d662a9d57_57_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_57_1.png)

## 纯代码中的 Hello World

因为使用 Interface Builder 开发完全是可选的，本部分展示了如何使用代码构建与前一部分相同的应用程序。

要开始，你再次创建一个新的 iPhone 窗口式项目。这会自动创建 MainWindow.xib 和设计器文件，但这次你不会使用它们。相反，你将在 FinishedLaunching 方法中编写所有代码。

> > 如果 FinishedLaunching 方法在 10 秒内未返回，iPhone OS 会终止你的应用程序。管理此问题的最佳方法是创建一个作为主窗口子视图的新视图，并将要执行的任何任务添加到该视图中，而不是直接添加到 FinishedLaunching 方法中。由于这是一个简单示例，这无关紧要。

