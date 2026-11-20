

在此示例中，如果 C:\test.txt 文件不存在，将显示消息 "File not found."。

## 抛出 FileNotFoundException

假设你不想在 openFile 方法中处理此错误状况，而是希望将异常传递给调用 openFile 方法的方法。

为此，你省略 try 语句。相反，你向 openFile 方法的声明中添加一个 throws 子句。该子句表明 openFile 方法知道它包含一条可能抛出 FileNotFoundException 的语句，但不想在此处处理该异常。相反，异常被传递给调用者。

以下是添加了 throws 子句的 openFile 方法：

```java
public static void openFile(String name)
   throws FileNotFoundException
{
   FileInputStream f = new FileInputStream(name);
}
```

如你所见，throws 子句仅列出方法可能抛出的异常或异常。如果列表中有多个异常，请用逗号分隔异常：

```java
public static void readFile(String name)
   throws FileNotFoundException, IOException
```

向 openFile 方法添加 throws 子句意味着，当发生 FileNotFoundException 时，它会简单地传递给调用 openFile 方法的方法。这意味着调用方法（在此示例中为 main）必须捕获或抛出该异常。要捕获异常，main 方法必须像这样编写：

```java
public static void main(String[] args)
{
   try
   {
      openFile("C:\test.txt");
   }
   catch (FileNotFoundException e)
   {
      System.out.println("File not found.");
   }
}
```

然后，如果文件不存在，catch 块会捕获异常，并显示错误消息。

## 从 main 抛出异常

如果你不想让程序以任何方式处理 FileNotFoundException，可以向 main 方法添加 throws 子句，如下所示：

```java
public static void main(String[] args)
    throws FileNotFoundException
{
    openFile("C:\\test.txt");
}
```

然后，如果发生异常，程序会随异常消息和堆栈跟踪一起突然终止。

## 吞噬异常

如果发生受检异常时你不想做任何操作怎么办？换句话说，你想简单地忽略该异常。你可以通过在 try 语句的 catch 块中捕获异常但将 catch 块的主体留空来实现这一点。以下是一个示例：

```java
public static void openFile(String name)
{
    try
    {
        FileInputStream f = new FileInputStream(name);
    }
    catch (FileNotFoundException e)
    {
    }
}
```

在此处，FileNotFoundException 被捕获并忽略。这种技术称为吞噬异常。

![](img/a7a3ea72276c112c1453bb006c12f3e8_239_0.png)

吞噬异常被视为不良编程实践。在处理复杂程序时，简单地吞噬你知道应该处理的异常很诱人。因为你计划在梳理完程序的基本功能后再回头处理该异常处理程序，所以少量的异常吞噬似乎并不是个坏主意。问题是，不可避免地，你永远不会回头处理异常处理程序，因此你的程序会带着吞噬的异常被仓促投入生产。

如果必须吞噬异常，至少向控制台写一条消息，指示异常已发生。这样，你就会不断提醒自己程序中有一些必须处理的未完成细节。

请注意，并非所有异常吞噬都是不好的。假设你希望 openFile 方法返回一个布尔值，以指示文件是否存在，而不是抛出异常。那么你可以像这样编写该方法：

```java
public static boolean openFile(String name)
{
   boolean fileOpened = false;
   try
   {
      FileInputStream f = new FileInputStream(name);
      fileOpened = true;
   }
   catch (FileNotFoundException e)
   {
   }
   return fileOpened;
}
```

在此处，异常并未被真正吞噬。相反，其含义被转换为从方法返回的布尔结果。因此，FileNotFoundException 指示的错误状况不会丢失。

## 抛出你自己的异常

虽然此类方法不常见，但你可能希望编写自行抛出异常的方法。为此，你使用 throw 语句。throw 语句具有以下基本格式：

```
throw new exception-class ();
```

exception-class 可以是 Exception 或从 Exception 派生的类。你将在 Book III 中了解如何创建自己的类——包括异常类。目前，我只专注于编写抛出一般 Exception 的方法。

以下是一个演示抛出异常的方法基本结构的程序：

```java
public class MyException
{
   public static void main(String[] args)
   {
      try
      {
         doSomething(true);
      }
      catch (Exception e)
      {
          System.out.println("Exception!");
      }
   }
   public static void doSomething(boolean t)
   throws Exception
   {
       if (t)
           throw new Exception();
   }
}
```

在此处，doSomething 方法接受一个布尔值作为参数。如果该值为 true，它会抛出一个异常；否则它不执行任何操作。

从这个诚然很琐碎的示例中，可以提炼出以下要点：

- 通过执行 throw 语句来抛出异常。throw 语句指定要抛出的异常对象。
- 如果方法包含 throw 语句，则必须在其声明中包含 throws 子句。
- 调用抛出异常的方法的方法必须捕获或抛出该异常。
- 是的，这个示例非常琐碎。但它说明了基本要点。

## 捕获多个异常

Java 7 中引入的一项功能允许你使用单个 catch 语句捕获两个或多个异常类型。假设你有一段代码可能会抛出两个不同的异常——例如 FileNotFoundException 和 IOException——并且你希望以相同的方式处理它们。一种方法是编写两个 catch 语句（每个捕获一个部分），然后为两个 catch 块编写相同的代码，如下所示：

```java
try
{
    // statements that might throw FileNotFoundException
    // or IOException
}
catch (FileNotFoundException e)
{
    System.out.println(e.getMessage());
}
catch (IOException e)
{
    System.out.println(e.getMessage());
}
```

这种方法有效，但很笨拙。Java 允许你在 catch 语句中指定两个或多个异常类型。你用竖线分隔异常类型，如下所示：

```java
try
{
    // statements that might throw FileNotFoundException
    // or IOException
}
catch (FileNotFoundException | IOException e)
{
    System.out.println(e.getMessage());
}
```

这样，你可以只用一段代码来处理两种异常类型。

## 图书 III

## 面向对象编程

![](img/a7a3ea72276c112c1453bb006c12f3e8_244_0.png)

你可以在 www.dummies.com/extras/javaai.o 上找到一个有趣的编程挑战，该挑战要求使用本小书中涵盖的许多编程技术。该挑战要求你创建为 Book II 编写的井字棋程序的增强版本，以便在计算机的下棋中加入简单策略。

## 目录概览

## 第 1 章：理解面向对象编程 ......... 223

- 什么是面向对象编程？ ......... 223
- 理解对象 ......... 224
- 理解对象的生命周期 ......... 228

## 第 2 章：创建你自己的类 ......... 235

- 声明类 ......... 235
- 使用成员 ......... 239
- 使用 Getters 和 Setters ......... 240

## 第 3 章：使用静态成员 ......... 253

- 理解静态字段和方法 ......... 253
- 使用静态字段 ......... 254
- 使用静态方法 ......... 255

## 第 4 章：使用子类和继承 ......... 261

- 介绍继承 ......... 261
- 创建子类 ......... 264
- 重写方法 ......... 266

## 第 5 章：使用抽象类和接口 ......... 281

- 使用抽象类 ......... 281
- 使用接口 ......... 284
- 使用接口的更多操作 ......... 287

## 第 6 章：使用 Object 和 Class 类 ......... 297

- 所有类之母：Object ......... 297
- toString 方法 ......... 301
- equals 方法 ......... 303

## 第 7 章：使用内部类、匿名类和 lambda 表达式 ......... 321

- 声明内部类 ......... 321
- 使用静态内部类 ......... 325
- 使用匿名内部类 ......... 326

## 第 8 章：打包和记录你的类 ......... 333

- 使用包 ......... 333
- 将类放入 JAR 文件 ......... 338
- 使用 JavaDoc 记录你的类 ......... 342

