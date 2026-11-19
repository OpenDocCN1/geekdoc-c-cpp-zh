

"添加服务引用"用于访问在 Windows Communication Foundation 中开发的 .svc 服务。

- 5. 将打开“添加 Web 引用”对话框。您可以搜索想要在应用程序中使用的服务。在本示例中，我们将使用在第 6.31 节中开发的基本服务。如果您开发了该服务，请使用本地主机上的 URL (http://localhost:49187/WebStrar/Service.asmx)，或使用已部署的服务：

http://venus.eas.asu.edu/WSRepository/Services/BasicThree/Service.asmx

将 URL 复制并粘贴到窗口的 URL 文本框中，然后单击“Go”。将找到三个服务并将其链接到应用程序，如图 6.13 所示。您可以为创建的代理类选择一个名称。在示例中，我们选择“myFirstServices”。单击按钮“Add Reference”。代理“myFirstServices”中的服务将被添加到应用程序堆栈中。添加服务后，它将显示在解决方案资源管理器中，如图 6.12(b) 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_383_0.png)

## 图 6.12. 将 Web 服务链接到应用程序之前和之后的解决方案资源管理器。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_383_1.png)

## 图 6.13. 在 Windows 应用程序中添加 Web 引用。

请注意，在上述步骤 2 中，您也可以选择“新建”和“网站”，并选择 ASP.Net 网站作为模板。在这种情况下，创建的应用程序将在服务器上运行，用户可以通过 Internet 使用该应用程序。

Web 应用程序和 WS 都需要部署在 Web 服务器上。但是，它们是不同的。前者是指需要用户界面的应用程序。用户可以使用浏览器访问应用程序的功能。Web 应用程序示例包括网上银行、网上购物、Web 游戏和在线考试。后者是指通过编程接口访问的一段可执行代码。任何配备人机界面的 WS 都被视为 Web 应用程序。Web 应用程序可以将所有本地函数、所有 WS 或两者作为其组件。

将远程 WS 链接到 Windows 窗体应用程序后，我们现在可以设计 GUI。图 6.14 显示了在 `Form1.cs` 中定义的 GUI。我们可以将系统工具箱（按钮、标签、文本框等）左侧的 GUI 控件（组件）拖放到 `Form1` 的空白区域，并为它们添加字符串。在本示例中，我们添加了四个按钮，并分别命名为：

- 1. **调用字符串服务**：此按钮将链接到 WS 函数 HelloWorld()，返回的字符串将显示在名为“Print String Value Here”的标签区域中。
- 2. **获取 Pi 值**：此按钮将链接到返回 Pi 值的 WS 函数 PiValue()，返回的值将显示在名为“Print Pi Value Here”的标签区域中。
- 3. **获取绝对值**：此按钮将链接到返回绝对值的 WS 函数 abs()，返回的值将显示在名为“Print Return Value Here”的标签区域中。
- 4. **添加 Pi 和 Abs 值**：此按钮将链接到由 PiValue() 加 abs() 组成的 WS 函数。和将显示在名为“Print Result Here”的标签区域中。

上述每个函数都可以被视为一个独立的应用程序。前三个应用程序各使用一个 Web 操作，而第四个应用程序使用两个 Web 操作。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_384_0.png)

## 图 6.14. 使用工具箱设计 GUI。

在将 GUI 控件（按钮、标签、文本框）添加到窗体时，默认名称为 button1、button2、label1、label2、textbox1、textbox2 等。为了使代码更易读，我们已将按钮重命名为 btnString、btnPi、btnAbs 和 btnPiAbs。我们已将标签重命名为 lblString、lblPi、lblAbs 和 lblPiAbs。我们保留 textbox1 和 textbox2 不变。请注意，重命名是在属性列表中完成的，并且必须在单击按钮并为按钮添加代码之前完成。

设计好图形界面后，绘制按钮、标签和文本框等图形项的代码会从库函数自动生成，这样我们就可以专注于执行所需功能的代码部分。在下面的代码中，我们已将添加到模板中的代码部分以粗体文本突出显示。

要添加代码，请双击窗体中的每个按钮。每次单击后，将创建一个方法模板（一个空方法）。您只需在模板中添加代码以执行按钮应完成的任务即可。下面的 C# 代码显示了所有按钮都编程完成后的完整代码。

请注意，您必须逐个按钮添加代码。您不能一次性复制所有代码。如果一次性复制代码，则按钮与代码之间的链接将不会创建。

```
using System;
using System.Windows.Forms;
using WindowsFormsApplication1.myFirstServices;// add this line
namespace WindowsFormsApplication1{
public partial class Form1 : Form {
public Form1() {
InitializeComponent();
}
private void Form1_Load(object sender, EventArgs e) { }
private void btnString_Click(object sender, EventArgs e) {
Service hw = new Service();
this.lblString.Text = hw.HelloWorld();
}
private void btnPi_Click(object sender, EventArgs e) {
Service pivar = new Service();
this.lblPi.Text = pivar.PiValue().ToString();
}
private void btnAbs_Click(object sender, EventArgs e) {
Service absvar = new Service();
int number = Convert.ToInt32(this.textBox1.Text);
int result = absvar.abs(number);
this.lblAbs.Text = result.ToString();
}
private void btnPiAbs_Click(object sender, EventArgs e) {
int number = Convert.ToInt32(this.textBox2.Text);
Service absvar = new Service();
number = absvar.abs(number);
double result = number + absvar.PiValue();
this.lblPiAbs.Text = result.ToString();
}
}
}
```

双击按钮时会生成部分代码。我们添加的代码已突出显示。首先，我们添加了命名空间，其中在图 6.13 中选择了服务名称 myFirstServices。

```
using WindowsFormsApplication1.myFirstServices;
```

该命名空间指向远程 WS Service()。如果不使用此命名空间，我们必须为每次使用 Service() 添加路径。

在四个按钮后面分别添加了四个函数，每个函数都定义了用户单击按钮时的操作：

- 1. **BtnString_Click()**：该函数首先创建 WS Service() 的一个对象，然后调用方法 HelloWorld()。返回的字符串值将分配给 lblString 区域。
- 2. **BtnPi_Click()**：该函数首先创建 Service() 的一个对象，然后调用方法 PiValue()。返回的 double 值将转换为字符串，然后分配给 lblPi 区域。
- 3. **BtnAbs_Click()**：与前两个函数不同，此函数将从 textbox1 获取输入，将其转换为整数类型，然后调用 Service() 中的 abs 函数。返回的值将显示在 lblAbs 中。
- 4. **BtnPiAbs_Click()**：该函数将调用 Service() 中的两个函数。它首先调用 abs() 函数，获取来自 textbox2 的输入。然后它调用 PiValue()，将两个数字相加，并将结果显示在 lblPiAbs 中。

编译并执行程序时，将生成应用程序 GUI。单击按钮后（如果需要，输入适当的值），结果将显示在标签区域中，如图 6.15 所示。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_386_0.png)

## 图 6.15. 基于远程 Web 服务的 Web 应用程序的图形界面。

请注意，由于此应用程序是 Web 应用程序，因此需要将其部署到 Web 服务器。另一方面，该应用程序不必是 Web 应用程序。它可以是 Windows 应用程序。例如，如果我们基于 WS 开发游戏，该游戏既可以是 Web 应用程序本身，也可以是 Windows 应用程序。在后一种情况下，应用程序可以下载到 Windows 计算机。但是，玩游戏时计算机必须有 Internet 访问权限，因为游戏将在运行时联系 WS。

在上述代码中，远程服务“Service()”被用作类来实例化对象，对象中的方法用于执行所需功能：

```
Service hw = new Service();
```

但是，引用 hw 链接的对象是一个“虚拟对象”或代理，不包含方法的代码。它为远程服务中的每个方法创建一个通道，如图 6.16 所示。

请注意，由于此应用程序是窗体应用程序，因此不需要将其部署到 Web 服务器。例如，如果我们基于 WS 开发游戏，该游戏可以是 Windows 窗体应用程序。在这种情况下，应用程序可以下载到 Windows 计算机上进行游戏。但是，玩游戏时计算机必须有 Internet 访问权限，因为游戏将在运行时联系 WS。另一方面，网站应用程序必须部署到 Web 服务器。如果我们将游戏开发为网站应用程序，可以在 Web 浏览器中玩游戏而无需下载。在下一个示例中，我们将介绍网站应用程序的开发。

