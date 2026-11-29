

## 测试

程序启动后，即会出现一个填充了随机数的二维标签矩阵。将 TrackBar 移动到某一特定列，其内容将被复制到右侧的一维矩阵中。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_224_0.png)

## 备注

- 如果示例仍然太复杂，则应首先尝试以下配方：

- R70 通过代码生成控件数组

- 当然，除了使用标签外，还可以以相同的方式生成其他控件类型的数组（TextBox、Button 等）。

## R71 访问控件数组

以“棋盘”为例，我们将演示如何为在运行时生成的控件数组配备交互式行为，即为每个字段注册事件处理程序。顺便还会使用其他技术，例如用于标记行和列的图形方法，或 Tag 属性的使用。

### 界面

除了启动窗体 Form1 之外，基本上只需要一个位于底部的标签，用于显示所单击字段的名称。

### 源代码

```csharp
public partial class Form1 : Form
{
 ...
}
```

以下方法生成一个“棋盘”。传递参数为 x0、y0（棋盘左上角）和 a（单个单元格的宽度和高度）。

```csharp
public void createChessTable(int x0, int y0, int a)
{

```

以下三条语句用于标记行和列：

```csharp
Graphics g = CreateGraphics();
g.TranslateTransform(x0, y0);
Brush b = new SolidBrush(Color.Black);
```

棋盘作为由 64 个标签控件组成的二维矩阵生成：

```csharp
Label lb = null;
Color farbe = Color.White;
```

遍历所有行：

```csharp
for (int z = 0; z < 8; z++)
{
 if (farbe.Equals(Color.Black)) farbe = Color.White;
 else farbe = Color.Black;
}
```

标记行：

```csharp
g.DrawString((8 - z).ToString(), new Font("Arial", 8), b, -30, a + z + 10);
```

遍历所有列：

```csharp
for (int s = 0; s < 8; s++)
{
 lb = new Label();
 lb.Bounds = new Rectangle(x0 + s * a, y0 + z * a, a, a);
 if (farbe.Equals(Color.Black)) farbe = Color.White;
 else farbe = Color.Black;
 lb.BackColor = farbe;
}
```

字段的标识符存储在 Tag 属性中：

```csharp
lb.Tag = (char)(s + 65) + (8 - z).ToString();
```

标记列：

```csharp
g.DrawString((char)(s + 65).ToString(), new Font("Arial", 8),
 b, s + a + 10, y0 + 8 * a);
```

注册一个共享的 Click 事件处理程序：

```csharp
lb.Click += lb_Click;
```

不要忘记：每个生成的控件都必须添加到窗体的 Controls 集合中：

```csharp
this.Controls.Add(lb);
}
}
```

Click 事件处理程序显示 Tag 属性的值：

```csharp
private void lb_Click(object sender, EventArgs e)
{
    Label lb = sender as Label;
    label1.Text = lb.Tag.ToString();
}
```

由于标记所需的图形操作，调用在窗体基类的重写 OnPaint 方法中进行：

```csharp
protected override void OnPaint(PaintEventArgs e)
{
    createChessTable(60, 20, 30);
    base.OnPaint(e);    // Basisklassenmethode aufrufen
}
```

### 测试

程序启动后，会立即呈现一个标记清晰的棋盘。单击某个字段，将显示符合国际象棋规则的字段标识符。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_226_0.png)

## R72 使用 TextBox

TextBox 毫无疑问是 Windows 用户界面中最重要的控件之一。在这个小配方中，我们将更深入地了解它。

### 界面

设计一个包含两个 TextBox 和若干按钮的界面（参见运行时截图）。将两个 TextBox 的 MultiLine 属性设置为 True。

### 源文本

```csharp
public partial class Form1 : Form
{
    ...

Text zuweisen:
private void button1_Click(object sender, EventArgs e)
{
    textBox1.Text = "Ein erster Test mit der TextBox" +
    Environment.NewLine + "Das ist die zweite Zeile!";
}

Die TextBox löschen:
private void button2_Click(object sender, EventArgs e)
{
    textBox1.Clear();
}

Ab dem 4. Zeichen wollen wir 11 Zeichen markieren:
private void button3_Click(object sender, EventArgs e)
{
    textBox1.Select(4, 11);
}

Oder als Alternative dasselbe umständlicher:
    textBox1.SelectionStart = 4;
    textBox1.SelectionLength = 11;

Selektierten Text markieren:
    textBox1.Focus();

Die Verbindung zur Windows-Zwischenablage verwaltet das Clipboard-Objekt.
Möchten Sie den selektierten Inhalt einer TextBox in die Zwischenablage kopieren, genügt der folgende Aufruf:
```

```csharp
private void button4_Click(object sender, EventArgs e)
{
    if (textBox1.SelectedText != String.Empty)
        Clipboard.SetText(textBox1.SelectedText);
    else
        MessageBox.Show("Kein Text selektiert!");
}
```

将剪贴板中的数据插入到右侧 TextBox 中：

```csharp
private void button5_Click(object sender, EventArgs e)
{
    if (Clipboard.ContainsText())
        textBox2.Text = Clipboard.GetText();
    else
        MessageBox.Show("Keine geeigneten Daten in der Zwischenablage!");
}
```

在右侧 TextBox 中显示左侧 TextBox 的第二行：

```csharp
private void button6_Click(object sender, EventArgs e)
{
    if (textBox1.Lines.Length > 1) textBox2.Text = textBox1.Lines[1];
}
```

### 测试

启动程序并测试所有功能。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_228_0.png)

如果在粘贴前没有将文本复制到剪贴板，您将会收到提示：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_228_1.png)

## R73 在 TextBox 中查找

在这个配方中，您将学习如何使用 String 类的 IndexOf() 方法在文本中进行查找。此外，还将展示如何使用 TextBox 的 SelectionStart 和 SelectionLength 属性来标记特定的文本位置。

### 界面

除了启动窗体外，基本上还需要两个 TextBox 用于输入文本和查找词，一个 Label 用于报告查找结果，以及一个 Button 用于启动查找（参见运行时截图）。

将 textBox1 的 HideSelection 属性设置为 False，MultiLine 设置为 True。

### 源代码

```csharp
public partial class Form1 : Form
{
    ...
}
```

两个全局变量，用于第一个字符的位置和要查找的字符串的长度：

```csharp
private int pos, len;
```

以下初始初始化仅用于简化工作：

```csharp
protected override void OnLoad(EventArgs e)
{
    textBox1.Text = "Willkommen in der Skatstadt Altenburg!";
    textBox2.Text = "Altenburg";
    label1.Text = String.Empty;
    pos = 0;
    button1.Select(); // Eingabefokus
    base.OnLoad(e);
}
```

查找开始：

```csharp
private void button1_Click(object sender, System.EventArgs e)
{
    if (pos == 0)
    {
        // Suche starten
        pos = textBox1.Text.IndexOf(textBox2.Text, 0);
    }
    else
    {
        // Suche fortsetzen
        if (pos > textBox1.Text.Length - 1) pos = -1; // Position zurücksetzen
        pos = textBox1.Text.IndexOf(textBox2.Text, pos + 1); // Suche ab pos fortsetzen
    }
}
```

### 显示查找结果：

```csharp
if (pos >= 0)
{
    len = textBox2.Text.Length;
    label1.Text = "Wort gefunden an Position " + pos.ToString() +
        " bis " + (pos + len - 1).ToString() + "!";
}
```

### 标记：

```csharp
textBox1.SelectionStart = pos;
textBox1.SelectionLength = len;
textBox1.Select();
}
else
    label1.Text = "Leider nichts (mehr) gefunden!";
}
...
}
```

### 测试

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_230_0.png)

提示：也可以尝试查找多次出现的字符或单词。通过重复单击按钮，将显示下一个“匹配位置”（如果存在）。

## R74 仅允许数字输入

在 TextBox 中输入时，通常只允许输入数字（包括逗号），例如价格信息。本配方展示了一种实现方法。

