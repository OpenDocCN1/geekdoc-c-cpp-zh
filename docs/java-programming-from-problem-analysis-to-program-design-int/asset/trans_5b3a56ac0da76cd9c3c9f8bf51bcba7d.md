

- 18. 类的引用变量既可以指向其自身类的对象，也可以指向其子类的对象。

- 19. 在早期绑定中，方法的定义在代码编译时与其调用相关联。

- 20. 在晚期绑定中，方法的定义在执行时（即方法执行时）与其调用相关联。

- 21. 除少数（特殊）情况外，Java 对所有方法都使用晚期绑定。

- 22. 多态一词是指为同一方法赋予多种含义。在 Java 中，多态是通过晚期绑定实现的。

- 23. 不能自动将超类对象视为子类对象。换句话说，不能自动使子类类型的引用变量指向超类类型的对象。

- 24. 假设 supRef 是超类类型的引用变量。此外，假设 supRef 指向一个子类对象。你可以对 supRef 使用适当的强制类型转换运算符，使子类类型的引用变量指向该对象。另一方面，如果 supRef 不指向子类对象，而你对 supRef 使用强制类型转换运算符来使子类类型的引用变量指向该对象，则 Java 会抛出 ClassCastException——指示不允许进行类转换。

- 25. 抽象方法是只有方法头而没有方法体的方法。此外，抽象方法的方法头以分号结束。

- 26. 抽象类是在其类头中使用保留字 abstract 声明的类。

- 27. 以下是关于抽象类的一些事实：
  - 抽象类可以包含实例变量、构造方法、终结器和非抽象方法。
  - 抽象类可以包含抽象方法。
  - 如果一个类包含抽象方法，则该类必须声明为抽象类。
  - 不能实例化抽象类的对象。只能声明抽象类类型的引用变量。
  - 可以实例化抽象类子类的对象，但前提是子类提供了超类所有抽象方法的定义。

- 28. 接口是仅包含抽象方法和/或命名常量的类。

- 29. Java 允许一个类实现多个接口。这实际上是实现 Java 中多重继承的一种形式。

- 30. 在组合中，一个类的一个或多个成员是一个或多个其他类的对象。

- 31. 组合（聚合）可以视为一种“has-a”关系。

## 练习

- 1. 将以下语句标记为真或假。
  - a. 子类的构造方法在其定义的方法头中指定对超类构造方法的调用。
  - b. 子类的构造方法使用类名指定对超类构造方法的调用。
  - c. 子类必须定义一个构造方法。
  - d. 在 Java 中，多态是通过晚期绑定实现的。

- 2. 绘制一个类层次结构，其中多个类是单个超类的子类。

- 3. 假设类 Employee 派生自类 Person（参见第 8 章中的示例 8-8）。给出可以添加到类 Employee 的数据和方法成员的示例。

- 4. 在以下每对类中，识别超类和子类。
  - a. Employee, Person	d. BankAccount, SavingsAccount
  - b. Vehicle, Truck		e. GradStudent, Student
  - c. Circle, Cylinder	f. Dog, Animal

- 5. 绘制显示类 Person、Student、Employee 和 Instructor 之间继承关系的继承层次图。

- 6. 绘制显示类 Vehicle、Car、Sedan、Truck、PickupTruck、Object 和 Animal 之间继承关系的继承层次图。

- 7. 考虑以下语句：
```
public class Dog extends Animal
{
... 
}
```
在此声明中，哪个类是基类，哪个类是派生类。

- 8. 考虑以下类定义：
```
class Circle
{
private double radius;
public Circle(double)
{
}
public Circle()
{
}

public String toString()
{
}

public void setRadius(double)
{
}

public double getRadius()
{
}

public double area()
{
}
}

public class Cylinder extends Circle
{
private double height;
public Cylinder()
{
}
public Cylinder(double, double)
{
}

public String toString()
{
}

public void setHeight(double)
{
}

public double getHeight()
{
}

public double volume()
{
}

public double area()
{
}
}
```

假设你有以下声明：

```
Cylinder newCylinder = new Cylinder();
```

确定对象 newCylinder 的私有成员。

- 9. 考虑以下类定义：

```
public class AClass
{
    private int u;
    private int v;

    public void print()
    {
    }

    public void set(int x, int y)
    {
    }

    public AClass()
    {
    }

    public AClass(int x, int y)
    {
    }
}
```

以下类定义有什么问题？

```
class BClass extends AClass
{
    private int w;
    public void print()
    {
        System.out.println("u + v + w = " + (u + v + w));
    }

    public BClass()
    {
        super();
        w = 0;
    }

    public BClass(int x, int y, int z)
    {
        super(x, y);
        w = z;
    }
}
```

- 10. 考虑以下语句：

```
public class YClass
{
    private int a;
    private int b;

    public void one()
    {
    }

    public void two(int x, int y)
    {
    }

    public YClass()
    {
    }
}
```

```
class XClass extends YClass
{
    private int z;

    public void one()
    {
    }

    public XClass()
    {
    }
}
```

YClass yObject;
XClass xObject;

- a. YClass 的私有成员是 XClass 的公共成员。
- 真或假？

- b. 将以下语句标记为有效或无效。如果语句无效，请说明原因。

- i. 以下是 YClass 方法 one 的有效定义。

```
public void one()
{
   System.out.println(a + b);
}
```

- ii. yObject.a = 15;

- iii. xObject.b = 30;

- iv. 以下是 XClass 方法 one 的有效定义：

```
public void one()
{
   a = 10;
   b = 15;
   z = 30;
   System.out.println(a + b + z);
}
```

- v. System.out.println(yObject.a + " + yObject.b + " " + xObject.z);

- 11. 假设练习 10 的声明。

- a. 编写 YClass 默认构造方法的定义，以便将 YClass 的实例变量初始化为 0。

- b. 编写 XClass 默认构造方法的定义，以便将 XClass 的实例变量初始化为 0。

- c. 编写 YClass 方法 two 的定义，以便将实例变量 a 初始化为 two 的第一个参数的值，并将实例变量 b 初始化为 two 的第二个参数的值。

- 12. 假设类 Three 派生自类 Two，类 Two 派生自类 One，且每个类都有实例变量。假设类 Three 的一个对象进入其作用域，因此这些类的构造方法将执行。确定这些类构造方法执行的顺序。

- 13. 重载方法名和重写方法名有什么区别？

- 14. 列出两种会使用保留字 super 的情况。

- 15. 假设类 GradStudent 派生自类 Student，且类 Student 有以下方法：

```
public void printGrades()
```

进一步假设类 GradStudent 有以下方法：
public void printGrades(String status)
类 GradStudent 将有多少个 printGrades 方法，它们的方法头是什么？

- 16. 假设你有以下类：

```java
public class classA
{
 private int x; //Line 1
 protected void setX(int a) //Line 2
 { //Line 3
 x = a; //Line 4
 }
}
```

以下代码有什么问题？

```java
public class Exercise16 //Line 5
{
 public static void main(String[] args) //Line 6
 {
 classA aObject; //Line 7
 aObject.setX(4); //Line 8
 }
}
```

- 17. 假设你有以下类定义：

```java
public class One
{
 private int x;
 private int y;
 
 public void print()
 {
 System.out.println(x + " " + y);
 }
 
 protected void setData(int u, int v)
 {
 x = u;
 y = v;
 }
}
```

考虑以下类定义：

```java
public class Two extends One
{
 private int z;
```

