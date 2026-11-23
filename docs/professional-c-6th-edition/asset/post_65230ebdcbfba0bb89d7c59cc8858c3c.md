
## 0

The 0 part of the specifier means that, for numeric values, zeros are inserted into the formatted value to reach the desired minimum width specified by the [width] part of the specifier (see earlier). These zeros are inserted at the front of the numeric value, but after any sign, and after any 0x, 0X, 0b, or 0B prefix. The 0 specifier is ignored if an alignment is specified.

Here are some examples:

```
int i { 42 };
println("{:d}", i); // 000042
println("{:06d}", i); // 000042
println("{:06X}", i); // 00002A
println("{:#06X}", i); // 0X002A
```

## L

The optional L specifier enables locale-specific formatting. This option is valid only for arithmetic types, such as integers, floating-point types, and Booleans. When used with integers, the L option specifies that the locale-specific digit group separator character must be used. For floating-point types, it means to use the locale-specific digit group and decimal separator characters. For Boolean types output in textual form, it means to use the locale-specific representation of true and false.

When using the L specifier, you have to pass an std::locale instance as the first parameter to std::format(). This works only with format(), not with print() and println(). Here is an example that formats a floating-point number using the nL locale:

```
float f { 1.2f };
cout << format(std::locale{ "nl" }, "{:|Lg}\n", f); // |1,2
```

Locales are discussed in Chapter 21.

## Formatting Escaped Characters and Strings

C++23 allows you to format escaped strings and characters by using the ? type specifier. This use case does not occur often, but it can be helpful for logging and debugging purposes. The output resembles how you write string and character literals in your code: they start and end with double or single quotes, and they use escaped character sequences. The following table shows what the output is of certain characters when using escaped formatting:

| CHARACTER | ESCAPED OUTPUT |
| :--- | :--- |
| Horizontal tab | \\t |
| New line | \\n |
| Carriage return | \\r |
| Backslash | \\\\ |
| Double quote | \\" |
| Single quote | \\' |

The escaping of double quotes happens only when the output is a double-quoted string, while the escaping of single quotes happens only when the output is a single-quoted character. The escaped output of unprintable characters is `\u{hex-code-point}`.

Here are some examples:

```
println("{:?}", "Hello\tWorld\n"); // |Hello\tWorld\n|
println("{:?}", "\n\n"); // |\n\n|
println("{:?}", "\t"); // |\t|
println("{:?}", "\n"); // |\n|
```

## Formatting Ranges

Chapter 1 introduces the `std::vector`, array, and pair containers to store multiple elements of data. Chapter 18, “Standard Library Containers,” introduces quite a few additional containers provided by the Standard Library. Starting with C++23, it’s possible to directly format such ranges of elements. For ranges such as vectors and arrays, the output, by default, is surrounded by square brackets and individual elements are separated by commas. If the elements of the range are strings, their output is escaped by default.

The formatting of ranges can be controlled using nested format specifiers. The general form is as follows:

```
[[:fill]align [width] [n] [range-type] [:range-underlying-spec]
```

Everything between square brackets is optional. As with other format specifiers, `fill` specifies a fill character, `align` specifies the alignment of the output, and `width` specifies the width of the output field. If `n` is specified, the output will not contain the opening and closing brackets of the range. The `range-type` can be one of the following:

| RANGE-TYPE | DESCRIPTION |
|---|---|
| `m` | Available only for pairs and tuples with two elements. By default, these are surrounded by parentheses and separated by commas. If `m` is specified, they are not surrounded by any type of brackets, and the two elements are separated by ` : `. |
| `s` | Formats the range as a string (cannot be combined with `n` or a `range-underlying-spec`). |
| `?s` | Formats the range as an escaped string (cannot be combined with `n` or a `range-underlying-spec`). |

The `range-underlying-spec` is an optional format specifier for the individual elements of the range. Range specifiers can be nested multiple levels deep. If the elements are again ranges (e.g., a vector of vectors), then the `range-underlying-spec` is another range format specifier, and so on.

Let’s look at some examples. First, let’s format a vector of numbers:

```
vector values { 11, 22, 33 };
```

```
println("{*}", values); // [11, 22, 33]
println("{:n}", values); // 11, 22, 33
```

If you want to replace the starting and ending square brackets, you can combine the `n` specifier with surrounding the format specifier with your own starting and ending characters. For example, the following surrounds the output with curly brackets instead. Curly brackets that you want to appear in the output need to be escaped as `{{` and `}}`.

```
println("{(*:[n])}", values); // ([11, 22, 33])
```

The following provides a format specifier for the entire range. For both, the range is output in the center of a field that is 16 characters wide with `*` as a fill character. For the second, the `n` specifies that the opening and closing brackets should be omitted:

```
println("{*^16}", values); // **{11, 22, 33}**
println("{*^16:n}", values); // ***11, 22, 33***
```

The following does not provide an explicit specifier for the entire range, but it does specify how individual elements are to be formatted. In this case, the individual elements are output in the center of a field that's six characters wide with `*` as a fill character:

```
println("{:*^6}", values); // [**11**, **22**, **33**]
```

This can again be combined with the `n` specifier:

```
println("{n:*^6}", values); // [**11**, **22**, **33**]
```

Here are some examples formatting a vector of strings:

```
vector strings { "Hello"s, "World!"s, "2023"s };
println("{}", strings); // ["Hello", "World!", "2023"]
println("{:*}", strings); // ["Hello", "World!", "2023"]
println("{:|}", strings); // |Hello|World!|2023|
println("{:n}", strings); // Hello, World!, 2023
```

If you have a vector of characters, you can format them as individual characters, or you can consider the entire vector as a string using the `s` or `?` range type:

```
vector chars { 'w', 'o', 'r', 'l', 'd', '!', '\\t', '\\n', '\\t', '!' };
println("{}", chars); // ['w', 'o', 'r', 'l', 'd', '!', '\\t', '\\n', '\\t', '!']
println("{:#x}", chars); // [0x77, 0x6f, 0x72, 0x6c, 0x64, 0x9, 0xa, 0x21]
println("{:s}", chars); // World !
println("{:?}", chars); // "World!\\t"
```

Here are some examples of outputting a pair. By default, a pair is surrounded by parentheses instead of square brackets, and the two elements are separated by a comma. Using the `n` specifier removes the opening and closing parentheses. The `m` specifier also removes the parentheses and separates the elements with ` : `.

```
pair p { 11, 22 };
println("{}", p); // (11, 22)
println("{:n}", p); // 11, 22
println("{:m}", p); // 11 : 22
```

Finally, here are some examples of outputting a vector of vectors:

```
vector<vector<int>> vv { { 11, 22 }, { 33, 44, 55 } };
```

```
println("{}", vv); // [(11, 22), (33, 44, 55)]
println("{:n}", vv); // [(11, 22), (33, 44, 55)]
println("{:n:*}", vv); // 11, 22, 33, 44, 55
println("{:n:*a*}", vv); // *11*, *22*, *33*, *44*, *55*
```

## Support for Custom Types

The formatting library can be extended to add support for custom types. This involves writing a specialization of the std::formatter class template containing two member function templates: parse() and format(). I know, at this point in the book, you will not understand all the syntax in this example yet, as it uses all of the following techniques:

- constexpr functions, discussed in Chapter 9
- Template specialization, member function templates, and abbreviated function template syntax, explained in Chapter 12 “Writing Generic Code with Templates”
- Exceptions, discussed in Chapter 14, “Handling Errors”
- Iterators, discussed in Chapter 17, “Understanding Iterators and the Ranges Library”

Still, for completeness and to give you a taste of what is possible, let’s see how you will be able to implement a custom formatter once you advance further in the book, at which point you can come back to this example.

Suppose you have the following class to store a key-value pair:

```
class KeyValue
{
public:
    KeyValue(string_view key, int value) : m_key { key }, m_value { value } {}

    const string& getKey() const { return m_key; }
    int getValue() const { return m_value; }

private:
    string m_key;
    int m_value { 0 };
};
```

A custom formatter for KeyValue objects can be implemented by writing the following class template specialization. This KeyValue formatter supports:

- Custom format specifiers: {:k} outputs only the key, {:v} outputs only the value, and {} output both key and value.
- Nested format specifiers: These specify optional formats for the key and or the value. The syntax is as follows: {b:KeyFormat:ValueFormat}.

```
template <>
class std::formatter<KeyValue>
{
public:
    constexpr auto parse(auto& context)
    {
```
