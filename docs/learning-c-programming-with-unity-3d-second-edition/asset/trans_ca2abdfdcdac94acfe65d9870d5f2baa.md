

一个名为 PublicBoxParams 的新结构体位于 Structs 类作用域之外。这将 PublicBoxParams 变成了一个全局可访问的结构体。

创建类时，其内容会被封装在花括号内。在类内容中创建的变量或函数是该类的成员。如果将任何新的枚举或结构体移出该类，它将成为一个全局声明的对象。

### 6.8.6 全局访问

在实践中，为你的全局可访问结构体和枚举设置一个更集中的位置是个好主意。全局一词的意思只是指可被整个项目访问。项目中名为 Globals.cs 的附加类可以包含以下代码：

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
/* ... */
public struct BoxParameters
{
    public float width;
    public float height;
    public float depth;
    public Color color;
}
```

像这样简单的东西，就能为所有全局可访问的信息创建一个集中位置。从 public struct BoxParameters 这样的简单事物开始，我们可以不断向全局可访问数据添加更多有用信息。每个 C# 脚本文件不需要声明类。虽然这很常见，但并非强制要求 C# 脚本文件必须包含一个类。像 Globals.cs 这样的实用文件很方便，可以提供一个干净的系统，让团队中的每个程序员都能找到可在场景中不同对象之间共享的有用结构。

### 6.8.7 我们学到了什么

在 6.8.6 节中，我们讨论了全局访问。这个概念并不新鲜。当你编写一个类时，例如 Structs，它可以被任何其他类访问。因此，当我们将 Structs 分配给场景中的 Struct 游戏对象时，它可以使用 BoxParameters 的全局版本。

```csharp
public class OtherClass
{
    // BoxParams Not accessible
    BoxParameters box;
    // Public Box Params is visible!

    BoxParameters globalBox;
    // Found in Global.cs
}
```

## 6.9 类数据

打开 ClassData_Scene，在层级结构中找到附加到 ClassData 游戏对象上的 ClassData 脚本以跟随学习。由于计算机管理内存的方式，使用结构体优于使用类。不深入细节，一种内存称为堆，另一种称为栈。一般来说，栈是分配给游戏的内存中较小、更有组织、更快速的部分。堆通常更大，访问速度可能比栈慢。

值可以分配到栈上，结构体是值类型；因此，栈的访问速度比类快。虽然结构体和其他值类型经常以不允许其分配到栈的方式使用，它们反而会进入堆中。类和其他引用数据类型无论如何都会进入堆中。

在简单的函数调用中，其中出现的变量都会被压入栈中。一旦函数完成，函数内部创建和使用的任何临时值在函数执行完毕后会立即被销毁。

```csharp
void DoThings()
{
    int[] arrayOfInts = new int[100];
    for (int i = 0; i < 100; i++)
    {
        arrayOfInts[i] = i;
    }
}
```

DoThings() 函数几乎什么也不做，但会创建一个添加到栈中的 int 数组。一旦此函数完成，int 数组就会被清除。一般来说，栈的增长和收缩速度非常快。添加到栈中的第二个对象是 for 循环内部使用的 int i。

类相对于结构体的主要优势在于增加了构造函数和类继承。除此之外，你可以在创建类时为每个变量添加赋值。

```csharp
struct MyStruct
{
    public int a = 0;
    public MyStruct()
    {
    }
}
```

结构体不能有无参构造函数。此外，结构体不能在声明变量时对其进行初始化。

```csharp
struct MyStruct
{
    public int a = 0;
}
```

![](img/c2d973d966e3bd0374c67db0671bafd0_356_1.png)

另一方面，如前面所见，类允许这样做。

```csharp
class MyClass
{
    public int a = 0;
    public MyClass()
    {
    }
}
```

在结构体中，不允许为字段赋值。因此，`public a = 0;` 仅在类中允许。默认值仅在类中允许。同样，构造函数 `public MyStruct()` 不被允许，但在类中允许。此外，结构体不能从另一个结构体继承属性。

```csharp
struct AddingToMyStruct : MyStruct
{
}
```

![](img/c2d973d966e3bd0374c67db0671bafd0_357_0.png)

我们可以轻松声明一个仅包含数据的类；这看起来与任何结构体非常相似。

```csharp
class PlayerData
{
    public Vector3 Position;
    public int HitPoints;
    public int Ammo;
    public float RunSpeed;
    public float WalkSpeed;
}
```

这在功能上与同等复杂度的结构体相同。但是，结构体访问速度可能比类快一些。结构体也是相对于枚举的进步。声明可能看起来有些相似，但枚举不允许为其组成声明分配任何值。

### 6.9.1 角色基类

为了让所有怪物和玩家能够相互平等地理解，它们需要共享一个共同的基类。这意味着它们都需要共享同一个包含数据结构的父类，并且它们都了解这个父类。这个概念称为继承，而这是只有类才能做到的。

```csharp
public class BaseMonster
{
}
```

```csharp
public class Zombie : BaseMonster
{
}
```

Zombie 使用 : BaseMonster 语句告诉 C# Zombie 正在从 BaseMonster 继承。我们将在 6.13 节和 6.23 节中再次讨论这一点，但重要的是我们要习惯看到这种表示法及其用途。

一旦每种角色共享相同的父类，它们就可以使用相同的数据。这很重要，这样僵尸才能理解构成人类的数据，吸血鬼才能知道要避开僵尸血液。为此，僵尸需要知道如何处理玩家的数据结构，玩家需要知道如何处理僵尸和吸血鬼。

当我们开始游戏时，将为玩家和每个怪物设置一个起始点。类是在游戏开始时存储数据的一种干净方式。起始数据可以包括不变的基本信息块，例如最小值和最大值。结构体不允许在创建变量时为其声明值。而类则允许你赋值。更重要的是，我们可以使它们不可更改。

### 6.9.2 Const

const 关键字用于告诉阅读类的任何人，分配的值在游戏期间不能更改。该关键字是 constant 的缩写，意味着你也不应该尝试更改它。有几种不同的方法可以让值表现得像 const 一样，但仅通过查看代码，你就应该知道以下代码中有一个值在游戏过程中不应该更改。

```csharp
public class BaseMonster
{
    /* ... */
    const int MaxHitPoints = 10;
}
```

如果一个值被声明为 const，那么你应该记住它的用途。这些值适合用于比较，因此，如果一个值大于 MaxHitPoints，那么你就有非常明确的理由来解释为什么设置这个值。

当你声明了一个类并设置了多个 const 值时，这为类提供了一个存储各种“刻在石头上的”数字的有目的位置。给类设置 const 值的一个问题是，它们一旦设置后就无法更改。因此，请确保这些值在游戏运行后不需要更改。

这允许你为类创建一个常量值。为了使值可访问，我们需要更改声明。此外，const 值必须初始化。这意味着 const int MaxHitPoints; 是无效的。Visual Studio 会警告：

```csharp
public const int MaxHitPoints; // = 10;
```

![](img/c2d973d966e3bd0374c67db0671bafd0_358_0.png)

正确的声明如下所示：

```csharp
public const int MaxHitPoints = 10;
```

![](img/c2d973d966e3bd0374c67db0671bafd0_358_1.png)

访问修饰符必须位于变量可见性之前。同样，这也可以设为 private const int MaxHitPoints = 10;。这允许你在编写类代码时设置值。但是，如果你想让变量的设置可用性受到限制，那么我们可以使用不同的声明。

