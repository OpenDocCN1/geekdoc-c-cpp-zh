

你的程序可以对类的实例做的一切。一般规则是，如果某项内容未在 .java 文件中定义，特别是未在 .java 文件的 public 部分中定义，那么在程序中就无法实现。

有一种情况尤其重要。将一个类实例的所有属性值赋值给另一个实例，这往往很诱人。但这并不像预期那样工作！例如，这段代码完全合法，但可能并不像程序员所期望的那样运行。¹

```
Duck elvis = new Duck();
Duck buddy = new Duck();
elvis.moveTo(10, 10); // change position
buddy = elvis;
```

这确实会将第二只鸭子的位置改为 (10, 10)，但实际发生了更微妙的事情。这两个对象现在实际上是相同的；也就是说，elvis 和 buddy 这两个名称现在都指向计算机内存中的同一位置。这确实非常微妙，目前你不需要太担心。现在的问题是，后续语句如：

```
elvis.moveTo(10, 11);
```

会同时影响 buddy 和 elvis，因为两者的属性都存储在同一位置。重要的是要记住，属性必须使用类中定义的方法来复制。

## 使用类

类实际上扩展了你在编写程序时可用的数据类型范围。检查 .java 文件可为你提供使用该类所需的所有信息。编译类后，对象的声明方式与变量类似。

通过用点号连接方法名和实例标识符来在对象上调用方法。如果方法需要参数，则必须按预期顺序提供正确数量的参数，且参数类型必须与预期类型匹配。

这其实没有看起来那么复杂！现在是看一些示例，了解这一切如何运作的时候了。

![](img/88ab59a8a914ad6d2054af193af2fe40_176_0.png)

## 示例 1 – 一个简单的鸭子类

Martinure 先生喜欢追踪他所有贵重鸭子的位置。如果它们离池塘边缘太远，他会非常担心；如果发生这种情况，他就得想办法把它们弄回来。他购买了一个原型追踪设备，并将其安装在 Elvis 身上以供测试。

Martinure 先生想要一个小型 Java 程序，用于与追踪设备交互。如果该程序未来易于扩展，那将非常有用。Bruce 开发了一个类来存储鸭子的详细信息。.java 文件如下：

```
/* Duck.java - A simple Duck Class.
Author : Bruce, after AMD
Date : 31st December 2002
Tested on : Red Hat 7.3, JDK 1.4.0
*/
public class Duck
{
// Attributes
private String name;
private int x, y;
// Constructor
public Duck ()
{
}
// Methods
public void moveTo (int newX, int newY)
{
x = newX;
y = newY;
}
public void setName (String newName)
{
name = newName;
}
public void printLocation ()
{
System.out.println ("("+x+", "+y+")");
}
}
```

```
public void printNameAndLocation ()
{
System.out.println (name + " is at " + "(" + x + ", " + y + ")");
}
```

```
public String getStatus ()
{
if (distanceFrom(0,0) > 10.0) {
return name+" is too far away!";
}
else return name+" is in range.";
}
```

```
public double distanceFrom (int atX, int atY)
{
return Math.sqrt ( (double) ( (atX - x) * (atX - x) ) + (atY - y) * (atY - y) );
}
```

编写一个程序，声明该类的一个实例，然后提示用户输入其位置和名称。使用 printNameAndLocation 方法整齐地打印位置，并使用 getStatus 方法在鸭子偏离令人担忧的距离时显示警告。

显然，要完成此练习，你需要该类的 .java 文件。它可在网站上获取，以免你手动输入。以这种方式获取副本是最佳方法，因为你可以避免因输入错误而可能引起的各种问题。

开发此程序的第一步是编译该类以生成 .class 文件。所需的确切步骤自然取决于你的特定 Java 系统，但可能需要类似下面的命令：

```
telnet$ javac Duck.java
```

此步骤还会验证你是否正确复制了文件，或者至少你的版本可以正确编译。任何可能报告的错误都应在继续之前予以纠正。在非常早期的阶段，缺少的大括号更容易发现和纠正，开始编写使用无法编译的类的程序是非常不明智的。

Duck 对象的声明很简单：

```
Duck aDuck = new Duck();
```

可以使用简单的对话框来获取用户输入的鸭子名称和初始位置。在将这些值保存到对象实例之前，需要一些临时变量来存储它们；由于属性定义为 private，无法直接访问属性值本身。如果我们使用已经遇到过的 Console 类，那么对话框的代码可能是：

```
int x, y;
String name;
// get details of duck
System.out.print ("Enter the duck's name: ");
name = Console.readString ();
System.out.print ("Enter " + name + "'s x position: ");
x = Console.readInt ();
System.out.print ("Enter " + name + "'s y position: ");
y = Console.readInt ();
```

然后使用方法调用将这些值复制到 aDuck：

```
aDuck.setName (name);
aDuck.moveTo (x, y);
```

输入并保存这些值后，可以打印鸭子的位置：

```
aDuck.printNameAndLocation ();
```

类似地，调用 getStatus 方法将显示状态消息。

现在，由于 Martinmere 先生经常在他的保护区散步，因此状态消息当然出现在 Bruce 的显示牌上将非常有用，因为 Martinmere 先生的台式电脑可能在几百码之外！

将此功能添加到程序中实际上非常简单；printNameAndLocation 方法提供了一个合适的字符串，可以直接显示在 Bruce 的显示牌上。

这如此简单，我们也可以顺便实现。完整的程序如下：

```
/* DuckTracker.java - Mr Martinmere's program to
keep track of his ducks.

Author : AMJ
Date : 31st December 2002
Tested on : Red Hat 7.3, JDK 1.4.0
*/

import httpju.*;

public class DuckTracker
{
private Duck aDuck;
public DuckTracker ()
{
aDuck = new Duck ();
}

public void readDuckInfo ()
{
int x, y;
String name;

System.out.print ("Enter the duck's name : ");
name = Console.readString ();
System.out.print ("Enter " + name + "\'s x position : ");
x = Console.readInt ();
System.out.print ("Enter " + name + "\'s y position : ");
y = Console.readInt ();
aDuck.setName (name);
aDuck.moveTo (x, y);
}

public String getStatus ()
{
return aDuck.getStatus ();
}
}
```

```java
public static void main(String args[])
{
    DuckTracker tracker = new DuckTracker ( );
    Sign brucesSign = new Sign ( );
    // get ducky details
    tracker.readDuckInfo ( );
    // print details
    brucesSign.setMessage ( tracker.getStatus ( ) );
    brucesSign.display ( );
}
```

此程序突显了使用类的另一个优势。该程序做了很多事情（幕后有些部分相当复杂！），但仍然非常简短；大部分处理是在方法的实现中进行的。此外，假设你了解它们的功能，你可以使用那些采用你自己尚未学习的编程技术的方法。主要观点是，即使鸭子移动太远，这当然也使用了你尚未见过的 Java。

如果你再次查看类的定义，你会发现该程序并未使用该类中定义的所有方法；这非常正常。该类将被开发，以便希望能在许多程序中使用，而任何单个程序都不太可能需要使用所有方法。

## 示例 2 – 水鸡也有类

Martinirne 先生也使用程序来追踪池塘中的水鸡。他特别关注每只水鸡的价值，该价值由多种因素以极其复杂的公式组合而定。他想要一个程序，获取两只水鸡的详细信息，并计算并显示两者之间的价值差异。

Bruce 开发了一个 Java 类来存储水鸡的详细信息。其定义如下：

```java
/* Coot.java - A simple Coot Class.
   Author : Bruce, after AMJ
   Date   : 31st December 2002
   Tested on : Red Hat 7.3, JDK 1.4.0
*/
public class Coot
{
   // Attributes
   private String name;
   private int x, y;
   private int age;
   private int height;    // in cm
   private double weight; // in oz
   // Constructor
   public Coot( )
   {
   }
   // Methods
```

