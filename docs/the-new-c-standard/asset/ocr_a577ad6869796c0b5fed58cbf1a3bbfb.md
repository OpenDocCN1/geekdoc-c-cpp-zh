# # Coding Guidelines

It is possible that a character constant may denote a value that is not representable in some implementations `char` type. An implementation’s inability to support the desired behavior for these values is an issue that may need to be taken into account when selecting which vendors’ translator to use. A guideline recommending against creating such a character constant serves no practical purpose (it is assumed that such a value was denoted using a character constant for a purpose).

wide character constant of type

A wide character constant has type `wchar_t`, an integer type defined in the `<stddef.h>` header.

size_t 127 result type

# ## Commentary

It is the responsibility of the implementation to ensure that the definition of `wchar_t` contained in the `<stddef.h>` header is compatible with the internal type used by the translator to assign a type to wide character constants. A developer-defined typedef whose name is `wchar_t` does not have any effect on the type of a wide character constant, as per the behavior for `sizeof` and `size_t`.

# ## C++

> > A wide-character literal has type `wchar_t`.

In C++ `wchar_t` is one of the basic types (it is also a keyword). There is no need to define it in the `<stddef.h>` header.

> > Type `wchar_t` shall have the same size, signedness, and alignment requirements (3.9) as one of the other integral types, called its underlying type.

Although C++ includes the C library by reference, the `<stddef.h>` header, in a C++ implementation, cannot contain a definition of the type `wchar_t`, because `wchar_t` is a keyword in C++. It is thus possible to use the type `wchar_t` in C++ without including the `<stddef.h>` header.

# ## Other Languages

In Java all character constants are capable of representing the full Unicode character set; there is no distinction between ordinary characters and wide characters.

# ## Common Implementations

The type `wchar_t` usually has a character type on implementations that only support the basic execution character set.

# ## Coding Guidelines

A program that contains wide characters is also likely to use the type `wchar_t` and the coding guideline issues are discussed under that type.

multibyte character mapped by mbtowc

extended character set 216

The value of a wide character constant containing a single multibyte character that maps to a member of the extended execution character set is the wide character corresponding to that multibyte character, as defined by the `mbtowc` function, with an implementation-defined current locale.

# ## Commentary

This requirement applies to members of the extended character set, not to members of the basic source character set.

From the practical point of view, translators need at least some of the members of the basic source character set to always map to the same values. For instance, the format specifiers used in the `scanf` family of functions treat white space as a special directive. Multibyte characters in the format string are converted to wide characters in parsing the format, but there is no `isspace` library function to test for these characters. The only method is to check whether a character value is within the range of the basic execution character set and use the `isspace` library function. The translator behaves as-if the program fragment: