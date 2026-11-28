# 7. Expressions

except that E is evaluated only once. The compiler can be expected to optimize E as T to perform at most one dynamic type check as opposed to the two dynamic type checks implied by the expansion above.

If the compile-time type of E is dynamic, unlike the cast operator, the as operator is not dynamically bound (§7.2.2). Therefore the expansion in this case is

E is T ? (T)(object)(E) : (T)null

Note that some conversions, such as user-defined conversions, are not possible with the as operator and should instead be performed using cast expressions.

In the example

```
```text
class X
{
    public string F(object o) {
        return o as string;
        // Okay: string is a reference type
    }

    public T G<T>(object o) where T : Attribute {
        return o as T;
        // Okay: T has a class constraint
    }

    public U H<U>(object o) {
        return o as U;
        // Error: U is unconstrained
    }
}
```
```

the type parameter T of G is known to be a reference type, because it has the class constraint. The type parameter U of H is not known, however; hence the use of the as operator in H is disallowed.

> **CHRIS SELLS** If you’re using FxCop (and you should be!) out of the box, it doesn’t like it when you do this:
> 
> ```csharp
> if( x is Foo ) { ((Foo)x).DoFoo(); }
> ```
> 
> Instead, it prefers that you do this:
> 
> ```csharp
> Foo foo = x as Foo;
> if( foo != null ) { foo.DoFoo(); }
> ```
> 
> Why? Because is, as, and casting are all essentially the same underlying .NET operation, so it’s better that you perform the operation once, check the result for null, and then do something with the non-null result than that you perform the operation twice.

354

7.  Expressions