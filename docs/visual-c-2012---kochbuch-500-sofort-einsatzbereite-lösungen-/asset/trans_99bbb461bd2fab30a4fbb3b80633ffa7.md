

示例：国内出差始于2012年10月10日17时，止于2012年10月13日16时。膳食额外费用为60欧元，构成如下：

- 第一天0欧元，因在途不足8小时；
- 第二天和第三天共48欧元，因每天在途24小时；
- 离开日12欧元，因在途超过14小时。

不过，这里谈不上准确。

示例：某人于2012年10月10日16:05出发出差，次日7:55返回，尽管在途约16小时甚至彻夜奔波，……却一无所获。不过，也必须怀疑当事人的智力，因为在报销表上（2012年10月10日16:05至2012年10月11日8:00）稍微填写一下，至少也能拿到6欧元。

## 操作界面

打开一个新的 Windows 应用程序。在启动窗体上放置两个文本框、两个按钮和三个标签（参见运行时视图）。

## 源代码

实际问题不在于完整的出差天数，而在于出发日和返回日，为此我们编写一个辅助过程 pHours。传递参数 dat1 和 dat2 是同一天的日期/时间值，因此它们仅在时间部分上有所不同！

```
private decimal pHours(DateTime dat1, DateTime dat2)
{
    decimal betrag = 0;
}
```

由于日期差的 Hours 属性始终返回向下取整的小时数，因此膳食津贴能够正确计算，即仅在达到完整小时时才生效：

```
int stunden = (dat2 - dat1).Hours;
if (stunden >= 8) betrag += 6.0M;
if (stunden >= 14) betrag += 6.0M;
return (betrag);
}
```

主过程 getExpenses 需要以行程的开始（beginn）和结束（ende）作为参数，返回值为报销金额：

```
public decimal getExpenses(DateTime beginn, DateTime ende)
{
    decimal vp = 0;
```

我们引入两个辅助变量 d1 和 d2，它们分别对应不带时间部分的 dat1 和 dat2：

```
string sdi1 = beginn.ToShortDateString();
DateTime d1 = Convert.ToDateTime(sdi1); // 0 Uhr am Anreisetag
string sdi2 = ende.ToShortDateString();
DateTime d2 = Convert.ToDateTime(sdi2); // 0 Uhr am Abreisetag
```

行程天数，其中出发日和返回日也各算作一天：

```
int tage = (d2 - d1).Days + 1;
if (tage == 1) vp += pHours(beginn, ende); // eintägige Reise
if (tage > 1)
{
   DateTime d1E = d1.AddDays(1); // Ende des Anreisetags (0 Uhr am zweiten Tag)
   vp += pHours(beginn, d1E); // Spesen für Anreisetag
   vp += pHours(d2, ende); // ..... Abreisetag
}
```

相比之下，介于出发日和返回日之间的完整天数的报销计算轻而易举：

```
if (tage > 2) vp += 24.0M * (tage - 2);
return (vp);
}
```

启动按钮，这次我们在错误处理上不吝啬：

```
private void button1_Click(object sender, EventArgs e)
{
   DateTime dat1; DateTime dat2;
   try
   {
      dat1 = Convert.ToDateTime(textBox1.Text);
      dat2 = Convert.ToDateTime(textBox2.Text);
      if (dat2 > dat1)
      {
         decimal vp = getExpenses(dat1, dat2);
         label3.Text = "Sie erhalten " + vp.ToString("c") + " Spesen!";
      }
      else label3.Text = "Beginn-Datum muss vor Ende-Datum liegen!";
   }
   catch (Exception ex)
   { label3.Text = ex.Message.ToString(); }
}
```

## 测试

从现在起，您应该能够精确计算出差费用了，不再是问题：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_104_0.png)

## R31 商业舍入金额

如何才能始终将金额进位到50美分，例如从11.35欧元进位到11.50欧元，或从11.52欧元进位到12.00欧元？Math 类的 Round 函数无法实现这一点，因为它会根据最接近的整数值进行进位或舍入。

我们将开发一个解决此问题的函数！

## 界面

基本上只需要一个用于输入金额的文本框和一个用于显示舍入后金额的标签（参见运行时图）。

## 源代码

由于显式类型转换 Convert.ToInt32 也会四舍五入到最接近的整数值，因此首先必须定义一个仅向下取整的辅助函数，即始终只返回浮点数的整数部分。

Math 类的 Floor 函数前来解救，它返回最接近的等于或更小的整数值：

```
public partial class Form1 : Form
{
    ...
    private double Int(double z)
    {
        return(Math.Floor(z));
    }
}
```

商业舍入由以下函数完成：

```
public double betragK(double betr, double rdUp)
{
    return(rdUp * (1 + Int((betr - 0.001) / rdUp)));
}
```

以下展示了在文本框的 KeyUp 事件中应用函数 _betragk_ 的示例。计算过程在按下 Enter 键后启动：

```
private void textBox1_KeyUp(object sender, KeyEventArgs e)
{
    if ((int) e.KeyCode == 13)
    {
        double geld = Convert.ToDouble(textBox1.Text);
        label1.Text = betragK(geld, 0.5d).ToString("c"); // rundet auf 50 Cent
    }
}
```

## 测试

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_105_0.png)

**注意：** 还要检查整数值的舍入，例如12.00欧元不得进位到12.50欧元！

## R32 处理数学运算中的错误

此示例旨在顺便展示（虽然相对简单）数学基本运算的应用。重点在于说明使用 _try-catch_ 块和 _throw Exception_ 进行错误处理的可能性。

## 界面

图示显示了一个非常简单的“计算器”，仅针对整数（Integer）设计。

在一个组框中排列了五个单选按钮。用于结果显示的文本框（textBox4）之所以如此宽，是因为其中也应显示可能的错误消息。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_106_0.png)

## 源代码

```
public partial class Form1 : Form
{
    ...
}
```

为每个五种算术基本运算定义了一个独立的函数，用于显示表达式并执行计算。

所有五种运算都只接受整数值作为操作数，并返回整数值作为结果！

### 加法：

```
private int addiere(int op1, int op2)
{
    textBox3.Text = op1.ToString() + " + " + op2.ToString();
    return (op1 + op2);
}
```

### 减法：

```
private int subtrahiere(int op1, int op2)
{
    textBox3.Text = op1.ToString() + " - " + op2.ToString();
    return (op1 - op2);
}
```

### 乘法：

```
private int multipliziere(int op1, int op2)
{
    textBox3.Text = op1.ToString() + " * " + op2.ToString();
    return (checked(op1 * op2)); // Überlaufsteuerung
}
```

### 整数除法：

```
private int dividere(int op1, int op2)
{
    textBox3.Text = op1.ToString() + " / " + op2.ToString();
    return (op1 / op2);
}
```

### 取模运算：

```
private int modulo(int op1, int op2)
{
    textBox3.Text = op1.ToString() + " % " + op2.ToString();
    return (op1 % op2);
}
```

根据所单击的单选按钮，以下函数执行运算或返回错误消息：

```
private int berechne(int op1, int op2)
{
    int res = 0;
    if (radioButton1.Checked) res = addiere(op1, op2);
    else if (radioButton2.Checked) res = subtrahiere(op1, op2);
    else if (radioButton3.Checked) res = multipliziere(op1, op2);
    else if (radioButton4.Checked) res = dividere(op1, op2);
    else if (radioButton5.Checked) res = modulo(op1, op2);
    else throw new InvalidOperationException("Kein Operator ausgewählt!");
    return res;
}
```

### “计算”按钮：

```
private void button1_Click(object sender, EventArgs e)
{
    try
    {


