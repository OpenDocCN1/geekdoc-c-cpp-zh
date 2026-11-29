| Type | Description | Examples |
|---|---|---|
| int | integer | 42, -17 |
| float a.k.a. double | real number | 3.14, 2.4e-6 |
| boolean a.k.a. bool | logical value | TRUE, FALSE |
| string | text string | "Hello there", 'how are you' |
| array | 0-based indexed list of elements | |
| object | encapsulation of state and behavior | |
| NULL | the absence of an object | |

You can manually convert between types by *type casting*, though this is often not necessary. A type cast is a forced type conversion, achieved in PHP by writing the desired type in front of the value to convert. When float values are cast to int, they are rounded down. When string values are cast to numeric types, they are converted to the equivalent number if possible, or to 0 if the string isn't numeric. Type casting has high precedence and only applies to the term directly next to it, unless additional parentheses are used. Table 5.2 shows several examples of type casting.

| Expression | Result |
|---|---|
| (int) 2.71 | 2 |
| (int) "2.71" | 2 |
| (float) "2.71" | 2.71 |
| (int) "billybob" | 0 |
| (int) 3 / 2 | 1.5 |
| (int) (3 / 2) | 1 |

Not to get ahead of ourselves, but also PHP has some functions related to examining types. A *function* is much like methods or procedures in other languages; they are named groups of statements that you can execute. Some functions can accept values called *parameters* that affect their behavior. Functions are executed (or *called*) in PHP by writing the function's name, and any needed parameter values between parentheses separated by commas, following the syntax shown in Example 5.9. As in other languages, functions can return result values.

```
name(value, ..., value);
```

# Example 5.9 Syntax template for calling a function

The `gettype` function returns the type of a given value as a string. There is also a set of `is_type` functions that return *boolean* values based on whether a value is of a given type, such as `is_float` which returns TRUE if the value passed to it is of type float and FALSE otherwise. Table 5.3 demonstrates both functions.