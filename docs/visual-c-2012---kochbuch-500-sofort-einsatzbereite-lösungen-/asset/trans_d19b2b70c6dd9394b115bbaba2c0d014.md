
```csharp
...
listeAnzeigen(al);
}

private void listeAnzeigen(List<string> gl)
{
    listBox1.Items.Clear();
    for (int i = 0; i < gl.Count; i++)
        listBox1.Items.Add(gl[i]);
}

...
// restlicher Code siehe Vorgängerrezept:
}
```

### 测试

程序按预期显示与前一个配方相同的行为。

### 注释

与 ArrayList 相比，泛型 List 提供了类型安全编程的所有优势：

- 如果你想在 List 中存储错误的数据类型，你会立即获得一个编译器错误，而不是运行时错误。

- 当你想访问泛型 List 的值时，无需进行类型转换（Typecasting）。

- 不再需要对值类型进行装箱（Boxing），因为在我们的示例中，List<string> 现在“知道”要存储哪种数据类型以及需要为其保留多少内存。

## R14 生成随机数

.NET Framework 包含一个名为 Random 的类，可用于生成随机整数值。本配方展示了随机数生成器的实现。

### 界面

在启动窗体上放置一个标签和两个 NumericUpDown 组件。此外还需要一个计时器（Interval = 1000；Enabled = True）。

为了稍微美化示例，可以将 Form1 的 FormBorderStyle 属性设置为 Fixed3D，并更改 Label1 的 Font.Size 和 Font.Bold 属性。

### 源代码

```csharp
public partial class Form1 : Form
{
    ...
    private void timer1_Tick(object sender, EventArgs e)
    {
        int uWert = (int)numericUpDown1.Value;
        int oWert = (int)numericUpDown2.Value;
        if (oWert >= uWert)
        {
            System.Random rnd = new System.Random();
            int z = rnd.Next(uWert, oWert + 1);
            label1.Text = z.ToString();
        }
        else label1.Text = String.Empty;
    }
}
```

### 测试

程序启动后，两个边界之间的随机数每秒变化一次。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_69_0.png)

### 注释

- 在我们的示例中，将两个范围边界作为参数传递给 Random 对象的 Next 方法，生成的随机数大于或等于下边界，但小于上边界。Next 方法的另外两个重载允许仅传递上边界作为参数（下边界为 0）或不带参数调用（将耗尽整个正整数范围）。

- 一个更舒适的示例请参见

- R287 编程一个图形骰子

## R15 理解迭代（平方根）

实际上，计算机本身是“愚蠢”的，它之所以显得“智能”，仅仅是因为它以高速执行原始运算操作。聪明的程序员可以利用这一点，给计算机布置那些不能立即解决，而只能通过逐步尝试才能解决的任务。这类任务的典型特征是所谓的迭代循环，它从一个初始近似值开始，并在末尾检查终止条件。循环将执行多少次，无法确切预先确定。

本配方不深入探讨数学基础，而是演示用于计算平方根的迭代循环。因此，我们放弃了由 Math 类标准提供的 Sqrt 函数，而是自行编写一个解决方案。

### 程序流程图

尽管在面向对象和面向事件的编程中，PAP 已完全过时，但它仍然非常适合用于说明迭代周期。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_70_0.png)

### 界面

输入使用文本框，输出使用标签组件。我们用一个按钮启动迭代循环。列表框并非绝对必要，但出于好奇，我们也想查看中间结果（参见运行时图像）。

### 源代码

上述 PAP 的程序化实现（结合用于输入和输出以及显示中间结果的代码）得出以下解决方案：

```csharp
public partial class Form1 : Form
{
    ...
}

// Die Schaltfläche "Quadratwurzel":
private void button1_Click(object sender, EventArgs e)
{
    double x, y, ya;
    x = Convert.ToDouble(textBox1.Text);

    // Die Quadratwurzel darf nur aus positiven Zahlen gezogen werden.
    if (x > 0)
    {
        listBox1.Items.Clear(); // Inhalt der ListBox löschen

        // Die Startnäherung:
        y = (1 + x) / 4 + x / (1 + x);

        // Wie geschaffen für unsere Iterationsschleife ist die do...while-Anweisung:
        do
        {
            ya = y;
            y = (ya + x / ya) / 2;

            // Das Zwischenergebnis anzeigen:
            listBox1.Items.Add(y.ToString());
        }
        // Die Abbruchbedingung prüfen:
        while (y < ya);

        // Das Endergebnis anzeigen:
        label1.Text = y.ToString();
    }
    else label1.Text = "Bitte geben Sie einen positiven Wert ein";
}
```

### 测试

中间结果逐步逼近最终解。你会发现，大约需要五到七次迭代才能满足终止条件，即以 double 类型足够的精度确定平方根：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_72_0.png)

### 补充

高级程序员会将上述代码（尤其是考虑到其可重用性）封装在一个名为 qWurzel 的函数中。由于测试阶段已完成，也可以省略在列表框中显示中间结果：

```csharp
public double qWurzel(double x)
{
    double y, x0 = 0;
    y = (1 / x) / 4 + x / (1 + x);
    int i = 0;
    do
    {
        ya = y;
        y = (ya + x / ya) / 2;
        i++;
    }
    while (y < ya);
    label.Text = i.ToString();
    return(y);
}
```

调用现在变得更加清晰：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    double x = Convert.ToDouble(textBox1.Text);
    if (x > 0)
    label1.Text = qWurzel(x).ToString();
    else label1.Text = "Bitte geben Sie einen positiven Wert ein!";
}
```

## R16 理解迭代（黄金分割）

所谓的“黄金分割”将一条线段 c 分为两个不相等的部分 a 和 b，使得总长度 c 与长边 a 的比等于长边 a 与短边 b 的比，因此存在以下关系：

```
c = a + b
```

和

```
c / a = a / b
```

结果产生以下二次方程，其解为 a 等于总长度 c 的 61.8%，b 等于总长度 c 的 38.2%：

```
a² - ab - b² = 0
```

那些不再那么精通数学的人可以省去计算的麻烦，而是尝试使用迭代循环来求解。

### 界面

为了以直观的方式演示黄金分割，我们使用一个进度条，其初始属性为 Minimum = 0、Maximum = 100 和 Value = 0。此外，在 Form1 上放置一个按钮和两个标签（参见运行时视图）。

### 源代码

```csharp
public partial class Form1 : Form
{
    private void button1_Click(object sender, EventArgs e)
    {
        decimal a = 0;

        // Die folgende Schleife vergrößert die Variable a in kleinen Schritten (0.001) solange, bis ihr Verhältnis zur kurzen Seite (100-a) dem Goldenen Schnitt entspricht:
        do
        {
            a += 0.001M;
            progressBar1.Value = (int)a;
        }
        while (100 / a > a / (100 - a));

        // Die Prozentanzeige der beiden Teilabschnitte:
        label1.Text = a.ToString("##0.00") + " %";
        label2.Text = (100 - a).ToString("##0.00") + " %";
    }
}
```

### 测试

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_74_0.png)

## R17 递归调用函数

我们将通过 Fibonacci¹ 数列的示例来演示，函数可以反复调用自身，从而启动一个类似迭代循环的过程。

### 界面

在启动窗体上放置一个文本框、一个按钮和一个标签（参见运行时图像）。

### 源代码

```csharp
public partial class Form1 : Form
{
    ...
}

// Die Funktion zur Berechnung der Fibonacci-Zahl für den Zeitpunkt n sieht zwar kurz und harmlos aus, hat es aber in sich:
private int berechneFibo(int n)
{
    if (n == 0) return(0);
    if (n == 1) return(1);

    // Hintereinander erfolgen hier zwei rekursive Aufrufe:
    return (berechneFibo(n - 1) + berechneFibo(n - 2));
}
```

¹ 对这些数字在各种自然过程中的非同小可角色感兴趣的读者，可以在数学基础书籍中查阅，否则理论背景无关紧要。
