

在这里，if 语句会在用户尝试输入不适当的赌注时显示消息“What, are you crazy?”。

您可以通过添加一个布尔变量来避免重复执行数据验证的表达式，如果数据无效，该变量会在 do-while 循环体中被设置，如本示例所示：

```
import java.util.Scanner;

public class GetABet3
{

    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        int bank = 1000;    // assume the user has $1,000
        int bet;            // the bet entered by the user
        boolean validBet;   // indicates if bet is valid
        System.out.println
            ("You can bet between 1 and " + bank);
        do
        {
            System.out.print("Enter your bet: ");
            bet = sc.nextInt();
            validBet = true;
            if ( (bet <= 0) || (bet > bank) )
            {
                validBet = false;
                System.out.println
                    ("What, are you crazy?");
            }
        } while (!validBet);
        System.out.println("Your money’s good here.");
    }
}
```

在本示例中，我使用一个名为 validBet 的布尔变量来指示用户是否输入了有效的赌注。在用户输入赌注后，该变量在 if 语句测试验证条件之前被设置为 true。然后，如果 if 语句发现赌注无效，validBet 会被设置为 false。

## 使用著名的 for 循环

除了 while 和 do-while 循环，Java 还提供 for 循环。您可能已经注意到，本小册子中迄今介绍的许多循环都涉及计算。事实证明，计数循环在计算机程序中非常普遍，因此设计计算机编程语言的人（他们被称为计算机编程语言设计师）很久以前就发明了一种专门用于计算的特殊循环机制。

for 循环背后的基本原理是，循环本身维护一个计数器变量——即，每次执行循环体时其值都会增加的变量。如果您想要一个从 1 计数到 10 的循环，您会使用一个初始值为 1 且每次循环递增 1 的计数器变量。然后，您会使用一个测试来在计数器变量达到 10 时结束循环。for 循环让您在一个方便的语句中完成所有这些设置。

![](img/a7a3ea72276c112c1453bb006c12f3e8_178_0.png)

主修计算机科学的人把计数器变量称为迭代器。他们这么做是因为他们认为我们不知道它的含义。但我们非常清楚，迭代器是你放啤酒以保持冰凉的地方。

## 第二册 第 5 章 兜圈子（或使用循环）

## 了解 for 循环的正式格式

我现在想向您介绍 for 循环的正式格式，以便您从现在开始知道如何构建它。for 循环遵循以下基本格式：

```
for (initialization-expression; test-expression; count-expression) statement;
```

关键字 for 后面括号中的三个表达式控制 for 循环的工作方式。以下段落解释了这三个表达式的作用：

- 初始化表达式在循环开始前执行。通常，您使用此表达式来初始化计数器变量。如果您在 for 语句之前未声明计数器变量，也可以在此处声明它。
- 测试表达式在每次执行循环时都会被求值，以确定循环是否应继续循环。通常，此表达式会测试计数器变量，以确保它仍然小于或等于您要计数到的值。只要该表达式的求值结果为 true，循环就会继续执行。当测试表达式的求值结果为 false 时，循环结束。
- 计数表达式在每次执行循环时都会被求值。它的工作通常是递增计数器变量。

图 5-3 显示了一个流程图，帮助您可视化 for 循环的工作方式。

![](img/a7a3ea72276c112c1453bb006c12f3e8_179_0.png)

图 5-3：for 循环的流程图。

以下是一个简单的 for 循环，它在控制台上显示数字 1 到 10：

```
public class CountToTen
{
    public static void main(String[] args)
    {
        for (int i = 1; i <= 10; i++)
            System.out.println(i);
    }
}
```

运行此程序，控制台上显示的内容如下：

```
1
2
3
4
5
6
```

这个 for 循环包含以下部分：

- 初始化表达式是 int i = 1。此表达式声明一个名为 i 的 int 类型变量，并为其赋予初始值 1。
- 测试表达式是 i <= 10。因此，只要 i 小于或等于 10，循环就会继续执行。
- 计数表达式是 i++。因此，每次执行循环时，变量 i 都会递增。
- 循环体是单条语句 System.out.println(i)。因此，每次执行循环时，变量 i 的值都会打印到控制台。

我编造了用来描述 for 循环中三个表达式的术语。官方，Java 将它们称为 ForInit 表达式、表达式和 ForUpdate 表达式。您不觉得我的术语更具描述性吗？

![](img/a7a3ea72276c112c1453bb006c12f3e8_180_0.png)

## 计数器变量的作用域

如果您在初始化语句中声明计数器变量，则计数器变量的作用域仅限于 for 语句本身。因此，您可以在括号内出现的其他表达式和循环体中使用该变量，但不能在循环外部使用它。此示例代码会导致编译器错误：

```
public class CountToTenError
{
   public static void main(String[] args)
   {
       for (int i = 1; i < 10; i++)
       System.out.println(i);
       System.out.println("The final value of i is " +
       i);
   }
}
```

这是因为 main 方法中的最后一条语句引用了变量 i，该变量已超出作用域，因为它是在 for 循环内声明的。

但是，您不必在 for 语句本身中声明计数器变量。以下程序可以正常工作：

```
public class CountToTenErrorFixed
{
   public static void main(String[] args)
   {
      int i;
      for (i = 1; i <= 10; i++)
      {
         System.out.println(i);
         System.out.println("The final value of i is " +
         i);
      }
   }
}
```

请注意，由于 i 变量在 for 语句之前声明，初始化表达式未指定变量的数据类型。运行此程序时，控制台窗口中会出现以下内容：

```
1
2
3
4
5
6
7
8
9
10
The final value of i is 11
```

## 计算偶数

本章前面，您看到过一个计算到 20 的偶数的程序。您也可以使用 for 循环来实现。您只需调整计数表达式即可。以下是使用 for 循环的 CountEven 程序的一个版本：

```
public class ForEvenCounter
{
   public static void main(String[] args)
   {
      for (int number = 2; number <= 20; number += 2)
         System.out.print(number + " ");
      System.out.println();
   }
}
```

运行此程序，控制台窗口果然显示以下内容：

```
2 4 6 8 10 12 14 16 18 20
```

## 倒序计数

没有规定 for 循环只能正向计数。要倒序计数，您只需调整 for 循环的三个表达式。和往常一样，初始化表达式指定计数器变量的起始值。测试表达式使用大于测试而不是小于测试，而计数表达式是从计数器变量中减去而不是加上。

例如：

```
public class CountDown
{
   public static void main(String[] args)
   {
      for (int count = 10; count >= 1; count--)
      {
         System.out.println(count);
      }
   }
}
```

运行此程序，控制台窗口中会显示以下结果：

```
10
9
8
7
6
5
4
3
2
1
```

如果我像我一样，在 1960 年代虔诚地观看 NASA 发射长大，您会欣赏这个倒计时程序的变体：

![](img/a7a3ea72276c112c1453bb006c12f3e8_182_0.png)

```
public class LaunchControl
{
   public static void main(String[] args)
   {
      System.out.print(
         "We are go for launch in T minus ");
      for (int count = 10; count >= 0; count--)
      {
         if (count == 8)
         {
            System.out.println
               ("Ignition sequence start!");
         }
         else
         {
            System.out.println(count + "...");
         }
      }
      System.out.println("All engines running!");
   }
}
```

