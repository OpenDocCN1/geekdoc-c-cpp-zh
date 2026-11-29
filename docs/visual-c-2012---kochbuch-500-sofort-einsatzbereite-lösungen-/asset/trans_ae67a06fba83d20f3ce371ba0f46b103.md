

点击“确定”后，在设计视图中即可看到已“继承”的窗体。蓝色标签指示其来源：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_161_0.png)

在解决方案资源管理器中，除了新添加的 Form2.cs 之外，还可以发现一个新添加的对命名空间 FirmaLibrary 的引用：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_161_1.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_161_2.png)

由于我们不需要默认生成的启动窗体 Form1.cs，因此在解决方案资源管理器中删除 Form1.cs（通过上下文菜单）。

如果此时按 F5 编译，将会收到一条错误消息，因为启动窗体 Form1 已不存在。在解决方案资源管理器中打开文件 Program.cs，并在 Main 方法中更改调用 ...

```
Application.Run(new Form1());
```

... in

```
Application.Run(new Form2());
```

## 补充界面

我们从 KundenForm 继承的不仅仅是文本框和标签，还有三个方法 clearTextBoxes、getTextBoxes 和 setTextBoxes，我们现在要对其进行测试。因此请放大 Form2 并添加四个按钮和一个列表框：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_162_0.png)

## 源代码

在已有的源代码中可以注意到，现在不再从类 Form 继承，而是从 FirmaLibrary.KundenForm 继承。

> 注意：在继承层次结构中，类 FirmaLibrary.KundenForm 已插入到 Form2 和 Windows.Forms.Form 之间！

```
public partial class Form2 : FirmaLibrary.KundenForm
{
    ...
}
```

一个字符串数组封装了输入掩码的值：

```
private string[] values;
```

通过“删除”按钮测试基类的 clearTextBoxes 方法：

```
private void button3_Click(object sender, EventArgs e)
{
    this.clearTextBoxes();
}
```

按钮 "=>" 用于测试继承的 getTextBoxes 方法。为进行控制，返回的字符串数组内容将在列表框中显示：

```
private void button1_Click(object sender, EventArgs e)
{
}
```

字符串数组被填充：

```
values = this.getTextBoxes();
for (int i = 0; i < values.Length; i++)
    listBox1.Items.Add(values[i].ToString());
if (values[0] == "")
    MessageBox.Show("Geben Sie einen Kunden-Code ein!");
}
```

最后，通过 "<=>" 按钮测试反向方向，即继承的方法 setTextBoxes。

```
private void button2_Click(object sender, System.EventArgs e)
{
    this.setTextBoxes(values); // füllt die Textboxen
    listBox1.Items.Clear();
}
...
```

## 测试

你输入的内容完全无关紧要，因为这只是一个测试窗体，尚未连接到数据源。

建议按以下顺序操作按钮：

- `"=>" `（四个文本框的内容出现在列表框中），
- `"删除",`
- `"<="`

在这个循环结束时，输入掩码应恢复到其初始状态：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_164_0.png)

## 备注

- 即使你用 VB 而不是 C# 编写测试项目，也完全无关紧要，因为从包含在程序集 `FirmaLibrary.dll` 中的窗体无法看出它是用哪种编程语言创建的。这正是 .NET 跨语言组件化开发理念的体现！

- 测试时，可能需要频繁在母窗体项目和继承项目之间来回切换。此时请始终注意在项目资源管理器中检查对 `FirmaLibrary` 的引用是否存在，如有需要，可通过上下文菜单 `Verweis hinzufügen` 来补充它...

## R54 从现有控件继承

在 .NET 实践中，经常需要扩展工具箱中包含的控件的功能。当然，为此会使用强大的 .NET 继承机制。

Visual Studio 帮助对此给出了以下指导：

- 你的项目可以是任意类型，例如 Windows 窗体应用程序项目或 Windows 控件库项目（如果选择 Windows 控件库项目，可以跳过以下两个步骤）。

- 选择菜单 `Projekt(Geerbtes Steuerelement hinzufügen...`。将显示对话框 `Neues Element hinzufügen`。

- 选择 `Benutzerdefiniertes Steuerelement`，以将新的自定义控件添加到项目中。

在代码编辑器中查找指定要从中继承的基类（通常是 Control）的行，并将基类名称更改为要从中继承的控件的名称。

本示例展示了一条稍微简单一点的路径，即使用空类的骨架作为起点。作为“试验品”，我们将使用一个“手工编织”的、从 Button 类继承的控件。

我们的 Button 后代的微小改进：

- 红色边框，
- 按下时按钮应变为黄色。

## 类 CNewButton 的源代码

打开一个新的常规 Windows 窗体应用程序项目。通过菜单 项目|添加类... 添加一个名为 CNewButton 的新类。

```
...
Binden Sie zusätzlich die folgenden beiden Namensräume ein:
using System.Windows.Forms;
using System.Drawing;
namespace WindowsFormsApplication1
{
```

重要的是，你要将新类 CNewButton 声明为 Button 类的后代：
public class CNewButton : Button // erbt von Button-Klasse!
一个用于按钮空闲状态颜色的状态变量：
private Color bc;
构造函数接收按钮的文本(xt)、左上角(x,y)、高度(h)和宽度(b)：
public CNewButton(string xt, int x, int y, int h, int b)
{
    this.Text = xt;
    this.Bounds = new Rectangle(new Point(x,y), new Size(b, h));
    bc = this.BackColor; // geerbte Standardfarbe "merken"
}
OnPaint 事件方法被重写，以便可以在传递的 Graphics 对象上绘制红色边框：
protected override void OnPaint(PaintEventArgs e)
{
base.OnPaint(e); // Aufruf der Basisklassemethode
Graphics g = e.Graphics;
Pen p = new Pen(Color.Red, 3);
g.DrawRectangle(p, this.ClientRectangle); // rote Umrandung
}
```

注意：不要忘记在开头调用 base.OnPaint，否则将出现一个黑色方块而不是按钮！

还必须重写事件处理程序 OnMouseDown/OnMouseUp，以便能够更改背景颜色：

```
protected override void OnMouseDown(MouseEventArgs e)
{
    base.OnMouseDown(e);
    this.BackColor = Color.Yellow;
}

protected override void OnMouseUp(MouseEventArgs e)
{
    base.OnMouseUp(e);
    this.BackColor = bc;
}
}
```

## 测试界面

在启动窗体 (Form1) 上放置一个带有标签“添加”的普通按钮（我们的新 NewButton 将在运行时创建）。

## 源代码 Form1

```
public partial class Form1 : Form
{
```

我们用一条语句创建并初始化新按钮：

```
private CNewButton nb = new CNewButton("Bitte klicken!", 100, 50, 100, 300);
```

既然我们想用新按钮做一些更有用的事情，它至少应该对 Click 事件做出反应（当然，它是从基类继承了这种能力）。在 Form1 的构造函数代码中，我们将新按钮的 Click 事件与一个事件处理程序连接起来：

```
public Form1()
{
    InitializeComponent();
nb.Click += new EventHandler(nb_Click);
}
```

要使新按钮可见或不可见，必须将其添加到 Form1 的 Controls 集合中或从中将其删除。

```
private void button1_Click(object sender, EventArgs e)
{
    if (button1.Text == "Hinzufügen")
    {
        this.Controls.Add(nb);        // neuen Button hinzufügen
        button1.Text = "Entfernen";
    }
    else
    {
        this.Controls.Remove(nb);     // neuen Button entfernen
        button1.Text = "Hinzufügen";
    }
}
```

我们必须完全“手动”添加新按钮的事件处理程序（Visual Studio 在此不提供支持！）：

```
private void nb_Click(object sender, EventArgs e)
{
    MessageBox.Show("Der neue Button wurde geklickt!");
}
```

## 测试

程序启动后，单击按钮，即可像鬼魅一样添加巨大的新按钮或使其再次消失。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_167_0.png)

