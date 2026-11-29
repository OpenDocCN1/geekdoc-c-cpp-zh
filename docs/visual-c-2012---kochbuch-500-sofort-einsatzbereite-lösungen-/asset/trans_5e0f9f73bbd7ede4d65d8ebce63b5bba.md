

```
if (oForm == null)
 Marshal.ReleaseComObject(oForm);
 oForm = null;
```

选择数据库窗口中的窗体并赋予焦点：

```
oAccess.DoCmd.SelectObject(ObjectType: ACC.AccessObjectType.acForm,
 ObjectName: "Bericht aufrufen", InDatabaseWindow: true);
```

显示窗体并编辑其标题：

```
oAccess.DoCmd.OpenForm(FormName: "Bericht aufrufen", View: ACC.AcFormView.acNormal);
oForm = Access.Forms["Bericht aufrufen"];
oForm.Caption = "Access-Automation mit C#";
```

使用Controls集合编辑按钮Befehl1的标题：

```
dynamic oCtl = oForm.Controls["Befehl1"];
oCtl.Caption = "Report aufrufen";
Marshal.ReleaseComObject(oCtl);
oCtl = null;
oForm.SetFocus();
```

释放对象：

```
Marshal.ReleaseComObject(oForm);
oForm = null;
```

释放Application对象并允许用户关闭Access：

```
if (oAccess.UserControl)
oAccess.UserControl = true;
Marshal.ReleaseComObject(oAccess);
oAccess = null;
```

## 测试

测试数据库Test.mdb（参见图书示例）没有什么特别之处，它仅由表BGA和一个窗体组成，可以通过该窗体上的按钮调用报表Report1。

编译C#项目并点击“调用Access”按钮后，Microsoft Access会如鬼魅般启动，并出现所需的窗体，然后你可以从中调用Access中实现的打印和预览功能。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_627_0.png)

从窗体和按钮更改后的标题也可以看出，自动化正常工作。

点击“调用报表”按钮后，首先会出现预览，然后你可以从中启动打印：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_627_1.png)

## 注释

- 当然，也可以直接从C#启动打印或打印预览。但我们决定“插入”一个Access窗体作为中间层，以保持源代码的清晰可读。

- 与这里为Access窗体演示的方式相同，所有其他Access对象（表、报表、查询、模块）也可以通过Automation从任何.NET应用程序中“远程控制”。

## R196 编程并嵌入托管加载项

你希望用MS Access实现一些用内置VBA无法实现的功能。首先想到的主要是Web服务、Remoting、Windows Forms、WPF等。

访问上述功能没有直接途径，但微软开发人员留了一扇小巧且相当高效的后门。指的是在Microsoft Access中集成托管加载项的可能性，例如可以用C#或VB编程。

注意：这些加载项只能使用Visual Studio 2010创建。在Visual Studio 2012中不再提供相应支持。

Visual Studio 2010为此目的提供了“共享加载项”项目类型。你只需“再”在Access应用程序和加载项之间创建一个合适的接口。如果你现在担心要处理大量声明等，请放心，这项工作大部分由向导完成，真正只剩下纯粹的接口。

但是，Access应用程序与加载项之间可以进行哪些形式的交互？实际上几乎没有限制，在传递引用后，你可以例如访问：

- 应用程序（通过Application对象），
- 打开的窗体和报表（通过Me引用），
- 控件（属性、方法、事件）

一个小示例程序将演示这种协作。为此，我们将通过加载项提供两个方法，配置一个Access按钮，并显示一个.NET窗体来配置Access组合框。但按部就班。

### 加载项设计

启动Visual Studio，选择文件|新建|项目|其他项目类型|扩展|共享加载项：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_629_0.png)

接下来会出现一个向导，此处将编程语言选择为“Visual C#”。作为应用程序主机（步骤2），Microsoft Access即可：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_629_1.png)

第三步是设置加载项的名称和描述：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_630_0.png)

我们将以下两个选项在设计时保持勾选状态，这样加载项会在Access启动时自动加载并随时可用。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_630_1.png)

片刻之后，Visual Studio中应该会出现一个新项目，它由实际的加载项和一个设置项目组成（稍后详述）。

## 设置引用

按照项目当前的配置，编程肯定不够舒适，因为我们需要的所有数据类型/对象和常数……因此，请再添加一个对Microsoft Access 12.0 Object Library的引用。

为此，在解决方案资源管理器中单击加载项节点（上下文菜单“添加引用”），并在以下对话框的“COM”类别中选择上述库。随后，所需的引用应该会出现在你的项目中。

还需要在“.NET”类别中选择另一个引用，即程序集System.Windows.Forms。

## 加载项源代码

这样我们就可以着手编写加载项的源代码了。以下列出的清单将通过加粗的行进行补充或扩展：

```
namespace DokoAddin
{
 using System;
 using Extensibility;
 using System.Runtime.InteropServices;
}
```

对Access命名空间的支持：

```
using Access = Microsoft.Office.Interop.Access;
 using System.Windows.Forms;
```

```
[GuidAttribute("07EDA440-A614-4140-B40C-3406438688EF"), ProgId("DokoAddin.Connect")]
 public class Connect : Object, Extensibility.IDTExtensibility2
 {
```

在以下变量中，我们存储对调用Access应用程序的引用：

```
private Access.Application AccessApp;
 private Microsoft.Office.Core.COMAddIn addinInstance;
```

这里存储了一些对Access对象的引用：

```
private Access.CommandButton _button1;
 private Access.ComboBox _combo1;
 private Access.Form _form;
```

加载项与Access的首次联系：

```
public void OnConnection(object application, Extensibility.ext_ConnectMode connectMode,
 object addininst, ref System.Array custom)
 {
```

我们保存引用（需要类型化，因为只传递了Object）：

```
AccessApp = (Access.Application) application;
```

```
addinInstance = (Microsoft.Office.Core.COMAddIn)addininst;
```

当前对象（this）被传递给加载项实例：

```
addinInstance.Object = this;
```

通过上述addinInstance.Object，我们也在Access中访问加载项的成员。

我们加载项的第一个方法：

```
public void Info()
{
    MessageBox.Show("Hallo User");
}
```

通过以下方法，我们将Access对象与加载项连接。为此，我们在Access中传递所需对象的引用：

```
public void ControlsAnbinden(Access.CommandButton btn, Access.ComboBox cb,
    Access.Form frm)
{
```

保存引用：

```
_button1 = btn;
_form = frm;
_combo1 = cb;
```

从这里开始，程序可能与VBA程序不同，我们使用Access对象，只是有一个“小”区别，即这是C#：

```
_button1.Caption = "Hier geht die Post ab ...";
```

以下声明虽然对C#不是必需的，但如果缺少以下赋值，Access不会触发事件：

```
_button1.OnClick = "[Event Procedure]";
_form.OnClose = "[Event Procedure]";
```

我们填充一个Access组合框：

```
_combo1.RowSourceType = "Wertliste";
_combo1.AddItem("Zeile 1");
_combo1.AddItem("Zeile 2");
_combo1.AddItem("Zeile 3");
_combo1.AddItem("Zeile 4");
_combo1.AddItem("Zeile 5");
_combo1.AddItem("Zeile 6");
```

还要给按钮加上标题并绑定两个事件过程：

```
_button1.Caption = "ENDE"; // Nicht schön, aber möglich
_button1.Click += _button1Click;
_form.Close += _formClose;
}
```

