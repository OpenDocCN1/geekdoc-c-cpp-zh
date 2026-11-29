
要使子窗口从属于主窗口，必须设置其 MdiParent 属性。

```
f.MdiParent = this; // MDI-Hauptfenster zuordnen
f.Text = "manch|WeiderMal|VonNicht|ToolStripMenuItem.Text";
f.Anzeigen("Bild1.wmf");
f.Show();
}
```

其余调用的编程方式完全类似。

通过“窗口”菜单应设置子窗口的排列方式。为此，需设置主窗口的 LayoutMdi 属性：

## 重叠：

```
private void überlappendToolStripMenuItem_Click(object sender, EventArgs e)
{
    this.LayoutMdi(MdiLayout.Cascade);
}
```

## 水平排列：

```
private void horizontalAnordnenToolStripMenuItem_Click(object sender, EventArgs e)
{
    this.LayoutMdi(MdiLayout.TileHorizontal);
}
```

## 垂直排列：

```
private void vertikalAnordnenToolStripMenuItem_Click(object sender, EventArgs e)
{
    this.LayoutMdi(MdiLayout.TileVertical);
}
```

## 调整子窗口（Form2 至 Form5）

其余窗体无需再被告知它们已放弃独立存在并“沦为”MDI子窗口，因为这已在 Form1 的代码中处理完毕（f.MdiParent = this）。因此一切保持原样！

## 测试

程序启动后，最初只显示空白框架窗口。现在可通过“视图”菜单随意添加子窗口，并通过“窗口”菜单以不同方式排列它们。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_217_0.png)

## R68 在窗体中显示窗体

本配方将向你展示，如何——作为 MDI 应用程序的一种替代方案——不仅在普通窗体内显示其他窗体，还可以在其他控件（如 Panel 或 Button）内显示。

### 界面

单击菜单 **项目|添加 Windows 窗体...**，向启动窗体（_Form1_）添加第二个窗体（_Form2_）。

如下图所示，为两个窗体配备控件。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_218_0.png)

### Form1 源代码

```
public partial class Form1 : Form
{
    ...
}

Die Schaltfläche Zeigen:
private void button1_Click(object sender, EventArgs e)
{
    Form2 f = new Form2();
    f.TopLevel = false;
    this.Controls.Add(f);
    f.Show();
}

Die Beenden-Schaltfläche:
private void button2_Click(object sender, System.EventArgs e)
{
    this.Close();
}
```

### Form2 源代码

```
public partial class Form2 : Form
{
    ...
}

Die Schließen-Schaltfläche:

private void button1_Click(object sender, EventArgs e)
{
    this.Close();
}
```

### 测试

程序启动后，你可以多次单击“显示”按钮，目睹 Form2 的神奇增殖。

> 注意：由于生成的 Form2 实例最初完全重叠，你需要用鼠标“抓住”并拖开它们！

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_219_0.png)

### 备注

将 Form2 的 TopLevel 属性设置为 False 很重要，因为顶层控件不能添加到另一个控件中。

你也可以将 Form2 添加到 Form1 上的任何其他控件中。

### 示例：将 Form2 添加到 panel1：

```
Form2 f = new Form2();
f.TopLevel = false;
this.panel1.Controls.Add(f);
f.Show();
```

## R69 在运行时创建控件

本简单配方将展示如何不从工具箱拖放控件，而是通过代码自行创建任意控件。

任务是向窗体添加一个按钮，用于关闭该窗体。

### 界面

空启动窗体 Form1 即可！

### 源代码

```
public partial class Form1 : Form
{
    ...
}
```

在全局级别，首先声明一个 Button 类型的对象变量：

private Button button1;

在本示例中，button1 应在 Form1 初始化时创建，因此我们补充构造函数代码：

public Form1()
{
    InitializeComponent();
}

将创建 Button 类的一个实例：

this.button1 = new Button();

接着分配最重要的属性，如左上角位置 (200, 100)、尺寸（宽度 = 100，高度 = 50）和标题：

this.button1.Bounds = new Rectangle(new Point(200, 100), new Size(100, 50));
this.button1.Text = "Beenden";

新创建的按钮必须添加到 Form1 的 Controls 集合中：

this.Controls.Add(button1);

最后，我们的按钮不仅用于装饰，还应响应 Click 事件：

this.button1.Click += new System.EventHandler(this.button1_Click);

上述行也可以更简短地编写，但则不够直观：

button1.Click += button1_Click; // verkürzte Notation

此次事件处理程序的框架代码你必须完全手动输入，因为 Visual Studio 无法在此提供帮助：

private void button1_Click(object sender, System.EventArgs e)
{
    this.Close();
}

### 测试

启动后，新按钮便如鬼斧神工般出现并完成其任务：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_221_0.png)

### 备注

- 按照同样的原理，你可以在运行时创建任何控件。
- 有关事件处理的更多详情，请参见例如配方
  - R77 筛选多个 TextBox 的键盘输入

## R70 通过代码创建控件数组

将大量呈矩阵排列的控件“挤在一起”是一件相当愚蠢，甚至令人恼火的事情。这里应优先采用纯代码编程，放弃可视化设计器。除了节省时间外，还能受益于控件的像素级精确定位。

在本配方中，我们将通过代码创建一维和二维 Label 数组。为了赋予其意义，我们将使用 TrackBar 标记二维数组中的某一列，并将其内容复制到一维数组中。

### 界面

由于我们希望所有控件（包括 TrackBar）仅在运行时添加，因此一个空白窗体即可。

### 源代码

```
public partial class Form1 : Form
{
    Referenzen auf die per Code zu erzeugenden Steuerelemente:
    private Label[] labels_A; // Quell-Array
    private Label[] labels_B; // Ziel-Array
    private TrackBar tbar; // zum Markieren der zu kopierenden Spalte des Quell-Arrays
}
```

创建一维目标数组（x0, y0 = 左上角；b, h = 单元格宽度和高度；zmax = 行数）：

```
private void createArray_B(int x0, int y0, int b, int h, int zmax)
{
    labels_B = new Label[zmax]; // Label-Array instanziieren
    for (int z = 0; z < zmax; z++)
    {
        Label lb = new Label();
        lb.Bounds = new Rectangle(new Point(x0, y0 + z * h), new Size(b, h));
        lb.BorderStyle = BorderStyle.Fixed3D;
        this.Controls.Add(lb); // Label zum Formular hinzufügen
        labels_B[z] = lb; // Label in Array eintragen
    }
}
```

我们生成二维源数组（x0, y0 = 左上角；b, h = 单元格宽度和高度；zmax, smax = 行数和列数）：

```
private void createArray_A(int x0, int y0, int b, int h, int zmax, int smax)
{
    labels_A = new Label[zmax, smax]; // Label-Array instanziieren
    Random rnd = new Random();
    for (int z = 0; z < zmax; z++)
    {
        for (int s = 0; s < smax; s++)
        {
            Label lb = new Label();
            lb.Bounds = new Rectangle(new Point(x0 + s * b, y0 + z * h), new Size(b, h));
            lb.BorderStyle = BorderStyle.Fixed3D;
            this.Controls.Add(lb); // Label zum Formular hinzufügen
            double wert = rnd.Next(100); // Zufallszahl erzeugen und
            lb.Text = wert.ToString(); // ... in Label eintragen
            labels_A[z, s] = lb; // Label in Array eintragen
        }
    }
}
```

### 添加 TrackBar 并将其定位在源数组上方：

```
tbar = new TrackBar();
tbar.Bounds = new Rectangle(new Point(x0, y0 - h), new Size(b * smax, h));
tbar.Minimum = 0; tbar.Maximum = smax - 1;
tbar.LargeChange = 1;
this.Controls.Add(tbar);
```

### 为 TrackBar 注册事件处理：

```
tbar.ValueChanged += new EventHandler(tbar_ValueChanged);
```

### 或者使用简写形式：

```
tbar.ValueChanged += tbar_ValueChanged;
```

### TrackBar 值更改时：

```
private void tbar_ValueChanged(object sender, EventArgs e)
{
    int s = tbar.Value; // die ausgewählte Spalte
}
```

### 将列复制到一维目标数组 B：

```
for (int z = 0; z < labels_A.GetLength(0); z++) // für alle Zeilen der Spalte
{
    labels_B[z].Text = labels_A[z, s].Text; // Kopieren des Wertes
}
```

### 程序启动时创建数组：

```
private void Form1_Load(object sender, EventArgs e)
{
    createArray_A(40, 70, 50, 30, 3, 4); // zweidimensional (3 Zeilen, 4 Spalten)
    createArray_B(300, 70, 50, 30, 3); // eindimensional (3 Zeilen)
}
```
