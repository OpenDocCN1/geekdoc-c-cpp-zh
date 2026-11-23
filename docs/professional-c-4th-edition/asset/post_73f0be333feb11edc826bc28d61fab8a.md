
There are six versions of the regex_replace() algorithm. The difference between them is in the type of arguments. Four of them have the following format:

```
string regex_replace(InputSequence, RegEx, FormatString[, Flags]);
```

These four versions return the resulting string after performing the replacement. Both the InputSequence and the FormatString can be an std::string or a C-style string. The RegEx parameter is the regular expression that needs to be matched. The optional Flags parameter specifies options for the replace algorithm.

Two versions of the regex_replace() algorithm have the following format:

```
OutputIterator regex_replace(OutputIterator,
                             BidirectionalIterator first,
                             BidirectionalIterator last,
                             RegEx, FormatString[, Flags]);
```

These two versions write the resulting string to the given output iterator and return this output iterator. The input sequence is given as a begin and end iterator. The other parameters are identical to the other four versions of regex_replace().

## regex_replace() Examples

As a first example, take the following HTML source string,

```
<body><h1>Header</h1><p>Some text</p></body>
```

and the regular expression,

```
<h1>(.*)</h1><p>(.*)</p>
```

The following table shows the different escape sequences and what they will be replaced with.

| ESCAPE SEQUENCE | REPLACED WITH |
|---|---|
| $1 | Header |
| $2 | Some text |
| $& | <h1>Header</h1><p>Some text</p> |
| $` | <body> |
| $' | </body> |

The following code demonstrates the use of regex_replace():

```
const string str("<body><h1>Header</h1><p>Some text</p></body>");
regex rx("<h1>(.*)</h1><p>(.*)</p>");

const string format("$H=$1 and P=$2"); // See above table
string result = regex_replace(str, rx, format);

cout << "Original string: '" << str << "'" << endl;
cout << "New string     : '" << result << "'" << endl;
```

The output of this program is as follows:

```
Original string : '<body><h1>Header</h1><p>Some text</p></body>'
New string      : '<body>H1-Header and P-Some text</body>'
```

The regex_replace() algorithm accepts a number of flags that can be used to manipulate how it is working. The most important flags are given in the following table.

| FLAG | DESCRIPTION |
|---|---|
| format_default | The default is to replace all occurrences of the pattern, and to also copy everything to the output that does not match the pattern. |
| format_no_copy | Replaces all occurrences of the pattern, but does not copy anything to the output that does not match the pattern. |
| format_first_only | Replaces only the first occurrence of the pattern. |

The following example modifies the previous code to use the format_no_copy flag:

```
const string str("*<body><h1>Header</h1><p>Some text</p></body>*");
regex r("<h1>(.*)</h1><p>(.*)</p>");
const string format("<H1>$1 and P-$2");
string result = regex_replace(str, r, format,
regex_constants::format_no_copy);
cout << "Original string: " << str << "\n" << endl;
cout << "New string     : " << result << "\n" << endl;
```

The output is as follows. Compare this with the output of the previous version.

```
Original string : '<body><h1>Header</h1><p>Some text</p></body>'
New string      : 'H1-Header and P-Some text'
```

Another example is to get an input string and replace each word boundary with a newline so that the output contains only one word per line. The following example demonstrates this without using any loops to process a given input string. The code first creates a regular expression that matches individual words. When a match is found, it is replaced with $1\n where $1 is replaced with the matched word. Note also the use of the format_no_copy flag to prevent copying whitespace and other non-word characters from the source string to the output.

```
regex reg("(\\w+)");
const string format("$1\n");
while (true) {
    cout << "Enter a string to split over multiple lines (q=quit): ";
    string str;
    if (!(getline(cin, str)) || str == "q")
        break;
    cout << regex_replace(str, reg, format,
    regex_constants::format_no_copy) << endl;
}
```

The output of this program can be as follows:

```
Enter a string to split over multiple lines (q-quit): This is a test.
This
is
a
test
```

## SUMMARY

This chapter gave you an appreciation for coding with localization in mind. As anyone who has been through a localization effort will tell you, adding support for a new language or locale is infinitely easier if you have planned ahead; for example, by using Unicode characters and being mindful of locales.

The second part of this chapter explained the regular expressions library. Once you know the syntax of regular expressions, it becomes much easier to work with strings. Regular expressions allow you to validate strings, search for substrings inside an input sequence, perform find-and-replace operations, and so on. It is highly recommended that you get to know regular expressions and start using them instead of writing your own string manipulation routines. They will make your life easier.

## 20

## Additional Library Utilities

### WHAT'S IN THIS CHAPTER?

- How to work with compile-time rational numbers
- How to work with time
- How to generate random numbers
- How to work with optional values
- How to use the variant and any data types
- What tuples are and how to use them
- How to use the filesystem support library

### WROX.COM DOWNLOADS FOR THIS CHAPTER?

Please note that all the code examples for this chapter are available as a part of this chapter's code download on the book's website at www.wrox.com/go/proc++4e on the Download Code tab.

This chapter discusses some additional library functionality that is available in the C++ Standard Library and that does not naturally fit into other chapters.

### RATIOS

The Ratio library allows you to exactly represent any finite rational number that you can use at compile time. Ratios are used in the std::chrono::duration class discussed in the next section. Everything is defined in the <ratio> header file and is in the std namespace.

The numerator and denominator of a rational number are represented as compile-time constants of type `std::intmax_t`, which is a signed integer type with the maximum width supported by a compiler. Because of the compile-time nature of these rational numbers, using them might look a bit complicated and different than what you are used to. You cannot define a `ratio` object the same way as you define normal objects, and you cannot call methods on it. Instead, you need to use type aliases. For example, the following line defines a rational compile-time constant representing the fraction 1/60:

```
using r1 = ratio<1, 60>;
```

The numerator and denominator of the `r1` rational number are compile-time constants and can be accessed as follows:

```
intmax_t num = r1::num;
intmax_t den = r1::den;
```

Remember that a `ratio` is a *compile-time constant*, which means that the numerator and denominator need to be known at compile time. The following generates a compilation error:

```
intmax_t n = 1;
intmax_t d = 60;
using r1 = ratio<n, d>; // Error
```

Making `n` and `d` constants removes the error:

```
const intmax_t n = 1;
const intmax_t d = 60;
using r1 = ratio<n, d>; // Ok
```

Rational numbers are always normalized. For a rational number `ratio<n, d>`, the greatest common divisor, `gcd`, is calculated and the numerator, `num`, and denominator, `den`, are then defined as follows:

- num = sign(n)*sign(d)*abs(n)/gcd
- den = abs(d)/gcd

The library supports adding, subtracting, multiplying, and dividing rational numbers. Because all these operations are also happening at compile time, you cannot use the standard arithmetic operators. Instead, you need to use specific templates in combination with type aliases. The following arithmetic ratio templates are available: `ratio_add`, `ratio_subtract`, `ratio_multiply`, and `ratio_divide`. These templates calculate the result as a new `ratio` type. This type can be accessed with the embedded type alias called `type`. For example, the following code first defines two ratios, one representing 1/60 and the other representing 1/30. The `ratio_add` template adds those two rational numbers together to produce the result rational number, which, after normalization, is 1/20.

```
using r1 = ratio<1, 60>;
using r2 = ratio<1, 30>;
using result = ratio_add<r1, r2>::type;
```

The standard also defines a number of ratio comparison templates: `ratio_equal`, `ratio_not_equal`, `ratio_less`, `ratio_less_equal`, `ratio_greater`, and `ratio_greater_equal`. Just like the arithmetic ratio templates, the ratio comparison templates are all evaluated at compile time.
