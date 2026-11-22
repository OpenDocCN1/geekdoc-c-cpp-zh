

class Test3
{
    public static void main(String args[])
    {
        System.out.println("****The use of super Demo-2****");
        B3 obB3 = new B3();
        obB3.display();
    }
}

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_32_0.png)

注意：

学生问：

*我们可以使用 super 关键字来调用被子类隐藏的方法吗？*

是的。

## 重载

教师问：

*请考虑下面的程序片段。您注意到任何特定的模式吗？*

```java
int sum(int x, int y)
{
    return x + y;
}
double sum(double x, double y)
{
    return x + y;
}
String sum(String s1, String s2)
{
    return s1.concat(s2);
}
```

学生回答：

是的，老师。我们看到所有方法都有相同的名称“sum”，但从方法体来看，每个方法似乎在做不同的事情。

教师说：是的。你说得对。当我们进行这种编码时，我们称之为方法重载。但你应该注意，虽然方法名称相同，但这里的方法签名不同。

学生问：

**什么是方法签名？**

理想情况下，方法名称与参数的数量和类型共同构成方法签名。Java 编译器可以区分名称相同但参数列表不同的方法。因此，对于 Java 编译器，double sum(double x, double y) 与 int sum(int x, int y) 是不同的。

请考虑下面的程序。这里我们用以下示例来表示方法重载：

```java
package javaclassnotes.programs;
class Addition
{
    int sum(int x, int y)
    {
        return x + y;
    }
    double sum(double x, double y)
    {
        return x + y;
    }
    String sum(String s1, String s2)
    {
        return s1.concat(s2);
    }
}

public class OverloadingEx
{
    public static void main(String args[])
    {
        System.out.println("****Method Overloading Demo****");
        Addition additionOb = new Addition();
        int sumOfIntegers = additionOb.sum(10, 20);
        System.out.println("Sum of 10 and 20 is :" + sumOfIntegers);
        double sumOfDoubles = additionOb.sum(10.5, 20.7);
        System.out.println("Sum of 10.5 and 20.7 is :" + sumOfDoubles);
        String sumOfStrings = additionOb.sum("Amit", "Kumar");
        System.out.println("Concatenation of Amit and Kumar is :" + sumOfStrings);
    }
}
```

## 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_35_0.png)

教师问：

这是方法重载的示例吗？

```java
int sum(int x, int y)
{
    return x + y;
}
```

```java
int sum(int x, int y, int z)
{
    return x + y + z;
}
```

答案：是的。

教师问：

## 这是方法重载的示例吗？

```java
int sum(int x, int y)
{
    return x + y;
}
```

```java
double sum(int x, int y)
{
    return x + y;
}
```

答案：不。编译器不会将“返回类型”作为区分这些方法的考虑因素。返回类型不被视为方法签名的一部分。

学生问：

## 老师，我们可以有构造函数重载吗？

当然可以。你可以编写类似的程序来实现构造函数重载。

```java
package javaclassnotes.testprograms;
class A1
{
    A1()
    {
        System.out.println("Constructor with no argument");
    }
    A1(int a)
    {
        System.out.println("Constructor with one integer argument");
    }
    A1(int a, double b)
    {
        System.out.println("Constructor with one integer argument and one double argument");
    }
}

class Test1
{
    public static void main(String args[])
    {
        System.out.println("***Constructor Overloading Demo***");
        A1 ob1 = new A1();
        A1 ob2 = new A1(2);
        A1 ob3 = new A1(2, 3.7);
    }
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_37_0.png)

学生问：

> **老师，在我看来这也是方法重载。构造函数和方法有什么区别？**

请仔细注意。构造函数与类同名，且没有返回类型。因此，你可以将构造函数视为一种特殊的方法，它与类同名且没有返回类型。但还有许多其他区别：构造函数的主要焦点是初始化对象。它们不能直接调用。

学生问：

> **那么老师，我们可以这样写代码吗？**

```java
class A1
{
    //It is a constructor. It has no return type.
    A1()
    {
        System.out.println("Constructor with no argument");
    }
    //It is a method. It has return types.
    void A1()
    {
        System.out.println("I am a method");
    }
}
```

当然。现在，main 函数内的以下行

```java
A1 ob1 = new A1();
    ob1.A1(5);
```

可以生成如下输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_38_0.png)

## 重写

有时我们想要重新定义或修改父类的行为。在这种情况下，方法重写就派上用场了。请考虑下面的程序。请注意，showMe() 方法在父类和子类中具有相同的签名。

```java
package javaclassnotes.programs;
class ParentClass
{
    public void showMe()
    {
        System.out.println("I am in Parent class");
    }
}
class ChildClass extends ParentClass
{
    public void showMe()
    {
        System.out.println("I am in Child class");
    }
}
class OverridingEx
{
    public static void main(String args[])
    {
        System.out.println("***Method Overriding Demo***");
        ChildClass childOb = new ChildClass();
        childOb.showMe();
    }
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_41_0.png)

## 动态方法分派：

这是 Java 中一个非常重要的概念。Java 可以通过这种技术实现运行时多态。这种技术被认为可以实现运行时多态，因为对重写方法的调用是在运行时动态解析的。Java 将根据我们引用的对象调用适当的方法。

```java
package javaclassnotes.programs;
class MyParentClass
{
    public void showMe()
    {
        System.out.println("I am in Parent class");
    }
}
class MyChildClass extends MyParentClass
{
    public void showMe()
    {
        System.out.println("I am in Child class");
    }
}
class DynamicMethodDispatchEx
{
    public static void main(String args[])
    {
        System.out.println("****Dynamic Method Dispatch Demo****");
        MyParentClass parent = new MyParentClass();
        parent.showMe();
        MyChildClass childOb = new MyChildClass();
        /*Parent class reference to a child object*/
        parent = childOb;
        childOb.showMe();
    }
}
```

## 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_42_0.png)

## 要点：

通过父类引用，我们可以引用子类对象，但反之则不适用。

所以，

```java
MyParentClass parent = new MyChildClass(); is ok but
```

```java
MyChildClass child = new MyParentClass(); will raise error.
```

## 教师问：

> 现在可能存在一些情况，我们想要一个限制：父类中的方法不应被其子类重写。我们如何实现这一点？

在许多面试中，你可能会遇到这个问题。我们必须记住，我们可以通过使用 static、private 或 final 关键字来防止重写。但这里我们只讨论“final”的使用。它非常有帮助，因为编译器本身将防止重写过程。

```java
class ParentClass
{
    //Use of final to prevent overriding
    final public void showMe()
    {
        System.out.println("I am in Parent class");
    }
}
```

```java
class ChildClass extends ParentClass
{
    //Cannot override now: It is not allowed
    public void showMe()
    {
        System.out.println("I am in Child class");
    }
}
```

因此，使用上述代码，编译器将引发错误。

## 抽象类

这些是不完整的类，我们无法从此类类型实例化对象。

一般来说，如果一个类包含至少一个不完整/抽象方法，那么该类本身就是抽象类。通过“抽象方法”这一术语，我们的意思是该方法具有声明（或签名）但没有实现。

当超类可以定义一个通用形式（将由其子类共享）并将填充详细信息的责任传递给其子类时，这种技术很有用。

一个简单的抽象类演示：

实现-1：

```java
package javaclassnotes.programs;
abstract class MyAbstractClass
{
    public abstract void showMe();
}
class MyConcreteClass extends MyAbstractClass
{
    @Override
    public void showMe()
    {
        System.out.println("I am from concrete class:");
        System.out.println("I am supplying the method body for showMe()");
    }
}
class AbstractClassEx
{
    public static void main(String args[])
    {
        System.out.println("***Abstract class Demo***");
        //Illegal:Cannot instantiate
    }
}

