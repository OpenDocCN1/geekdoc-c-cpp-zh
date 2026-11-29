

## 取消按钮:

```csharp
private void button1_Click(object sender, EventArgs e)
{
    textBox1.CausesValidation = false;
    textBox2.CausesValidation = false;
    textBox3.CausesValidation = false;
    button1.Focus();
}
```

不要忘记在进入文本框时重置 CausesValidation：

```csharp
private void textBox_Enter(object sender, System.EventArgs e)
{
    (sender as TextBox).CausesValidation = true;
}
```

上述 Enter 事件的共同处理在窗体加载时分配：

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    textBox1.Enter += new EventHandler(textBox_Enter);
    textBox2.Enter += new EventHandler(textBox_Enter);
    textBox3.Enter += new EventHandler(textBox_Enter);
    button1.CausesValidation = false; // 允许取消！
}
```

## 结束:

```csharp
private void button2_Click(object sender, System.EventArgs e)
{
    this.Validate();
    this.Close();
}
```

## 测试

首次尝试时，您将无法在输入无效数据后离开文本框或关闭应用程序。每次都会被无情地“弹回”，即使在日期中作弊涉及闰年也是如此。

> 注意：摆脱恶性循环的唯一方法是进行有效输入或单击取消按钮。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_276_0.png)

## 备注

- 所示的输入验证仅在直接离开控件后有意义。如果您想在单击 OK 按钮后再进行检查，最好使用该按钮的 Click 事件。
- 通过调用窗体的 Validate 方法，还可以检查最后拥有焦点的控件。

## R91 在任务栏中使用 NotifyIcon 控件

NotifyIcon 控件可让您以较小的编程工作量将图标放置在任务栏通知区域（TNA）中，并从此启动应用程序。通常，TNA 由那些在系统启动时加载但最初没有可见窗口的程序使用。本示例通过一个在后台运行的应用程序来演示编程，该程序在需要时可以显示不同时区的时间。

### 界面

在启动窗体 Form1 上，仅放置了一个填充整个客户区域的标签（Dock = Fill）。在组件托盘中，除了 NotifyIcon 控件外，还包含一个 ContextMenuStrip 和一个 Timer（Interval = 1000，Enabled = True）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_277_0.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_277_1.png)

为您创建以下上下文菜单应该不成问题（菜单编辑器在您选中 contextMenuStrip1 后会自动打开）：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_277_2.png)

在 notifyIcon1 的属性窗口中，还要分配以下属性：

- ContextMenuStrip = contextMenuStrip1
- BalloonTipText = "其他地方几点了？"
- Text = "时区"

还要为 Icon 属性指定一个合适的符号（例如地球仪）。

## Program.cs 源代码

与以往的惯例不同，必须首先对 Program.cs 文件的内容进行修改，因为我们希望防止 Form1 在程序启动后立即显示。另一方面，NotifyIcon 的图标应立即在 TNA 中可见。为此，虽然会实例化 Form1，但它不会放入由 Application.Run 方法启动的消息循环中。

```csharp
static void Main()
{
    Application.EnableVisualStyles();
    Application.SetCompatibleTextRenderingDefault(false);
    // Application.Run( new Form1());
    Form1 frm = new Form1();
    Application.Run();
}
```

## Form1.cs 源代码

```csharp
public partial class Form1 : Form
{
```

在构造函数中，我们设置气泡提示（BalloonTipText）的内容显示约 5 秒：

```csharp
public Form1()
{
    InitializeComponent();
    notifyIcon1.ShowBalloonTip(5);
}
```

一个全局变量存储相应时区与当前系统时间的差值：

```csharp
private int diff = 0;
```

计时器事件以秒为间隔触发，并在标签中显示相应的时间：

```csharp
private void timer1_Tick(object sender, EventArgs e)
{
    DateTime dat = DateTime.Now.AddHours(diff);
    this.label1.Text = dat.ToShortTimeString();
}
```

接下来是处理 NotifyIcon 上下文菜单触发的事件。在每个事件处理程序中，都会创建一个新的 Form1 实例：

```csharp
private void berlinToolStripMenuItem_Click(object sender, EventArgs e)
{
    Form1 frm = new Form1();
}
```

以下语句确保 TNA 中不会显示另一个图标（Form1 启动实例的 NotifyIcon 图标已经存在）：

```csharp
frm.notifyIcon1.Visible = false;
```

时区差值和窗体标题栏的标题将被设置：

```csharp
frm.diff = 0;
frm.Text = "Berlin";
frm.Show();
}
```

其余事件处理程序的结构类似，例如：

```csharp
private void sanFranciscoToolStripMenuItem_Click(object sender, EventArgs e)
{
    Form1 frm = new Form1();
    frm.notifyIcon1.Visible = false;
    frm.diff = -9;
    frm.Text = "San Franzisko";
    frm.Show();
}
```

单击上下文菜单中的“退出”条目时，将关闭所有 Form1 实例。为了使图标也从 TNA 中消失，必须将 NotifyIcon 的 Icon 属性额外赋值为 null：

```csharp
private void beendenToolStripMenuItem_Click(object sender, EventArgs e)
{
    this.notifyIcon1.Icon = null;
    Application.Exit();
}
```

## 测试

程序启动后，气泡提示会立即出现在任务栏图标上方，然后慢慢消失：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_279_0.png)

通过任务栏的上下文菜单打开一个实例：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_279_1.png)

此处运行了三个 Form1 实例：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_280_0.png)

## 备注

- 通常，所有可通过任务栏访问的应用程序都通过双击打开。为了在上下文菜单之外还拥有此功能，我们在 notifyIcon1 属性窗口的事件页中，将 DoubleClick 事件分配给 berlinToolStripMenuItem_Click 事件。这样，我们的图标也能响应双击，并默认显示带有当前系统时间的窗口。

- 对于大多数通过任务栏启动的应用程序（与我们的程序不同），应防止多次启动，即只允许一个实例。这种保护可以通过所谓的互斥体（Mutex）实现，它是一种特殊的系统对象，用于同步多个线程对资源的访问（请参阅我们的书 [Visual C# 2012 – 基础与专业知识]）。

## R92 在 ListView 中显示数组

对于以表格形式输出数字，通常需要一个可滚动的组件。本示例展示了如何将二维整数数组的内容显示在 ListView 中。诚然，ListView 并非操作友好的典范。它不是允许简单的索引访问，而是我们必须与 Item 和 SubItem 对象作斗争。

### 界面

一个带有 ListView 的窗体，我们为其分配属性 View = Details 和 GridLines = True，以及一个按钮就足够了（参见运行时视图）。

## 源代码

```csharp
public partial class Form1 : Form
{
...
```

### 启动按钮:

```csharp
private void button1_Click(object sender, EventArgs e)
{
```

将创建一个包含 21 行和 11 列的二维整数数组，并用 0 到 100 之间的随机数填充：

```csharp
int[,] A = new int[20, 10];          // 20 Zeilen, 10 Spalten
Random rnd = new Random();
for (int i = 0; i < A.GetLength(0); i++)   // alle Zeilen
{
    for (int j = 0; j < A.GetLength(1); j++) // alle Spalten
        A[i, j] = rnd.Next(100);
}
```

数组将传递给 ListView 的显示例程：

```csharp
showlistView(A);
}
```

现在是显示例程，它将二维整数数组作为参数接收：

```csharp
private void showlistView(int[,] M)
{
```

删除完整内容：

```csharp
listView1.Clear();
```

首先，我们要创建并标记所有列。我们从左侧（空白）边缘列开始，为其指定 20 像素的宽度和右对齐：

```csharp
listView1.Columns.Add("", 20, HorizontalAlignment.Right);
```

创建其余列并标记标题：

```csharp
for (int j = 0; j < M.GetLength(1); j++)
    listView1.Columns.Add("j.ToString()", 30, HorizontalAlignment.Center);
```

现在开始主要工作：创建所有行，标记它们并填充单元格。

```csharp
for (int i = 0; i < M.GetLength(0); i++)
```

每行需要一个新的 ListViewItem，我们同时用行号对其进行标记（左侧边缘列）：

```csharp
ListViewItem item = new ListViewItem(i.ToString());
```

现在是添加 SubItem 对象，每个对象对应数组中的一个字段：

```csharp
for (int j = 0; j < M.GetLength(1); j++)
    item.SubItems.Add(M[i, j].ToString());
```

