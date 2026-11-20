
is invoked as if it were a delegate of type Action<Derived>, its argument must be of type Derived. This argument can always be passed safely to the underlying method, because the method's parameter is of type Base.

In general, a covariant type parameter can be applied as the return type of a delegate, and contravariant type parameters can be seen as parameter types.

Basically, both covariance and contravariance are referred to as variance. A generic type parameter that is not set as covariant or contravariant is referred to as invariant. A summary of facts about variance in the common language runtime:

- Variant type parameters are restricted to generic interface and generic delegate types.
- A generic interface or generic delegate type can have both covariant and contravariant type parameters.
- Variance applies only to reference types; if you specify a value type for a variant type parameter, that type parameter is invariant for the resulting constructed type.
- Variance does not apply to delegate combination. That is, given two delegates of types Action<Derived> and Action<Base> (Action(Of Derived) and Action(Of Base) in Visual Basic), you cannot combine the second delegate with the first, although the result would be type safe.
- Variance allows the second delegate to be assigned to a variable of type Action<Derived>, but delegates can combine only if their types match precisely.

Now let's take a look at the following example to elaborate covariant type parameters. The example defines two types: Base has a static method named PrintBases that takes an IEnumerable<Base> (IEnumerable(Of Base) in Visual Basic) and prints the elements. Derived inherits from Base. The example creates an empty List<Derived> (List(Of Derived) in Visual Basic) and demonstrates that this type can be passed to PrintBases and assigned to a variable of type IEnumerable<Base> without casting. List<T> implements IEnumerable<T>, which has a single covariant type parameter.

```csharp
using System;
using System.Collections.Generic;
class Base
{
    public static void PrintBases(IEnumerable<Base> bases)
    {
        foreach(Base b in bases)
        {
            Console.WriteLine(b);
        }
    }
}
class Derived : Base
{
    public static void Main()
    {
        List<Derived> dlist = new List<Derived>();
        Derived.PrintBases(dlist);
        IEnumerable<Base> bEnum = dlist;
    }
}
```

## Generic Interfaces with Contravariant Type Parameters

Several generic interfaces have contravariant type parameters; for instance: IComparer<T>, IComparable<T>, and IEqualityComparer<T>. These interfaces have only contravariant type parameters, so the type parameters are used only as parameter types in the members of the interfaces.

In order to explain how contravariant type parameters are used, let's take a look at the following example. The example defines an abstract (MustInherit in Visual Basic) Shape class with an Area property. It also defines a ShapeAreaComparer class that implements IComparer<Shape> (IComparer(Of Shape) in Visual Basic). The implementation of the IComparer<T>.Compare method is based on the value of the Area property, so ShapeAreaComparer can be used to sort Shape objects by area.

You can also observe how the Circle class inherits Shape and overrides Area. The example creates a SortedSet<T> of Circle objects, using a constructor that takes an IComparer<Circle> (IComparer(Of Circle) in Visual Basic). However, instead of passing an IComparer<Circle>, the example passes a ShapeAreaComparer object, which implements IComparer<Shape>. The example can pass a comparer of a less derived type (Shape) when the code calls for a comparer of a more derived type (Circle), because the type parameter of the IComparer<T> generic interface is contravariant.

At the same time, the parameter type of the method (Shape) is less derived than the type that is being passed (Circle), so the call is type safe. Contravariance enable ShapeAreaComparer to sort a collection of any single type, as well as a mixed collection of types, that derive from Shape.⁸
⁸ https://csisolutions.wordpress.com/tag/generic-type/, Wordpress

```csharp
using System;
using System.Collections.Generic;

abstract class Shape
{
    public virtual double Area { get {
    return 0; }}
}

class Circle : Shape
{
    private double r;
    public Circle(double radius) { r = radius; }
    public double Radius { get { return r; } }
    public override double Area { get {
    return Math.PI * r * r; }}
}

class ShapeAreaComparer : System.Collections.Generic.IComparer<Shape>
{
    int IComparer<Shape>.Compare(Shape a,
    Shape b)
    {
    if (a == null) return b == null ?
    0 : -1;
    return b == null? 1 : a.Area.CompareTo(b.Area);
    }
}
class Program
{
    static void Main()
    {
        // You can pass ShapeAreaComparer,
        // which implements IComparer<Shape>,
        // even though the constructor for
        // SortedSet<Circle> expects
        // IComparer<Circle>, because type
        // parameter T of IComparer<T> is
        // contravariant.
        SortedSet<Circle> circlesByArea =
        new SortedSet<Circle>(new ShapeAreaComparer())
        { new Circle(7.2), new Circle(100), null, new Circle(.01) };
        foreach (Circle c in circlesByArea)
        {
            Console.WriteLine(c == null? "null" :
            "Circle with area " + c.Area);
        }
    }
}
/* This code example produces the following
output:
null
Circle with area 0.00031458979
Circle with area 162.8613162095
Circle with area 31415.92653
*/
```

# Functional Programming and Lambdas in C#

## IN THIS CHAPTER

- Functional Programming
- Lambda Expression
- LINQ

We have covered Generics and its methods in the previous chapter, and now we are going to discuss Functional Programming. Functional Programming and its very concepts are becoming more critical to the software industry and data-driven applications. But to benefit from functional programming, we don’t have to use a strictly functional language like Haskell.

C# lets higher order functions through delegation. That means we can accept functions as parameters or return functions. In other words, functions are a first-class citizen in C#, which means we can structure together with a program in a functional manner just like functional languages.

Functional programming is older than computers. It came basically from mathematical logic (lambda calculus). In functional programming, we program with functions, and they don’t change or mutate anything. They map an input to output.

## FUNCTIONAL PROGRAMMING

Functional programming is a kind of programming paradigm in which one developer tries to bind everything in pure mathematical functions style. After a programmer manages to build the function and sends the function to the computer, it’s the computer’s turn to do its job. In general, the role of the computer is to evaluate the expression in the function and return the result. We can imagine that the computer acts as a calculator since it will analyze the expression from the function and yield the result to the user in a printed format. The calculator will evaluate a function composed of variables passed as parameters and expressions that form the body of the function. Their values substitute variables in the expression. We can give simple expressions and compound expressions using algebraic operators. Since expressions without assignments never alter the value, sub expressions need to be evaluated only once.

Suppose we have the expression 3 + 5 inside a function. The computer will return 8 as the result right after it thoroughly evaluates it. However, this is just a simple example of how the computer acts in evaluating an expression. A programmer can increase the computer's ability by creating a complex definition and expression inside the function. Not only can the computer evaluate the simple expression, but it can also evaluate the complex calculation, and expression is a declarative type of programming style. Its primary focus is how to solve instead of an imperative style where the exact direction is how to solve it. It uses expression instead of statements. An expression is evaluated to create a value, whereas a statement is executed to assign variables.

## Benefits of Functional Programming¹

- Pure functions make it simpler to reason about our code.

One of the most significant things that help us understand a piece of code better is to know where the source of change is. It is imperative because if we know for sure what a piece of code does and doesn't do, then we can alter our code with more conviction. Another benefit that this sort of code clarity can bring is when we need to find a problem in a system or debug.

- Testing pure functions are easier.
