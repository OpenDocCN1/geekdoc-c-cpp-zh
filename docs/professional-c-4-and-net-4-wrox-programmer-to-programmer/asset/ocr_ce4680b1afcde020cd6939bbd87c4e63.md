This will display the number 4, because an `int` is 4 bytes long.

If you are using the `sizeof` operator with complex types (and not primitive types), you will need to block the code within an `unsafe` block as illustrated here:

```
unsafe
{
    Console.WriteLine(sizeof(Customer));
}
```

Chapter 13 looks at unsafe code in more detail.

# ## The typeof Operator

The `typeof` operator returns a `System.Type` object representing a specified type. For example,
`typeof(string)` will return a `Type` object representing the `System.String` type. This is useful when you
want to use reflection to find information about an object dynamically. Chapter 14, “Reflection,” looks at
reflection.

# ## Nullable Types and Operators

Looking at the Boolean type, you have a true or false value that you can assign to this type. However, what
if you wanted to define the value of the type as undefined? This is where using nullable types can have a
distinct value to your applications. If you use nullable types in your programs, you must always consider
the effect a `null` value can have when used in conjunction with the various operators. Usually, when using a
unary or binary operator with nullable types, the result will be `null` if one or both of the operands is `null`.
For example:

```
int? a = null;
int? b = a + 4;    // b = null
int? c = a * 5;    // c = null
```

However, when comparing nullable types, if only one of the operands is `null`, the comparison will always
equate to false. This means that you cannot assume a condition is true just because its opposite is false,
as often happens in programs using non-nullable types. For example:

```
int? a = null;
int? b = -5;
if (a > b)
{
    Console.WriteLine("> a > b");
}
else
Console.WriteLine("< a < b");
```

> The possibility of a null value means that you cannot freely combine nullable and
> non-nullable types in an expression. This is discussed in the “Type Conversions”
> section later in this chapter.

# ## The Null Coalescing Operator

The null coalescing operator (??) provides a shorthand mechanism to cater to the possibility of `null` values
when working with nullable and reference types. The operator is placed between two operands — the first
operand must be a nullable type or reference type, and the second operand must be of the same type as the
first or of a type that is implicitly convertible to the type of the first operand. The null coalescing operator
evaluates as follows:

+   - If the first operand is not null, then the overall expression has the value of the first operand.

+   - If the first operand is null, then the overall expression has the value of the second operand.