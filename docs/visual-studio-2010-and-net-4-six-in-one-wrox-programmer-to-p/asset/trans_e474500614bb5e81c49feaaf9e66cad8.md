

IEnumerable<Pet> dogsAsPets = dogs.Cast<Pet>();
IEnumerable<Pet> macawsAsPets = macaws.Cast<Pet>();
var youngsters = from pet in Pet.ShackUpWith(dogsAsPets, macawsAsPets)
                 where pet.Age < 5
                 select pet;

使用C# 4.0，简单多了，不是吗？

## 逆变

逆变在C# 4.0中也适用于泛型接口和委托。创建一个控制台应用程序并将其命名为ContravarianceSample。将Animal.cs文件添加到项目中，代码如清单24-6所示。

## 清单24-6：Animals.cs

```csharp
using System;
namespace ContravarianceSample
{
    public abstract class Animal : IComparable<Animal>
    {
        public string Name { get; set; }
        int IComparable<Animal>.CompareTo(Animal other)
        {
            return Name.CompareTo(other.Name);
        }
    }
    public class Elephant : Animal
    {
        public static int CompareWithOther(IComparable<Elephant> first, Elephant other)
        {
            return first.CompareTo(other);
        }
    }
}
```

代码文件[Animals.cs]可在Wrox.com下载

修改Program.cs文件，如清单24-7所示。

## 清单24-7：ContravarianceSample的Program.cs

```csharp
namespace ContravarianceSample
{
    class Program
    {
        static void Main(string[] args)
        {
            var jack = new Elephant { Name = "Jack" };
            var jane = new Elephant { Name = "Jane" };
            var compare = Elephant.CompareWithOther(jane, jack);
        }
    }
}
```

代码文件[Program.cs]可在Wrox.com下载

虽然Elephant中的CompareWithOther方法将IComparable<Elephant>实例作为其第一个参数，但在C# 4.0中，它仍然可以与Elephant实例一起工作，尽管Elephant并未实现IComparable<Elephant>。Elephant间接地（通过Animal）实现了IComparable<Animal>，可以替代IComparable<Elephant>。这是因为IComparable<T>的定义：

```csharp
public interface IComparable<in T>
{
    int CompareTo(T other);
}
```

这里，类型参数T使用in变体修饰符，将T限制为仅出现在输入位置中，并且与out修饰符的情况一样，编译器将检查T的适当用法。这种限制提供（当然，也可以证明）该接口在T中是逆变的，这意味着如果X到Y有引用转换，则IComparable<X>被视为IComparable<Y>。

在示例中，Elephant到Animal有引用转换，因此IComparable<Elephant>可以被IComparable<Animal>替代。

## 关于变体的几点补充

关于C# 4.0中变体的实现，有几点重要事项你应该了解。这些可以帮助你理解使用此语言版本时的机会和限制。

## 多个类型参数的变体

乍一看，许多开发人员可能认为协变或逆变是泛型类型的属性。这不是真的！变体是泛型类型中类型参数的属性。当你有一个泛型类型，比如说MyType<T>时，你不能说"MyType是不变的、协变的或逆变的。"你可以说的是"MyType在T中是不变的、协变的或逆变的。"

这意味着你实际上可以拥有同时具有协变和逆变类型参数的泛型类型。在你认为这只是理论且可能没有实际用途之前，请考虑这样一个事实：有许多常用的泛型类型具有这种行为。

Func<>泛型委托系列的定义如下：

```csharp
public delegate TResult Func<in T, out TResult>(T arg);
public delegate TResult Func<in T1, in T2, out TResult>(T1 arg1, T2 arg2);
```

你可以看到它们同时具有两种类型参数。使用一个简单的控制台应用程序，很容易展示泛型Func委托的威力。

创建一个控制台应用程序并将其命名为FuncExample。将一个新的Pet.cs文件添加到项目中，代码如清单24-8所示。

## 清单24-8：FuncExample中的Pet.cs

```csharp
namespace FuncExample
{
    public abstract class Pet
    {
        public string NickName { get; set; }
        public int Age { get; set; }
    }

    public sealed class Dog : Pet { }
    public sealed class Macaw : Pet { }
    public sealed class Eagle : Pet { }
}
```

代码文件[Pet.cs]可在Wrox.com下载

你将使用Func<>委托来定义宠物之间的转换。清单24-9显示了实现此功能的Program.cs文件。

## 清单24-9：FuncExample中的Program.cs

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace FuncExample
{
    class Program
    {
        static void Main(string[] args)
        {
            var dogs = new List<Dog>
            {
                new Dog { NickName = "Spike", Age = 3 },
                new Dog { NickName = "Murray", Age = 12 },
                new Dog { NickName = "Peach", Age = 2 },
            };
        }
    }
}
```

## 清单24-9（续）

```csharp
var macaws = new List<Macaw>
{
    new Macaw { NickName = "Georgey", Age = 32 },
    new Macaw { NickName = "Bella", Age = 4 },
    new Macaw { NickName = "Grey", Age = 11 },
};

var macawsToDogs = TransformMacawTo(macaws, TransformToDog);
var macawsToEagles = TransformMacawTo(macaws, TransformToEagle);
var dogsToEagles = TransformDogTo(dogs, TransformToEagle);
}

public static IEnumerable<Pet> TransformMacawTo(
    IEnumerable<Macaw> pets,
    Func<Macaw, Pet> transformation)
{
    foreach (var pet in pets)
        yield return transformation(pet);
}

public static IEnumerable<Pet> TransformDogTo(
    IEnumerable<Dog> pets,
    Func<Dog, Pet> transformation)
{
    foreach (var pet in pets)
        yield return transformation(pet);
}

static Dog TransformToDog(Macaw macaw)
{
    return new Dog { NickName = macaw.NickName, Age = macaw.Age };
}

static Eagle TransformToEagle(Pet pet)
{
    return new Eagle { NickName = pet.NickName, Age = pet.Age };
}
}
```

在TransformMacawTo函数中，使用了Func<Macaw, Pet>委托，而在TransformDogTo函数中，传递了一个Func<Dog, Pet>参数。

两个函数，TransformToDog和TransformToEagle，负责执行宠物的“神奇变换”。以下代码行利用了变体：

```csharp
var macawsToDogs = TransformMacawTo(macaws, TransformToDog);
var macawsToEagles = TransformMacawTo(macaws, TransformToEagle);
var dogsToEagles = TransformDogTo(dogs, TransformToEagle);
```

在前两个TransformMacaw调用中，Func<Macaw, Pet>参数分别被替换为Func<Macaw, Dog>和Func<Pet, Eagle>。在调用TransformDogTo时，使用Func<Pet, Eagle>代替Func<Pet, Pet>。这完全有效，强类型，并且背后没有进行任何类型转换魔法。

例如，为什么Func<Dog, Pet>可以被Func<Pet, Eagle>替代？因为Func<Dog, Pet>在Pet中是协变的，这意味着你可以返回一个Pet的派生类型，即Eagle，因为Eagle是一种Pet。同样的思路表明，Func<Dog, Pet>在Dog中是逆变的，因此任何对Pet的操作也适用于Dog，因为Dog是从Pet派生的。因此，Func<Pet, Eagle>是Func<Dog, Pet>的一个良好替代。

## 用户类型的变体

显然，你不局限于仅使用具有变体类型参数的现有泛型类型。你可以创建自己的泛型接口和委托。你可以使用in修饰符表示逆变，使用out修饰符表示协变类型参数。没有修饰符时，类型参数保持不变。

例如，考虑以下声明：

```csharp
public interface IMyOperations<in T, U, V> { ... }
public delegate X MyDelegate<in T, U, out X>(T t, U u);
```

在这里，X是协变的，T是逆变的，U和V是不变的类型参数。

编译器会检查以确保你遵循变体类型参数的规则。例如，在以下接口声明中，所有方法声明都是无效的，因为一个或多个逆变类型参数位于输出位置：

```csharp
public interface IMyOperations<in T, in U, V>
{
    T OutputUnsafeOp1();
    U[] OutputUnsafeOp2();
    List<T> OutputUnsafeOp3();
    Func<V, U> OutputUnsafeOp4();
    void OutputUnsafeOp5(out T t);
    void OutputUnsafeOp6(ref Func<V, U> t);
}
```

同样，在以下接口定义中，所有操作都是无效的，因为协变类型参数位于输入位置：

```csharp
public interface IMyOperations<out T, U>
{
    void InputUnsafeOp1(T t);
    U InputUnsafeOp2(T[] t);
    Func<V, U> InputUnsafeOp3(out T t);
    void InputUnsafeOp4(U u, ref T t);
}
```

