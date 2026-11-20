

## 示例 4.17

假设所有变量都已正确声明，请考虑以下语句：

```
if (temperature >= 50)          //Line 1
    if (temperature > 80)       //Line 2
        System.out.println("Good day for swimming."); //Line 3
    else                        //Line 4
        System.out.println("Good day for golfing.");  //Line 5
else                            //Line 6
    System.out.println("Good day to play tennis.");   //Line 7
```

在这段 Java 代码中，第 4 行的 else 与第 2 行的 if 配对，第 6 行的 else 与第 1 行的 if 配对。请注意，第 4 行的 else 不能与第 1 行的 if 配对。如果将第 4 行的 else 与第 1 行的 if 配对，则第 2 行的 if 将成为第 1 行 if 的动作语句部分，从而导致第 6 行的 else 悬而未决。另外，第 2 至 5 行的语句构成了第 1 行 if 的语句部分。

## 示例 4.18

假设所有变量都已正确声明，请考虑以下语句：

```
if (temperature > 60)           //Line 1
    if (temperature >= 80)      //Line 2
        System.out.println("Good day for swimming."); //Line 3
    else                        //Line 4
        System.out.println("Good day for golfing.");  //Line 5
```

在这段代码中，第 4 行的 else 与第 2 行的 if 配对。请注意，对于第 4 行的 else，最近的未完成 if 是第 2 行的 if。在这段代码中，第 1 行的 if 没有 else，是一个单向选择结构。

## 将 if...else 语句与一系列 if 语句进行比较

请考虑以下两个 Java 程序片段，它们都完成相同的任务：

- (a)
- if (month == 1)                 //Line 1
-     System.out.println("January"); //Line 2
- else if (month == 2)            //Line 3
-     System.out.println("February"); //Line 4
- else if (month == 3)            //Line 5
-     System.out.println("March");   //Line 6
- else if (month == 4)          //Line 7
-     System.out.println("April"); //Line 8
- else if (month == 5)          //Line 9
-     System.out.println("May");   //Line 10
- else if (month == 6)          //Line 11
-     System.out.println("June");  //Line 12

```
(b)
if (month == 1)
    System.out.println("January");
if (month == 2)
    System.out.println("February");
if (month == 3)
    System.out.println("March");
if (month == 4)
    System.out.println("April");
if (month == 5)
    System.out.println("May");
if (month == 6)
    System.out.println("June");
```

程序片段 (a) 编写为一系列 if...else 语句；程序片段 (b) 编写为一系列 if 语句。两个程序片段都完成相同的任务。如果 month 是 3，则两个程序片段都输出 March。如果 month 是 1，则在程序片段 (a) 中，第 1 行 if 语句中的表达式求值为 true。与此 if 关联的语句（第 2 行）随后执行。结构的其余部分（即此 if 语句的 else）被跳过，剩余的 if 语句不再求值。在程序片段 (b) 中，计算机必须对每个 if 语句中的逻辑表达式求值，因为没有 else 语句。因此，程序片段 (b) 的执行速度比程序片段 (a) 慢。

## 短路求值

Java 中的逻辑表达式使用高效算法求值。以下语句有助于说明该算法：

```
(x > y) || (x == 5)
(a == b) && (x >= 7)
```

在第一条语句中，运算符 || 的两个操作数是表达式 (x > y) 和 (x == 5)。如果操作数 (x > y) 或操作数 (x == 5) 为 true，则该表达式求值为 true。使用短路求值时，计算机从左到右对逻辑表达式求值。一旦整个逻辑表达式的值可以确定，求值即停止。例如，在第一条语句中，如果操作数 (x > y) 求值为 true，则整个表达式求值为 true，因为 true || true 为 true 且 true || false 为 true。因此，操作数 (x == 5) 的值对最终结果没有影响。

同样，在第二条语句中，运算符 `&&` 的两个操作数是 `(a == b)` 和 `(x >= 7)`。现在，如果操作数 `(a == b)` 求值为 `false`，则整个表达式求值为 `false`，因为 `false && true` 为 `false` 且 `false && false` 为 `false`。

**短路求值**（逻辑表达式）：计算机从左到右对逻辑表达式求值，一旦表达式的值确定即停止的过程。

## 示例 4.19

请考虑以下表达式：

```
(age >= 21) || (x == 5) //Line 1
(grade == 'A') && (x > 7) //Line 2
```

对于第 1 行中的表达式，假设 `age` 的值为 25。因为 `(25 >= 21)` 是 `true` 且表达式中使用的逻辑运算符是 `||`，所以该表达式求值为 `true`。由于短路求值，计算机不求值表达式 `(x == 5)`。同样，对于第 2 行中的表达式，假设 `grade` 的值为 `'B'`。因为 `('A' == 'B')` 是 `false` 且表达式中使用的逻辑运算符是 `&&`，所以该表达式求值为 `false`。计算机不求值 `(x > 7)`。

> 在 Java 中，`&&` 和 `||` 也是运算符。你可以在逻辑表达式中使用运算符 `&` 代替运算符 `&&`。同样，你可以使用运算符 `|` 代替运算符 `||`。但是，如果用 `&` 代替 `&&` 或用 `|` 代替 `||`，则逻辑表达式不会进行短路求值。例如，假设 `a` 和 `b` 是 `int` 变量，且 `a = 10` 且 `b = 18`。在对表达式 `(a > 10) && (b+4 < 5)` 求值后，`b` 的值仍为 18。这是因为表达式 `a > 10` 求值为 `false`，而 `false && expression` 为 `false`（同 `false && true` 为 `false`），因此使用短路求值时，表达式 `(a > 10) && (b+4 < 5)` 求值为 `false`，表达式 `(b+4 < 5)` 不会被求值。

## 比较浮点数是否相等：一项注意事项

比较浮点数是否相等的行为可能与你预期的不一致。例如，请考虑以下程序。

```
public class FloatingPointNumbers
{
    public static void main(String[] args)
    {
        double x = 1.0;
        double y = 3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0;
        System.out.println("3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0 = "
            + (3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0));

        System.out.println("x = " + x);
        System.out.println("y = " + y);

        if (x == y)
            System.out.println("x and y are the same.");
        else
            System.out.println("x and y are not the same.");

        if (Math.abs(x - y) < 0.000001)
            System.out.println("x and y are the same within the "
            + "tolerance 0.000001.");
        else
            System.out.println("x and y are not the same within "
            + "the tolerance 0.000001.");
    }
}
```

## 示例运行：

```
3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0 = 0.9999999999999999
x = 1.0
y = 0.9999999999999999
x and y are not the same.
x and y are the same within the tolerance 0.000001.
```

在这个程序中，x 初始化为 1.0，y 初始化为 3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0。现在，由于舍入误差，如输出所示，该表达式求值为 0.9999999999999999。因此，表达式 (x == y) 求值为 false。但是，如果你使用纸和笔手动计算表达式 3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0，你会得到 3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0 = (3.0 + 2.0 + 2.0) / 7.0 = 7.0 / 7.0 = 1.0。也就是说，y 的值应设置为 1.0。

前面的程序及其输出表明，在比较浮点数是否相等时应当小心。检查两个浮点数是否相等的一种方法是检查它们差值的绝对值是否小于某个容差值。例如，假设容差为 0.000001。那么，如果 (x - y) 的绝对值小于 0.000001，则 x 和 y 相等。要计算绝对值，可以使用 Math 类的 Math.abs 函数，如程序所示。因此，(x - y) 小于 0.000001。

