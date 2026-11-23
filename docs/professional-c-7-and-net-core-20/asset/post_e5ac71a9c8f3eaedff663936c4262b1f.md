
an int. With dictionaries, the key can be used with the indexer. In the following sample, the string `first` is passed to the index operator to set this element in the dictionary and then the same string is passed to the indexer to retrieve this element:

```
var dict = new Dictionary<string, int>();
dict["first"] = 1;
int x = dict["First"];
```

> NOTE Later in this chapter in the “Implementing Custom Index Operators” section, you can read how to create index operators in your own classes.

## Nullable Types and Operators

An important difference between value types and reference types is that reference types can be null. A value type, such as int, cannot be null. This is a special issue on mapping C# types to database types. A database number can be null. In earlier C# versions, a solution was to use a reference type for mapping a nullable database number. However, this method affects performance because the garbage collector needs to deal with reference types. Now you can use a nullable int instead of a normal int. The overhead for this is just an additional Boolean that is used to check or set the null value. A nullable type still is a value type.

With the following code snippet, the variable i1 is an int that gets assigned to it. i2 is a nullable int that has i1 assigned. The nullability is defined by using the ? with the type. int? can have an integer value assigned similar to the assignment of i1. The variable i3 demonstrates that assigning null is also possible with nullable types (code file NullableTypesSample/Program.cs):

```
int i1 = 1;
int? i2 = 2;
int? i3 = null;
```

Every struct can be defined as a nullable type as shown with long? and DateTime?:

```
long? ll = null;
DateTime? di = null;
```

If you use nullable types in your programs, you must always consider the effect a null value can have when used in conjunction with the various operators. Usually, when using a unary or binary operator with nullable types, the result will be null if one or both of the operands is null. For example:

```
int? a = null;
int? b = 4; // b = null
int? c = a + 5; // c = null
```

When comparing nullable types, if only one of the operands is null, the comparison always equates to false. This means that you cannot assume a condition is true just because its opposite is false, as often happens in programs using non-nullable types. For example, in the following example if a is null, the else clause is always invoked no matter whether b has a value of 5 or -5.

```
int? a = null;
int? b = 5;
if (a > b) // if a or b is null, this condition is false
{
    Console.WriteLine("a > b");
}
else
{
    Console.WriteLine("a < b");
}
```

> NOTE The possibility of a null value means that you cannot freely combine nullable and non-nullable types in an expression. This is discussed in the section “Type Conversions” later in this chapter.

> NOTE When you use the C# keyword ? with the type declaration—for example, int?—the compiler resolves this to use the generic type Nullable<int>. The C# compiler converts the shorthand notation to the generic type to reduce typing needs.

## The Null Coalescing Operator

The null coalescing operator (??) provides a shorthand mechanism to cater to the possibility of null values when working with nullable and reference types. The operator is placed between two operands—the first operand must be a nullable type or reference type, and the second operand must be of the same type as the first or of a type that is implicitly convertible to the type of the first operand. The null coalescing operator evaluates as follows:

- If the first operand is not null, then the overall expression has the value of the first operand.
- If the first operand is null, then the overall expression has the value of the second operand.

For example:

```
int? a = null;
int b;
a = b = 77 / 10; // b has the value 10
a = 3;
b = a ?? 77 / 10; // b has the value 3
```

If the second operand cannot be implicitly converted to the type of the first operand, a compile-time error is generated.

The null coalescing operator is not only important with nullable types but also with reference types. In the following code snippet, the property Val returns the value of the _val variable only if it is not null. In case it is null, a new instance of MyClass is created, assigned to the _val variable, and finally returned from the property. This second part of the expression within the get accessor only happens when the variable _val is null.

```
private MyClass _val;
public MyClass Val
{
    get => _val ?? (_val = new MyClass());
}
```

## The Null-Conditional Operator

A feature of C# to reduce the number of code lines is the null-conditional operator. A great number of code lines in production code verifies null conditions. Before accessing members of a variable that is passed as a method parameter, it needs to be checked to determine whether the variable has a value of null. Otherwise a NullReferenceException would be thrown. A .NET design guideline specifies that code should never throw exceptions of these types and should always check for null conditions. However, such checks could be missed easily. This code snippet verifies whether the passed parameter p is not null. In case it is null, the method just returns without continuing:

```
public void ShowPerson(Person p)
{
    if (p == null) return;
    string firstName = p.FirstName;
//...
}
```

Using the null-conditional operator to access the FirstName property (p?.FirstName), when p is null, only null is returned without continuing to the right side of the expression (code file OperatorsSample/Program.cs):

```
public void ShowPerson(Person p)
{
    string firstName = p?.FirstName;
//...
}
```

When a property of an int type is accessed using the null-conditional operator, the result cannot be directly assigned to an int type because the result can be null. One option to resolve this is to assign the result to a nullable int:

```
int? age = p?.Age;
```

Of course, you can also solve this issue by using the null coalescing operator and defining another result (for example, 0) in case the result of the left side is null:

```
int age1 = p?.Age ?? 0;
```

Multiple null-conditional operators can also be combined. Here the Address property of a Person object is accessed, and this property in turn defines a City property. Null checks need to be done for the Person object, and if it is not null, also for the result of the Address property:

```
Person p = GetPerson();
string city = null;
if (p != null && p.HomeAddress != null)
{
    city = p.HomeAddress.City;
}
```

When you use the null-conditional operator, the code becomes much simpler:

```
string city = p?.HomeAddress?.City;
```

You can also use the null-conditional operator with arrays. With the following code snippet, a NullReferenceException is thrown using the index operator to access an element of an array variable that is null:

```
int[] arr = null;
int x1 = arr[0];
```

Of course, traditional null checks could be done to avoid this exceptional condition. A simpler version uses ?[0] to access the first element of the array. In case the result is null, the null coalescing operator returns the value for the x1 variable:

```
int x1 = arr?[0] ?? 0;
```

## Operator Precedence and Associativity

The following table shows the order of precedence of the C# operators. The operators at the top of the table are those with the highest precedence (that is, the ones evaluated first in an expression containing multiple operators).

| GROUP | OPERATORS |
| :--- | :--- |
| Primary | . ? ( ) [ ] ?[ ] x++ x-- new typeof sizeof checked unchecked |
| Unary | + - ! ~ ++x --x and casts |
| Multiplication/division | * / % |
| Addition/subtraction | + - |
| Shift operators | << >> |
| Relational | < <= > >= is as |
| Comparison | == != |
| Bitwise AND | & |
| Bitwise XOR | ^ |
| Bitwise OR | | |
| Logical AND | && |
| Logical OR | || |
| Null coalescing | ?? |
| Conditional-expression operator | ? : |
| Assignment and Lambda | = += -= *= /= %= &= |= ^= <<= >>= >>>= => |

Besides operator precedence, with binary operators you need to be aware of operator evaluations from left to right or right to left. With a few exceptions, all binary operators are left associative.

For example,

```
x + y + z
```

is evaluated as

```
(x + y) + z
```

You need to pay attention to the operator precedence before the associativity. With the following expression, first y and z are multiplied before the result of this multiplication is assigned to x, because multiplication has a higher precedence than addition:

```
x + y * z
```

The important exceptions with associativity are the assignment operators; these are right associative. The following expression is evaluated from right to left:

```
x = y = z
```

Because of the right associativity, all variables x, y, and z have the value 3 because it is evaluated from right to left. This wouldn't be the case if this operator would be evaluated from left to right:

```
int z = 3;
int y = 2;
int x = 1;
x = y = z;
```

An important right associative operator that might be misleading is the conditional-expression operator. The expression

```
a ? b : c ? d : e
```
