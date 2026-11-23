+   If the first operand is not null, then the overall expression has the value of the first operand.

+   If the first operand is null, then the overall expression has the value of the second operand.

For example:

```
int? a = null;
int b;

b = a ?? 10; // b has the value 10
a = 3;
b = a ?? 10; // b has the value 3
```

If the second operand cannot be implicitly converted to the type of the first operand, a compile-time error is generated.

# Operator Precedence

The following table shows the order of precedence of the C# operators. The operators at the top of the table are those with the highest precedence (that is, the ones evaluated first in an expression containing multiple operators).

| GROUP | OPERATORS |
| :--- | :--- |
| Primary | `()` `.` `[ ]` `x++` `x--` `new` `typeof` `sizeof` `checked` `unchecked` |
| Unary | `+` `-` `!` `~` `++x` `--x` `+x` `-x` and casts |
| Multiplication/division | `*` `/` `%` |
| Addition/subtraction | `+` `-` |
| Bitwise shift operators | `<<` `>>` |
| Relational | `<` `>` `<=` `>=` `is` `as` |
| Comparison | `==` `!=` |
| Bitwise AND | `&` |
| Bitwise XOR | `^` |
| Bitwise OR | `|` |
| Boolean AND | `&&` |
| Boolean OR | `||` |
| Conditional operator | `?:` |
| Assignment | `=` `+=` `-=` `*=` `/=` `%=` `&=` `|=` `^=` `<<=` `>>=` `>>>=` |

> NOTE In complex expressions, avoid relying on operator precedence to produce the correct result. Using parentheses to specify the order in which you want operators applied clarifies your code and prevents potential confusion.

# TYPE SAFETY

Chapter 1, ".NET Architecture," noted that the Intermediate Language (IL) enforces strong type safety upon its code. Strong typing enables many of the services provided by .NET, including security and language interoperability. As you would expect from a language compiled into IL, C# is also strongly typed. Among other things, this means that data types are not always seamlessly interchangeable. This section looks at conversions between primitive types.