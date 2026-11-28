+   6.

![](bbox=[0.0, 0.35, 0.05, 0.5])

# 6.1.8  **Implicit Dynamic Conversions**

An implicit dynamic conversion exists from an expression of type `dynamic` to any type T. The conversion is dynamically bound (§7.2.2), which means that an implicit conversion will be sought at runtime from the runtime type of the expression to T. If no conversion is found, a runtime exception is thrown.

> VLADIMIR RESHETNIKOV  This does not imply that an implicit conversion from **type** `dynamic` to any type T exists—which is an important difference in some overload resolution scenarios:
> 
> ```csharp
> class A
> {
>     static void Foo(string x) { }
>     static void Foo(dynamic x) { }
> 
>     static void Main()
>     {
>         Foo(null);
>     }
> }
> ```
> 
> The overloaded `Foo(string x)` is better than `Foo(dynamic x)`, because there is an implicit conversion from `string` to `dynamic`, but *not* from `dynamic` to `string`.

Note that this implicit conversion seemingly violates the advice in the beginning of §6.1 that an implicit conversion should never cause an exception. However, it is not the conversion itself, but the *finding* of the conversion, that causes the exception. The risk of runtime exceptions is inherent in the use of dynamic binding. If dynamic binding of the conversion is not desired, the expression can be first converted to `object`, and then to the desired type.

The following example illustrates implicit dynamic conversions:

```
```csharp
object o    = "object"
dynamic d   = "dynamic";

string s1 = o; // Fails at compile time: no conversion exists
string s2 = d; // Compiles and succeeds at runtime
int i     = d; // Compiles but fails at runtime: no conversion exists
```
```

The assignments to s2 and i both employ implicit dynamic conversions, where the binding of the operations is suspended until runtime. At runtime, implicit conversions are sought from the runtime type of d – `string` – to the target type. A conversion is found to `string` but not to `int`.