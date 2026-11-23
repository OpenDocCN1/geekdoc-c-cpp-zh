
```cpp
string keyFormat, valueFormat;
size_t numberOfParsedColons { 0 };
auto iter { begin(context) };
for (; iter != end(context); ++iter) {
    if (*iter == '!') { break; }
    if (numberOfParsedColons == 0) { // Parsing output type
        switch (*iter) {
        case 'k': case 'K': // {k format specifier
            m_outputType = OutputType::keyOnly;
            break;
        case 'v': case 'V': // {v format specifier
            m_outputType = OutputType::valueOnly;
            break;
        case 'b': case 'B': // {b format specifier
            m_outputType = OutputType::keyAndValue; break;
        case ':': // ++numberOfParsedColons; break;
        default:
            throw format_error { "Invalid KeyValue format." };
        }
    } else if (numberOfParsedColons == 1) { // Parsing key format
        if (*iter == ':') { ++numberOfParsedColons; }
        else { keyFormat += *iter; }
    } else if (numberOfParsedColons == 2) { // Parsing value format
        valueFormat += *iter;
    }
}
// Validate key format specifier.
if (!keyFormat.empty()) {
    format_parse_context keyFormatterContext { keyFormat };
    m_keyFormatter.parse(keyFormatterContext);
}
// Validate value format specifier.
if (!valueFormat.empty()) {
    format_parse_context valueFormatterContext { valueFormat };
    m_valueFormatter.parse(valueFormatterContext);
}
if (iter != end(context) && *iter != '}') {
    throw format_error { "Invalid KeyValue format." };
}
return iter;
}
```

```cpp
auto format(const KeyValue& kv, auto& ctx) const
{
    switch (m_outputType) {
    using enum OutputType;
    case KeyOnly:
        ctx.advance_to(m_keyFormatter.format(kv.getKey(), ctx));
        break;
    case ValueOnly:
        ctx.advance_to(m_valueFormatter.format(kv.getValue(), ctx));
        break;
    default:
        ctx.advance_to(m_keyFormatter.format(kv.getKey(), ctx));
        ctx.advance_to(format_to(ctx.out(), " - "));
        ctx.advance_to(m_valueFormatter.format(kv.getValue(), ctx));
        break;
    }
    return ctx.out();
}

private:
    enum class OutputType { KeyOnly, ValueOnly, KeyAndValue };
    OutputType m_outputType { OutputType::KeyAndValue };
    formatter<string> m_keyFormatter;
    formatter<int> m_valueFormatter;
};
```

The parse() member function is responsible for parsing the format specifier given as a character range [begin(context), end(context)). It stores the result of the parsing in data members of the format class and returns an iterator pointing to the character after the end of the parsed format specifier string. Two of the data members are m_keyFormatter of type formatter<string> and m_valueFormatter of type formatter<int> to handle parsing the KeyFormat and ValueFormat parts, respectively, of the format specifier.

The format() member function formats the value given as first argument according to the format specification parsed by parse(), writes the result to ctx.out(), and returns an iterator to the end of the output. The function uses std::format_to(), which is similar to std::format(), except that it accepts an output iterator indicating where the output should be written to.

The KeyValue formatter can be tested as follows:

```cpp
const size_t len ( 34 ); // Label field length
KeyValue kv { "Key 1", 255 };
println("{:>}} {{}}", "Default:", len, kv);
println("{:>{}}} {{}}", "Key only:", len, kv);
println("{:>{}}} {{v:k}}", "Key only:", len, kv);
println("{:>{}}} {{v}}", "Value only:", len, kv);
println("{:>{}}} {{v:k}}", "Value only:", len, kv);
println("{:>{}}} {{v:#11}}", "Key and value with default format:", len, kv);
println("{:>{}}} {{v:#106X}}", "Value only with special format:", len, kv);
println("{:>{}}} {{v:#106X}}", "Key and value with special format:", len, kv);
try {
    auto formatted { vformat("{:cd}", make_format_args(kv)) };
    println("{}", formatted);
} catch (const format_error& caught_exception) {
    println("{}", caught_exception.what());
}
```

The output is as follows:

```
Default: Key 1 - 255
Key only: Key 1
Value only: 255
Key and value with default format: Key 1 - 255
Key only with special format: ****Key 1****
Value only with special format: 0X00FF
Key and value with special format: ****Key 1**** - 0X00FF
Invalid KeyValue format.
```

As an exercise, you could add support for a different separator symbol between the key and the value. With custom formatters, the possibilities are endless, and everything is type safe!

## SUMMARY

This chapter discussed the C++ string and string_view classes and what their benefits are compared to plain old C-style character arrays. It also explained how a number of helper functions make it easier to convert numerical values into strings and vice versa, and it introduced the concept of raw string literals.

The chapter finished with a discussion of the string formatting library, used throughout examples in this book. It is a powerful mechanism to format strings with fine-grained control over how the formatted output should look.

The next chapter discusses guidelines for good coding style, including code documentation, decomposition, naming, code formatting, and other tips.

## EXERCISES

By solving the following exercises, you can practice the material discussed in this chapter. Solutions to all exercises are available with the code download on the book’s website at www.wiley.com/go/proc++-6e. However, if you are stuck on an exercise, first reread parts of this chapter to try to find an answer yourself before looking at a solution from the website.

- Exercise 2-1: Write a program that asks the user for two strings and then prints them out in alphabetical order, using the three-way comparison operator. To ask the user for a string, you can use the std::cin stream, briefly introduced in Chapter 1. Chapter 13, “Demystifying C++ I/O,” explains input and output in detail, but for now, here is how to read in a string from the console. To terminate the line, just press Enter.

```cpp
std::string s;
getline(cin, s);
```

- Exercise 2-2: Write a program that asks the user for a source string (= haystack), a string to find in the source string (= needle), and a replacement string. Write a function with three parameters—the haystack, needle, and replacement string—that returns a copy of the haystack with all needles replaced with the replacement string. Use only std::string, no string_view. What kind of parameter types will you use and why? Call this function from main() and print out all the strings for verification.

- Exercise 2-3: Modify the program from Exercise 2-2 and use std::string_view on as many places as reasonable.

- Exercise 2-4: Write a program that asks the user to enter an unknown number of floating-point numbers and stores all numbers in a vector. Each number should be entered followed by a new line. Stop asking for more numbers when the user inputs the number 0. To read a floating-point number from the console, use cin in the same way it was used in Chapter 1 to input integer values. Format all numbers in a table with a couple of columns where each column outputs the number in a different format. Each row in the table corresponds to one of the inputted numbers.

- Exercise 2-5: Write a program that asks the user to enter an unknown number of words. Stop the input when the user enters *. Store all the individual words in a vector. You can input individual words using the following:

```cpp
std::string word;
cin >> word;
```

When the input is finished, calculate the length of the longest word. Finally, output all the words in columns, five on a row. The width of the columns is based on the longest word. Output the words centered within their column, and separate the columns with the | character.

## Coding with Style

### WHAT'S IN THIS CHAPTER?

- The importance of documenting your code and what kind of commenting styles you can use
- What decomposition means and how to use it
- What naming conventions are
- What code formatting rules are

If you're going to spend several hours each day in front of a keyboard writing code, you should take some pride in all that work. Writing code that gets the job done is only part of a programmer's work. After all, anybody can learn the fundamentals of coding. It takes a true master to code with style.

This chapter explores the question of what makes stylistically good code. Along the way, you'll see several approaches to C++ style. As you will discover, simply changing the style of code can make it appear very different. For example, C++ code written by Windows programmers often has its own style, using Windows conventions. It almost looks like a completely different language than C++ code written by Mac OS programmers. Exposure to several different styles will help you avoid that sinking feeling you get when opening a C++ source file that barely resembles the C++ you thought you knew.

### THE IMPORTANCE OF LOOKING GOOD

Writing code that is stylistically “good” takes time. You probably don’t need much time to whip together a quick-and-dirty program to parse an XML file. Writing the same program with functional decomposition, adequate comments, and a clean structure would take you more time. Is it really worth it?
