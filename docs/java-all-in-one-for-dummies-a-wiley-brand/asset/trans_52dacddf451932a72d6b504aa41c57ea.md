

这里，你将可能抛出异常的语句放在 try 块中，然后使用 catch 块捕获异常。

关于 try 语句，有几点需要注意：

- 你可以编写多个 catch 块。这样，如果 try 块中的语句可能抛出多种类型的异常，你可以在单独的 catch 块中捕获每种类型的异常。

- 出于作用域目的，try 块是一个独立的自包含块，与 catch 块分开。因此，你在 try 块中声明的任何变量对 catch 块不可见。如果你希望它们可见，请在 try 语句之前立即声明它们。

- 你也可以在所有 catch 块之后编写一个特殊块（称为 finally 块）。有关编写 finally 块的更多信息，请参见本章后面的“使用 finally 块”部分。

- Java API 中的各种异常类定义在不同的包中。如果你使用的异常类未定义在始终可用的标准 java.lang 包中，则需要为定义该异常类的包提供 import 语句。

## 简单示例

为了说明如何处理异常，下面是一个除以两个数字的程序，它使用 try/catch 语句来捕获异常，以防第二个数字恰好为零：

```
public class DivideByZero
{
   public static void main(String[] args)
   {
      int a = 5;
      int b = 0;     // you know this won't work
      try
      {
         int c = a / b;     // but you try it anyway
      }
      catch (ArithmeticException e)
      {
         System.out.println("Oops, you can't "
            + "divide by zero.");
      }
   }
}
```

在这里，除法发生在 try 块中，catch 块处理 ArithmeticException。ArithmeticException 由 java.lang 定义，因此不需要为它编写 import 语句。

运行此程序时，控制台上会显示以下内容：

哎呀，你不能除以零。

这里没有其他内容可看。不过，下一节展示了一个更复杂的示例。

## 另一个示例

清单 8-1 展示了一个简单示例，该程序使用方法从用户处获取有效整数。如果用户输入的值不是有效整数，catch 块会捕获错误并强制循环重复。

### 清单 8-1：获取有效整数

```
import java.util.*;

public class GetInteger
{
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        System.out.print("Enter an integer: ");
        int i = GetAnInteger();
        System.out.println("You entered " + i);
    }

    public static int GetAnInteger()
    {
        while (true)
        {
            try
            {
                return sc.nextInt();
            }
            catch (InputMismatchException e)
            {
                sc.next();
                System.out.print("That's not "
                    + "an integer. Try again: ");
            }
        }
    }
}
```

在这里，从用户处获取输入并将其返回给调用方法的语句被编码在 try 块中。如果用户输入有效整数，则该语句是该方法中唯一被执行的语句。

但是，如果用户输入无法转换为整数的数据，nextInt 方法会抛出 InputMismatchException。然后，此异常被 catch 块拦截——该块通过调用 next 方法处理用户的错误输入，并显示错误消息。然后 while 循环重复。

以下是该程序典型执行时控制台可能显示的内容：

```
Enter an integer: three
That's not an integer. Try again: 3.001
That's not an integer. Try again: 3
You entered 3
```

关于此程序，还有几点需要注意：

- import 语句指定 java.util.* 以导入 java.util 包中的所有类。这样，InputMismatchException 类就会被导入。

- 必须在 catch 块中调用 next 方法来处理用户的无效输入，因为如果抛出 InputMismatchException，nextInt 方法会将输入值留在 Scanner 的输入流中。如果你省略调用 next 的语句，整个循环会不断读取它，抛出异常，并在无限循环中显示错误消息。如果你不相信我，请看图 8-2。我是吃了苦头才发现这个错误的。（让它停止的唯一方法是关闭控制台窗口。）

![](img/a7a3ea72276c112c1453bb006c12f3e8_230_0.png)

图 8-2 为什么必须调用 next 来丢弃下一个无效输入。

## 采取先发制人措施处理异常

try 语句是任何 Java 程序员工具箱中有用且必需的工具。然而，处理异常的最佳方法是从一开始就防止它们发生。这并非随时都可行，但在许多情况下是可行的。关键是在执行可能导致异常的操作之前测试你的数据，然后跳过或绕过有问题数据的操作。（我非常讨厌的一件事就是有问题的数据。）

通常可以通过在执行除法之前检查数据来避免因将整数数据除以零而导致的 ArithmeticException：

```
if (b != 0)
 c = a / b;
```

这消除了将除法放在 try 块中的必要性，因为你知道除以零的情况不会发生。

你可以将此技术应用于输入验证，方法是使用 Scanner 类的 hasNextInt 方法。该方法检查下一个输入值，以确保它是有效整数。（Scanner 类将下一个输入值称为标记，但这不会出现在考试中。）你可以用几种方式实现此技术，我一直鼓励你自 Book II 第 2 章以来思考这个问题。现在，请看备受期待的答案：清单 8-2 展示了一个使用 while 循环来避免异常的 GetInteger 方法版本。

### 清单 8-2：GetInteger 方法的另一个版本

```
import java.util.*;

public class GetInteger2
{
 static Scanner sc = new Scanner(System.in);

 public static void main(String[] args)
 {
 System.out.print("Enter an integer: ");
 int i = GetAnInteger();
 System.out.println("You entered " + i);
 }

 public static int GetAnInteger()
 {
 while (!sc.hasNextInt())
 {
 sc.nextLine();
 System.out.print("That's not "
 + "an integer. Try again: ");
 }
 return sc.nextInt();
 }
}
```

这是一个巧妙的小技巧，你不觉得吗？while 语句中的条件表达式调用 Scanner 的 hasNextInt 方法，以查看下一个值是否为整数。只要此调用返回 false，while 循环就会重复，表明下一个值不是有效整数。循环体调用 nextLine 来丢弃错误数据，然后显示错误消息。只有在你知道输入流中有良好数据时，循环才会结束，因此 return 语句调用 nextInt 将数据解析为整数并返回结果值。

## 一次捕获所有异常

Java 提供了一个名为 Exception 的捕获所有异常的类，所有其他类型的异常都基于此类。（不用担心我这句话的具体含义。当你读到 Book III 第 4 章时，就会更明白。）

如果你不想在 catch 块中过于具体，可以指定 Exception 而不是更具体的异常类。例如：

```
try
{
    int c = a / b;
}
catch (Exception e)
{
    System.out.println("Oops, you can't "
        + "divide by zero.");
}
```

在这个示例中，catch 块指定 Exception 而不是 ArithmeticException。

如果你有一些可能抛出多种类型异常的代码，并且希望对某些类型提供特定处理，而对所有其他类型提供一般处理，请按以下方式编写 try 语句：

```
try
{
    // statements that might throw several types of
    // exceptions
}
catch (InputMismatchException e)
{
    // statements that process InputMismatchException
}
catch (IOException e)
{
    // statements that process IOException
}
```

