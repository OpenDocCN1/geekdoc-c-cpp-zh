
IEnumerable<Pet> dogsAsPets = dogs.Cast<Pet>();
IEnumerable<Pet> macawsAsPets = macaws.Cast<Pet>();
var youngsters = from pet in Pet.ShackUpWith(dogsAsPets, macawsAsPets)
                 where pet.Age < 5
                 select pet;

It is much simpler with C# 4.0, isn't it?

## Contravariance

Contravariance also works with generic interfaces and delegates in C# 4.0. Create a console application and name it ContravarianceSample. Add the Animal.cs file to the project with the code in Listing 24-6.

## LISTING 24-6: Animals.cs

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

Code file [Animals.cs] available for download at Wrox.com

Modify the Program.cs file, as shown in Listing 24-7.

## LISTING 24-7: Program.cs of ContravarianceSample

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

Code file [Program.cs] available for download at Wrox.com

Although the CompareWithOther method in Elephant takes an IComparable<Elephant> instance as its first parameter, it still works in C# 4.0 with an Elephant instance, in spite of the fact that Elephant does not implement IComparable<Elephant>. Elephant indirectly (through Animal) implements IComparable<Animal> that can substitute IComparable<Elephant>. This is because the definition of IComparable<T>:

```csharp
public interface IComparable<in T>
{
    int CompareTo(T other);
}
```

The type parameter T here uses the in variant modifier, restricting T to occur only in input positions, and, just as in case of the out modifier, the compiler will check the appropriate usage of T. This restriction provides (and, of course, it also can be proven) that the interface becomes contravariant in T, which means that an IComparable<X> is considered an IComparable<Y> if X has a reference conversion to Y.

In the example, Elephant has a reference conversion to Animal, and so IComparable<Elephant> can be substituted by IComparable<Animal>.

## A Few More Points on Variance

There are a few important things about the C# 4.0 implementation of variance you should be aware of. These can help you to understand the opportunities and limitations you have with this language version.

## Variance with Multiple Type Parameters

At first sight, many developers may think that to be covariant or contravariant is a property of a generic type. This is not true! Variance is property of type parameters in generic types. When you have a generic type, let's say MyType<T>, you cannot say "MyType is invariant, covariant or contravariant." What you can say is "MyType is invariant, covariant, or contravariant in T."

This means that you can actually have generic types that have both covariant and contravariant type parameters. Before you think this is theoretical and might not have practical reason, consider the fact that there are generic types frequently used with such a behavior.

The Func<> family of generic delegates is defined like this:

```csharp
public delegate TResult Func<in T, out TResult>(T arg);
public delegate TResult Func<in T1, in T2, out TResult>(T1 arg1, T2 arg2);
```

You can see that they have both kinds of type parameters. With a simple console application, it is pretty easy to show the power of the generic Func delegate.

Create a console application and name it FuncExample. Add a new Pet.cs file to the project with the code in Listing 24-8.

## LISTING 24-8: Pet.cs in FuncExample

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

Code file [Pet.cs] available for download at Wrox.com

You are going to use the Func<> delegate to define transformations among pets. Listing 24-9 shows the Program.cs file implementing this functionality.

## LISTING 24-9: Program.cs in FuncExample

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

## LISTING 24-9 (continued)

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

In the TransformMacawTo function, the Func<Macaw, Pet> delegate is used, while in the TransformDogTo function, a Func<Dog, Pet> argument is passed.

Two functions, TransformToDog and TransformToEagle, are responsible for performing the “magical change” of pets. The following lines of codes utilize variance:

```csharp
var macawsToDogs = TransformMacawTo(macaws, TransformToDog);
var macawsToEagles = TransformMacawTo(macaws, TransformToEagle);
var dogsToEagles = TransformDogTo(dogs, TransformToEagle);
```

In the first two TransformMacaw calls, the Func<Macaw, Pet> arguments are substituted with Func<Macaw, Dog> and Func<Pet, Eagle>, respectively. In the invocation of TransformDogTo, a Func<Pet, Eagle> is used instead of the Func<Pet, Pet>. It is entirely valid, strongly typed, and no type conversion magic is done behind the scenes.

Why can, for example, Func<Dog, Pet> be substituted with Func<Pet, Eagle>? The fact that Func<Dog, Pet> is covariant in Pet means that you can return a Pet derived type, namely Eagle, because an Eagle is a Pet. The same thinking says that Func<Dog, Pet> is contravariant in Dog, and so any operation with Pet also will work on Dog, because Dog is derived from Pet. Therefore, Func<Pet, Eagle> is a good substitution for Func<Dog, Pet>.

## Variance with User Types

Obviously, you are not constrained to using only the existing generic types with variant type parameters. You can create your own generic interfaces and delegates. You can use the in modifier for signifying a contravariant, and the out modifier for a covariant type parameter. Without a modifier, the type parameter remains invariant.

For example, consider the following declarations:

```csharp
public interface IMyOperations<in T, U, V> { ... }
public delegate X MyDelegate<in T, U, out X>(T t, U u);
```

Here, X is covariant, T is contravariant, and U and V are invariant type parameters.

The compiler checks to ensure that you keep within the rules for variant type parameters. For example, in the following interface declarations, all method declarations are invalid because one or more contravariant type parameters are in output positions:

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

Similarly, in the following interface definition, all operations are invalid because covariant type parameters are in input positions:

```csharp
public interface IMyOperations<out T, U>
{
    void InputUnsafeOp1(T t);
    U InputUnsafeOp2(T[] t);
    Func<V, U> InputUnsafeOp3(out T t);
    void InputUnsafeOp4(U u, ref T t);
}
```
