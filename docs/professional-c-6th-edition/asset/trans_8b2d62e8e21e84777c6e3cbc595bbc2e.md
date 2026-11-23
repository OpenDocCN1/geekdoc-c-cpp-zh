

using u16string = basic_string<char16_t>;
using u32string = basic_string<char32_t>;
```

Similarly, the Standard Library provides `std::string_view`, `wstring_view`, `u8string_view`, `u16string_view`, and `u32string_view`, all based on `basic_string_view`.

Multibyte strings are strings with characters composed of one or more bytes using a locale-dependent encoding. Locales are discussed later in this chapter. A multibyte string could use Unicode encoding, or any other kind of encoding such as Shift-JIS, EUC-JP, and so on. Conversion functions are available to convert between `char8_t`/`char16_t`/`char32_t` and multibyte strings, and vice versa: `mbrtoc8()` and `c8rtomb()`, and `mbrtoc16()`, `c16rtomb()`, `mbrtoc32()`, and `c32rtomb()`.

Unfortunately, the support for `char8_t`, `char16_t`, and `char32_t` doesn't go much further. There are some conversion classes available (see later in this chapter), but, for example, there is nothing like a version of `cout`, `cin`, `println()`, `format()`, and so on, that supports these character types; this makes it difficult to print such strings to a console or to read them from user input. If you want to do more with such strings, you need to resort to third-party libraries. International Components for Unicode (ICU) is one well-known library that provides Unicode and globalization support for your applications. (See icu-project.org.)

C++23 improves things slightly. It allows a u8 UTF-8 string literal to initialize an array of type `const char` or `const unsigned char`, and functions like `std::format()` and `print()` do support `const char[]`. For example, the following initializes a `const char[]` array with a UTF-8 string literal and then prints it using `println()`. If your environment is set up to handle Japanese characters, then the output is "Hello" in Japanese.

```
const char hello[] { u8"こんにちは世界" };
println("{}", hello);
```

If you would use `char8_t[]` instead of `char[]` as follows, you will get a compilation error as `println()` doesn't understand the `char8_t` type.

```
const char8_t hello[] { u8"こんにちは世界" };
println("{}", hello); // Error: doesn't compile!
```

## 本地化字符串字面量

A critical aspect of localization is that you should never put any native-language string literals in your source code, except maybe for debugging strings targeted at the developer. In Microsoft Windows applications, this is accomplished by putting all strings at an application in `STRINGTABLE` resources. Most other platforms offer similar capabilities. If you need to translate your application to another language, translating those resources should be all you need to do, without requiring any source changes. There are tools available that will help you with this translation process.

To make your source code localizable, you should not compose sentences out of string literals, even if the individual literals can be localized. Here is an example:

```
unsigned n { 5 };
wstring filename { L"file.txt" };
wcout << n << L" bytes read from " << filename << endl;
```

This statement cannot be localized to, for example, German because it requires a reordering of the words. The German translation is as follows:

```
wcout << n << L" Bytes aus " << filename << L" gelesen" << endl;
```

To make sure you can properly localize such strings, you could implement it as follows:

```
vprint_unicode(loadResource(IDS_TRANSFERRED), make_format_args(n, filename));
```

IDS_TRANSFERRED is the name of an entry in a string resource table. For the English version, IDS_TRANSFERRED could be defined as "(0) bytes read from {1}", while the German version of the resource could be defined as "(0) Bytes aus {1} gelesen". The loadResource() function loads the string resource with the given name, and vprint_unicode() (see Chapter 2) substitutes {0} with the value of n and {1} with the value of filename.

## 区域设置和 Facet

Character sets are only one of the differences in data representation between countries. Even countries that use similar character sets, such as Great Britain and the United States, still differ in how they represent certain data, such as dates and monetary values.

The standard C++ mechanism that groups specific data about a particular set of cultural parameters is called a locale. An individual component of a locale, such as date format, time format, number format, and so on, is called a facet. An example of a locale is US English. An example of a facet is the format used to display a date. Several built-in facets are common to all locales. C++ also provides a way to customize or add facets.

There are third-party libraries available that make it easier to work with locales. One example is boost.locale (boost.org), which is able to use ICU as its backend, supporting collations and conversions, converting strings to uppercase (instead of converting character by character to uppercase), and so on.

### Locales

When using I/O streams, data is formatted according to a particular locale. Locales are objects that can be attached to a stream, and they are defined in <locale>. Locale names are implementation specific. The POSIX standard is to separate a language and an area into two-letter sections with an optional encoding. For example, the locale for the English language as spoken in the United States is en_US, while the locale for the English language as spoken in Great Britain is en_GB. The locale for Japanese spoken in Japan with Japanese Industrial Standard encoding is ja_JP.jis.

Locale names on Windows can have two formats. The preferred format is similar to the POSIX format but uses a dash instead of an underscore. The second, old format looks as follows where everything between square brackets is optional:

```
lang[_country_region[.code_page]]
```

The following table shows some examples of the POSIX, preferred Windows, and old Windows locale formats:

| LANGUAGE | POSIX | WINDOWS | WINDOWS OLD |
|---|---|---|---|
| US English | en_US | en-US | English_United States |
| Great Britain English | en_GB | en-GB | English_Great Britain |

Most operating systems have a mechanism to determine the locale as defined by the user. In C++, you can pass an empty string to the `std::locale` constructor to create a `locale` from the user's environment. Once this object is created, you can use it to query the `locale`, possibly making programmatic decisions based on it.

### Global Locale

The `std::locale::global()` function can be used to replace the global C++ locale in your application with a given locale. The default constructor of `std::locale` returns a copy of this global locale. Keep in mind, though, that the C++ Standard Library objects that use locales, for example streams such as `cout`, store a copy of the global locale at construction time. Changing the global locale afterwards does not impact objects that were already created before. If needed, you can use the `imbue()` member function on streams (see the next section) to change their locale after construction.

Here is an example outputting a number with the default locale, changing the global locale to US English and outputting the same number again:

```
void print()
{
    stringstream stream;
    stream << 32767;
    printIn("", stream.str());
}

int main()
{
    print();
    locale::global(locale { "en-US" }); // "en_US" for POSIX
    print();
}
```

The output is as follows:

```
32767
32,767
```

### Using Locales

The following code demonstrates how to use the user's locale for a stream by calling the `imbue()` member function on the stream. The result is that everything that is sent to `cout` is formatted according to the formatting rules of the user's environment:

```
cout.imbue(locale { "" });
cout << "User's locale: " << 32767 << endl;
```

This means that if your system locale is English United States and you output the number 32767, the number is displayed as 32,767; however, if your system locale is Dutch Belgium, the same number is displayed as 32.767.

