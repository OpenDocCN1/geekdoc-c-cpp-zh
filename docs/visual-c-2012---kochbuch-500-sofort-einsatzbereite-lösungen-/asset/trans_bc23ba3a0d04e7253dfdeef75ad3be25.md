

## 类 CComplexN 的编程

打开一个新的 Windows 窗体应用程序项目。起初可以暂时不理会启动窗体 _Form1_，因为有经验的 .NET 程序员会将代码封装在类中，而不是简单地将其添加到窗体代码中。

将实际问题合理地划分为不同的类并定义依赖关系，无疑是面向对象编程中最困难的部分，这需要一定的练习和经验，直到所需的抽象思维最终变得自然而然¹。

¹ UML（统一建模语言）为此提供了特殊的工具。

此处提出的解决方案使用了类 _CComplexN_，该类表示一个复数。该类在状态变量 _Re_ 和 _Im_（在本例中同时也是属性）中以笛卡尔坐标存储复数的值。另外两个属性 _Len_ 和 _Ang_ 以极坐标表示同一个数。不过，_Len_ 和 _Ang_ 并不会直接存储在对象中，而是通过所谓的属性方法（property procedures）分别从 _Re_ 和 _Im_ 中计算得出。

通过菜单 **项目|添加类...** 创建类的框架代码。

```
public class CComplexN
{
}
```

两个公共状态变量构成了类的“记忆”，几乎可以像属性一样使用（不是最整洁的方式，但却是最有效的）：

```
public double Re, Im; // Real- und Imaginärteil
```

构造函数将状态变量设置为初始值：

```
public CComplexN(double r, double i)
{
    Re = r;
    Im = i;
}
```

属性方法 _Ang_ 从状态变量 _Re_ 和 _Im_ 计算相位角：

```
public double Ang
{
    get
    {
        double g = 0;
        if (Re != 0)
        {
            g = 180 / Math.PI * Math.Atan(Im / Re);
            if (Re < 0) g += 180;
        }
        else
        {
            if (Im == 0)
            {
                if (Im > 0) g = 90;
                else g = -90;
            }
            return g;
        }
    }
    set
    {
        double b, l;
        b = value * Math.PI / 180;
        l = Math.Sqrt(Re * Re + Im * Im);
        Re = l * Math.Cos(b); // neuer Realteil
        Im = l * Math.Sin(b); // neuer Imaginärteil
    }
}
```

属性 _Len_ 从 _Re_ 和 _Im_ 确定模长（向量的长度）：

```
public double Len
{
    get
    {
        return Math.Sqrt(Re * Re + Im * Im);
    }
    set
    {
        double b;
        b = Math.Atan(Im / Re);
        Re = value * Math.Cos(b);
        Im = value * Math.Sin(b);
    }
}
```

特别有趣的是以下三个（静态）方法，它们重新定义了加法、乘法和除法的运算符重载。

“+”运算符获得了新的含义，它现在用于相加两个复数：

```
public static CComplexN operator +(CComplexN a, CComplexN b)
{
    CComplexN z = new CComplexN(0, 0);
    z.Re = a.Re + b.Re;
    z.Im = a.Im + b.Im;
    return z;
}
```

“*”运算符用于相乘两个复数：

```
public static CComplexN operator *(CComplexN x, CComplexN y)
{
    CComplexN z = new CComplexN(0, 0);
    z.Re = x.Re * y.Re - x.Im * y.Im;
    z.Im = x.Re * y.Im + x.Im * y.Re;
    return z;
}
```

“/”运算符用于相除两个复数：

```
public static CComplexN operator /(CComplexN x, CComplexN y)
{
    CComplexN z = new CComplexN(0, 0);
    z.Re = (x.Re * y.Re + x.Im * y.Im) / (y.Re * y.Re + y.Im * y.Im);
    z.Im = (x.Im * y.Re - x.Re * y.Im) / (y.Re * y.Re + y.Im * y.Im);
    return z;
}
```

**注意：** 你可能已经注意到，与经典的“设备编程”相比，有一个显著的区别：不再需要专门的方法来在笛卡尔坐标和极坐标之间进行转换，因为类型为 `CComplexN` 的对象已经将两种表示形式都封装为属性！

## 测试程序的用户界面

为了验证所开发类的功能，我们需要一个小型测试程序，它能够实现复数的输入和输出、运算操作的选择以及坐标表示形式的选择。

我们将使用已有的启动窗体 `Form1`，并根据下图对其进行设计。

**注意：** 将 `textBox3` 和 `textBox6` 的 `ReadOnly` 设置为 `True`，`TabStop` 设置为 `False` 也无妨，因为你只需要这两个右侧字段来显示结果。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1479_0.png)

## 测试程序的源代码

令人想起传统 DOS 时代的 EVA 原则（输入、处理、显示）在 .NET 中丝毫未失其基本重要性。

客户端源代码在原则流程上与经典的顺序式编程相符，但明显更清晰、更无障碍，因为我们使用了三个已经是复数的对象变量，而不是大量的标量变量！

```
public partial class Form1 : Form
{
    ...
}
```

所需的对象变量：

```
private CComplexN A = new CComplexN(1,1);     // Operand A
private CComplexN B = new CComplexN(1,1);     // Operand B
private CComplexN Z = new CComplexN(1,1);     // Ergebnis
```

根据设定的显示方式（矩形坐标或极坐标），以下方法将输入面板的值读入对象：

```
private void Eingabe()
{
    if (radioButton4.Checked)     // Rechteck-Koordinaten
    {
        A.Re = Convert.ToDouble(textBox1.Text);
        B.Re = Convert.ToDouble(textBox2.Text);
        A.Im = Convert.ToDouble(textBox4.Text);
        B.Im = Convert.ToDouble(textBox5.Text);
    }
    else // Polar-Koordinaten
    {
        A.Len = Convert.ToDouble(textBox1.Text);
        B.Len = Convert.ToDouble(textBox2.Text);
        A.Ang = Convert.ToDouble(textBox4.Text);
        B.Ang = Convert.ToDouble(textBox5.Text);
    }
}
```

处理例程使用加法、乘法和除法的熟悉符号执行所需的运算操作。为此，使用了类 CComplexN 中定义的运算符重载：

```
private void Verarbeitung()
{
    if (radioButton1.Checked) Z = A + B; // Addition
    if (radioButton2.Checked) Z = A * B; // Multiplikation
    if (radioButton3.Checked) Z = A / B; // Division
}
```

作为输入方法的对应方法，显示方法负责显示 A、B 和 Z，其中还包括调整输入字段的标签：

```
private void Anzeige()
{
    if (radioButton4.Checked) // Anzeige in Rechteck-Koordinaten
    {
        label11.Text = "Realteil A";
        label12.Text = "Realteil B";
        label13.Text = "Realteil Z";
        label14.Text = "Imaginärteil A";
        label15.Text = "Imaginärteil B";
        label16.Text = "Imaginärteil Z";
        textBox1.Text = A.Re.ToString(); // Anzeige Realteil A
        textBox4.Text = A.Im.ToString(); // Anzeige Imaginärteil A
        textBox2.Text = B.Re.ToString(); // Anzeige Realteil B
        textBox5.Text = B.Im.ToString(); // Anzeige Imaginärteil B
        textBox3.Text = Z.Re.ToString(); // Anzeige Realteil Z
        textBox6.Text = Z.Im.ToString(); // Anzeige Imaginärteil Z
    }
    else // Anzeige in Polarkoordinaten
    {
        label11.Text = "Betrag A";
        label12.Text = "Betrag B";
        label13.Text = "Betrag Z";
        label14.Text = "Winkel A";
        label15.Text = "Winkel B";
        label16.Text = "Winkel Z";
        textBox1.Text = A.Len.ToString(); // Anzeige Betrag A
        textBox4.Text = A.Ang.ToString(); // Anzeige Winkel A
        textBox2.Text = B.Len.ToString(); // Anzeige Betrag B
        textBox5.Text = B.Ang.ToString(); // Anzeige Winkel B
        textBox3.Text = Z.Len.ToString(); // Anzeige Betrag Z
        textBox6.Text = Z.Ang.ToString(); // Anzeige Winkel Z
    }
}
```

程序启动时的初始化，最干净的实现方式是重写基类（Form）的 OnLoad 方法：

```
protected override void OnLoad(System.EventArgs e)
{
    Z = A + B;
    Anzeige();
    base.OnLoad(e); // Aufruf der Basisklassenmethode
}
```

“启动”按钮：

```
private void button1_Click(object sender, EventArgs e)
{
    Eingabe();
    Verarbeitung();
    Anzeige();
}
```

显示在矩形坐标和极坐标之间切换：

```
private void radioButton4_CheckedChanged(object sender, EventArgs e)
{
    Anzeige();
}
...
}
```

## 程序测试

例如，如果要解决任务 (2.5 + 3j) / (+2 + j)，请先将显示设置为“矩形”。然后在左上角输入第一个操作数的实部（2.5）及其下方的虚部（3）。类似地，在右上角输入第二个操作数的实部（-2）及其下方的虚部（1）。最后，单击所需的操作（）。

按下启动按钮后，结果将显示为复数 -0.4 -1.7j。

