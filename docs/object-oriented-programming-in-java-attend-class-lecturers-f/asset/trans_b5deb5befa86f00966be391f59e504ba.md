

![](img/6ec362c19fdbeea7adcd81233ec12ee4_64_0.png)

- 2. 提供所需信息并单击完成。

![](img/6ec362c19fdbeea7adcd81233ec12ee4_64_1.png)

- 3. 现在你将在包资源管理器视图中看到该包，例如，它可能如下所示：

```
JavaClassNotes
javaclassnotes
assignments
programs
testprograms
```

> [注意：在此包中，已有一些我们之前创建的包和类。]

- 4. 现在右键单击包名->新建->类/包等，以将类/子包等放入创建的包中。它可能具有以下结构：

## 实现：

现在让我们通过一个示例来了解。考虑两家旅行公司-a 和 b。公司 a 为果阿和喀拉拉组织旅游。公司 b 为果阿和安达曼组织旅游。任何游客都可以向它们咨询任何特定旅游套餐的信息。

这里我们涵盖了以下两种场景：

- 1. 较不具挑战性的情况：

只有公司 a 为喀拉拉组织旅游，只有公司 b 为安达曼组织旅游。

- 2. 更具挑战性的情况：

请注意，两家公司都在为果阿提供旅游。我们需要通过 GoaPackage 类获取信息。[请注意两个包都使用相同的类名]

## Eclipse 包资源管理器视图：

```
tour.company
a
GoaPackage.java
KeralaPackage.java
b
AndamanPackage.java
GoaPackage.java
```

```java
// GoaPackage.java [For Company A, in tour.company.a package]
package tour.company.a;
public class GoaPackage
{
int basic_price=10000;
public void ShowPrice()
{
System.out.println("***Tariff for Goa tour in Company A***" );
System.out.println("For two person , Goa tour package is Rs. "+ basic_price*2);
System.out.println("For four person , Goa tour package is Rs. "+ basic_price*4 );
    System.out.println("******************");
}
}
```

```java
// KeralaPackage.java [For Company A, in tour.company.a package]
package tour.company.a;

public class KeralaPackage
{
int basic_price=7000;
public void ShowPrice()
{
    System.out.println("***Tariff for Kerala tour in Company A***");
    System.out.println("For two person , Kerala tour package is Rs. "+ basic_price*2 );
    System.out.println("For four person , Kerala tour package is Rs. "+ basic_price*4 );
    System.out.println("******************");
}
}
```

```java
// AndamanPackage.java [For Company B, in tour.company.b package]
package tour.company.b;

public class AndamanPackage
{
int basic_price=12000;
public void ShowTariff()
{
    System.out.println("***Tariff for Andaman tour in Company B***");
    System.out.println("For two person , Andaman tour package is Rs. "+ basic_price*2 );
    System.out.println("For four person , Andaman tour package is Rs. "+ basic_price*4 );
    System.out.println("**********");
}
}
```

```java
// GoaPackage.java [For Company B, in tour.company.b package]
package tour.company.b;
public class GoaPackage
{
int basic_price=15000;
int serviceTax=2000;
public void ShowTariff()
{
int forTwoPerson=basic_price*2 +serviceTax;
int forFourPerson=basic_price*4 +serviceTax;
System.out.println("***Tariff for Goa tour in Company B***");
System.out.println("In Company A:For two person , Goa tour package is Rs. "+ forTwoPerson);
System.out.println("In Company A:For four person , Goa tour package is Rs. "+ forFourPerson );
System.out.println("**************************");
}
}
```

```java
//Our main
package javaclassnotes.programs;
/*
import tour.company.a.KeralaPackage;
import tour.company.a.GoaPackage;
//or, simply use the following statement*/
import tour.company.a.*;
 //For company B packages
import tour.company.b.*;

public class PackageEx {
public static void main(String args[])
{
System.out.println("****Package Example Demo****");
// Only CompanyA has KeralaPackage
KeralaPackage keralaPackageInA=new KeralaPackage();
keralaPackageInA.ShowPrice();
//Only CompanyB has AndamanPackage
AndamanPackage companyBAndamanPackage=new AndamanPackage();
companyBAndamanPackage.ShowTariff();
//Company A and B both have package for //Goa.
tour.company.a.GoaPackage companyAGoaPackage=new tour.company.a.GoaPackage();
//GoaPackage companyAGoaPackage=new //GoaPackage();
companyAGoaPackage.ShowPrice();
tour.company.b.GoaPackage companyBGoaPackage=new tour.company.b.GoaPackage();
companyBGoaPackage.ShowTariff();
}
}
```

## 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_68_0.png)

## 注意：

- 1. 请记住，在 Java 中，java.lang 包中的所有类默认都会被导入。
- 2. 你必须记住以下表格中的可见性控制机制：

| | public | protected | private | 默认/无修饰符 |
|---|---|---|---|---|
| 同一类 | 是 | 是 | 是 | 是 |
| 同一包中的子类 | 是 | 是 | 否 | 是 |
| 同一包中的非子类 | 是 | 是 | 否 | 是 |
| 不同包中的子类 | 是 | 是 | 否 | 否 |
| 不同包中的非子类 | 是 | 否 | 否 | 否 |

## 重温 OOP 概念

面向对象编程的基本特征如下：

- 1. 类和对象
- 2. 多态性
- 3. 抽象
- 4. 封装
- 5. 继承
- 6. 消息传递
- 7. 动态绑定。

教师问：

**你能告诉我们在 Java 中是如何涵盖这些内容的吗？**

- 1. 类和对象 - 几乎每个示例中我们都使用了类和对象。
- 2. 多态性 - 方法重载和重写。
- 3. 抽象 - 抽象类和接口。
- 4. 封装 - 每个类都可以作为示例。更有效的示例可以是带有私有成员和 getter-setter 的类。
- 5. 继承 - 继承中的示例。
- 6. 消息传递 - 主要在多线程环境中观察到。但动态方法分派示例也可归为此类。
- 7. 动态绑定 - 通过动态方法分派（方法重写）中的示例。

学生问：

**多态性有哪些不同类型？**

- 1. 编译时多态性 - 需要调用哪个方法由编译器解析。因此，它也称为早期绑定。由于调用早早解析，通常速度更快。
- 2. 运行时多态性（或动态多态性） - 需要调用哪个方法将在运行时决定。这就是为什么它也称为晚期绑定，并且与早期绑定相比速度较慢。

学生问：

## Java 是否支持类似 C/C++ 的指针？

不支持。主要原因之一是我们可以访问超出预期数据边界的内容，这非常危险。除此之外，如果支持指针，内存管理将变得繁琐，因为在许多情况下，它们容易出错。我们认为，只要我们在 Java 执行环境中，就永远不会感到需要使用指针。

## static 关键字的使用

有时我们需要可以在不创建该类任何对象的情况下使用的变量。为了实现这一目的，我们使用关键字 static 标记成员。当成员前面带有关键字 static 时，该成员可以在创建该类的任何对象之前访问，即在这种情况下我们不需要引用任何对象。

请参考以下示例：

实现-1：

```java
package javaclassnotes.programs;

class StaticDemo1
{
//static members
static int myStaticInt=5;
static String myStaticString="I am a static string";
//Non static members
int myNonStaticInt=25;
}

public class StaticEx1
{
public static void main(String args[])
{
    System.out.println("***Use of static variables***");
//We can call static members with the class name itself
//No need to create objects
System.out.println("myStaticInt value is : "+StaticDemo1.myStaticInt);
System.out.println("myStaticString value is : "+StaticDemo1.myStaticString);
//Error:We cannot call instance variable with class name.
//System.out.println("myNonStaticInt value is : "+StaticDemo1.myNonStaticInt);
}
}
```

