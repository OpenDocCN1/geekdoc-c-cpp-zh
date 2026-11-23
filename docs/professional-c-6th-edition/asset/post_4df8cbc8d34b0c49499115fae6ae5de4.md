
The default locale is the classic/neutral locale, and not the user's locale. The classic locale uses ANSI C conventions and has the name C. The classic C locale is similar to US English, but there are slight differences. For example, numbers are handled without any punctuation.

```cpp
cout.imbue(locale("C"));
cout << "C locale: " << 32767 << endl;
```

The output of this code is as follows:

C locale: 32767

The following code manually sets the US English locale, so the number 32767 is formatted with US English punctuation, independent of your system locale:

```cpp
cout.imbue(locale("en-US")); // "en_US" for POSIX
cout << "en-US locale: " << 32767 << endl;
```

The output of this code is as follows:

en-US locale: 32,767

By default, std::print() and println() use the C locale. For example, the following prints 32767:

```cpp
println("println() : {}", 32767);
```

You can specify the L format specifier, in which case the global locale is used.

```cpp
println("println() using global locale: {L}", 32767);
```

std::format() also supports locales by using the L format specifier and optionally accepts a locale as first argument. When the L format specifier is used and a locale is passed to format(), then that locale is used for formatting. If the L format specifier is used without passing a locale to format(), the global locale is used. For example, the following prints 32,767 according to English formatting rules:

```cpp
cout << format(locale { "*en-US" }, "format() with en-US locale: {L}", 32767);
```

A locale object allows you to query information about the locale. For example, the following program creates a locale matching the user's environment. The name() member function is used to get a C++ string that describes the locale. Then, the find() member function is used on the string object to find a given substring, which returns string::npos when the given substring is not found. The code checks for the Windows name and the POSIX name. One of two messages is printed, depending on whether the locale appears to be US English.

```cpp
locale loc { "" };
if (loc.name().find("en_US") == string::npos &&
    loc.name().find("en-US") == string::npos) {
    println("Welcome non-US English speaker!");
} else {
    println("Welcome US English speaker!");
}
```

NOTE When you have to write data to a file that is supposed to be read back by a program, it's recommended to write it using the neutral "C" locale; otherwise, parsing will be difficult. On the other hand, when displaying data in a user interface, it's recommended to format the data according to the user locale, "".

## Character Classification

<locale> contains the following character classification functions: std::isspace(), isblank(), iscntrl(), isupper(), islower(), isalpha(), isdigit(), ispunct(), isxdigit(), isalnum(), isprint(), and isgraph(). They all accept two parameters: the character to classify and the locale to use for the classification. The exact meaning of the different character classes are discussed later in this chapter in the context of regular expressions. Here is an example of using isupper() with a French locale to verify whether a letter is uppercase or not:

```cpp
println("{}", isupper(L'É', locale { "*fr-FR" }));
println("{}", isupper(L'É', locale { "*fr-FR" }));
```

The output is as follows:

- É true
- É false

## Character Conversion

<locale> also defines two character conversion functions: std::toupper() and tolower(). They accept two parameters: the character to convert and the locale to use for the conversion. Here is an example:

```cpp
auto upper { toupper(L'É', locale { "fr-FR" } ); } // É
```

## Using Facets

You can use the std::use_facet() function template to obtain a particular facet for a particular locale. The template type argument specifies the facet to retrieve, while the function argument specifies the locale from which to retrieve the facet. For example, the following expression retrieves the standard monetary punctuation facet of the British English locale using the POSIX locale name:

```cpp
use_facet<moneypunct<wchar_t>>(locale { "en_GB" })
```

Note that the innermost template type determines the character type to use. The result is an object that contains all the information you want to know about British monetary punctuation. The data available in the standard facets is defined in <locale>. The following table lists the facet categories defined by the standard. Consult a Standard Library reference (see Appendix B, "Annotated Bibliography") for details about the individual facets.

| FACET | DESCRIPTION |
| :--- | :--- |
| ctype | Character classification facets |
| codecvt | Conversion facets; see next section |
| collate | Comparing strings lexicographically |
| time_get | Parsing dates and times |
| time_put | Formatting dates and times |
| num_get | Parsing numeric values |
| num_put | Formatting numeric values |
| numpunct | Defines the formatting rules for numeric values |
| money_get | Parsing monetary values |
| money_put | Formatting monetary values |
| moneypunct | Defines the formatting rules for monetary values |

The following code snippet brings together locales and facets by printing out the currency symbol in both US English and British English. Note that, depending on your environment, the British currency symbol may appear as a question mark, a box, or not at all. If your environment is set up to handle it, you may actually get the British pound symbol.

```cpp
locale locUS { "en-US" }; // "en_US" for POSIX
locale locBritEng { "en-GB" }; // "en_GB" for POSIX

wstring dollars { use_facet<money_put<wchar_t>>(locUS).curr_symbol() };
wstring pounds { use_facet<money_put<wchar_t>>(locBritEng).curr_symbol() };

wcout << L"In the US, the currency symbol is " << dollars << endl;
wcout << L"In Great Britain, the currency symbol is " << pounds << endl;
```

## Conversions

The C++ standard provides the `codecvt` class template to help with converting between different character encodings. `<locale>` defines the following four encoding conversion classes:

| CLASS | DESCRIPTION |
| :--- | :--- |
| codecvt<char, char, mbstate_t> | Identity conversion, that is, no conversion |
| codecvt<char16_t, char, mbstate_t> | Conversion between UTF-16 and UTF-8 |
| codecvt<char16_t, char8_t, mbstate_t> | |
| codecvt<char32_t, char, mbstate_t> | Conversion between UTF-32 and UTF-8 |
| codecvt<char32_t, char8_t, mbstate_t> | |
| codecvt<wchar_t, char, mbstate_t> | Conversion between wide (implementation-specific) and narrow character encodings |

Unfortunately, these facets are rather complicated to use. As an example, the following code snippet converts a narrow string to a wide string:

```cpp
auto& facet { use_facet<codecvt<wchar_t, char, mbstate_t>>(locale { }) };
string narrowString { "Hello" };
mbstate_t mb {};
wstring wideString(narrowString.size(), L'\0');
const char* fromNext { nullptr };
wchar_t* toNext { nullptr };
facet.in(mb,
         narrowString.data(), narrowString.data() + narrowString.size(), fromNext,
         wideString.data(), wideString.data() + wideString.size(), toNext);
wideString.resize(toNext - wideString.data());
wcout << L"wideString: " << endl;
```

Before C++17, the following three code conversion facets were defined in <codecvt>: codecvt_utf8, codecvt_utf16, and codecvt_utf8_utf16. These could be used with two convenience conversion interfaces: wstring_convert and wbuffer_convert. However, C++17 has deprecated those three conversion facets (the entirety of <codecvt>) and the two convenience interfaces, so they are not further discussed in this book. The C++ Standards Committee decided to deprecate this functionality because it does not handle errors very well. Ill-formed Unicode strings are a security risk, and in fact can be and have been used as an attack vector to compromise the security of systems. Also, the API is too obscure and too hard to understand. I recommend using third-party libraries, such as ICU, to work correctly with Unicode strings until the Standards Committee comes up with a suitable, safe, and easier-to-use replacement for the deprecated functionality.

## REGULAR EXPRESSIONS

Regular expressions, defined in <regex>, are a powerful string-related feature of the Standard Library. They support a special mini-language for string processing and might seem complicated at first, but once you get to know them, they make working with strings easier. Regular expressions can be used for several string operations:

- Validation: Check if an input string is well formed. For example, is the input string a well-formed phone number?
- Decision: Check what kind of string an input represents. For example, is the input string the name of a JPEG or a PNG file?
- Parsing: Extract information from an input string. For example, extract the year, month, and day from a date.
- Transformation: Search substrings and replace them with a new formatted substring. For example, search all occurrences of "C++23" and replace them with "C++".
- Iteration: Search all occurrences of a substring. For example, extract all phone numbers from an input string.
- Tokenization: Split a string into substrings based on a set of delimiters. For example, split a string on whitespace, commas, periods, and so on, to extract the individual words.

Of course, you could write your own code to perform any of these operations on strings, but I recommend using the regular expressions functionality, because writing correct and safe code to process strings is tricky.

Before going into more detail on regular expressions, there is some important terminology you need to know. The following terms are used throughout the discussion:

- Pattern: The actual regular expression is a pattern represented by a string.
