


![](img/9e8943a8ec32fe260d556824a524bdf0_64_0.png)

- 6. 在“设计视图”窗口中，选择 TextBlock 控件。“属性”窗口显示 TextBlock 控件的属性。

- 7. 在“属性”窗口中，展开 TextBlock 控件的 Text 属性。将 FontSize 属性更改为 30 px 并按 Enter。该属性位于包含字体名称的下拉列表框旁边，该列表框将显示 Segoe UI。

![](img/9e8943a8ec32fe260d556824a524bdf0_64_1.png)

> 注意 前缀 px 表示字体大小以像素为单位。

- 8. 在“设计视图”窗口下方的 XAML 窗格中，检查定义 TextBlock 控件的文本。如果滚动到列表末尾，应能看到文本 FontSize="30"。使用“属性”窗口所做的任何更改都会自动反映在 XAML 定义中，反之亦然。

在 XAML 窗格中键入 FontSize 属性的值并将其更改为 36。“设计视图”窗口和“属性”窗口中 TextBlock 控件的文本字体大小将随之更改。

- 9. 在“属性”窗口中，检查 TextBlock 控件的其他属性。随意通过更改它们来进行实验，以查看其效果。请注意，在更改属性值时，这些属性会添加到 XAML 窗格中 TextBlock 控件的定义中。添加到窗体的每个控件都有一组默认的属性值，除非更改这些值，否则它们不会显示在 XAML 窗格中。

- 10. 将 **文本块** 控件的 **文本** 属性值从 **文本块** 更改为 **请输入您的姓名**。可以通过编辑 XAML 窗格中的 Text 元素或更改“属性”窗口中的值来实现此操作。（该属性位于“属性”窗口的“常规”部分中。）

- 11. 在“设计视图”窗口中选择窗体，然后再次显示“工具箱”。

- 12. 在“工具箱”中，选择并拖动 TextBox 控件到窗体上。将 TextBox 控件移动到 TextBlock 控件的正下方。

> 提示 在窗体上拖动控件时，对齐指示器会自动出现。这些指示器可提供快速的视觉提示，以确保控件整齐排列。您也可以手动编辑 XAML 窗格中的 Margin 属性，以将左边距设置为与 TextBlock 控件相同的值。

- 13. 在“设计视图”窗口中，将鼠标指针悬停在 TextBox 控件右边缘的句柄上。鼠标指针将变为双向箭头，指示可以调整控件大小。拖动 TextBox 控件的右边缘，直到其与上方 TextBlock 控件的右边缘对齐。如果看不到右边缘的句柄，请使用百分比下拉列表框控件进行缩放。

![](img/9e8943a8ec32fe260d556824a524bdf0_65_0.png)

- 14. 在选中 TextBox 控件的同时，在“属性”窗口顶部，将 Name 属性的值从 <No Name> 更改为 userName。还将 Text 属性的字体大小更改为 36 px，以与 TextBlock 控件匹配。

![](img/9e8943a8ec32fe260d556824a524bdf0_66_0.png)

> > 注意 您将在第 2 章“使用变量、运算符和表达式”中了解有关控件和变量命名规则的更多信息。

- 15. 再次显示“工具箱”。然后选择并拖动一个 Button 控件到窗体上，位于窗体上 TextBox 控件的右侧，使按钮的底部与文本框的底部水平对齐。

- 16. 在“属性”窗口中，将 Button 控件的 Name 属性更改为 ok，将字体大小设置为 36 px，并将 Content 属性（“属性”窗口的“常规”部分中）从 Button 更改为 OK，然后按 Enter。

- 17. 验证窗体上 Button 控件的标题是否更改为显示文本 OK。

- 18. 在“属性”窗口的“布局”部分中，将宽度更改为 120。窗体现在应类似于下图。

![](img/9e8943a8ec32fe260d556824a524bdf0_67_0.png)

> 注意 “设计视图”窗口左上角的下拉菜单可让您查看窗体在不同屏幕尺寸和分辨率下的呈现效果。在本示例中，已选择带有 3,000 x 2,000 分辨率的 13.5 英寸 Surface Book 的默认视图。在横向菜单右侧，两个按钮可让您在纵向视图和横向视图之间切换。

- 19. 在“生成”菜单上，选择“生成解决方案”，然后验证项目是否成功生成。

- 20. 确保“调试目标”下拉列表设置为“本地计算机”。（它可能默认为“设备”并尝试连接到 Windows 手机设备，在这种情况下，生成可能会失败。）然后，在“调试”菜单上，选择“开始调试”。

![](img/9e8943a8ec32fe260d556824a524bdf0_67_1.png)

应用程序应运行并显示您的窗体。窗体如下所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_68_0.png)

> 注意 在调试模式下运行 UWP 应用时，调试工具栏会出现在窗体顶部附近。您可以使用此工具栏跟踪用户在窗体中的导航方式，并监控窗体上控件内容的变化。暂时可以忽略此菜单；选择工具栏底部的双栏以将其最小化。

- 21. 在框中，用您的姓名覆盖现有文本，然后选择“确定”。

目前尚未发生任何情况。您需要添加一些代码来指示用户选择“确定”按钮时应发生什么，这正是您接下来要做的。

- 22. 返回 Visual Studio 2022。在“调试”菜单上，选择“停止调试”。

> 注意 您也可以选择“关闭”按钮（窗体右上角的 X）来关闭窗体、停止调试并返回 Visual Studio。

您已成功创建一个图形应用程序，而无需编写一行 C# 代码。它目前功能不多（您很快就需要编写一些代码），但 Visual Studio 2022 生成了大量代码来处理所有图形应用程序都必须执行的运行时任务，例如启动和显示窗口。在向应用程序添加自己的代码之前，了解 Visual Studio 为您生成了什么会很有帮助。以下部分介绍了这些自动生成的项目。

## 检查通用 Windows 平台应用

在“解决方案资源管理器”中，展开 MainPage.xaml 节点。将出现文件 MainPage.xaml.cs；双击此文件。窗体的以下代码将在“代码和文本编辑器”窗口中显示：

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices.WindowsRuntime;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;

// The Blank Page item template is documented at https://go.microsoft.com/fwlink/?LinkId=402352
//&cid=0x409

namespace HelloUWP
{
    /// <summary>
    /// An empty page that can be used on its own or navigated to within a Frame.
    /// </summary>
    public sealed partial class MainPage : Page
    {
        public MainPage()
        {
            this.InitializeComponent();
        }
    }
}
```

除了大量 using 指令以将大多数 UWP 应用使用的某些命名空间引入作用域之外，该文件还包含名为 MainPage 的类定义，但除此之外没什么内容。MainPage 类中有一小段称为构造函数的代码，它会调用名为 InitializeComponent 的方法。构造函数是与类同名的特殊方法。在创建类的实例时运行，可以包含用于初始化实例的代码。您将在第 7 章了解构造函数。

该类包含的代码远多于 MainPage.xaml.cs 文件中显示的几行代码，但其中大部分是根据窗体的 XAML 描述自动生成的，并且对您隐藏。此隐藏代码执行诸如创建和显示窗体以及在窗体上创建和定位各种控件等操作。

此时，您可能想知道 Main 方法在哪里，以及应用程序运行时如何显示窗体。请记住，在控制台应用程序中，Main 定义了程序的起始点。图形应用程序略有不同。

