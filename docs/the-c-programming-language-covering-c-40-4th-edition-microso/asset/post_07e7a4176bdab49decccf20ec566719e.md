
Here, a compiler-generated class is created for each statement block in which locals are captured, such that the locals in the different blocks can have independent lifetimes. An instance of `__Locals2`, the compiler-generated class for the inner statement block, contains the local variable z and a field that references an instance of `__Locals1`. An instance of `__Locals1`, the compiler-generated class for the outer statement block, contains the local variable y and a field that references this of the enclosing function member. With these data structures, it is possible to reach all captured outer variables through an instance of `__Locals2`, and the code of the anonymous function can thus be implemented as an instance method of that class.

> **BILL WAGNER** If F() returned an instance of D, the lives of all the variables this function captures would be extended.

```csharp
class Test
{
    void F()
    {
        __Locals1 __locals1 = new __Locals1();
        __locals1.__this = this;
        __locals1.y = 123;
        for (int i = 0; i < 10; i++)
        {
            __Locals2 __locals2 = new __Locals2();
            __locals2.__locals1 = __locals1;
            __locals2.z = i * 2;
            D d = new D(__locals2.__Method0);
        }
    }

    class __Locals1
    {
        public Test __this;
        public int y;
    }

    class __Locals2
    {
        public __Locals1 __locals1;
        public int z;

        public void __Method0() {
            Console.WriteLine(__locals1.__this.x + __locals1.y + z);
        }
    }
}
```

The same technique applied here to capture local variables can also be used when converting anonymous functions to expression trees. References to the compiler-generated objects can be stored in the expression tree, and access to the local variables can be represented as field accesses on these objects. The advantage of this approach is that it allows the “lifted” local variables to be shared between delegates and expression trees.

> **ERIC LIPPERT** A downside of this implementation technique (and a disadvantage shared by many implementations of many languages that have similar closure semantics) is that two different anonymous functions in the same method that are closed over two different local variables cause the lifetimes of both variables to be extended to match the lifetime of the longest-lived delegate.

Suppose you have two local variables, expensive and cheap, and two delegates, one closed over each variable:

```csharp
D longlived = ()=>cheap;
D shortlived = ()=>expensive;
```

The lifetime of expensive is at least as long as the lifetime of the object referred to by longlived, even though expensive is not actually used by longlived. A more sophisticated implementation would partition closed-over variables into separate compiler-generated classes and avoid this problem.

## 6.6 Method Group Conversions

An implicit conversion (§6.1) exists from a method group (§7.1) to a compatible delegate type. Given a delegate type D and an expression E that is classified as a method group, an implicit conversion exists from E to D if E contains at least one method that is applicable in its normal form (§7.5.3.1) to an argument list constructed by use of the parameter types and modifiers of D, as described in the following.

The compile-time application of a conversion from a method group E to a delegate type D is described in the following. Note that the existence of an implicit conversion from E to D does not guarantee that the compile-time application of the conversion will succeed without error.

> **VLADIMIR RESHETNIKOV** In particular, it is possible that overload resolution will pick the best function member containing a delegate type in its signature, while an implicit conversion from a method group, provided as the corresponding argument, to that delegate type will result in a compile-time error. This situation may occur, for instance, because overload resolution cannot find the single best method in that group. Even if the best method is found, constraints on its type parameters might be violated, or the method might not be compatible with the delegate type, or it might be an instance method referenced in a static context.

- A single method `M` is selected corresponding to a method invocation (§7.6.5.1) of the form `E(A)`, with the following modifications:
  - The argument list `A` is a list of expressions, each classified as a variable and with the type and modifier (ref or out) of the corresponding parameter in the *formal-parameter-list* of `D`.
  - The candidate methods considered are only those methods that are applicable in their normal form (§7.5.3.1), not those applicable only in their expanded form.
- If the algorithm of §7.6.5.1 produces an error, then a compile-time error occurs. Otherwise, the algorithm produces a single best method `M` having the same number of parameters as `D` and the conversion is considered to exist.
- The selected method `M` must be compatible (§15.2) with the delegate type `D`; otherwise, a compile-time error occurs.
- If the selected method `M` is an instance method, the instance expression associated with `E` determines the target object of the delegate.
- If the selected method `M` is an extension method, which is denoted by means of a member access on an instance expression, that instance expression determines the target object of the delegate.
- The result of the conversion is a value of type `D`—namely, a newly created delegate that refers to the selected method and target object.

Note that this process can lead to the creation of a delegate to an extension method, if the algorithm of §7.6.5.1 fails to find an instance method but succeeds in processing the invocation of `E(A)` as an extension method invocation (§7.6.5.2). A delegate thus created captures the extension method as well as its first argument.

> **VLADIMIR RESHETNIKOV** If the first parameter of an extension method converted to a delegate type is of a value type or type parameter not known to be a reference type (§10.1.5), a compile-time error occurs.

If an instance method declared in `System.Nullable<T>` is converted to a delegate type, a compile-time error occurs as well.

The following example demonstrates method group conversions:

```csharp
delegate string D1(object o);
delegate object D2(string s);
delegate object D3();
delegate string D4(object o, params object[] a);
```

## 6. Conversions

```csharp
delegate string D5(int i);

class Test
{
    static string F(object o) {...}
    static void G() {
        D1 d1 = F;      // Okay
        D2 d2 = F;      // Okay
        D3 d3 = F;      // Error: not applicable
        D4 d4 = F;      // Error: not applicable in normal form
        D5 d5 = F;      // Error: applicable but not compatible
    }
}
```

The assignment to **d1** implicitly converts the method group **F** to a value of type **D1**.

The assignment to **d2** shows how it is possible to create a delegate to a method that has less derived (contravariant) parameter types and a more derived (covariant) return type.

The assignment to **d3** shows how no conversion exists if the method is not applicable.

The assignment to **d4** shows how the method must be applicable in its normal form.

The assignment to **d5** shows how parameter and return types of the delegate and method are allowed to differ only for reference types.

As with all other implicit and explicit conversions, the cast operator can be used to explicitly perform a method group conversion. Thus the example

```csharp
object obj = new EventHandler(myDialog,OkClick);
```

could instead be written

```csharp
object obj = (EventHandler)myDialog.OkClick;
```

Method groups may influence overload resolution, and participate in type inference. See §7.5 for further details.

The runtime evaluation of a method group conversion proceeds as follows:

- If the method selected at compile time is an instance method, or if it is an extension method that is accessed as an instance method, the target object of the delegate is determined from the instance expression associated with *E*:
  - The instance expression is evaluated. If this evaluation causes an exception, no further steps are executed.
  - If the instance expression is of a *reference-type*, the value computed by the instance expression becomes the target object. If the selected method is an instance method
