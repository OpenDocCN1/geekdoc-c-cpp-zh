

```csharp
// as mentioned already, the first
// member is initialized to 0
// hence the output will numbers
// from 0 1 2 3 4 5 6
Console.WriteLine("Value of Monday is " +
(int)Days.Monday);
Console.WriteLine("Value of Tuesday is " +
(int)Days.Tuesday);
Console.WriteLine("Value of Wednesday is " +
(int)Days.Wednesday);
Console.WriteLine("Value of Thursday is " +
(int)Days.Thursday);
Console.WriteLine("Value of Friday is " +
(int)Days.Friday);
Console.WriteLine("Value of Saturday is " +
(int)Days.Saturday);
Console.WriteLine("Value of Sunday is " +
(int)Days.Sunday);
// Now the use of special
// initialisation cases is demonstrated as expected
// Red will be assigned 0 value
// similarly
// yellow will be 1 and blue will be 2
```

// however, green will be assigned
// the value 1+5=6; similarly is the case
// with brown and black
Console.WriteLine("\n\nColor Enum");
Console.WriteLine("Value of Red Color is " +
(int)Color.Red);
Console.WriteLine("Value of Yellow Color is " +
(int)Color.Yellow);
Console.WriteLine("Value of Blue Color is " +
(int)Color.Blue);
Console.WriteLine("Value of Green Color is " +
(int)Color.Green);
Console.WriteLine("Value of Brown Color is " +
(int)Color.Brown);
Console.WriteLine("Value of Black Color is " +
(int)Color.Black);
}
}

- 输出：
- 星期一的值为 0。
- 星期二的值为 1。
- 星期三的值为 2。
- 星期四的值为 3。
- 星期五的值为 4。
- 星期六的值为 5。
- 星期日的值为 6。

- 颜色枚举：
  - 红色的值为 0。
  - 黄色的值为 1。
  - 蓝色的值为 2。
  - 绿色的值为 6。
  - 棕色的值为 7。
  - 黑色的值为 9。

## 命名空间

命名空间用于组织类。它们非常适合管理方法和类的作用域。简单来说，它提供了一种方法，使一组名称（如类名）与其他一组名称保持不同。使用命名空间的最重要优势是，一个命名空间中声明的类名不会与另一个命名空间中显示的相同类名冲突。它也被称为具有共同特征的类的命名组。命名空间的项目可以是命名空间、接口、结构和委托。

在 C# 中定义命名空间时，将使用 namespace 关键字，后跟命名空间的名称，以及包含命名空间主体的花括号，如下所示：

```
namespace name_of_namespace {
// Namespace (Nested Namespaces)
// Classes
// Interfaces
// Structures
// Delegates
}
```

## 示例

```
// defining the namespace name1
namespace name1
{
    // C1 is the class in the namespace
    class C1
    {
        // class code
    }
}
```

请记住，命名空间的成员是通过使用点(.)运算符来访问的。其各自的命名空间完全了解 C# 中的一个类：

```
[namespace_name].[member_name]
```

同时，请记住，在单个程序中，可以在两个不同的命名空间内创建同名的两个类。在一个命名空间内，不能有两个类具有相同的名称。

在 C# 中，类的全名从其命名空间名称开始，后跟点(.)运算符和类名，这被称为类的完全限定名。例如：⁶

```
// C# program to illustrate the
// use of namespaces
// namespace declaration
```

```
namespace first {
    // name_1 namespace members
    // i.e. class
    class Newsco_1
    {
        // function of class Newsco_1
        public static void display()
        {
            // Here System is the namespace
            // under which Console class
            // is defined
            // You can avoid writing System
            // with the help of "using" keyword
            // later in this article
            System.Console.WriteLine("Hello Newsco!");
        }
    }

    /* Removing comment will give the error
    because no two classes can have the
    same name under a single namespace
    class Newsco_1
    {
    }
    */
} // ending of first namespace
```

```
class Newsco_2
{

    // Main Method
    public static void Main(String []args)
    {
        // calling the display method of
        // class Newsco_1 by using two dot
        // operator as one is use to access
        // the class of first namespace
        // and
        // another is use to access the
        // static method of class Newsco_1.
        // Termed as fully qualified name
        first.Newsco_1.display();

    }
}
```

输出将如下所示：

- Hello Newsco!

每次使用完全限定名来调用函数或类（或命名空间的任何其他成员）实际上并不实际。在上面的示例中，System.Console.WriteLine("Hello Newsco!"); 和 first.Newsco_1.display(); 是完全限定名。因此，C# 使用关键字 "using"，帮助用户避免每次都编写完全限定名。用户需要在程序开头添加命名空间名称，然后就可以轻松省略使用完全限定名。为了演示：7

```
// predefined namespace name
using System;
// user-defined namespace name
using name1;
// namespace having subnamespace
using System.Collections.Generic;
```

## 程序：

```
// C# program to illustrate the
// use of using keyword
// predefined namespace
using System;
// user-defined namespace
using first;

// namespace declaration
namespace first {
    // name_1 namespace members
    // i.e. class
    class Newsco_1
    {
        // function of class
        public static void display()
        {
            // No need to write fully qualified name
            Console.WriteLine("Hello Newsco!");
        }
    }
}
// ending of first namespace
// Class declaration
class Newsco_2
{
    // Main Method
    public static void Main(String []args)
    {
        // calling the display method of
        // class Newsco_1 by using only
        // one dot operator as display is the
        // static method of class Newsco_1
        Newsco_1.display();
    }
}
```

最终输出为：

- Hello Newsco!

## 嵌套命名空间

作为一种替代方案，您可以在另一个命名空间中定义一个命名空间，这被称为嵌套命名空间。为了访问嵌套命名空间的成员，用户必须使用点(.)运算符。

例如，Generic 是 collections 命名空间中的嵌套命名空间，即 System.Collections.Generic，其语法如下：⁸

```
namespace name_of_namespace_1
{
    // Member declarations & definitions
    namespace name_of_namespace_2
    {
        // Member declarations & definitions
    }
}
```

## 程序：

```
// C# program to illustrate use of
// nested namespace
using System;

// You can also use
// using Main_name.Nest_name;
// to avoid the use of fully
// qualified name
// main namespace
namespace Main_name
{
    // nested namespace
    namespace Nest_name
    {
        class Newsco_1
        {
            // Constructor of nested namespace class Newsco_1
            public Newsco_1() {
                Console.WriteLine("Nested Namespace Constructor");
            }
        }
    }
}
// Driver Class
class Driver
{
    // Main Method
    public static void Main(string[] args)
    {
        // accessing the Nested Namespace by using fully qualified name
        // "new" is used as Newsco_1() is the Constructor
        new Main_name.Nest_name.Newsco_1();
    }
}
```

最终输出将为

- Nested Namespace Constructor.

![](img/6b4a11430094ffae479912974fe57937_144_0.png)

## 泰勒与弗朗西斯

Taylor & Francis Group
http://taylorandfrancis.com

## C# 中的面向对象编程

## 本章内容

- 什么是 OOP
- OOP 的实现
- 封装和继承

我们在上一章中探讨了用户定义的类型，现在将讨论 C# 中的面向对象编程 (OOP)。这是一种编程结构，其中程序围绕对象进行排列，作为操作和逻辑的替代方案。这是一种使用不同编程语言集的设计，例如 C#。理解 OOP 概念可以帮助决定我们应该如何设计应用程序以及使用什么语言。

