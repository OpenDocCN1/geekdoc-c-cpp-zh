

factorial = factorial * count;

表达式 1 * 2 的求值结果为 2。因此，2 被存储为 factorial 的新值。

```
factorial = factorial * count;
```

接下来，count 的值增加到 3。因此，右侧表达式为 2 * 3。

```
factorial = factorial * count;
```

表达式 2 * 3 的求值结果为 6。因此，6 被存储为 factorial 的新值。

```
factorial = factorial * count;
```

接下来，count 的值增加到 4。因此，右侧表达式为 6 * 4。

```
factorial = factorial * count;
```

表达式 6 * 4 的求值结果为 24。因此，24 被存储为 factorial 的新值。

```
factorial = factorial * count;
```

接下来，count 的值增加到 5。因此，右侧表达式为 24 * 5。

```
factorial = factorial * count;
```

表达式 24 * 5 的求值结果为 120。因此，120 被存储为 factorial 的新值。

```
factorial = factorial * count;
```

接下来，count 的值增加到 6。我们的循环条件现在为假，因此循环停止。for 语句的执行已完成。

请注意，每次执行 for 语句的循环体时，factorial 的结果值确实等于当前 count 值的阶乘。因此，当循环停止时，factorial 的最终值等于 5 的阶乘。

```
factorial = (factorial * count);
```

| 5! | = | 120 |
|---|---|---|
| 计数 | 阶乘 | |
| 5 | 120 | |

我们可以通过在循环体内添加对 println() 函数的以下调用来显示每个计算出的阶乘：

```
int integer;
integer = 5;

int factorial;
factorial = 1;

for (int count = 1; count <= integer; count = count + 1)
{
    factorial = factorial * count;
    println(count + "! = " + factorial);
}
```

另外，在 for 语句之后，让我们再添加一个对 println() 函数的调用以显示最终结果：

```
int integer;
integer = 5;

int factorial;
factorial = 1;

for (int count = 1; count <= integer; count = count + 1)
{
    factorial = factorial * count;
    println(count + "! = " + factorial);
}

println("Answer: " + integer + "! is " + factorial);
```

当我们运行此程序时，我们现在在控制台中看到以下输出：

```
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120

Answer: 5! is 120
```

此输出正确。如果我们将 integer 的初始值更改为 6，

```
integer = 6;
```

那么当我们运行程序时，我们看到以下输出：

```
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
6! = 720
Answer: 6! is 720
```

此输出也正确。现在，让我们将 integer 变量的初始值更改为 1：

```
integer = 1;
```

现在，当我们运行程序时，我们在控制台中看到以下输出：

```
1! = 1
Answer: 1! is 1
```

此输出也正确。最后，让我们将 integer 变量的初始值更改为 0：

```
integer = 0;
```

现在，当我们运行程序时，我们在控制台中只看到以下输出：

```
Answer: 0! is 1
```

此结果正确，因为根据阶乘的数学定义，0! 等于 1。但是，请仔细查看控制台输出。for 语句循环体中的语句根本没有执行，甚至一次也没有。这是因为当 integer 的值为 0 时，for 循环标题中的条件已经为假：

![](img/d1536b76dc9068b304a24b0563beff53_369_0.png)

```
for (int count = 1; count <= integer; count = count + 1)
{
   factorial = factorial * count;
   println(count + "! = " + factorial);
}
```

因此，在这种情况下，for 语句的整个循环体被跳过。但是，因为我们将 factorial 变量的值初始化为 1，所以当程序的最后一条语句显示答案时，我们仍然获得正确结果。

阶乘增长非常快！在我们的数值达到 16 之前，int 变量类型的容量就会溢出，控制台中开始显示负整数。Processing 还提供 long 原始数据类型用于存储更大的整数。如果我们将 factorial 变量的声明更改为 long 类型，如下所示，那么在发生溢出之前，我们可以计算到 20 的阶乘：

```
int integer;
integer = 5;

long factorial;
factorial = 1;

for (int count = 1; count <= integer; count = count + 1)
{
    factorial = factorial * count;
    println(count + "! = " + factorial);
}

println("Answer: " + integer + "! is " + factorial);
```

现在，当我们运行此程序时，我们在控制台中得到以下输出：

```
1! = 1

...

20! = 2432902008176640000
Answer: 20! is 2432902008176640000
```

保存并关闭 Factorial 程序。

## 嵌套 for 循环

可以将一个 for 语句嵌套在另一个 for 语句内。这些被称为嵌套 for 语句。

在本文中，嵌套 for 循环不会经常使用，因此如果您不理解以下示例中介绍的所有内容也没关系。不过，了解嵌套 for 语句可以产生什么样的效果是有好处的，这些示例旨在帮助您获得这种概念。

选择 文件 > 新建 以启动新程序。将此程序保存为 NestedSeats。

![](img/d1536b76dc9068b304a24b0563beff53_371_0.png)

作为两个嵌套 for 语句基本逻辑的示例，让我们考虑一个例子。假设有一个教室，有四排，编号为 1-4。每排有六个座位，编号为 1-6。

| | 座位 | 座位 | 座位 | 座位 | 座位 | 座位 |
|---|---|---|---|---|---|---|
| 第 1 行 | 1 | 2 | 3 | 4 | 5 | 6 |
| 第 2 行 | 1 | 2 | 3 | 4 | 5 | 6 |
| 第 3 行 | 1 | 2 | 3 | 4 | 5 | 6 |
| 第 4 行 | 1 | 2 | 3 | 4 | 5 | 6 |

现在，假设我们想要编写一个 for 语句来计数并显示任何一行中出现的座位号。为了实现这一点，我们可以编写

```
for (int seat = 1; seat <= 6; seat = seat + 1)
{
    print( "Seat " + seat );
}
```

让我们也添加一个对 println() 函数的调用以标识行的结束：

```
for (int seat = 1; seat <= 6; seat = seat + 1)
{
    print( "Seat " + seat );
}
println( "-- end of row");
```

当我们运行此程序时，我们在控制台中看到以下输出：

```
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
```

现在，假设我们想要编写一个 for 语句来计数并显示行号。为此，我们可以编写

```
for (int row = 1; row <= 5; row = row + 1)
{
    println("Row: " + row );
}
```

当我们运行此程序时，我们现在在控制台中看到以下输出：

```
Row: 1
Row: 2
Row: 3
Row: 4
Row: 5
```

现在，假设我们希望逐行计数所有座位。此计数的顺序如下

![](img/d1536b76dc9068b304a24b0563beff53_372_0.png)

为了在程序中实现此计数顺序，让我们尝试将座位计数 for 语句的代码放入行计数 for 语句中：

```
for (int row = 1; row <= 5; row = row + 1)
{
    println("Row: " + row);
    for (int seat = 1; seat <= 6; seat = seat + 1)
    {
        print(" Seat " + seat);
    }
    println(" -- end of row");
}
```

现在，当我们运行此程序时，我们在控制台中看到以下输出：

```
Row: 1
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
Row: 2
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
Row: 3
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
Row: 4
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
Row: 5
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
```

如您所见，这些嵌套 for 语句的效果是逐行计数教室中的每个座位。通过将一个 for 语句嵌套在另一个 for 语句中，每当外层 for 循环在其程序中前进一行时，内层 for 循环就会执行其遍历座位的完整范围。保存并关闭 NestedSeats 程序。

## 嵌套 for 语句与像素：图形示例

嵌套 for 语句有些复杂。但是，它们也可以使我们在 Processing 中产生一些有趣的图形效果。例如，当我们想要在整个画布上执行某些操作时，嵌套 for 语句非常有用。为了说明这一点，我们可以使用两个嵌套 for 语句逐个像素地操作整个画布。选择 文件 > 新建 以启动新程序。将此程序保存为 NestedPixels。

![](img/d1536b76dc9068b304a24b0563beff53_373_0.png)

我们将使用 300 像素乘 200 像素的画布：

```
size(300, 200);
```

我们可以以与教室座位示例相同的方式计数画布中的每个像素。以下 for 语句将计数画布中的每个像素列：

```
for (int column = 0; column < width; column = column + 1)
{
}
```

![](img/d1536b76dc9068b304a24b0563beff53_373_1.png)

