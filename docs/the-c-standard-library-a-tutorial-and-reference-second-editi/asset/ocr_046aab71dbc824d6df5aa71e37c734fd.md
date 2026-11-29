See Section 13.2.15, page 689, for the implementation of a user-defined traits class that lets strings behave in a case-insensitive manner.

# 16.1.5 Internationalization of Special Characters

One issue with character encodings remains: How are special characters, such as the newline or the string termination character, internationalized? The class `basic_ios<>` has members `widen()` and `narrow()` that can be used for this purpose. Thus, the newline character in an encoding appropriate for the stream str can be written as follows:

```
strm.widen('\n') // internationalized newline character
```

The string-termination character in the same encoding can be created like this:

```
strm.widen('\0') // internationalized string-termination character
```

See the implementation of the end() manipulator in Section 15.6.2, page 777, for an example use.

The functions `widen()` and `narrow()` use a locale object: more precisely, the `ctype<>` facet of this object. This facet can be used to convert all characters between `char` and some other character representations. It is described in Section 16.4.4, page 891. For example, the following expression converts the character c of type `char` into an object of type `charType` by using the locale object `loc`:

```
std::use_facet<std::ctype<charType>>(loc).widen(c)
```

The details of the use of locales and their facets are described in the following sections.

# 16.2 The Concept of Locales

A common approach to internationalization is to use environments, called _locales_, to encapsulate national or cultural conventions. The C community uses this approach. Thus, in the context of internationalization, a locale is a collection of parameters and functions used to support national or cultural conventions. According to X/Open conventions, the environment variable LANG is used to define the locale to be used. Depending on this locale, different formats for floating-point numbers, dates, monetary values, and so on, are used.

The format of the string defining a locale is normally this:

```
language[_area[.code]][@modifier]
```

where

+   - `language` represents the language, such as English or German. It is usually a string of two lowercase letters, such as en or de.
+   - `area` is the area, country, or culture where this language is used. It is usually a string of two uppercase letters, such as US or DE.