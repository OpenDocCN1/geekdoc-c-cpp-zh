You cannot implicitly convert `bool` values to and from integer values. If a variable (or a function return type) is declared as a `bool`, you can only use values of `true` and `false`. You will get an error if you try to use zero for `false` and a nonzero value for `true`.

# The Character Type

For storing the value of a single character, C# supports the `char` data type.

| NAME | CTS TYPE | VALUES |
|---|---|---|
| `char` | `System.Char` | Represents a single 16-bit (Unicode) character |

Literals of type `char` are signified by being enclosed in single quotation marks—for example, `'A'`. If you try to enclose a character in double quotation marks, the compiler will treat this as a string and throw an error.

As well as representing `char`s as character literals, you can represent them with four-digit hex Unicode values (for example, `\u0041`), as integer values with a cast (for example, `(char)65`), or as hexadecimal values (for example, `\x0041`). You can also represent them with an escape sequence, as shown in the following table.

| ESCAPE SEQUENCE | CHARACTER |
|---|---|
| `\'` | Single quotation mark |
| `"` | Double quotation mark |
| `\\` | Backslash |
| `\0` | Null |
| `\a` | Alert |
| `\b` | Backspace |
| `\f` | Form feed |
| `\n` | Newline |
| `\r` | Carriage return |
| `\t` | Tab character |
| `\v` | Vertical tab |

# Predefined Reference Types

C# supports two predefined reference types, `object` and `string`, described in the following table.

| NAME | CTS TYPE | DESCRIPTION |
|---|---|---|
| `object` | `System.Object` | The root type. All other types (including value types) in the CTS are derived from `object`. |
| `string` | `System.String` | Unicode character string |

# The object Type

Many programming languages and class hierarchies provide a root type, from which all other objects in the hierarchy are derived. C# and .NET are no exception. In C#, the `object` type is the ultimate parent type from which all other intrinsic and user-defined types are derived. This means that you can use the `object` type for two purposes:

+   - You can use an `object` reference to bind to an object of any particular subtype. For example, in Chapter 7, “Operators and Casts,” you will see how you can use the `object` type to box a value object on the stack to move it to the heap; `object` references are also useful in reflection, when code must manipulate objects whose specific types are unknown.