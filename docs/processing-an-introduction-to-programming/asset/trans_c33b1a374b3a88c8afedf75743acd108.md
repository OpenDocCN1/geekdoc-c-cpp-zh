

![](img/d1536b76dc9068b304a24b0563beff53_201_0.png)

然后，我们可以在对话框中输入一个名称，并单击确定按钮：

![](img/d1536b76dc9068b304a24b0563beff53_201_1.png)

然而，showInputDialog() 不是一个 void 函数。相反，它的返回类型是 String。这意味着该函数会向我们返回一个 String 值——具体来说，就是用户在对话框中输入的任何 String 值。

请记住，每当我们调用一个返回值的函数时，都需要立即使用该返回值。我们养成的习惯是将返回值赋给同类型的变量：

```
variable = function(arguments);
```

因此，在此情况下，让我们定义一个名为 input 的 String 类型变量，并将 showInputDialog() 函数返回的 String 值赋给该变量：

```
import static javax.swing.JOptionPane.*;

String input;
input = showInputDialog("Enter your name.");
```

用户输入的 String 值现在存储在名为 input 的 String 变量中。因此，我们可以使用这个变量来进一步利用输入的 String 值。例如，如果我们向程序中添加以下语句，

```
println("Hello, " + input + "!");
```

那么用户输入的值将被输出到控制台。

我们的程序现在是

```
import static javax.swing.JOptionPane.*;
String input;
input = showInputDialog("Enter your name.");

println("Hello, " + input + "!");
```

当我们运行程序时，用户输入的 String 值将从对话框中读取，

![](img/d1536b76dc9068b304a24b0563beff53_202_0.png)

控制台的输出是

```
Hello, Rebecca!
```

保存 Dialog 程序。我们将在下一节中继续使用它。

## 输入 int 或 float 值

重要的是要记住，用户输入的值始终由 showInputDialog() 函数作为 String 值返回。即使用户在对话框中的输入看起来像是一个 int 或 float 值，这个输入值仍然由 showInputDialog() 函数作为 String 值返回。

例如，让我们将 Dialog 程序更改为以下提示用户输入整数的程序：

```
import static javax.swing.JOptionPane.*;

String input;
input = showInputDialog("Enter an integer to be squared: ");
```

当我们运行此程序时，我们可以看到用户可以输入一个看起来像整数的值：

![](img/d1536b76dc9068b304a24b0563beff53_202_1.png)

然而，正如我们所学到的，showInputDialog() 函数返回的输入值始终是一个 String 值。在这种情况下，返回的值是 String 值 "8"，而不是它看起来像的 int 值 8。这就是为什么我们将 input 变量声明为 String 类型。这给我们带来了一个问题：尽管 "8" 看起来像 int 值 8，但我们无法对存储在 input 变量中的返回 String 值进行任何数学运算。因此，在对其进行平方之前，我们需要将存储在 input 变量中的 String 值 "8" 转换为相应的 int 值 8。

幸运的是，正如我们在本章前面学到的，Processing 的 int() 函数会将任何看起来像整数的 String 值转换为其相应的 int 值。这个 int 结果可以存储在 int 变量中，然后可用于数学运算。因此，让我们向程序中添加以下两条语句：

```
import static javax.swing.JOptionPane.*;
String input;
input = showInputDialog("Enter an integer: ");
int integer;
integer = int(input);
```

我们现在可以对存储在 integer 变量中的 int 值进行算术运算。例如，我们可以通过向程序中添加以下三条语句来计算并显示输入值的平方：

```
import static javax.swing.JOptionPane.*;
String input;
input = showInputDialog("Enter an integer to be squared: ");
int integer;
integer = int(input);

int square;
square = integer * integer;
println(integer + " squared is: " + square );
```

当我们运行此程序时，用户可以在输入对话框中输入一个值，

![](img/d1536b76dc9068b304a24b0563beff53_203_0.png)

与用户输入相对应的平方将输出到控制台：

8 的平方是：64

选择 File > Save 保存 Dialog 程序。然后选择 File > Save As 将此程序另存为 Percent。

![](img/d1536b76dc9068b304a24b0563beff53_204_0.png)

以类似的方式，可以使用 float() 函数将用户输入的适当 String 值转换为相应的 float 类型值。例如，让我们将当前的 Percent 程序修改为以下内容：

```
import static javax.swing.JOptionPane.*;
String input;
input = showInputDialog("Enter a percentage:");
float percent;
percent = float(input);
float fraction;
fraction = percent / 100;
println(percent + " % is equivalent to: " + fraction);
```

现在，用户可以在输入对话框中输入一个百分比：

![](img/d1536b76dc9068b304a24b0563beff53_204_1.png)

在这种情况下，"12.5" 是输入的 String 值。使用 float() 函数，这个 String 值被转换为存储在 percent 变量中的 float 值。然后使用该变量计算在控制台中显示的等效分数：

> 12.5% 等效于：0.125

保存并关闭 Percent 程序。

## 使用对话框输出：showMessageDialog() 函数

在 Processing 中选择 File > New 以启动一个新程序。通过向此程序添加 import 语句，

```
import static javax.swing.JOptionPane.*;
```

我们也可以访问 showMessageDialog() 函数，该函数在对话框中向用户显示一条消息。

调用 showMessageDialog() 函数的基本形式是

```
showMessageDialog(frame, message)
```

参数是

- **frame** 这是一个特殊关键字，我们不需要更改。
- **message** 显示给用户的消息。类型：任意，但通常是 String。

showMessageDialog() 函数是一个 void 函数。因此，它不返回值。为了说明此函数的用法，让我们向当前程序中添加以下语句。

```
import static javax.swing.JOptionPane.*;
showMessageDialog(frame, "Hello!");
```

当我们运行此程序时，我们会看到以下消息对话框显示给用户，直到单击确定按钮：

![](img/d1536b76dc9068b304a24b0563beff53_205_0.png)

不保存关闭此程序。然后，重新打开 Dialog 程序。我们可以简单地将对 println() 函数的调用替换为对 showMessageDialog() 函数的调用，从而在对话框中显示平方整数，而不是作为控制台输出：

```
import static javax.swing.JOptionPane.*;

String input;
input = showInputDialog("Enter an integer to be squared:");

int integer;
integer = int(input);

int square;
square = integer * integer;

showMessageDialog(frame, integer + " squared is: " + square);
```

与之前一样，当我们运行此程序时，用户在输入对话框中输入一个整数：

![](img/d1536b76dc9068b304a24b0563beff53_205_1.png)

但是，这个整数的平方现在在消息对话框中显示给用户：

![](img/d1536b76dc9068b304a24b0563beff53_206_0.png)

保存并关闭 Dialog 程序。

## 交互示例：绘制角度

在本节中，我们将编写一个绘制角度的程序。选择 File > New 以启动一个新程序。将此程序保存为 DrawAngle。

![](img/d1536b76dc9068b304a24b0563beff53_206_1.png)

让我们先绘制一个无填充的黑色圆圈，黑色描边粗细为 3 像素，直径为 150 像素。我们将此圆的中心定位在画布中心：

```
noFill();
stroke(0, 0, 0);
strokeWeight(3);
ellipse(width / 2, height / 2, 80, 80);
```

当我们运行此程序时，我们现在看到以下内容：

![](img/d1536b76dc9068b304a24b0563beff53_206_2.png)

接下来，让我们插入语句来声明一个名为 degrees 的 int 变量以保存角度测量值。目前，我们将值 45 赋给此变量。我们还将在控制台中显示此变量的值：

```
int degrees;
degrees = 45;

println("angle: " + degrees + char(176));

noFill();
stroke(0, 0, 0);
strokeWeight(3);
ellipse(width / 2, height / 2, 80, 80);
```

