

- SR 6.4 将以下嵌套 if 语句转换为等效的 switch 语句。

```
if (num1 == 5)
    myChar = 'W';
else
    if (num1 == 6)
        myChar = 'X';
    else
        if (num1 == 7)
            myChar = 'Y';
        else
            myChar = 'Z';
```

## 6.2 条件运算符

Java 条件运算符在某些方面类似于 if-else 语句。它是一个三元运算符，因为它需要三个操作数。条件运算符的符号通常写作 ?:，但它不同于其他运算符，因为构成它的两个符号始终被分隔开。以下是包含条件运算符的表达式示例：

```
(total > MAX) ? total + 1 : total * 2;
```

? 之前是一个布尔条件。? 之后是由 : 符号分隔的两个表达式。整个条件表达式在条件为真时返回第一个表达式的值，在条件为假时返回第二个表达式的值。

### 关键概念
条件运算符根据布尔条件求值为两个可能值之一。

请记住，这个示例是一个返回值的表达式。条件运算符仅仅是一个运算符，而不是独立存在的语句。通常我们希望对该值做些什么，例如将其赋给一个变量：

```
total = (total > MAX) ? total + 1 : total * 2;
```

条件运算符与条件语句之间的区别可能很微妙。在许多方面，?: 运算符让我们能够形成精简的逻辑，充当缩写的 if-else 语句。前一节在功能上等同于，但有时比以下内容更方便：

```
if (total > MAX)
    total = total + 1;
else
    total = total * 2;
```

### 自测题（答案见附录 N）

- SR 6.5 条件运算符与条件语句有什么区别？
- SR 6.6 编写一条声明，初始化名为 id 的 char 变量，如果布尔变量 first 为真则赋值为 'A'，否则赋值为 'B'。
- SR 6.7 使用条件运算符以简洁的方式表达以下逻辑。
```
if (val <= 10)
    System.out.println("The value is not greater than 10.");
else
    System.out.println("The value is greater than 10.");
```

## 6.3 do 语句

请记住第 5 章的内容：while 语句首先检查其条件，如果条件为真，则执行其循环体。do 语句与 while 语句类似，只是其终止条件位于循环体末尾。与 while 循环一样，do 循环执行循环体中的语句，直到条件变为假。条件写在循环体末尾，以指示它在循环体执行之前不被求值。请注意，do 循环的循环体始终至少执行一次。图 6.1 展示了此处理过程。

![](img/1efaab5d34a978460f04ec9facb45c1a_300_0.png)

### 图 6.1 do 循环的逻辑

以下代码使用 do 循环打印 1 到 5 的数字。将此代码与第 5 章中使用 while 循环完成相同任务的类似示例进行比较。

```
int count = 0;
do
{
    count++;
    System.out.println(count);
}
while (count < 5);
```

### 关键概念
do 语句至少执行一次其循环体。

请注意，do 循环仅以保留字 do 开头。do 循环的循环体持续执行，直到遇到包含布尔条件的 while 子句，该条件决定是否再次执行循环体。有时，难以确定以保留字 while 开头的一行代码是 while 循环的开始还是 do 循环的结束。

让我们看一下 do 循环的另一个示例。清单 6.2 中所示的名为 ReverseNumber 的程序从用户读取一个整数，并在数学上反转其数字。

```
Do Statement
• — do — Statement — while — ( — Expression — ) — ; — •
```

只要布尔表达式为真，do 循环就会反复执行指定的语句。该语句至少执行一次，然后对表达式求值以确定是否应再次执行该语句。

### 示例：

```
do
{
    System.out.print ("Enter a word:");
    word = scan.next();
    System.out.println (word);
}
while (!word.equals("quit"));
```

### 清单 6.2

```
//********************************************************************
//  ReverseNumber.java       Author: Lewis/Loftus
//
//  Demonstrates the use of a do loop.
//********************************************************************

import java.util.Scanner;

public class ReverseNumber
{
   //-----------------------------------------------------------------
   //  Reverses the digits of an integer mathematically.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      int number, lastDigit, reverse = 0;

      Scanner scan = new Scanner (System.in);

      System.out.print ("Enter a positive integer: ");
      number = scan.nextInt();

      do
      {
         lastDigit = number % 10;
         reverse = (reverse * 10) + lastDigit;
         number = number / 10;
      } while (number > 0);

      System.out.println ("That number reversed is " + reverse);
   }
}
```

### 清单 6.2 续 输出

```
Enter a positive integer: 2896
That number reversed is 6982
```

ReverseNumber 程序中的 do 循环使用余数运算确定个位上的数字，然后将其加入反转后的数字中，再使用整数除法从原始数字中截断该数字。当没有数字可处理时，do 循环终止，这对应于变量 number 达到零值的点。请仔细用几个示例跟踪此程序的逻辑，以了解其工作原理。

如果你知道想要至少执行一次循环体，那么你可能想要使用 do 语句。do 循环与 while 语句具有许多相同的属性，因此也必须检查终止条件以避免无限循环。

### 自测题（答案见附录 N）

- SR 6.8 比较 while 循环和 do 循环的异同。
- SR 6.9 以下代码片段产生什么输出？
```
int low = 0, high = 10;
do
{
    System.out.println(low);
    low++;
} while (low < high);
```
- SR 6.10 以下代码片段产生什么输出？
```
int low = 10, high = 0;
do
{
    System.out.println(low);
    low++;
} while (low <= high);
```
- SR 6.11 编写一个 do 循环，从用户获取一系列正整数，使用零作为哨兵值。程序应输出这些数字的总和。

## 6.4 for 语句

当你最初不知道想要执行循环体多少次时，while 和 do 语句很有用。for 语句是另一种重复语句，特别适合在循环执行前就能确定具体次数的情况下执行循环体。

### 关键概念
当循环将执行固定次数时，通常使用 for 语句。

以下代码使用 for 循环打印 1 到 5 的数字，就像我们在之前的示例中使用其他循环语句所做的那样：

```
for (int count=1; count <= 5; count++)
    System.out.println (count);
```

for 循环的标题包含由分号分隔的三个部分。在循环开始之前，标题的第一部分（称为初始化）被执行。标题的第二部分是布尔条件，它在循环体之前求值（与 while 循环类似）。如果为真，则执行循环体，然后执行标题的第三部分，称为增量。请注意，初始化部分仅执行一次，但增量部分在每次循环迭代后执行。图 6.2 展示了此处理过程。

![](img/1efaab5d34a978460f04ec9facb45c1a_303_0.png)

### 图 6.2 for 循环的逻辑

