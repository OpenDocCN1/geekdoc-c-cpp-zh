

代码是相同的，但涉及的四种类型需要四种不同的方法。所以我们凭借四大加法存活下来。将它们统一将向我们表明你是一名真正的程序员。使用动态类型，你知道这是可能的。

## 目标：

- 使用 dynamic 创建一个单一的 Add 方法，替换上述所有四种方法。
- 在 main 方法中添加代码，使用两个 int、两个 double、两个字符串以及一个 DateTime 和 TimeSpan 调用新方法，并显示结果。
- 回答这个问题：你认为在这里使用 dynamic 有什么缺点？

## 挑战：机器人工厂 100 XP

Dynamak 摄政王对你的动态技能印象深刻，并请求你帮助让他们的机器人工厂重新运转。它在未编码者到来时受损。在收集机器人详细信息后制造机器人，所有信息均为可选，除了数字 ID。收集信息后，通过在控制台显示机器人详细信息来创建机器人。以下是两个示例：

```
You are producing robot #1.
Do you want to name that robot? no
Does this robot have a specific size? no
Does this robot need to be a specific color? no
ID: 1
Name:
Width: 0
Height: 0
Color:

You are producing robot #2.
Do you want to name that robot? yes
What is its name? R2-D2
Does this robot have a specific size? yes
What is its height? 9
What is its width? 4
Does this robot need to be a specific color? yes
What color should it be? azure
ID: 2
Name: R2-D2
Width: 9
Height: 4
Color: azure
```

作为回报，她提供动态勋章以及工厂在你与未编码者战斗前制造的所有机器人。

## 目标：

- 创建一个新的 dynamic 变量，保存对 ExpandoObject 的引用。
- 为 dynamic 对象添加一个类型为 int 的 ID 属性，并为每个机器人分配一个新编号。
- 询问用户是否要为机器人命名，如果是，收集名称并将其存储在 Name 属性中。
- 询问是否要为机器人提供尺寸。如果是，从用户处收集宽度和高度，并将其存储在 Width 和 Height 属性中。
- 询问是否要为机器人选择颜色。如果是，将选择存储在 Color 属性中。
- 使用以下代码将机器人的所有现有属性显示到控制台窗口：

```csharp
foreach (KeyValuePair<string, object> property in (IDictionary<string, object>)robot)
    Console.WriteLine($"Property: {property.Key}: {property.Value}");
```

- 重复循环，以允许用户设计和构建多个机器人。

## LEVEL 46

## 不安全代码

## 速成

- “不安全代码”允许你直接引用和操作内存位置。它主要用于与本机代码进行互操作。
- 你只能在不安全上下文中使用不安全代码，由 **unsafe** 关键字决定。
- 指针允许你引用特定的内存地址。C# 从 C++ 借用了 `*`、`&` 和 `->` 运算符。
- **fixed** 可用于将托管引用固定在原位，以便指针可以引用它们。
- **stackalloc** 关键字允许你定义局部变量数组，其数据存储在堆栈上。固定大小的数组对结构字段也做类似的事情。
- **sizeof** 可以告诉你非托管类型的大小：`sizeof(int)`、`sizeof(FancyStruct)`。
- **nint** 和 **nuint** 是本机大小的整数类型，其编译方式取决于架构。
- 你可以使用平台调用服务 (P/Invoke) 调用本机/非托管代码。

C# 和 .NET 的一个关键特性是它为你管理内存（第 14 级）。但 C# 的优势之一在于它允许你走出这个世界，进入非托管的“不安全”世界。其中，这使得使用不使用 .NET 的语言（如 C 或 C++）编写的代码变得容易。非托管代码有时被称为 *本机代码*。许多 C# 开发者永远不会接触非托管代码，即使你接触了，也可能不会在 C# 学习之初。然而，C# 在必要时能够跳转到非托管世界的能力，是选择 C# 而非其他语言的一个有力理由。

作为新 C# 程序员，现在唯一重要的教训是知道这是可能的。你不需要对不安全或非托管代码有深入掌握。如果你想浏览或跳过，这一级适合这样做。本级涵盖的基础知识将有助于揭示 C# 如何与运行时和垃圾回收器未管理的内存中的对象进行交互。本级是基础知识的概述。不安全代码的方方面面值得一整本书。

## 不安全上下文

大多数 C# 代码不需要跳出托管代码和托管内存的范畴。但是，C# 确实支持某些“不安全操作”——数据类型、运算符和其他操作，允许你直接引用、修改和分配内存。这些操作称为 _不安全代码_。尽管名字如此，它并非本质上危险。但是，编译器和运行时无法像通常那样保证类型和内存安全。一个较少见但或许更精确的名称是 _不可验证代码_。

不安全代码只能在 _不安全上下文_ 中使用。你可以使用 **unsafe** 关键字将类型、方法或代码块设为不安全上下文。此要求确保程序员有意地使用不安全操作，而非意外使用。

将代码块设为不安全上下文的示例如下：

```csharp
public void DoSomethingUnsafe()
{
    unsafe
    {
        // You can now do unsafe stuff here.
    }
}
```

要使整个方法或类型的每个成员不安全，请将 **unsafe** 关键字应用于方法或类型定义本身：

```csharp
public unsafe void DoSomethingUnsafe()
{
}
```

以及：

```csharp
public unsafe class UnsafeClass
{
}
```

但即使这样还不够。你还必须告诉编译器允许将不安全代码纳入你的程序。这通常在项目的配置文件（_.csproj_ 文件）中完成。但是，重新配置此类项目的最简单方法是在代码中放置一个不安全上下文。当编译器标记它时，使用快速操作在项目中启用不安全代码。

## 指针类型

在不安全上下文中，你可以创建 _指针类型_ 的变量。指针包含一个原始内存地址，某些感兴趣的数据大概就存放在那里。这个概念与引用几乎相同，尽管引用由运行时管理，运行时有时会在内存中移动数据以优化内存使用。这些与值类型和引用类型都是不同的东西。垃圾回收器管理引用，但不管理指针。

你在类型后使用 **\*** 来声明指针类型：

```csharp
int* p; // A pointer to an integer.
```

你可以创建指向任何 _非托管类型_ 的指针。非托管类型本质上是任何不包含引用的值类型。这包括所有数值类型、**char**、**bool**、枚举，以及任何没有引用类型成员的结构体，还有指针（指向指针的指针）。

C# 从 C++ 借用了三个运算符来处理指针类型：取地址运算符 (&) 用于获取变量的地址，间接运算符 (*) 用于解引用指针以访问其指向的对象，以及指针成员访问运算符 (->) 用于访问指针类型对象上的属性、方法等成员。如下所示：

```csharp
int x;
unsafe
{
    // Address-Of Operator. Gets the address of something and returns it.
    // This gets the address of 'x' and puts it in 'pointerToX'.
    int* pointerToX = &x;

    // Indirection Operator: Dereferences the pointer, giving you the object at
    // the location pointed to by a pointer. This puts a 3 in the memory location
    // pointerToX points at (the original 'x' variable).
    *pointerToX = 3;

    // Pointer Member Access Operator: allows access to members through a pointer.
    pointerToX->GetType();
}
```

这段代码说明了如何使用指针，但如果不是为了展示这一点，简单的 `x = 3;` 和 `x.GetType()` 会干净得多。

## 固定语句

你可能需要获取托管对象某部分的指针。这是可能的，但需要一些工作。记住，运行时和垃圾回收器管理引用类型。它们可能根据需要将数据从一个内存位置移动到另一个位置。由于指针是原始内存地址，我们不能允许指针的目标从我们脚下移动。**fixed** 语句告诉运行时暂时 *固定* 托管对象的位置，以便在我们使用它时它不会移动。

假设我们有一个带有公共字段的 `Point` 类，如下所示：

```csharp
public class Point
{
    public double X;
    public double Y;
}
```

获取实例的 `X` 或 `Y` 字段需要将其固定以获取指向它的指针：

```csharp
Point p = new Point();

fixed (double* x = &p.X)
{
    (*x)++;
}
```

在 **fixed** 块运行期间，垃圾回收器不会移动 `p`，确保我们的指针将继续引用其预期的数据。

**fixed** 语句要求声明一个新的指针变量；你不能使用方法中之前定义的变量。**fixed** 语句可以通过逗号分隔来声明多个同类型的新变量：`fixed (double* x = &p.X, y = &p.Y) { ... }`

