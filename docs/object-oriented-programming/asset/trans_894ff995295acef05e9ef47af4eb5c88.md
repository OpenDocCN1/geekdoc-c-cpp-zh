
在清单 19 中，使用 do-while 循环以与 while 循环相同的方式显示前十个偶数。然而，差异在于其实现方式。在这里，在清单 19 中，i 的值在求值条件表达式之前显示，而与 while 循环不同，后者先检查条件，然后才执行后续语句。

首先，将变量 i 设置为 2。要显示偶数，i 在每次迭代中递增 2。当求值结果为 false 时循环终止，即一旦 i 的值超过 20，如图 19 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_270_0.png)

### 图 19：显示 DoWhileDemo 程序的输出

在图 19 中，使用 do-while 循环显示最多 20 的偶数。在了解 while 和 do-while 循环之间的基本区别后，让我们现在讨论另一种称为 for 循环的迭代语句。

## 使用 for 循环

for 循环也类似于 while 循环，但在语法上更紧凑。for 循环在条件为 true 时执行一组语句。for 循环的一般语法如下：

```
for (initializer; condition; increment)
{
    Statements;
}
```

在上述语法中，initializer 用于设置控制迭代的计数器的初始值。为此，可以声明一个变量。在循环的每次遍历中都会求值布尔条件，以检查循环是否将继续运行。如果条件求值为 true，则循环将继续；否则，它将终止。清单 20 显示了如何在 ForDemo.java 文件中使用 for 循环（您可以在光盘的 code\chapter 4 文件夹中找到 ForDemo.java 文件）：

## 清单 20：使用 for 循环语句

```
class ForDemo
{
    public static void main(String args[])
    {
        int i=1;
        //setting the value to 1
        for(i=1;i<=20;i=i+2)
        {
            System.out.println(i);
        }
    }
}
```

在清单 20 中，借助 for 循环显示前十个奇数。首先，将变量 i 设置为 1。要显示奇数，i 在每次迭代中递增 2。一旦 i 的值超过 20，求值结果即为 false 且循环终止，如图 20 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_271_0.png)

### 图 20：显示 ForDemo 程序的输出

在图 20 中，借助 for 循环显示最多 20 的奇数。您将要学习的下一种迭代语句是 for-each 循环。该循环为集合的每个元素执行语句。

## 使用 for-each 循环

for-each 循环专门用于处理集合的元素。集合由一组对象表示。数组是集合的一个示例，因为它存储一组对象，例如整数值或字符串。同样，java.util 包中的类也是为处理一组对象而开发的。for-each 循环为集合的每个元素重复执行一组语句。使用 for-each 循环的一般语法如下：

```
for(var :collection)
{
    Statements:
}
```

在上述语法中，var 逐个表示集合的每个元素。例如，如果有一个包含 5 个元素的集合，则该循环将执行 5 次，var 将逐个表示这些元素。让我们通过清单 21 中所示的 ForEachDemo.java 文件来了解 for-each 循环的用法（您可以在光盘的 code/chapter 4 文件夹中找到 ForEachDemo.java 文件）：

## 清单 21：使用 for-each 循环

```
class ForEachDemo
{
public static void main(String args[])
{
int arr[]={1,3,5,7,9,11,13,15,17,19}; //declare an array with 10 elements
System.out.println("First 10 odd numbers are as follows:");
for(int i:arr) // use each to retrieve elements from an array
{
System.out.println(i); // i represents each element of array
}
}
}
```

在清单 21 中，使用 for-each 循环显示数组的每个元素。这里，有一个包含十个元素的数组类型集合。for-each 循环将执行 10 次，i 将表示这些元素，从而为每个元素执行语句，如图 21 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_272_0.png)

### 图 21：显示 ForEachDemo 程序的输出

在图 21 中，使用 for-each 循环显示数组中的数字。除了在程序中使用单个循环外，您还可以在程序中使用嵌套循环。让我们在下一节中讨论嵌套循环。

## 使用嵌套循环

在 Java 中，可以嵌套条件语句和迭代语句。嵌套语句可以是另一个条件语句内的条件语句（嵌套 if 语句），也可以是包含其他迭代语句的迭代语句（嵌套 for 循环、while 循环或 do-while 循环）。

嵌套 for 循环是另一个 for 循环内的 for 循环。在这里，执行从外部 for 循环开始，然后控制权传递给内部 for 循环。内部 for 循环将继续执行，直到内部循环条件求值为 true。一旦内部循环完成，执行流程将传递给外部循环以进行下一次迭代，并执行直到求值返回 true。让我们通过清单 22 中所示的 NestedLoopDemo.java 文件来了解嵌套 for 循环的用法（您可以在光盘的 code\chapter 4 文件夹中找到 NestedLoopDemo.java 文件）：

## 清单 22：使用嵌套循环语句

```
class NestedLoopDemo
{
public static void main(String args[])
{
int num1,num2;
for(num1 = 0; num2 < 3; num2++)
{
for(num1 = 0; num1 <= 2; num1++)
{
System.out.println(num2 + " " + num1);
}
}
}
}
```

在清单 22 中，执行从外部 for 循环开始，其中 num2 初始化为 0。现在，执行进入内部 for 循环，其中 num1 设置为 0。内部 for 循环将继续执行，直到条件变为 false。这样一来，内部循环执行三次，num1 的值从 0 变化到 2。

一旦内部 for 循环完成，执行就转到外部 for 循环，并将 num2 设置为 1。这一次，执行再次进入内部 for 循环，该循环后面的语句将再次执行三次。同样，控制权返回到外部 for 循环，并将 num2 设置为 2。外部循环将执行直到其值超过 3。这样一来，外部循环执行 4 次。

在清单 22 中，外部 for 循环执行 4 次，内部 for 循环对 num2 的每个值执行 3 次，因此内部循环总共执行 12 次，如图 22 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_273_0.png)

### 图 22：显示 NestedLoopDemo 程序的输出

图 22 显示了嵌套 for 循环的实现。在这里，一个 for 循环用于另一个 for 循环内。首先执行外部 for 循环。控制此循环迭代的变量是 num2，其初始值设置为 0。控制权很快转到内部 for 循环，其中 num1 设置为 0。该循环执行直到 num1 的值超过 2。在这种情况下，内部循环执行 3 次。在第一次外部循环执行时，num2 设置为 0，而 num1 的值在三次内部循环中分别为 0、1 和 2。

然后，执行流程传回外部循环，此时 num2 的值在递增后设置为 1。同样，控制权传递给内部循环，它将执行 3 次，此时 num2 的值设置为 1，num1 的值分别为 0、1 和 2。外部循环将继续执行，直到 num2 的值超过 3 且条件变为 false。在这种情况下，只要 num2 的值等于 3，外部循环就会继续执行。与 for 循环嵌套类似，其他循环也可以嵌套。

到目前为止，我们已经讨论了控制流语句，例如选择语句和迭代语句。在下一节中，我们将学习另一种称为跳转语句的控制流语句。

## 使用跳转语句

跳转语句是将控制权从程序的一部分转移到另一部分的语句。Java 支持的跳转语句如下：

- break
- continue
- return

现在让我们详细讨论跳转语句的类型。

## 使用 break 语句

break 语句的重要目的之一是退出 switch 语句。有时，您需要在整个循环执行完之前跳出循环。break 语句允许我们在循环完全执行之前退出循环。该语句以简单的 break 关键字后跟分号的形式编写。让我们通过清单 23 中所示的 BreakDemo.java 文件来了解 break 语句的用法（您可以在光盘的 code\chapter 4 文件夹中找到 BreakDemo.java 文件）：

## 清单 23：使用 break 语句

```
class BreakDemo
{
    public static void main(String[] args)
    {
        int i = 0;
        while (true) // loop will execute infinitely
        {
            i=i+2;
            if (i > 10)
            {
                break; // when the condition becomes true break
                       // will get execute
            }
            System.out.println(i);
        }
    }
}
```

在清单 23 中，显示了一个无限循环以显示无限多的偶数。为了避免无限情况，在条件中使用了 break 语句，指明如果 i 变量的值超过 10，则控制权将退出 while 循环。如果控制权退出循环，则将显示前 5 个偶数，如图 23 所示：
