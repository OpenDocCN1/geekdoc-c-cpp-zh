

- 1. 参数声明的作用域是声明所在方法的方法体。
- 2. 局部变量声明的作用域是从声明出现的位置到包含该声明的块的末尾。
- 3. 出现在 for 语句头部初始化部分的局部变量声明的作用域是 for 语句的方法体以及头部中的其他表达式。
- 4. 类的方法、属性或字段的作用域是类的整个方法体。这使得类的非静态方法和属性可以使用类的任何字段、方法和属性，而不考虑它们声明的顺序。同样，静态方法和属性可以使用类的任何静态成员。

任何块都可能包含变量声明。如果方法中的局部变量或参数与字段同名，则该字段会被隐藏，直到块结束——在第 10 章中，我们将讨论如何访问隐藏的字段。如果方法中的嵌套块包含与方法外部块中的局部变量同名的变量，则会发生编译错误。图 7.9 中的应用程序演示了字段和局部变量的作用域问题。

> 错误预防提示 7.1
> 为字段和局部变量使用不同的名称，以帮助防止在调用方法时发生的微妙逻辑错误，此时方法的局部变量会隐藏类中同名的字段。

```
1 // Fig. 7.9: Scope.cs
2 // Scope class demonstrates static and local variable scopes.
3
4 using System;
5
6 class Scope
7 {
8 // static variable that's accessible to all methods of this class
9 private static int x = 1;
10
11 // Main creates and initializes local variable x
12 // and calls methods UseLocalVariable and UseStaticVariable
13 static void Main()
14 {
15 int x = 5; // method's local variable x hides static variable x
16
17 Console.WriteLine("local x in method Main is {0}");
18
19 // UseLocalVariable has its own local x
20 UseLocalVariable();
21
22 // UseStaticVariable uses class Scope's static variable x
23 UseStaticVariable();
24 }
// UseLocalVariable reinitializes its own local x
UseLocalVariable();

// class Scope's static variable x retains its value
UseStaticVariable();

Console.WriteLine("\nlocal x in method Main is {0}");
}

// create and initialize local variable x during each call
static void UseLocalVariable()
{
    int x = 25; // initialized each time UseLocalVariable is called

    Console.WriteLine(
        $"\nlocal x on entering method UseLocalVariable is {x}");
    ++x; // modifies this method's local variable x
    Console.WriteLine(
        $"local x before exiting method UseLocalVariable is {x}");
}

// modify class Scope's static variable x during each call
static void UseStaticVariable()
{
    Console.WriteLine($"\nstatic variable x on entering method " +
        $"UseStaticVariable is {x}");
    x *= 10; // modifies class Scope's static variable x
    Console.WriteLine("static variable x before exiting " +
        $"method UseStaticVariable is {x}");
}
}
```

```
local x in method Main is 5

local x on entering method UseLocalVariable is 25
local x before exiting method UseLocalVariable is 26

static variable x on entering method UseStaticVariable is 1
static variable x before exiting method UseStaticVariable is 10

local x on entering method UseLocalVariable is 25
local x before exiting method UseLocalVariable is 26

static variable x on entering method UseStaticVariable is 10
static variable x before exiting method UseStaticVariable is 100

local x in method Main is 5
```

### 图 7.9 | Scope 类演示静态变量和局部变量作用域。（第 2 部分，共 2 部分）。

第 8 行声明并将静态变量 x 初始化为 1。在声明名为 x 的局部变量的块（或方法）中，此静态变量被隐藏。方法 Main（第 12–31 行）声明局部变量 x（第 14 行）并将其初始化为 5。输出此局部变量的值，以显示静态变量 x（其值为 1）在方法 Main 中被隐藏。该应用程序声明了另外两个方法——UseLocalVariable（第 34–43 行）和 UseStaticVariable（第 46–53 行）——它们都不接受参数且不返回结果。方法 Main 调用每个方法两次（第 19–28 行）。方法 UseLocalVariable 声明局部变量 x（第 36 行）。首次调用 UseLocalVariable 时（第 19 行），它创建局部变量 x 并将其初始化为 25（第 36 行），输出 x 的值（第 38–39 行），递增 x（第 40 行），然后再次输出 x 的值（第 41–42 行）。第二次调用 UseLocalVariable 时（第 25 行），它重新创建局部变量 x 并将其重新初始化为 25，因此每次调用 UseLocalVariable 的输出都相同。

方法 UseStaticVariable 不声明任何局部变量。因此，当它引用 x 时，使用类的静态变量 x（第 8 行）。首次调用方法 UseStaticVariable 时（第 22 行），它输出静态变量 x 的值（1）（第 48–49 行），将静态变量 x 乘以 10（第 50 行），然后在返回前再次输出静态变量 x 的值（10）（第 51–52 行）。下次调用方法 UseStaticVariable 时（第 28 行），静态变量具有其修改后的值 10，因此该方法输出 10，然后输出 100。最后，在方法 Main 中，该应用程序再次输出局部变量 x 的值（第 30 行），以显示没有任何方法调用修改了 Main 的局部变量 x，因为所有方法都引用了其他作用域中名为 x 的变量。

## 7.11.1 方法调用栈和激活记录

要了解 C# 如何执行方法调用，我们首先需要考虑一种称为栈的数据结构（即相关数据项的集合）。可以将栈类比为一堆盘子。当盘子放在堆中时，它被放在顶部——称为将盘子压入栈。同样，当从堆中移除盘子时，它从顶部移除——称为将盘子弹出栈。栈被称为后进先出（LIFO）数据结构——最后压入（插入）栈的项目是第一个从栈中弹出（移除）的项目。

### 7.11.1.1 方法调用栈

计算机科学学生需要理解的最重要机制之一是方法调用栈（有时也称为程序执行栈）。这种数据结构——“在幕后工作”——支持方法调用/返回机制。它还支持每个被调用方法的局部变量的创建、维护和销毁。正如我们将在图 7.11–7.13 中看到的，后进先出（LIFO）行为正是方法返回到调用它的方法所需要的。

### 7.11.2 栈帧

每次调用方法时，它可能反过来调用其他方法，而这些方法又可能反过来调用其他方法——所有这些都在任何方法返回之前发生。每个方法最终都必须将控制权返回给调用它的方法。因此，系统必须以某种方式跟踪每个方法返回到调用它的方法所需的返回地址。方法调用栈是处理此信息的完美数据结构。每次方法调用另一个方法时，一个条目被压入栈。此条目称为栈帧或激活记录，包含被调用方法返回到调用方法所需的返回地址。它还包含我们将很快讨论的一些其他信息。如果被调用方法在调用另一个方法之前返回，则该方法调用的栈帧被弹出，控制权转移到弹出的栈帧中的返回地址。当方法访问属性或属性调用方法时，也适用相同的技术。

调用栈的妙处在于，每个被调用方法始终可以在调用栈顶部找到返回到其调用者所需的信息。而且，如果方法调用另一个方法，则新方法调用的栈帧只是被压入调用栈。因此，新被调用方法返回到其调用者所需的返回地址现在位于栈顶部。

### 7.11.3 局部变量和栈帧

栈帧还有另一项重要职责。大多数方法都有局部变量——参数以及方法声明的任何局部变量。局部变量在方法执行期间需要存在。如果方法调用其他方法，它们需要保持活动状态。但是，当被调用方法返回到其调用者时，被调用方法的局部变量需要“消失”。被调用方法的栈帧是为被调用方法的局部变量预留内存的完美位置。只要被调用方法处于活动状态，该栈帧就存在。当该方法返回——不再需要其局部变量时——其栈帧从栈中弹出，这些局部变量不再存在。

### 7.11.4 栈溢出

当然，计算机的内存量是有限的，因此只能使用一定量的内存来存储方法调用栈上的激活记录。如果发生的方法调用多于可以在方法调用栈上存储其激活记录的数量，则会发生称为栈溢出的致命错误²——通常由无限递归（第 7.16 节）引起。

### 7.11.5 方法调用栈的实际运作

现在让我们考虑调用栈如何支持由 Main（第 8–12 行）调用的 Square 方法（图 7.10 第 15–18 行）的操作。

```
1 // Fig. 7.10: SquareTest.cs
2 // Square method used to demonstrate the method
3 // call stack and activation records.
4 using System;
5
6 class Program
7 {
8    static void Main()
9    {
10       int x = 10; // value to square (local variable in main)
11       Console.WriteLine($"{x} squared: {Square(x)}");
12    }
13 }
```

### 图 7.10 | 用于演示方法调用栈和激活记录的 Square 方法。（第 1 部分，共 2 部分）。

2. 网站 stackoverflow.com 正是由此得名。这是一个获取编程问题答案的绝佳网站。

