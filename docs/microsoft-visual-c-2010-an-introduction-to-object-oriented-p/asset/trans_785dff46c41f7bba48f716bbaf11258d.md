
应用程序启动，右侧显示用户单击“是”按钮三次后的窗体。图 5-21 显示了重要的窗体类代码。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_239_0.png)

图 5-20 启动时以及用户单击“是”三次后的 BankBalance 窗体

```
namespace LoopingBankBalGUI
{
    public partial class Form1 : Form
    {
        double bankBal = 1000;
        const double INT_RATE = 0.04;
        private void yesButton_Click(object sender, EventArgs e)
        {
            outputLabel.Text += String.Format("Bank balance is {0}\n",
                bankBal.ToString("C"));
            bankBal = bankBal + bankBal * INT_RATE;
        }

        private void noButton_Click(object sender, EventArgs e)
        {
            outputLabel.Text = "Have a nice day!";
        }
    }
}
```

图 5-21 LoopingBankBalGUI 程序的代码

在 LoopingBankBalGUI 程序中，你还可以选择禁用“是”按钮或将其设为不可见，以便用户在单击“否”后无法再次选择它。

图 5-21 的代码中没有编写循环，因为每次用户在窗体上单击“是”按钮时，都会自动触发循环体的执行。每当 yesButton_Click() 执行时，outputLabel 的文本会被追加，以包含一行显示银行余额的新行，然后银行余额会按利率增加。重要的是，bankBal 变量必须在 yesButton_Click() 方法外部初始化；如果在方法内部初始化，那么每次单击按钮时余额都会重置为原始值 $1000。在图 5-21 的应用程序中，当用户表示不再需要余额时，outputLabel 中的余额会被替换为“祝您愉快！”。

## 亲自实践

### 使用 while 循环

在接下来的步骤中，你将编写一个程序，不断提示用户输入有效的 ID 号，直到用户输入为止。对于此应用程序，假设有效的 ID 号必须在 1000 到 9999 之间（包含两端）。

要创建一个验证 ID 号的应用程序：

- 1. 在文本编辑器中打开一个新文件并输入程序的开头部分。程序首先声明用于 ID 号、用户输入以及最高和最低可接受 ID 号的常量变量。

```
using System;
public class ValidID
{
    public static void Main()
    {
        int idNum;
        string input;
        const int LOW = 1000;
        const int HIGH = 9999;
```

- 2. 添加代码以提示用户输入 ID 号，然后将其转换为整数。

```
Console.Write("Enter an ID number: ");
input = Console.ReadLine();
idNum = Convert.ToInt32(input);
```

- 3. 创建一个循环，只要输入的 ID 号超出范围就继续执行。当号码无效时，说明有效的 ID 参数并重新提示用户，将输入转换为整数。

```
while(idNum < LOW || idNum > HIGH)
{
    Console.WriteLine("{0} is an invalid ID number",
    idNum);
    Console.Write("ID numbers must be ");
    Console.WriteLine("between {0} and {1} inclusive",
    LOW, HIGH);
    Console.Write("Enter an ID number: ");
    input = Console.ReadLine();
    idNum = Convert.ToInt32(input);
}
```

- 4. 当用户最终输入有效的 ID 号时，循环结束。显示一条消息，并为 Main() 方法和类添加右花括号。

```
Console.WriteLine("ID number {0} is valid", idNum);
```

- 5. 将文件另存为 ValidID.cs。编译并运行程序。图 5-22 显示了用户多次输入无效值的典型执行过程。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_241_0.png)

图 5-22 ValidID 程序的典型执行

### 使用 for 循环

在接下来的步骤中，你将编写一个程序来创建小费表。餐厅顾客可以使用此表来估算餐费从 $10 到 $100、小费比例从 10% 到 25% 时的正确小费。该程序使用多个循环。

### 创建小费表：

- 1. 在文本编辑器中打开一个新文件并输入程序的开头部分。程序首先声明用于晚餐价格、小费百分比和小费金额的变量。

```
using System;
public class TippingTable
{
    public static void Main()
    {
        double dinnerPrice = 10.00;
        double tipRate;
        double tip;
    }
}
```

- 2. 接下来，创建一些常量。从 10% 到 25% 的每个小费都将按 5% 的间隔计算，因此请将这些值声明为 LOWRATE、MAXRATE 和 TIPSTEP。小费将按最高 $100.00 的晚餐价格、每 $10.00 一个间隔计算，因此也请声明这些常量。

```
const double LOWRATE = 0.10;
const double MAXRATE = 0.25;
const double TIPSTEP = 0.05;
const double MAXDINNER = 100.00;
const double DINNERSTEP = 10.00;
```

- 3. 要创建表格的标题，请显示 "Price"。（为了对齐，在引号和 Price 中的 P 之间插入三个空格。）在同一行上，使用一个循环，以 TIPSTEP 为增量显示从 LOWRATE 到 MAXRATE 的每个小费比例。换句话说，小费比例为 0.10、0.15、0.20 和 0.25。使用将光标移至下一输出行的 WriteLine() 语句和显示虚线的 WriteLine() 语句来完成表格标题。

```
Console.Write(" Price");
for(tipRate = LOWRATE; tipRate <= MAXRATE;
    tipRate += TIPSTEP)
    Console.Write("{0, 8}", tipRate.ToString("F"));
Console.WriteLine();
Console.WriteLine(
    "-----------------------------------------------");
```

请记住，在 for 循环中，第一个分号之前的表达式执行一次，中间表达式进行测试，循环体执行，然后第二个分号右侧的表达式执行。换句话说，TIPSTEP 只有在每次循环中 tipRate 显示之后才会被添加到 tipRate。

作为在 WriteLine() 语句中输入 40 个短划线的替代方案，你可以使用以下循环显示 40 次单个短划线。完成 40 个短划线后，可以使用 WriteLine() 将光标移至新行。

```
const int NUM_DASHES = 40;
for(int x = 0; x < NUM_DASHES; ++x)
    Console.Write("-");
Console.WriteLine();
```

- 4. 将 tipRate 重置为 0.10。必须重置该比率，因为在上一个循环之后，比率将增加到大于 0.25。

```
tipRate = LOWRATE;
```

- 5. 创建一个嵌套循环，只要 dinnerPrice 小于或等于 100.00（MAXDINNER）就继续执行。该循环的每次迭代都显示小费表的一行。在此循环中，先显示 dinnerPrice，然后循环显示四个小费，此时 tipRate 从 0.10 变化到 0.25。在循环结束时，将 dinnerPrice 增加 10.00，将 tipRate 重置为 0.10 以便为下一行做好准备，并写入新行以移动光标。

```
while(dinnerPrice <= MAXDINNER)
{
    Console.Write("{0, 8}", dinnerPrice.ToString("C"));
    while(tipRate <= MAXRATE)
    {
        tip = dinnerPrice * tipRate;
        Console.Write("{0, 8}", tip.ToString("F"));
        tipRate += 0.05;
    }
    dinnerPrice += DINNERSTEP;
    tipRate = LOWRATE;
    Console.WriteLine();
}
```

请记住，Write() 语句中的 {0, 8} 格式字符串在宽度为八个字符的字段中显示第一个参数。你在第 2 章中学习过格式字符串。

- 6. 添加两个右花括号——一个用于 Main() 方法，一个用于类。

- 7. 将文件另存为 TippingTable.cs。编译并运行程序。输出如图 5-23 所示。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_244_0.png)

图 5-23 TippingTable 程序的输出

在本章末尾的练习中，你将被指导制作 TippingTable 程序的交互版本，其中许多值由用户输入，而不是硬编码到程序中。

## 章节总结

- • 可以使用 while 循环在条件保持为真时连续执行语句块。while 循环由关键字 while、后跟括号内的布尔表达式、然后是循环体组成，循环体可以是单个语句，也可以是用花括号括起来的语句块。

- • 使用 for 语句时，可以在一个方便的位置指示循环控制变量的起始值、控制循环入口的测试条件以及更改循环控制变量的表达式。for 语句以关键字 for 开头，后跟一组括号。括号内有三个部分，由恰好两个分号分隔。这三个部分通常用于初始化、测试和更新循环控制变量。

- • do 循环在一次重复发生后，在循环底部检查循环控制的布尔表达式。

- • 可以嵌套任何组合的循环以实现所需结果。

- • 在计算机程序中，总计经常被累积——即在循环中一次累加一个。
