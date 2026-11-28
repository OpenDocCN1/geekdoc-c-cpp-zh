
```
unary-operator-declarator:
    type operator overloadable-unary-operator ( type identifier )
```

```
overloadable-unary-operator: one of
    + - ! ~ ++ -- true false
```

```
binary-operator-declarator:
    type operator overloadable-binary-operator ( type identifier , type identifier )
```

```
overloadable-binary-operator:
    +
    -
    *
    /
    %
    &
    |
    ^
    <<
    >>
    ==
    !=
    >
    <
    >=
    <=
```

```
conversion-operator-declarator:
    implicit operator type ( type identifier )
    explicit operator type ( type identifier )
```

```
operator-body:
    block
    ;
```

There are three categories of overloadable operators: unary operators (§10.10.1), binary operators (§10.10.2), and conversion operators (§10.10.3).

When an operator declaration includes an extern modifier, the operator is said to be an external operator. Because an external operator provides no actual implementation, its operator-body consists of a semicolon. For all other operators, the operator-body consists of a block, which specifies the statements to execute when the operator is invoked. The block of an operator must conform to the rules for value-returning methods described in §10.6.10.

The following rules apply to all operator declarations:

- An operator declaration must include both a public and a static modifier.
- The parameter(s) of an operator must be value parameters. It is a compile-time error for an operator declaration to specify ref or out parameters.
- The signature of an operator (§10.10.1, §10.10.2, §10.10.3) must differ from the signatures of all other operators declared in the same class.
- All types referenced in an operator declaration must be at least as accessible as the operator itself (§3.5.4).
- It is an error for the same modifier to appear multiple times in an operator declaration.

Each operator category imposes additional restrictions, as described in the following sections.

Like other members, operators declared in a base class are inherited by derived classes. Because operator declarations always require the class or struct in which the operator is declared to participate in the signature of the operator, it is not possible for an operator declared in a derived class to hide an operator declared in a base class. Thus the new modifier is never required, and therefore never permitted, in an operator declaration.

Additional information on unary and binary operators can be found in §7.3.

Additional information on conversion operators can be found in §6.4.

## 10.10.1 Unary Operators

The following rules apply to unary operator declarations, where T denotes the instance type of the class or struct that contains the operator declaration:

- A unary +, -, !, or ~ operator must take a single parameter of type T or T? and can return any type.
- A unary ++ or -- operator must take a single parameter of type T or T? and must return that same type or a type derived from it.
- A unary true or false operator must take a single parameter of type T or T? and must return type bool.

The signature of a unary operator consists of the operator token (+, -, !, ~, ++, --, true, or false) and the type of the single formal parameter. The return type is not part of a unary operator's signature, nor is the name of the formal parameter.

The true and false unary operators require pairwise declaration. A compile-time error occurs if a class declares one of these operators without also declaring the other. The true and false operators are described further in §7.12.2 and §7.20.

The following example shows an implementation and subsequent usage of operator `++` for an integer vector class:

```csharp
public class IntVector
{
    public IntVector(int length) {...}
    public int Length (...) // Read-only property
    public int this[int index] {...} // Read-write indexer
    public static IntVector operator ++(IntVector iv) {
        IntVector temp = new IntVector(iv.Length);
        for (int i = 0; i < iv.Length; i++)
            temp[i] = iv[i] + 1;
        return temp;
    }
}
class Test
{
    static void Main() {
        IntVector iv1 = new IntVector(4); // Vector of 4 x 0
        IntVector iv2;
        iv2 = iv1++; // iv2 contains 4 x 0, iv1 contains 4 x 1
        iv2 = ++iv1; // iv2 contains 4 x 2, iv1 contains 4 x 2
    }
}
```

Note how the operator method returns the value produced by adding 1 to the operand, just like the postfix increment and decrement operators (§7.6.9) and the prefix increment and decrement operators (§7.7.5). Unlike in C++, this method need not modify the value of its operand directly. In fact, modifying the operand value would violate the standard semantics of the postfix increment operator.

## 10.10.2 Binary Operators

The following rules apply to binary operator declarations, where `T` denotes the instance type of the class or struct that contains the operator declaration:

- A binary nonshift operator must take two parameters, at least one of which must have type `T` or `T?`, and can return any type.
- A binary `<<` or `>>` operator must take two parameters, the first of which must have type `T` or `T?` and the second of which must have type `int` or `int?`, and can return any type.

The signature of a binary operator consists of the operator token (+, -, *, /, %, &, |, ^, <<, >>, ==, !=, >, <, >=, or <=) and the types of the two formal parameters. The return type and the names of the formal parameters are not part of a binary operator’s signature.

Certain binary operators require pairwise declaration. For every declaration of either operator of a pair, there must be a matching declaration of the other operator of the pair. Two operator declarations match when they have the same return type and the same type for each parameter. The following operators require pairwise declaration:

- operator == and operator !=
- operator > and operator <
- operator >= and operator <=

> ERIC LIPPERT It is tempting to make a comparison operator on class Clothing that can represent Socks, Shirts, Tie, and Hat, and then define a user-defined comparison that makes Socks < Shirts < Shirt < Tie, and everything else equal. The hope is that sorting an array of these items will produce a sensible ordering—that Socks always go on before Shoes, Shirts go on before Ties, but everything else can be in any order. But this comparison is not logically consistent: If Hat equals Socks, Hat equals Shoes, and Socks is smaller than Shoes then logically Hat must be smaller than Hat, which is nonsensical. Most sorting algorithms are written with the assumption that the comparison operator defines a total ordering; some algorithms crash, run forever, or give nonsensical results when given a broken comparison operator. If you want to implement a partial order sort, it is wise to do it via some mechanism other than overloading the comparison operators.

## 10.10.3 Conversion Operators

A conversion operator declaration introduces a user-defined conversion (§6.4), which augments the predefined implicit and explicit conversions.

A conversion operator declaration that includes the implicit keyword introduces a user-defined implicit conversion. Implicit conversions can occur in a variety of situations, including function member invocations, cast expressions, and assignments. This is described further in §6.1.

> BILL WAGNER Implicit conversions should always succeed and never lose information because they will be called automatically, without the client coders knowing it. Implicit conversions should never involve expensive operations for the same reason.

> > **JON SKEET** As noted in §6.1.2, some implicit conversions from integral types to float or double can lose information. That possibility shouldn't be used as an excuse for your own user-defined implicit conversions losing information, though.

A conversion operator declaration that includes the `explicit` keyword introduces a user-defined explicit conversion. Explicit conversions can occur in cast expressions, and are described further in §6.2.

> > **BILL WAGNER** In contrast to implicit conversions, explicit conversions can fail, or can lose information, because the user must explicitly ask for the conversion.

A conversion operator converts from a source type, indicated by the parameter type of the conversion operator, to a target type, indicated by the return type of the conversion operator.

For a given source type S and target type T, if S or T are nullable types, let S0 and T0 refer to their underlying types; otherwise, S0 and T0 are equal to S and T, respectively. A class or struct is permitted to declare a conversion from a source type S to a target type T only if all of the following are true:

- S0 and T0 are different types.
- Either S0 or T0 is the class or struct type in which the operator declaration takes place.
- Neither S0 nor T0 is an `interface-type`.
- Excluding user-defined conversions, a conversion does not exist from S to T or from T to S.

For the purposes of these rules, any type parameters associated with S or T are considered to be unique types that have no inheritance relationship with other types, and any constraints on those type parameters are ignored.

In the example

```csharp
class C<T> {...}
class D<T>: C<T>
{
    public static implicit operator C<int>(D<T> value) {...} // Okay
    public static implicit operator C<string>(D<T> value) {...} // Okay
    public static implicit operator C<T>(D<T> value) {...} // Error
}
```
