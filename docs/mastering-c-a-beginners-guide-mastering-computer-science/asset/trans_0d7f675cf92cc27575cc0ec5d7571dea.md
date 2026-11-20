
我们创建一个包含三个 Shapes 的数组。

```
foreach (Shape shape in shapes)
{
    Console.WriteLine(shape.Area());
}
```

你需要遍历每个形状并对其调用 Area() 方法。编译器会为每个形状返回最合适的方法。这定义了多态的本质。

## OOP 的实现

OOP 背后的主要思想是将数据和管理数据的方法放在一个单元中；这样的单元称为对象。所有 OOP 语言都提供帮助你实现面向对象模型的机制——封装、继承、多态和可重用性。²

## 封装

封装将代码和它所管理的数据结合在一起，并保持两者的安全。封装是一种保护工具，可防止容器外部的其他代码篡改代码和数据。

## 继承

继承是一个对象接收另一个对象属性的过程。当你需要升级现有类型的功能时，继承最有用。例如，所有 .NET 类都继承自 System.Object 类，因此一个类既可以包含新功能，也可以使用现有对象的类函数和特性。

## 多态

多态是一种允许一个接口用于一般动作类的特性。这个概念有时被定义为“一个接口，多个动作”。具体动作由情况的精确性质决定。

## 可重用性

一旦一个类被编写并调试，它就可以与其他程序员共享，用于他们自己的程序。这称为可重用性。程序员可以使用现有类，并在不优化它的情况下，如果需要，添加其他功能。

这个简单的单类控制台“Hello world”程序阐述了许多基本概念：

```
using System;
namespace oops
{
    //class definition
    public class SimpleHelloWorld
    {
        //Entry point of the program
        static void Main(string[] args)
        {
            //print "Hello world"
            Console.WriteLine("Hello World!");
        }
    }
}
```

在第 1 行，using 指令指示编译器，此源文件引用 System 命名空间内声明的类和构造。第 6 行的 public 关键字显示程序对其他应用程序或组件的可访问性范围。

在第 7 行，我们可以看到左花括号 ("{")，它指示 SimpleHelloWorld 类体的开始。类体中属于类的所有内容，如字段、属性和方法，都出现在左花括号和右花括号之间。Main() 方法中的 static 关键字表示该方法将在不实例化类的情况下实现。

## 编译程序

可以将 C# 程序编译为程序集或模块。如果程序包含一个带有 Main() 方法的类，则可以直接将其编译为程序集。该文件具有 ".exe" 扩展名。没有 Main() 方法的程序可以编译为模块，如下所示：

```
csc /target:module "program name"
```

然后，你可以按 F9 编译此程序，或者直接运行 C# 命令行编译器 (csc.exe) 针对源文件，如下所示：

```
csc oops.cs
```

## 类和对象

类可以被视为特殊的模板，你可以从中创建对象。每个对象都有自己的数据和用于操作和访问该数据的方法。类定义了该类的每个对象可以包含的数据和功能。

类声明由类头和类体组成。类头包含修饰符、特性和 class 关键字。类体封装了类的成员，即数据成员和成员函数。类声明的语法如下：

- 特性 可访问性修饰符 class 标识符: 基列表 (类体)

特性可以为类带来额外的上下文，就像形容词一样。下表列出了可访问性关键字：³

| 关键字 | 描述 |
|---|---|
| Public | 公共类在当前程序集和引用程序集中可见。 |
| Private | 在当前类内可见。 |
| Protected | 在当前类和派生类内可见。 |
| Internal | 在包含程序集内可见。 |
| Internal protected | 在包含程序集和当前类的派生类内可见。 |

此外，你可以使用修饰符来细化类的声明。下表列出了所有定义的修饰符：4

| 修饰符 | 描述 |
| --- | --- |
| Sealed | 类不能被派生类继承 |
| Static | 类仅包含静态成员 |
| Unsafe | 类包含一些不安全的构造，如指针。 |
| Abstract | 如果类是抽象的，则不会创建类的实例。 |

## 多类声明

有时，情况需要在单个命名空间中声明多个类。因此，不需要将单独的类添加到解决方案中。相反，你可以将新类引入现有的 program.cs 或另一个文件，如下所示：5

```
using System;
namespace oops
{
    class Program
    {
        public void MainFunction()
        {
            Console.WriteLine("Main class");
        }
        static void Main(string[] args)
        {
            //main class instance
            Program obj = new Program();
            obj.MainFunction();

            //other class instance
            demo dobj = new demo();
            dobj.addition();
        }
    }

    class demo
    {
        int x = 10;
        int y = 20;
        int z;

        public void addition()
        {
            z = x + y;
            Console.WriteLine("other class in Namespace");
            Console.WriteLine(z);
        }
    }
}
```

在此示例中，我们在 program.cs 文件的第 12 行创建了一个额外的类“demo”。之后，我们在第 6 到 11 行的 Main() 方法中，实例化 demo 类。

## 部分类

通常，一个类会占用一个文件。但是，当多个开发人员需要访问同一个类时，将类放在多个文件中可能很有帮助。partial 关键字允许一个类跨越多个源文件。编译时，部分类型的元素会被收集到一个程序集中。

定义部分类时有一些规则，如下所示：

- 部分类型必须具有相同的可访问性。
- "partial" 关键字位于每个部分类型之前。
- 如果部分类型被密封或省略，则整个类将是抽象的。

在以下示例中，我们包含两个文件 partialPart1.cs 和 partialPart2.cs，并在两个类中声明一个部分类 partialclassDemo：

```
partialPart1.cs
using System;
namespace oops
{
    public partial class partialclassDemo
    {
        public void method1()
        {
            Console.WriteLine("method from part1 class");
        }
    }
}
```

```
partialPart2.cs
using System;
namespace oops
{
    public partial class partialclassDemo
    {
        public void method2()
        {
            Console.WriteLine("method from part2 class");
        }
    }
}
```

最后，我们在 program.cs 文件中创建 partialclassDemo 的实例，如下所示：

```
Program.cs
using System;
namespace oops
{
    class Program
    {
        static void Main(string[] args)
        {
            //partial class instance
            partialclassDemo obj = new partialclassDemo();
            obj.method1();
            obj.method2();
        }
    }
}
```

## 静态类

静态类使用“static”关键字声明。如果类被声明为静态，则编译器永远不会创建该类的实例。所有成员字段、属性和函数都应声明为静态，并且它们通过类名直接访问，而不是通过类实例对象。为了举例说明：

```
using System;
namespace oops
{
    static class staticDemo
    {
        //static fields
        static int x = 10, y;
        //static method
        static void calcute()
        {
            y = x * x;
            Console.WriteLine(y);
        }
        static void Main(string[] args)
        {
            //function calling directly
            staticDemo.calcute();
        }
    }
}
```

## 构造函数和析构函数

构造函数是一种专门用于初始化字段的函数。构造函数与类同名。实例构造函数通过 new 运算符调用，并
