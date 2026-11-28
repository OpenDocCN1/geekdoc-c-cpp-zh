
An array creation expression permits instantiation of an array with elements of an array type, but the elements of such an array must be manually initialized. For example, the statement

```
int[][] a = new int[100];
```

creates a single-dimensional array with 100 elements of type int[]. The initial value of each element is null. It is not possible for the same array creation expression to also instantiate the subarrays, and the statement

```
int[][] a = new int[100][5]; // Error
```

results in a compile-time error. Instantiation of the subarrays must instead be performed manually, as in

```
int[][] a = new int[100][];
for (int i = 0; i < 100; ++i) a[i] = new int[5];
```

> > **BILL WAGNER** The comment below violates an FxCop rule, but does explain under which conditions you should violate that rule.

When an array of arrays has a “rectangular” shape—that is, when the subarrays are all of the same length—it is more efficient to use a multi-dimensional array. In the example above, instantiation of the array of arrays creates 101 objects—one outer array and 100 subarrays. In contrast,

```
int[,] = new int[100, 5];
```

creates only a single object—that is, a two-dimensional array—and accomplishes the allocation in a single statement.

> > **PETER SESTOFT** It is somewhat dubious for a language specification to contain statements about efficiency, which is a matter dealing with implementation, not semantics. Indeed, whereas it may be faster to allocate (and subsequently manage) a single block of 500 integers than 100 blocks of 5 integers, a matrix multiplication algorithm that works on the “slow” array-of-arrays representation may be faster than one that works on the “efficient” rectangular array representation—probably thanks to a combination of JIT-compiler cleverness and modern CPU architecture.

The following are examples of implicitly typed array creation expressions:

```
var a = new[] { 1, 10, 100, 1000 }; // int[]
var b = new[] { 1, 1.5, 2, 5 }; // double[]
var c = new[] { { "hello", null }, { "world", "" } }; // string[,]
var d = new[] { 1, "one", 2, "two" }; // Error
```

The last expression causes a compile-time error because neither int nor string is implicitly convertible to the other, so there is no best common type. An explicitly typed array creation expression must be used in this case—for example, specifying the type to be object[]. Alternatively, one of the elements can be cast to a common base type, which would then become the inferred element type.

Implicitly typed array creation expressions can be combined with anonymous object initializers (57.6.10.6) to create anonymously typed data structures. For example:

```
var contacts = new[] {
 new {
 Name = "Chris Smith",
 PhoneNumbers = new[] { "206-555-0101", "425-882-8880" }
 },
 new {
 Name = "Bob Harris",
 PhoneNumbers = new[] { "650-555-0199" }
 }
};
```

## 7.6.10.5 Delegate Creation Expressions

A delegate-creation-expression is used to create a new instance of a delegate-type.

```
delegate-creation-expression:
delegate-type ( expression )
```

The argument of a delegate creation expression must be a method group, an anonymous function, or a value of either the compile-time type dynamic or a delegate-type. If the argument is a method group, it identifies the method and, for an instance method, the object for which to create a delegate. If the argument is an anonymous function, it directly defines the parameters and method body of the delegate target. If the argument is a value, it identifies a delegate instance of which to create a copy.

If the expression has the compile-time type dynamic, the delegate-creation-expression is dynamically bound (57.2.2), and the rules below are applied at runtime using the runtime type of the expression. Otherwise, the rules are applied at compile time.

The binding-time processing of a delegate-creation-expression of the form new D(E), where D is a delegate-type and E is an expression, consists of the following steps:

- If E is a method group, the delegate creation expression is processed in the same way as a method group conversion (56.6) from E to D.

- If E is an anonymous function, the delegate creation expression is processed in the same way as an anonymous function conversion (56.5) from E to D.

- If E is a value, E must be compatible (§15.1) with D, and the result is a reference to a newly created delegate of type D that refers to the same invocation list as E. If E is not compatible with D, a compile-time error occurs.

The runtime processing of a delegate-creation-expression of the form new D(E), where D is a delegate-type and E is an expression, consists of the following steps:

- If E is a method group, the delegate creation expression is evaluated as a method group conversion (§6.6) from E to D.

- If E is an anonymous function, the delegate creation is evaluated as an anonymous function conversion from E to D (§6.5).

- If E is a value of a delegate-type:
  - E is evaluated. If this evaluation causes an exception, no further steps are executed.
  - If the value of E is null, a System.NullReferenceException is thrown and no further steps are executed.
  - A new instance of the delegate type D is allocated. If there is not enough memory available to allocate the new instance, a System.OutOfMemoryException is thrown and no further steps are executed.
  - The new delegate instance is initialized with the same invocation list as the delegate instance given by E.

The invocation list of a delegate is determined when the delegate is instantiated and then remains constant for the entire lifetime of the delegate. In other words, it is not possible to change the target callable entities of a delegate once it has been created. When two delegates are combined or one is removed from another (§15.1), a new delegate results; no existing delegate has its contents changed.

It is not possible to create a delegate that refers to a property, indexer, user-defined operator, instance constructor, destructor, or static constructor.

As described above, when a delegate is created from a method group, the formal parameter list and return type of the delegate determine which of the overloaded methods to select. In the example

```
delegate double DoubleFunc(double x);

class A
{
    DoubleFunc f = new DoubleFunc(Square);
    static float Square(float x) {
        return x * x;
    }
}

static double Square(double x) {
    return x * x;
}
```

The f field is initialized with a delegate that refers to the second Square method because that method exactly matches the formal parameter list and return type of DoubleFunc. Had the second Square method not been present, a compile-time error would have occurred.

## 7.6.10.6 Anonymous Object Creation Expressions

An anonymous-object-creation-expression is used to create an object of an anonymous type.

```
anonymous-object-creation-expression:
    new anonymous-object-initializer

anonymous-object-initializer:
    { member-declarator-list_opt }
    { member-declarator-list , }

member-declarator-list:
    member-declarator
    member-declarator-list , member-declarator

member-declarator:
    simple-name
    member-access
    base-access
    identifier = expression
```

> > VLADIMIR RESHETNIKOV A base-access can be a member-declarator only if it is of the form base.identifier; that is, no base indexer access is allowed here.

An anonymous object initializer declares an anonymous type and returns an instance of that type. An anonymous type is a nameless class type that inherits directly from object. The members of an anonymous type are a sequence of read-only properties inferred from the anonymous object initializer used to create an instance of the type. Specifically, an anonymous object initializer of the form

```
new { p1 = e1 , p2 = e2 , ... , pn = en }
```

declares an anonymous type of the form

```
class __Anonymous1
{
    private readonly T_1 f_1 ;
    private readonly T_2 f_2 ;
    ...
    private readonly T_n f_n ;

    public __Anonymous1(T_1 a_1, T_2 a_2,..., T_n a_n) {
        f_1 = a_1 ;
        f_2 = a_2 ;
        ...
        f_n = a_n ;
    }

    public T_1 p_1 { get { return f_1 ; } }
    public T_2 p_2 { get { return f_2 ; } }
    ...
    public T_n p_n { get { return f_n ; } }

    public override bool Equals(object o) { ... }
    public override int GetHashCode() { ... }
}
```

where each \(T_i\) is the type of the corresponding expression \(e_x\). The expression used in a *member-declarator* must have a type. Thus it is a compile-time error for an expression in a *member-declarator* to be null or an anonymous function. It is also a compile-time error for the expression to have an unsafe type.

> **ERIC LIPPERT** The actual code generated by the Microsoft implementation for an anonymous type is somewhat more complex than this discussion suggests because of the desire (mentioned later) to have structurally equivalent anonymous types be represented by the same type throughout a program. Because the field types could be protected nested types, it becomes difficult to figure out where exactly to generate the anonymous class so that it can be effectively shared among different derived types. For this reason, the Microsoft implementation actually generates a generic class and then constructs it with the appropriate type arguments.

The name of an anonymous type is automatically generated by the compiler and cannot be referenced in program text.

> **JON SKEET** Oxymoronic as it sounds, I would dearly love to see named anonymous types: classes that are as easy to express as anonymous types and that possess the same properties of immutability, natural equality, and type and name safety of properties—but with a name. Although many tools can “expand” anonymous types into equivalent normal classes, the concise expression of the type is lost at that point.
