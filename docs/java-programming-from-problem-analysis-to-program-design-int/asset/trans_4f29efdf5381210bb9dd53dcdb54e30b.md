

```
System.out.println("Line 14: After again rolling "
   + "the sum of the numbers rolled is: "
   + (die1.roll() + die2.roll())); //Line 14
} //end main
} //Line 15
} //Line 16
```

## 示例运行

Line 9: die1: 1
Line 10: die2: 1
Line 11: After rolling die1: 5
Line 12: After rolling die2: 3
Line 13: Sum of the numbers rolled by the dice is: 8
Line 14: After again rolling the sum of the numbers rolled is: 4

前面的程序工作原理如下。第 7 行和第 8 行的语句创建对象 die1 和 die2，并使用默认构造函数将两个骰子都设置为 1。第 9 行和第 10 行的语句输出两个骰子的点数。第 11 行的语句掷骰子 die1 并输出掷出的点数。同样，第 12 行的语句掷骰子 die2 并输出掷出的点数。第 13 行的语句输出 die1 和 die2 掷出的点数之和。第 14 行的语句再次掷两个骰子并输出掷出的点数之和。

## 拷贝构造函数

假设你有以下语句：

```
Clock myClock = new Clock(8, 45, 22); //Line 1
```

你可以使用对象 myClock 来声明并实例化另一个 Clock 对象。考虑以下语句：

```
Clock aClock = new Clock(myClock); //Line 2
```

该语句将 aClock 声明为 Clock 类型的引用变量，实例化对象 aClock，并使用对象 myClock 中对应实例变量的值来初始化对象 aClock 的实例变量。但是，要成功执行第 2 行中的语句，你需要在类 Clock 中包含一个特殊的构造函数，称为拷贝构造函数。当使用现有对象来实例化和初始化对象时，拷贝构造函数会执行。

拷贝构造函数头部的语法如下：

```
public ClassName(ClassName otherObject)
```

例如，类 Clock 的拷贝构造函数头部如下：

```
public Clock(Clock otherClock)
```

类 Clock 的拷贝构造函数定义如下：

```
public Clock(Clock otherClock)
{
    hr = otherClock.hr;
    min = otherClock.min;
    sec = otherClock.sec;
}
```

如果在类 Clock 中包含拷贝构造函数的声明，那么第 2 行中的语句将 aClock 声明为 Clock 类型的引用变量，实例化对象 aClock，并使用对象 myClock 的实例变量的值来初始化对象 aClock 的实例变量。

> 注意
> 类 Clock 的拷贝构造函数定义也可以写成：
> public Clock(Clock otherClock)
> {
>     setTime(otherClock.hr, otherClock.min, otherClock.sec);
> }

拷贝构造函数很有用，并将包含在大多数类中。

## 类的静态成员

在第 7 章中，我们描述了类 Math 和 Character。在第 7 章的示例 7-1 中，我们使用了类 Math 和 Character 的多个方法；然而，我们不需要创建这些方法的任何对象。我们只是使用了导入语句：
import static java.lang.Math.*;

然后使用适当的实际参数列表调用方法。例如，要使用类 Math 的方法 pow，我们使用诸如以下的表达式：

```
pow(5, 3)
```

回顾第 7 章，如果你使用的 Java 版本低于 Java 5.0，或者不包含前面的导入语句，那么你调用方法 pow 的方式如下：

```
Math.pow(5, 3)
```

也就是说，我们可以简单地使用类名和点运算符来调用方法。

我们不能对类 Clock 使用相同的方法。虽然类 Math 的方法是 public 的，但它们也使用修饰符 static 定义。例如，类 Math 的方法 pow 的头部如下：

```
public static double pow(double base, double exponent)
```

头部中的修饰符 static 指定该方法可以通过使用类名来调用。同样，如果类的数据成员使用修饰符 static 声明，则可以通过使用类名来访问它。

以下示例澄清了修饰符 static 的效果。

## 示例 8-6

考虑以下类 Illustrate 的定义：

```
public class Illustrate
{
    private int x;
    private static int y;
    public static int count;
    //Default constructor
    //Postcondition: x = 0;
    public Illustrate()
    {
        x = 0;
    }

    //Constructor with parameters
    //Postcondition: x = a;
    public Illustrate(int a)
    {
        x = a;
    }

    //Method to set x.
    //Postcondition: x = a;
    void setX(int a)
    {
        x = a;
    }

    //Method to return the values of the instance
    //and static variables as a string
    //The string returned is used by the methods
    //print, println, or printf to print the values
    //of the instance and static variables.
    //Postcondition: The values of x, y, and count
    //are returned as a string.
    public String toString()
    {
        return("x = " + x + ", y = " + y
               + ", count = " + count);
    }

    //Method to increment the value of the private
    //static member y
    //Postcondition: y is incremented by 1.
    public static void incrementY()
    {
        y++;
    }
}
```

假设你有以下声明：
Illustrate illusObject = new Illustrate();

引用变量 illusObject 可以访问类 Illustrate 的任何 public 成员。

方法 incrementY 是 static 和 public 的，因此以下语句是合法的：
Illustrate.incrementY();

同样，因为数据成员 count 是 static 和 public 的，因此以下语句是合法的：
Illustrate.count++;

本质上，类的 public static 成员可以通过对象（即使用类类型的引用变量）或使用类名和点运算符来访问。

### 类的静态变量（数据成员）

假设你有一个类，比如说 MyClass，包含数据成员（static 和 non-static）。当你实例化类型为 MyClass 的对象时，只有类 MyClass 的 non-static 数据成员成为每个对象的数据成员。那么 MyClass 的 static 数据成员的内存呢？对于类的每个 static 数据成员，Java 只分配一次内存空间。所有 MyClass 对象都引用同一内存空间。事实上，即使没有实例化该类类型的任何对象，类的 static 数据成员也存在。此外，static 变量会初始化为其默认值。你可以在类外部访问 public static 数据成员，如前一节所述。

以下示例进一步澄清了如何为类的 static 和 non-static 数据成员分配内存空间。

假设你有类 Illustrate，如示例 8-6 所示。那么，static 数据成员 y 和 count 的内存空间存在。

考虑以下语句：

```
Illustrate illusObject1 = new Illustrate(3); //Line 1
Illustrate illusObject2 = new Illustrate(5); //Line 2
```

第 1 行和第 2 行的语句将 illusObject1 和 illusObject2 声明为 Illustrate 类型的引用变量，并实例化这些对象（参见图 8-15）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_541_0.png)

图 8-15 illusObject1 和 illusObject2

现在考虑以下语句：

```
Illustrate.incrementY();
Illustrate.count++;
```

这些语句执行后，对象和 static 成员如图 8-16 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_541_1.png)

图 8-16 执行语句 Illustrate.incrementY(); 和 Illustrate.count++; 后的 illusObject1 和 illusObject2

以下语句的输出：

```
System.out.println(illusObject1);
```

是：

x = 3, y = 1, count = 1

同样，以下语句的输出：

```
System.out.println(illusObject2);
```

是：

x = 5, y = 1, count = 1

现在考虑以下语句：

```
Illustrate.count++;
```

该语句执行后，对象和 static 成员如图 8-17 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_542_0.png)

图 8-17 执行语句 Illustrate.count++; 后的 illusObject1 和 illusObject2

以下语句的输出：

```
System.out.println(illusObject1);
System.out.println(illusObject2);
```

是：

```
x = 3, y = 1, count = 2
x = 5, y = 1, count = 2
```

示例 8-7 中的程序进一步说明了类的 static 成员的工作原理。

## 示例 8-7

```
public class StaticMembers
{
    public static void main(String[] args)
    {
        Illustrate illusObject1 = new Illustrate(3);    //Line 1
        Illustrate illusObject2 = new Illustrate(5);    //Line 2

        Illustrate.incrementY();                        //Line 3
        Illustrate.count++;                             //Line 4

        System.out.println("Line 5: illusObject1: "
            + illusObject1);                            //Line 5
        System.out.println("Line 6: illusObject2: "
            + illusObject2);                            //Line 6

        System.out.println("Line 7: ***Increment y "
            + "using illusObject1***");                 //Line 7
        illusObject1.incrementY();                      //Line 8

        illusObject1.setX(8);                           //Line 9

        System.out.println("Line 10: illusObject1: "
            + illusObject1);                            //Line 10
    }
}
```

