
## 基本方法

选择器和修改器，连同构造函数，是任何类需要实现的最基本方法。是时候进行更多练习了。

![](img/88ab59a8a914ad6d2054af193af2fe40_189_0.png)

## 示例 1 – 布鲁斯图书馆的更多内容

布鲁斯最初为编写存储其图书馆借阅者详细信息的程序所做的努力，产生了这个 Java 文件：

```java
public class Borrower {
private String name; // Name of borrower
private int number; // Unique borrower number

public Borrower ()
{
}

public void print ()
{
System.out.println ("Borrower: " + name);
System.out.println ("Number: " + number);
}
}
```

他现在希望扩展这个类以包含合适的选择器和修改器。完整的实现应该是什么样？

类定义需要两个选择器和两个修改器，每个私有属性各一个。这也是向文件中添加一些注释的好时机。

```java
/*
// Borrower.java - A class to store borrower details for
Author : AMJ
Date : 6th February 2003
Tested on: Red Hat 7.3, JDK 1.4.0
*/
public class Borrower
{
private String name; // Name of borrower
private int number; // Unique borrower number
// Constructor
public Borrower ()
{
}

// Print out details neatly formatted
public void print ()
{
    System.out.println ("Borrower: " + name);
    System.out.println ("Number: " + number);
}

// Selectors
public String getName ()
{
    return name;
}

public int getNumber ()
{
    return number;
}

// Mutators
public void setName (String newName)
{
    name = newName;
}

public void setNumber (int newNumber)
{
    number = newNumber;
}
}
```

构造函数似乎没有特别需要设置任何默认值，选择器和修改器遵循本章的常规模式。很简单。

## 示例 2 – 更多漫游的鸭子

马丁纳先生对其池塘中鸭子的去向依然非常关切。他有一个使用类的程序，但最近的硬盘故障加上他糟糕的备份策略，迫使他重写它！

幸运的是，他找到了该类的一个非常早期的打印件。它包含了所有方法的头部，但缺少实现。显然必须重新添加它们。

这是他拥有的文件：

```java
public class Duck {
    private String name;
    private int x, y;
    public Duck(String n) // All ducks start at 0,0
    // Selectors
    public String getName ()
    public int getX ()
    public int getY ()
    // Mutators
    public void setName (String n)
    public void setX(int newX)
    public void setY(int newY)

    // Other Methods
    // Move duck to newX, newY
    public void moveTo(int newX, int newY)
}
```

### 完整的实现是什么样？

逐个考察每个方法，第一个是构造函数。文件中的注释要求每只鸭子都有初始位置 (0, 0)。鸭子的名称，我们可以从构造函数的参数列表推断，是在对象创建之前获得的，然后作为唯一参数传递给构造函数。因此构造函数很简单：

```java
public Duck(String n)
{
    x = 0;
    y = 0;
    name = n;
}
```

选择器和修改器都遵循现在非常熟悉的模式。每个的示例如下：

```java
public int getX()
{
    return x;
}

public void setName(String n)
{
    name = n;
}
```

最后一个方法稍微有趣一些：

```java
// Move duck to newX, newY
public void moveTo(int newX, int newY)
```

这个方法将鸭子移动到新位置，因此实际上只不过是一个同时操作两个新位置属性的修改器。我们在上一章实际上已经见过它，但在这里再看一遍也是值得的。它的实现如下：

```java
public void moveTo(int newX, int newY)
{
    x = newX;
    y = newY;
}
```

这里有一个次要问题：这个类的实现将与任何使用马丁纳先生因不幸事故而丢失的实现的现有程序配合使用。公共接口没有改变，实现是否与丢失的实现相同并不重要，只要它能正确工作即可。

![](img/88ab59a8a914ad6d2054af193af2fe40_192_0.png)

### 13.1 用于处理水鸡详细信息的类具有以下定义：

```java
public class Coot
{
    private String name;
    private int age;
    private double value; // in UK Pounds
    public Coot () // sets no default values
    public String getName ()
    public int getAge ()
    public double getValue ()
    public void setName (String)
    public void setAge (int)
    public void setValue (double)
}
```

填充实现。

### 13.2 现在编写一个短程序，允许你测试该类。程序应提示用户输入类实例属性的一些值，然后依次使用和测试所有方法。我们以前见过这样的程序；它们被称为驱动程序，这类程序通常用于测试类。main 方法是放置它的好地方。

### 13.3 一个为测试此类而开发的程序包含以下代码行。出现了什么错误？应该如何纠正错误？

```java
Coot zoot;
zoot.setName ("Zoot");
System.out.println ("Name has been sent to " + zoot.name);
```

### 13.4 这个类定义的骨架中没有错误，但存在一些设计不良。解释设计不良之处并编写一个修正后的骨架文件。

```java
public class Coot
{
    private String name;
    private int age;
    private double value;
    private double valuePlusTax; // value plus 15%
    public Coot ()
    {
    }

    public String getName ()
    {
        return name;
    }

    public int getAge ()
    {
        return age;
    }

    public double getValue ()
    {
        return value;
    }

    public double getValuePlusTax ()
    {
        return valuePlusTax;
    }

    public void setName (String newName)
    {
        name = newName;
    }

    public void setAge (int newAge)
    {
        age = newAge;
    }

    public void setValue (double newValue)
    {
        value = newValue;
    }

    public void setValuePlusTax (double newValuePlusTax)
    {
        valuePlusTax = newValuePlusTax;
    }
}
```

### 13.5 在你迄今看到的示例中，每个私有属性都有修改器和选择器。这总是明智的吗？你认为修改器和选择器应该添加到每个类的设计中吗？

![](img/88ab59a8a914ad6d2054af193af2fe40_194_0.png)

你现在已经看到并使用了创建 Java 类的所有方面。你应该能够定义一个类，然后开发合适的实现，包括选择器和修改器。最后，你还应该能够编写使用你的类的程序。

你应该理解数据隐藏的概念。你应该知道控制对类私有属性的访问为什么很重要，以及为什么这种访问应仅通过类的公共接口来允许。这个接口在 Java 中通过选择器和修改器来实现；这些是简单的方法，要么返回私有属性的值，要么更改其值。

虽然你到目前为止只见过方法的简单示例，但你所学习和练习的细节在方法变得更复杂时仍然相同。你实际上已经见过用于定义、实现和使用非常简单的类的所有 Java。本书的其余部分将向你展示 Java，使你能够编写越来越复杂和有用的程序。

![](img/88ab59a8a914ad6d2054af193af2fe40_194_1.png)

## 第 14 章 让事情发生。

![](img/88ab59a8a914ad6d2054af193af2fe40_195_0.png)

![](img/88ab59a8a914ad6d2054af193af2fe40_196_0.png)

到目前为止，你的程序行为非常可预测。程序只是一系列语句，按从程序顶部到底部的严格顺序执行。虽然你能够从用户那里接受输入值，但你所能做的只是将这些值用于计算。你不能将它们作为决策的基础。更复杂的程序从用户那里获取值，并根据输入的值以不同方式行为。本章就是关于编写这样做的程序；它们获取值，测试条件，然后根据结果以不同方式行为。

阅读本章后，你应该理解如何在程序中包含条件语句。你应该更充分地理解布尔值的概念，并能够在程序中使用布尔变量和表达式。你应该能够使用布尔运算符组合这些值，并能够在条件语句中使用这些值和运算符。你应该理解并能够使用 Java 的 if 和 switch 语句。

![](img/88ab59a8a914ad6d2054af193af2fe40_196_1.png)

条件是一个为真或假的语句。程序需要能够测试条件，以便在不同情况下以不同方式行为。这是通过条件语句实现的；这些语句测试条件，然后根据条件为真或假，在两个（实际上更多）不同的可能行为之间进行选择。条件语句可用于允许程序在两个以上的可能行为之间进行选择。

Java（以及许多其他语言）中有几种类型的条件语句。最常见的是 if 语句；还有 switch 语句，它为特定类型的 if 语句提供了简写形式。可以将所有 switch 语句编写为 if 语句，
