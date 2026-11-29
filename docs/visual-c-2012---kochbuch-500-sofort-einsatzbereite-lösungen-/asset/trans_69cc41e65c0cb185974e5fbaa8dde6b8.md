
## R5 将控制台程序移植到 Windows

不仅是令人沮丧的黑色文本屏幕，还有那种计算机强制规定用户输入顺序的繁琐操作，都会让你感到眼中有刺。这应该是你从控制台应用程序转向 Windows 应用程序的重要原因（参见以下示例）。

## 任务

使用 Windows Forms 应用程序解决与示例中相同的问题（三个整数的最大值确定）：

- R1 应用 EVA 原则

## 解决方案建议

启动 Visual Studio 并打开一个新项目（“Visual C#”，“Windows 窗体应用程序”）。将名称设置为例如“Maximum3”：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_42_0.png)

按 F4 将 Form1 的属性窗口置于前台，并重新设置启动窗体 Form1 的 Text 属性（即标题栏的标签）：“三个数的最大值”。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_43_0.png)

从工具箱 (Strg+Alt+X) 将控件（3 个 TextBox、1 个 Button、4 个 Label）按照下图拖放到 Form1 上，并同样重新设置它们的某些 Text 属性：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_43_1.png)

## 编程

双击 button1 会自动打开 (partial) 类 Form1 的代码窗口，其中已准备好 Click 事件处理程序的框架代码。在此需要注意一个对初学者重要的提示，这也适用于未来：

> 提示：通常情况下，你不应该自己输入事件处理程序的框架代码，而应始终让 Visual Studio 生成！

```csharp
using System;
using System.Windows.Forms;
...
namespace Maximum3
{
 public partial class Form1 : Form
 {
 ...
 private void button1_Click(object sender, EventArgs e)
 {
 // Hier müssen Ihre C#-Anweisungen eingefügt werden!
 }
 }
}
```

用所需的语句填充事件处理程序的主体，以便完整的事件处理程序最终如下所示：

```csharp
private void button1_Click(object sender, EventArgs e)
{
 try
 {
 int a = Convert.ToInt32(textBox1.Text); // Eingabe a
 int max = a; // Initialisieren von max
 int b = Convert.ToInt32(textBox2.Text); // Eingabe b
 if (b > max) max = b; // Bedingung
 int c = Convert.ToInt32(textBox3.Text); // Eingabe c
 if (c > max) max = c; // Bedingung
 label1.Text = "Das Maximum ist " + max.ToString() + "!"; // Ergebnisausgabe
 }
 catch(Exception ex)
 {
 MessageBox.Show(ex.Message, "Fehler"); // Fehlermeldung
 }
}
```

**提示：**与控制台应用程序相比，你会发现输入和输出变得简单且清晰得多！

## 测试

保存项目后，按 F5 键（或单击 Visual Studio 工具栏上相应的带绿色三角形的小按钮）编译并启动程序。

如果将程序操作与控制台应用程序进行比较，你会发现 Windows 编程的一个主要特点：不再存在用户输入的固定顺序！你可以使用 Tab 键在操作界面的各个组件之间移动输入焦点！

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_45_0.png)

在我们的示例中，只能输入整数。但得益于 try-catch 块的错误处理，程序在输入错误时不会崩溃，而是会显示一条礼貌的消息：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_45_1.png)

### 备注

- 与控制台示例一样，这里也是 C# 语句，只不过它们现在位于事件处理方法（事件处理程序）中。

- 与控制台应用程序（ReadLine/WriteLine）不同，数字的输入/输出稍微麻烦一些。它们的值最初包含在三个文本框的 Text 属性中，必须借助 Convert 类将数据类型从 String 转换为 Integer。结果输出则正好相反，使用已知的 ToString 方法，其结果被赋值给 label1 的 Text 属性。

- 与控制台应用程序一样，class Program 去哪里了？打开“解决方案资源管理器”（菜单“视图/解决方案资源管理器”），双击文件 Program.cs。从其内容可以看出，C# 基础并未被动摇。不过，主程序现在仅负责初始化 Windows 应用程序和创建窗体。你需要编写的特定代码已被移至 Form1 类。

## R6 在 ListBox 中显示值

现在你已经尝到了甜头，想要尝试稍微高级一些的 Windows 应用程序。毕竟，Visual Studio 不仅拥有 Label、TextBox 和 Button 这样简单的控件，还拥有一整套吸引人且功能强大的控件。

## 任务

将控制台程序

- R4 将计算移至方法中

转换为 Windows 窗体应用程序，并在 ListBox 中显示数字序列。输入不仅应允许整数，还应允许浮点数。

## 解决方案建议

由于你已经在前一个示例中练习了一般步骤，以下说明将仅限于特定内容。

下图用于设计用户界面，仅供参考。一个 TextBox 用于输入数字，这些数字将通过 Enter 键导入 ListBox。为了方便操作和显示，还预留了两个 Button 和三个 Label 控件。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_46_0.png)

## 编程

首先将以下代码输入到 `Form1` 类中，这与你从相应的控制台应用程序中已知的代码类似：

```csharp
public partial class Form1 : Form
{
    private double[] arr;
    private double max, min;
    private string av;
    // globale Variablen deklarieren

    private void berechne()
    {
        double sum = arr[0];
        min = arr[0]; max = arr[0];
        // lokale Variablen deklarieren und initialisieren
        // globale Variablen initialisieren
        int n = arr.Length - 1;
        for (int i = 1; i <= n; i++)
        {
            if (arr[i] > max)
                max = arr[i];
            else
                if (arr[i] < min) min = arr[i];
            sum += arr[i];
        }
    }
```

计算平均值：

```csharp
double d = sum / (n + 1);
av = d.ToString("#0.00"); // globale Variable zuweisen
}
```

下面针对 `textBox1` 的 `KeyUp` 事件的事件处理程序会在按下 Enter 键时将条目传输到 `listBox1`。随后会清除文本框中的条目，以便准备好新的数字输入。

> 提示：不要手动输入这些事件处理程序的框架代码，而是通过属性窗口的 `Ereignisse` 页面（F4）生成！

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_47_0.png)

| 属性 | 解决方案资源管理器 |
|---|---|

```csharp
private void textBox1_KeyUp(object sender, KeyEventArgs e)
{
    if ((e.KeyCode == Keys.Enter) & (textBox1.Text != String.Empty)) // Enter-Taste
    {
        listBox1.Items.Add(textBox1.Text); // TextBox => ListBox
        textBox1.Text = String.Empty; // TextBox löschen
    }
}
```

另一个事件处理程序对 Button1 的 Click 事件进行求值。ListBox 的内容被读取并复制到数组中。由于 ListBox 的第一个条目（就像数组的第一个字段一样）始终具有索引零，因此可以优雅地在 for 循环中完成复制。调用 berechne 方法后，然后显示结果：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    int n = listBox1.Items.Count; // Anzahl der ListBox-Einträge feststellen
    if (n > 0) // mindestens ein Eintrag in der ListBox
    {
        arr = new double[n]; // Array dimensionieren
        for (int i = 0; i < n; i++) try
        {
            arr[i] = Convert.ToDouble(listBox1.Items[i]); // in ListBox kopieren
            berechne(); // Methodenaufruf
        }
        catch (Exception ex) // Fehlerbehandlung
        {
            MessageBox.Show(ex.Message, "Fehler");
        }
        label4.Text = max.ToString(); // Ergebnisanzeige
        label5.Text = min.ToString();
        label6.Text = av; // Gleitkommazahl formatieren
    }
}
```

最后一个事件处理程序允许删除整个数字序列，以便重新开始：

```csharp
private void button2_Click(object sender, EventArgs e)
{
    listBox1.Items.Clear();
    arr = null; // Array freigeben
    label4.Text = String.Empty; // Anzeige löschen
    label5.Text = String.Empty;
    label6.Text = String.Empty;
}
