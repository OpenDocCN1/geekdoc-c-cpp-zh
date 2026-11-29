+   - explicit
+   - public
+   - using
+   - export
+   - reinterpret_cast
+   - virtual
+   - false
+   - static_cast
+   - wchar_t
+   - friend
+   - template

The C++ Standard does not include the keywords restrict, _Bool, _Complex, and _Imaginary. However, identifiers beginning with an underscore followed by an uppercase letter is reserved for use by C++ implementations (17.4.3.1.21). So, three of these keywords are not available for use by developers.

In C the identifier wchar_t is a typedef name defined in a number of headers; it is not a keyword.

The C99 header <stdbool.h> defines macros named bool, true, false. This header is new in C99 and is not one of the ones listed in the C++ Standard as being supported by that language.

# Other Languages

Modula-2 requires that all keywords be in uppercase. In languages where case is not significant keywords may appear in a mixture of cases.

# Common Implementations

The most commonly seen keyword added by implementations, as an extension, is asm. The original K&R specification included entry as a keyword; it was reserved for future use.

The processors that tend to be used to host freestanding environments often have a variety of different memory models. Implementation support for these different memory models is often achieved through the use of additional keywords (e.g., near, far, huge, segment, and interrupt). The C for embedded systems TR defines the keywords __Accum, __Fract, and __Sat.

# Coding Guidelines

One of the techniques used by implementations, for creating language extensions is to define a new keyword. If developers decided to deviate from the guideline recommendation dealing with the use of extensions, some degree of implementation vendor independence is often desired. Some method for reducing the impact of the use of these keywords, on a program's portability, is needed. The following are a number of techniques:

+   - Use of macro names. Here a macro name is defined and this name is used in place of the keyword (which is the macro's body). This works well when there is no additional syntax associated with the keyword and the semantics of a program are unchanged if it is not used. Examples of this type of keyword include near, far and huge.
+   - Limiting use of the keyword in source code. This is possible if the functionality provided by the keyword can be encapsulated in a function that can be called whenever it is required.
+   - Conditional compilation. Littering the source code with conditional compilation directives is really a sign of defeat; it has proven impossible to control the keyword usage.

If there are additional tokens associated with an extension keyword, there are advantages to keeping all of these tokens on the same line. It simplifies the job of stripping them from the source code. Also a number of static analysis tools have an option to ignore all tokens to the end of line when a particular keyword is encountered. (This enables them to parse source containing these syntactic extensions without knowing what the syntax might be.)