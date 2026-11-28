
## 10.6.6 Abstract Methods

When an instance method declaration includes an abstract modifier, that method is said to be an *abstract method*. Although an abstract method is implicitly also a virtual method, it cannot have the modifier virtual.

An abstract method declaration introduces a new virtual method but does not provide an implementation of that method. Instead, nonabstract derived classes are required to provide their own implementation by overriding that method. Because an abstract method provides no actual implementation, the *method-body* of an abstract method simply consists of a semicolon.

Abstract method declarations are permitted only in abstract classes (§10.1.1.1).

In the example

```
public abstract class Shape
{
    public abstract void Paint(Graphics g, Rectangle r);
}

public class Ellipse: Shape
{
    public override void Paint(Graphics g, Rectangle r) {
        g.DrawEllipse(r);
    }
}

public class Box: Shape
{
    public override void Paint(Graphics g, Rectangle r) {
        g.DrawRect(r);
    }
}
```

the Shape class defines the abstract notion of a geometrical shape object that can paint itself. The Paint method is abstract because there is no meaningful default implementation. The Ellipse and Box classes are concrete Shape implementations. Because these classes are nonabstract, they are required to override the Paint method and provide an actual implementation.

It is a compile-time error for a *base-access* (§7.6.8) to reference an abstract method. In the example

```
abstract class A
{
    public abstract void F();
}
```

```
class B: A
{
    public override void F() {
        base.F(); // Error: base.F is abstract
    }
}
```

a compile-time error is reported for the base.F() invocation because it references an abstract method.

An abstract method declaration is permitted to override a virtual method. This allows an abstract class to force reimplementation of the method in derived classes, and makes the original implementation of the method unavailable. In the example

```
using System;

class A
{
    public virtual void F() {
        Console.WriteLine("A.F");
    }
}

abstract class B: A
{
    public abstract override void F();
}

class C: B
{
    public override void F() {
        Console.WriteLine("C.F");
    }
}
```

class A declares a virtual method, class B overrides this method with an abstract method, and class C overrides the abstract method to provide its own implementation.

> **MAREK SAFAR** There are no visibility restrictions on abstract methods except that they cannot be private. That access choice can cause trouble when someone accidentally declares an internal abstract method within a public abstract class; such a class, even though it is declared public, cannot be used outside the class assembly.

## 10.6.7 External Methods

When a method declaration includes an extern modifier, that method is said to be an external method. External methods are implemented externally, typically using a language other than C#. Because an external method declaration provides no actual implementation, the *method-body* of an external method simply consists of a semicolon. An external method may not be generic.

The `extern` modifier is typically used in conjunction with the `DllImport` attribute (§17.5.1), allowing external methods to be implemented by Dynamic Link Libraries (DLLs). The execution environment may support other mechanisms whereby implementations of external methods can be provided.

When an external method includes a `DllImport` attribute, the method declaration must also include a `static` modifier. This example demonstrates the use of the `extern` modifier and the `DllImport` attribute:

```
using System.Text;
using System.Security.Permissions;
using System.Runtime.InteropServices;

class Path
{
    [DllImport("kernel32", SetLastError=true)]
    static extern bool CreateDirectory(string name, SecurityAttribute sa);

    [DllImport("kernel32", SetLastError=true)]
    static extern bool RemoveDirectory(string name);

    [DllImport("kernel32", SetLastError=true)]
    static extern int GetCurrentDirectory(int bufSize, StringBuilder buf);

    [DllImport("kernel32", SetLastError=true)]
    static extern bool SetCurrentDirectory(string name);
}
```

## 10.6.8 Partial Methods

When a method declaration includes a `partial` modifier, that method is said to be a _partial method_. Partial methods can be declared only as members of partial types (§10.2) and are subject to a number of restrictions. Partial methods are further described in §10.2.7.

## 10.6.9 Extension Methods

When the first parameter of a method includes the `this` modifier, that method is said to be an _extension method_. Extension methods can be declared only in nongeneric, non-nested static classes. The first parameter of an extension method can have no modifiers other than `this`, and the parameter type cannot be a pointer type.

> **PETER SESTOFT** The parameter type also cannot be dynamic (although that would really just mean object). But it can be T, where T is a type parameter of the extension method, like so:
>
> public static void Foo<T>(this T x) { ... }
>
> This is potentially useful, especially if T has a type constraint and there are more parameters whose type involves T.

The following is an example of a static class that declares two extension methods:

```
using System;
public static class Extensions
{
    public static int ToInt32(this string s) {
        return Int32.Parse(s);
    }
    public static T[] Slice<T>(this T[] source, int index, int count) {
        if (index < 0 || count < 0 || source.Length - index < count)
            throw new ArgumentException();
        T[] result = new T[count];
        Array.Copy(source, index, result, 0, count);
        return result;
    }
}
```

An extension method is a regular static method. In addition, where its enclosing static class is in scope, an extension method can be invoked using instance method invocation syntax (§7.6.5.2), using the receiver expression as the first argument.

The following program uses the extension methods declared above:

```
static class Program
{
    static void Main() {
        string[] strings = { "1", "22", "333", "4444" };
        foreach (string s in Extensions.Slice(strings, 1, 2)) {
            Console.WriteLine(Extensions.ToInt32(s));
        }
    }
}
```

The Slice method is available on the string[], and the ToInt32 method is available on string, because they have been declared as extension methods. The meaning of the program is the same as the following, using ordinary static method calls:

```
static class Program
{
    static void Main() {
        string[] strings = { "1", "22", "333", "4444" };
        foreach (string s in Extensions.Slice(strings, 1, 2)) {
            Console.WriteLine(Extensions.ToInt32(s));
        }
    }
}
```

> **PETER SESTOFT** The Slice extension method is generic: It works on any array of T, regardless of which type parameter T is. You can also define generic extension methods that involve type bounds (method Issorted below) and extension methods that work on particular type instances of a generic type (method ConcatWith). The latter also shows that an extension method may, of course, have default arguments (§10.6.1):
>
> ```csharp
> public static bool Issorted<T>(this IEnumerable<T> xs)
>     where T : IComparable<T>
> {
>     ...
> }
>
> public static string ConcatWith(this IEnumerable<String> xs, string glue = ", ")
> {
>     ...
> }
> ```

> **CHRIS SELLS** On the one hand, extension methods are a great way to add methods that a type designer forgot, while still keeping the syntax as if the designer had your every whim in mind. On the other hand, these methods are easy to abuse. I saw an extension method on object in an experimental system once, and it became an ongoing joke in our group to see if we could top it for confusing design.

> **PETER SESTOFT** Here’s a shot at a most widely applicable extension method. Any attempt at calling a nonexistent method tostring, with lowercase t, on any object, with any number of arguments of any type, will call this instead:
>
> ```csharp
> public static string tostring(this object x, params object[] args) {
>     return "Make that ToString(), mate!";
> }
> ```
>
> Extension methods are non-virtual and do not override anything; hence one cannot replace the ToString method (with uppercase T) of an existing type YourType by declaring an extension method. The following declaration is legal but has no effect. A call o.ToString() will pick up Object.ToString() or some method that overrides or hides it, not this one:
>
> ```csharp
> public static string ToString(this YourType x) { ... }
> ```
