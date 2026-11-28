
If T is known to be a reference type, all of these conversions are classified as explicit reference conversions (§6.2.4). If T is *not* known to be a reference type, these conversions are classified as unboxing conversions (§6.2.5).

> **JOSEPH ALBAHARI** The behavior of conversions involving type parameters can be further illustrated with the following method:
> 
> `static T Cast<T>(object value) { return (T)value; }`
> 
> This method can perform a reference conversion or an unboxing, or user-defined conversion:
> 
> ```
> string s = Cast<string>("s"); // Okay - reference conversion
> int i = Cast<int>(3); // Okay - unboxing
> long l = Cast<long>(3); // InvalidCastException: attempts
> // an unboxing instead of an
> // int->long numeric conversion
> ```
> 
> An identical situation arises in the method System.Linq.Enumerable.Cast, which is a standard query operator in Microsoft's LINQ implementation.

The above rules do not permit a direct explicit conversion from an unconstrained type parameter to a non-interface type, which might be surprising. The reason for this rule is to prevent confusion and make the semantics of such conversions clear. For example, consider the following declaration:

```
class X<T>
{
    public static long F(T t) {
        return (long)t; // Error
    }
}
```

If the direct explicit conversion of t to int were permitted, one might easily expect that X<int>.F(7) would return 7l. However, it would not, because the standard numeric conversions are considered only when the types are known to be numeric at binding time. To make the semantics clear, the above example must instead be written:

```
class X<T>
{
    public static long F(T t) {
        return (long)(object)t; // Okay, but works only when T is long
    }
}
```

This code will now compile but executing X<int>.F(7) would then throw an exception at runtime, because a boxed int cannot be converted directly to a long.

## 6.2.8 User-Defined Explicit Conversions

A user-defined explicit conversion consists of an optional standard explicit conversion, followed by execution of a user-defined implicit or explicit conversion operator, followed by another optional standard explicit conversion. The exact rules for evaluating user-defined explicit conversions are described in §6.4.5.

> > **ERIC LIPPERT** The conversions that “sandwich” the user-defined conversion are explicit conversions and, therefore, might fail themselves. Thus a user-defined explicit conversion has three potential points of failure at runtime, not just one.
> >
> > Even so, at least the sandwiching conversions are never user-defined conversions themselves. For example, if there is a user-defined explicit conversion from X to Y, and a user-defined explicit conversion from Y to Z, then an attempt to cast X to Z will not succeed.
> >
> > That said, the chain of explicit conversions can get quite long in contrived scenarios. For example, consider a struct Foo with a user-defined explicit conversion from Foo? to decimal. A cast on an expression of type Foo to type int? will convert Foo to Foo?, then Foo? to decimal, then decimal to int, and then int to int?.

## 6.3 Standard Conversions

The standard conversions are those predefined conversions that can occur as part of a user-defined conversion.

### 6.3.1 Standard Implicit Conversions

The following implicit conversions are classified as standard implicit conversions:

- Identity conversions (§6.1.1).
- Implicit numeric conversions (§6.1.2).
- Implicit nullable conversions (§6.1.4).
- Implicit reference conversions (§6.1.6).
- Boxing conversions (§6.1.7).
- Implicit constant expression conversions (§6.1.8).
- Implicit conversions involving type parameters (§6.1.10).

The standard implicit conversions specifically exclude user-defined implicit conversions.

## 6. Conversions

### 6.3.2 Standard Explicit Conversions

The standard explicit conversions are all standard implicit conversions plus the subset of the explicit conversions for which an opposite standard implicit conversion exists. In other words, if a standard implicit conversion exists from a type A to a type B, then a standard explicit conversion exists from type A to type B and from type B to type A.

> VLADIMIR RESHETNIKOV For example, the predefined explicit numeric conversions from `double` to `decimal` and from `decimal` to `double` are not standard explicit conversions.

## 6.4 User-Defined Conversions

C# allows the predefined implicit and explicit conversions to be augmented by *user-defined conversions*. User-defined conversions are introduced by declaring conversion operators (§10.10.3) in class and struct types.

> BILL WAGNER Conversions, in general, imply that multiple types are somehow interchangeable. That notion, in turn, implies that one or more of the types may not be necessary. As you write more conversion methods, consider whether you might have created multiple types that serve the same purpose.
> 
> When you write conversions for reference types, be sure to preserve the property that the result of a reference conversion always refers to the same object as the source.

### 6.4.1 Permitted User-Defined Conversions

C# permits only certain user-defined conversions to be declared. In particular, it is not possible to redefine an already existing implicit or explicit conversion.

For a given source type S and target type T, if S or T are nullable types, let S₀ and T₀ refer to their underlying types; otherwise, S₀ and T₀ are equal to S and T, respectively. A class or struct is permitted to declare a conversion from a source type S to a target type T only if all of the following are true:

- S₀ and T₀ are different types.
- Either S₀ or T₀ is the class or struct type in which the operator declaration takes place.
- Neither S₀ nor T₀ is an interface-type.
- Excluding user-defined conversions, a conversion does not exist from S to T or from T to S.

The restrictions that apply to user-defined conversions are discussed further in §10.10.3.

### 6.4.2 Lifted Conversion Operators

Given a user-defined conversion operator that converts from a non-nullable value type S to a non-nullable value type T, a lifted conversion operator exists that converts from S? to T?. This lifted conversion operator performs an unwrapping from S? to S, followed by the user-defined conversion from S to T, followed by a wrapping from T to T?, except that a null-valued S? converts directly to a null-valued T?.

A lifted conversion operator has the same implicit or explicit classification as its underlying user-defined conversion operator. The term “user-defined conversion” applies to the use of both user-defined and lifted conversion operators.

### 6.4.3 Evaluation of User-Defined Conversions

A user-defined conversion converts a value from its type, called the source type, to another type, called the target type. Evaluation of a user-defined conversion centers on finding the most specific user-defined conversion operator for the particular source and target types. This determination is broken into several steps:

- Finding the set of classes and structs from which user-defined conversion operators will be considered. This set consists of the source type and its base classes and the target type and its base classes (with the implicit assumptions that only classes and structs can declare user-defined operators, and that non-class types have no base classes). For the purposes of this step, if either the source or target type is a nullable-type, their underlying type is used instead.

- From that set of types, determining which user-defined and lifted conversion operators are applicable. For a conversion operator to be applicable, it must be possible to perform a standard conversion (§6.3) from the source to the operand type of the operator, and it must be possible to perform a standard conversion from the result type of the operator to the target type.

- From the set of applicable user-defined operators, determining which operator is unambiguously the most specific. In general terms, the most specific operator is the one whose operand type is “closest” to the source type and whose result type is “closest” to the target type. User-defined conversion operators are preferred over lifted conversion operators. The exact rules for establishing the most specific user-defined conversion operator are defined in the following sections.
