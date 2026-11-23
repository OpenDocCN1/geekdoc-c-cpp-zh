
```
regex_constants::match_default);

template <class traits, class charT, class ST, class SA>
basic_string<charT, ST, SA>
regex_replace(const basic_string<charT, ST, SA>& s,
             const basic_regex<charT, traits>& e,
             const charT* fmt,
             regex_constants::match_flag_type flags =
             regex_constants::match_default);

template <class traits, class charT, class ST, class SA>
basic_string<charT>
regex_replace(const charT* s,
             const basic_regex<charT, traits>& e,
             const basic_string<charT, ST, SA>& fmt,
             regex_constants::match_flag_type flags =
             regex_constants::match_default);

template <class traits, class charT>
basic_string<charT>
regex_replace(const charT* s,
             const basic_regex<charT, traits>& e,
             const charT* fmt,
             regex_constants::match_flag_type flags =
             regex_constants::match_default);
```

## regex_replace() Examples

As a first example, take the source HTML string <body><h1>Header</h1><p>Some text</p></body> and the regular expression <h1>(.*)</h1><p>(.*)</p>. The following table shows the different escape sequences and with what they will be replaced with:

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
regex r("<h1>(.*)</h1><p>(.*)</p>");
const string format("H$1 and S$2");
cout << "Original string : " << str << "\n";
string result = regex_replace(str, r, format);
cout << "New string : " << result << "\n";
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_572_0.png)

The output of this program is as follows:

```
Original string: '<body><h1>Header</h1><p>Some text</p></body>'
New string : '<body>H1Header and PSome text</body>'
```

The regex_replace() algorithm accepts a number of flags that can be used to manipulate how it is working. The most important flags are given in the following table:

| FLAG | DESCRIPTION |
| :--- | :--- |
| format_default | The default is to replace all occurrences of the pattern, and to also copy everything that does not match the pattern to the result string. |
| format_no_copy | Replace all occurrences of the pattern, but do not copy anything that does not match the pattern to the result string. |
| format_first_only | Replace only the first occurrence of the pattern. |

The following example modifies the previous code to use the format_no_copy flag:

```
const string str("<body><h1>Header</h1><p>Some text</p></body>");
regex r("<h1>(.*)</h1><p>(.*)</p>");
const string format("<H1$1 and P$2>");
string result = regex_replace(str, r, format,
                              regex_constants::format_no_copy);
cout << "Original string: " << str << " " << endl;
cout << "New string : " << result << " " << endl;
```
Code snippet from RegularExpressions/regex_replace_2.cpp

The output is as follows. Compare this with the output of the previous version.

```
Original string: '<body><h1>Header</h1><p>Some text</p></body>'
New string : 'H1Header and PSome text'
```

Another example is to get an input string and replace each word boundary with a newline so that the target string contains only one word per line. The following example demonstrates this without using any loops to process a given string. The code first creates a regular expression that matches individual words. When a match is found it is replaced by $1\n where $1 will be replaced with the matched word. Note also the use of the format_no_copy flag to prevent copying whitespace from the source string to the result string:

```
regex reg("((\\w)+)");
const string format("$1\n");
while (true) {
cout << "Enter a string to split over multiple lines (q=quit) : ";
string str;
if (!getline(cin, str) || str == "q")
    break;
cout << regex_replace(str, reg, format,
    regex_constants::format_no_copy) << endl;
}
```
Code snippet from RegularExpressions\\regex_replace_3.cpp

The output of this program can be as follows:

```
Enter a string to split over multiple lines (q=quit): This is a test.
This
is
a
test
```

## SUMMARY

This chapter started with a discussion on the C++ `string` class and why you should use it instead of the old plain C-style character arrays. It also explained a number of new helper functions added to C++11 to make it easier to convert numerical values into `string`s and vice versa, and introduced the concept of raw string literals.

The second part of this chapter gave you an appreciation for coding with localization in mind. As anyone who has been through a localization effort will tell you, adding support for a new language or locale is infinitely easier if you have planned ahead, for example by using Unicode characters and being mindful of locales.

The last part of this chapter explained the new C++11 regular expressions library. Once you know the syntax of regular expressions, it becomes much easier to work with strings. Regular expressions allow you to easily validate strings, search for sub-strings inside a source string, perform find-and-replace operations on strings, and so on. It is highly recommended to get to know them and to start using them instead of writing your own string manipulation routines. They will make your life easier.

## Demystifying C++ I/O

## WHAT'S IN THIS CHAPTER?

- What streams are
- How to use streams for input and output of data
- What the available standard streams are in the Standard Library

A program's fundamental job is to accept input and produce output. A program that produces no output of any sort would not be very useful. All languages provide some mechanism for I/O, either as a built-in part of the language or through an OS-specific API. A good I/O system is both flexible and easy to use. Flexible I/O systems support input and output through a variety of devices, such as files and the user console. They also support reading and writing of different types of data. I/O is error-prone because data coming from a user can be incorrect or the underlying file system or other data source can be inaccessible. Thus, a good I/O system is also capable of handling error conditions.

If you are familiar with the C language, you have undoubtedly used `printf()` and `scanf()`. As I/O mechanisms, `printf()` and `scanf()` are certainly flexible. Through escape codes and variable placeholders, they can be customized to read in specially formatted data, or output any value that the formatting codes permit, which is currently limited to integer/character values, floating point values, and strings. However, `printf()` and `scanf()` falter on other measures of good I/O systems. They do not handle errors particularly well, they are not flexible enough to handle custom data types, and worst of all in an object-oriented language like C++, they are not at all object oriented!

C++ provides a more refined method of object oriented input and output through a mechanism known as streams. Streams are a flexible and object-oriented approach to I/O. In this chapter, you will learn how to use streams for data output and input. You will also learn how to use the stream mechanism to read from various sources and write to various destinations, such as the user console, files, and even strings. This chapter covers the most commonly used I/O features.

## USING STREAMS

The stream metaphor takes a bit of getting used to. At first, streams may seem more complex than traditional C-style I/O, such as `printf()`. In reality, they seem complicated initially only because there is a deeper metaphor behind streams than there is behind `printf()`. Don't worry though; after a few examples, you'll never look back.

### What Is a Stream, Anyway?

Chapter 1 compares the `cout` stream like a laundry chute for data. You throw some variables down the stream, and they are written to the user's screen, or _console_. More generally, all streams can be viewed as data chutes. Streams vary in their direction and their associated source or destination. For example, the `cout` stream that you are already familiar with is an output stream, so its direction is "out." It writes data to the console so its associated destination is "console." There is another standard stream called `cin` that accepts input from the user. Its direction is "in," and its associated source is "console." Both `cout` and `cin` are predefined instances of streams that are defined within the `std` namespace in C++. The following table gives a brief description of all predefined streams. The difference between _buffered_ and _unbuffered_ streams is explained in a later section:

| STREAM | DESCRIPTION |
|---|---|
| `cin` | An input stream, reads data from the "input console." |
| `cout` | A buffered output stream, writes data to the "output console." |
| `cerr` | An unbuffered output stream, writes data to the "error console," which is often the same as the "output console." |
| `clog` | A buffered version of `cerr`. |

Note that graphical user interface applications normally do not have a console; i.e., if you write something to `cout`, the user will not see it. If you are writing a library, you should never assume the existence of `cout`, `cin`, `cerr` or `clog` because you never know if your library will be used in a console or in a GUI application.

> Every input stream has an associated source. Every output stream has an associated destination.

Another important aspect of streams is that they include data but also have a so-called _current position_. The current position is the position in the stream where the next read or write operation will take place.
