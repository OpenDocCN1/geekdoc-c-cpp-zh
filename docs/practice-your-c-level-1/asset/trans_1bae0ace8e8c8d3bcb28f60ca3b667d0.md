

```
{
    public override double Area() => 1.720477401 * Math.Pow(length,2);
    public override double Perimeter() => length * 5;
    public Pentagon(double x) : base(x){}
}
public class Hexagon : Shape
{
    public override double Area() => 2.598076211 * Math.Pow(length, 2);
    public override double Perimeter() => length * 6;
    public Hexagon(double x) : base(x){}
}
```

- 70. 为 Circle、Triangle、Square、Pentagon、Hexagon 各个类实例化一个对象，每个对象的边长/半径均为 6.2。将它们各自放入名为 shapelist 的 List<Shape> 对象中。

```
using System;
using System.Collections.Generic; // for the List<T> class

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Circle circle01 = new Circle(6.2);
            Triangle triangle01 = new Triangle(6.2);
            Square square01 = new Square(6.2);
            Pentagon pentagon01 = new Pentagon(6.2);
            Hexagon hexagon01 = new Hexagon(6.2);

            List<Shape> shapelist = new List<Shape>();
            shapelist.Add(circle01); shapelist.Add(triangle01); shapelist.Add(square01);
            shapelist.Add(pentagon01); shapelist.Add(hexagon01);
            Console.ReadKey();
        }
    }
}
```

注意：本练习中使用 List<Shape> 是为了向你展示，你可以将派生类的对象放入与其祖先类具有相同类型的集合中，而无需对放入的对象进行强制转换。

- 71. 在上述答案的基础上，使用 foreach 循环遍历创建的列表，并打印出列表中每个项目的以下数据：1. 项目的类（使用实例方法 object.GetType()）2. 其面积（保留两位小数）3. 其周长（保留两位小数）将以下代码添加到 Main 中：

```
foreach (Shape z in shapelist)
{
    Console.WriteLine();
    Console.WriteLine("Object class = {0:0.00}", z.GetType().Name);
    Console.WriteLine("Its area = {0:0.00}", z.Area());
    Console.WriteLine("Its perimeter = {0:0.00}", z.Perimeter());
}
```

在 C# 6.0 中，此解决方案可以写成如下形式：（确保你的 using 声明中包含 using static System.Console；）：

```
foreach (Shape z in shapelist)
{
    WriteLine();
    WriteLine($"{z.GetType().Name:0.00}");
    WriteLine($"Its area = {z.Area():0.00}");
    WriteLine($"Its perimeter = {z.Perimeter():0.00}");
}
```

注意：输出显示，调用的是每个对象的重写抽象方法，尽管它们位于一个祖先类（本例中的类 Shape）的 List<T> 中。
这是多态在起作用的一个示例。
本章后面还有更多关于多态的练习。

## 密封类和方法

- 72. 密封先前定义的 Hexagon 类。
- 将类定义的第 1 行从：
- public class Hexagon : Shape
- 改为
- public sealed class Hexagon : Shape
- 注意：为了练习，你可以尝试从此密封类派生一个类，以观察编译器的反应。

- 73. 尝试编译以下代码会有什么结果，为什么？
```
using System;
namespace PracticeYourCSharp
{
public sealed class A
{
public virtual void Hello()
{
Console.WriteLine("1");
}
}
public class B:A
{
public override void Hello()
{
Console.WriteLine("2");
}
}
class Program
{
static void Main(string[] args)
{
}
}
}
```
它将无法编译，因为不可能从密封类派生，就像尝试用类 B 做的那样。

- 74. 尝试编译以下代码会有什么结果，为什么？
```
using System;
namespace PracticeYourCSharp
{
public class A
{
public virtual void Hello()
{
Console.WriteLine("1");
}
}
public class B:A
{
    public sealed override void Hello()
    {
        Console.WriteLine("2");
    }
}
public class C : B
{
    public override void Hello()
    {
        Console.WriteLine("3");
    }
}
class Program
{
    static void Main(string[] args)
    {
    }
}
```

该代码 *不会* 编译，因为方法 Hello 在类 B 中已被密封，因此无法在任何进一步的派生类中重写，就像在类 C 中尝试的那样。

- 75. 尝试编译以下代码会有什么结果，为什么？

```
using System;
namespace PracticeYourCSharp
{
    public class A
    {
        public virtual void Hello()
        {
            Console.WriteLine("Class A");
        }
    }
    public class B:A
    {
        public sealed override void Hello()
        {
            Console.WriteLine("Class B");
        }
    }
    public class C : B
    {
        public new void Hello()
        {
            Console.WriteLine("Class C");
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

该代码 *将* 编译。使用关键字 new 隐藏密封方法是合法的。

## 理解虚方法与非虚方法

本重要子主题上有大量练习；这些练习大量关注关键字 new、virtual 和 override 的用法以及其他相关主题。

## 使用关键字 new 进行方法隐藏

- 76. 预测并解释下面程序的输出。

```
using System;
namespace PracticeYourCSharp
{
class A
{
public void MyName() { Console.WriteLine("My Name is class A."); }
}
class B:A
{
public new void MyName() { Console.WriteLine("My Name is class B."); }
}
class Program
{
static void Main(string[] args)
{
B bObject01 = new B();
bObject01.MyName();
Console.ReadKey();
}
}
}
```

输出：My Name is class B.

解释：类 B 中的方法 MyName 隐藏了继承自类 A 的方法 MyName，这是因为在类 B 中为 MyName 使用了关键字 new。

- 77. 找出下面程序与前一个练习中程序的区别。预测该程序的输出并解释原因。同时指出并解释编译程序时出现的编译问题。

```
using System;
namespace PracticeYourCSharp
{
class A
{
public void MyName() { Console.WriteLine("My Name is class A."); }
}
class B:A
{
public void MyName() { Console.WriteLine("My Name is class B."); }
}
class Program
{
static void Main(string[] args)
{
B bObject01 = new B();
bObject01.MyName();
Console.ReadKey();
}
}
}
```

区别：两个程序之间的区别在于，在本题的程序中，类 B 的方法 MyName 的声明中未使用关键字 new，该方法与父类中的方法具有相同的签名。
输出：My Name is class B.
解释：类 B 中的方法 MyName 隐藏了继承自类 A 的方法 MyName，这与前一个练习中使用关键字 new 的方式完全相同！
编译问题：该程序可以编译和运行，但编译器会发出警告 CS0108，其内容为：
'PracticeYourCSharp.B.MyName()' hides inherited member 'PracticeYourCSharp.A.MyName()'. Use the new keyword if hiding was intended.

- 78. 解释前一个练习中程序所涉及的编译器警告及其对程序的影响。
- 编译器建议，当有意隐藏继承方法时，开发者应使用关键字 new。尽管如此，即使没有出现关键字 new，也 *不* 被视为错误，编译器会表现得好像你使用了关键字 new 一样。

- 79. （非常重要）
确定该程序的输出并解释原因。

```
using System;

namespace PracticeYourCSharp
{
    class A
    {
        public void MyName() { Console.WriteLine("My Name is class A."); }
    }
    class B:A
    {
        public new void MyName() { Console.WriteLine("My Name is class B."); }
    }

    class Program
    {
        static void Main(string[] args)
        {
            A object01 = new B(); // We are using a variable of type class A
            // to access an object of type class B
            object01.MyName();
            Console.ReadKey();
        }
    }
}
```

输出：My Name is class A.

解释：非常重要的是要注意，我们确实创建了类 B 的对象，但将其赋给了一个祖先类（类 A）类型的变量（这种赋值之所以可能，是多态的结果）。
我们在输出中观察到，运行的方法 MyName 版本来自类 A，而非类 B。
产生此输出的原因是，父类中原始方法 MyName *未* 被定义为虚方法。发生的情况是，C# 查看了变量 object01，查看了它的类（类 A），然后查看了其中哪些方法被定义为虚方法或非虚方法。如果方法被定义为虚方法，C# 知道它可能已被重写，因此会识别由类 A 类型变量访问的对象的实际类型，并确定该方法是否确实为该派生类重写；如果是，则将重写方法应用于该对象。但是，如果方法未被定义为虚方法，可以说从某种意义上说它不被期望被重写，因此 C# 只是使用在被考虑的类（本例中为类 A）中定义的方法。

## 总结

- 1. 对于非虚方法，C# 查看被考虑的 **变量** 的类，然后使用该类中的非虚方法。
- 2. 对于虚方法，C# 查看被考虑的 **对象** 的类，并运行与该对象类相关的重写方法（如果有）。

- 80. 确定该程序的输出并解释原因。

