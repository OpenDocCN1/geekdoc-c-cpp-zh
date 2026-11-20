
- two styles of comments provided
- comment starts with // and proceeds to end of line
- comment starts with /* and proceeds to first */

```
// This is an example of a comment.
/* This is another example of a comment. */
/* This is an example of a comment that
spans
multiple lines. */
```

- comments of /*...*/ style *do not nest*

```
/*
/* This sentence is part of a comment. */
This sentence is **not** part of any comment **and**
will probably cause a compile error.
*/
```

identifiers used to name entities such as: types, objects (i.e., variables), and functions

valid identifier is sequence of one or more letters, digits, and underscore characters that does not begin with a digit

identifiers that begin with underscore (in many cases) or contain double underscores are reserved for use by C++ implementation and should be avoided

examples of valid identifiers:
- event_counter
- eventCounter
- sqrt_2
- f_o_o_b_a_r_4_2

identifiers are case sensitive (e.g., counter and cOuNtEr are distinct identifiers)

identifiers cannot be any of reserved keywords (see next slide)

scope of identifier is context in which identifier is valid (e.g., block, function, global)

## Reserved Keywords

| alignas | default | noexcept | this |
| --- | --- | --- | --- |
| alignof | delete | not | thread_local |
| and | do | not_eq | throw |
| and_eq | double | nullptr | true |
| asm | dynamic_cast | operator | try |
| auto | else | or | typedef |
| bitand | enum | or_eq | typeid |
| bitor | explicit | private | typename |
| bool | export | protected | union |
| break | extern | public | unsigned |
| case | false | register | using |
| catch | float | reinterpret_cast | virtual |
| char | for | return | void |
| char16_t | friend | short | volatile |
| char32_t | goto | signed | wchar_t |
| class | if | sizeof | while |
| compl | inline | static | xor |
| const | int | static_assert | xor_eq |
| constexpr | long | static_cast | override* |
| const_cast | mutable | struct | final* |
| continue | namespace | switch | |
| decltype | new | template | |

*Note: context sensitive

## Section 2.3.1

## Preprocessor

- prior to compilation, source code transformed by preprocessor
- preprocessor output then passed to compiler for compilation
- preprocessor behavior can be controlled by preprocessor directives
- preprocessor directive occupies single line and consists of:
- 1. hash character (i.e., "#")
- 2. preprocessor instruction (i.e., define, undef, include, if, ifdef, ifndef, else, elif, endif, line, error, and pragma)
- 3. arguments (depending on instruction)
- 4. line break
- preprocessor can be used to:
- conditionally compile parts of source file
- define macros and perform macro expansion
- include other files
- force error to be generated

### The Preprocessor

- can include contents of another file in source using preprocessor #include directive
- syntax:
  #include <path_specifier>
  or
  #include "path_specifier"
- path_specifier is pathname (which may include directory) identifying file whose content is to be substituted in place of include directive
- typically, angle brackets used for system header files and double quotes used otherwise
- example:
  #include <iostream>
  #include <boost/tokenizer.hpp>
  #include "my_header_file.hpp"
  #include "some_directory/my_header_file.hpp"

- can include contents of another file in source using preprocessor #include directive
- syntax:
  #include <path_specifier>
  or
  #include "path_specifier"
- path_specifier is pathname (which may include directory) identifying file whose content is to be substituted in place of include directive
- typically, angle brackets used for system header files and double quotes used otherwise
- example:
  #include <iostream>
  #include <boost/tokenizer.hpp>
  #include "my_header_file.hpp"
  #include "some_directory/my_header_file.hpp"

## Defining Macros

- can define macros using `#define` directive
- syntax:
  `#define name value`
- `name` is name of macro and `value` is value of macro
- example:
  `#define DEBUG_LEVEL 10`
- macros can also take arguments
- generally, macros should be avoided when possible (i.e., when other better mechanisms are available to achieve desired effect)
- for example, although macros can be used as way to accomplish inlining of functions, such usage should be avoided since language mechanism exists for specifying inline functions

- can conditionally include code through use of if-elif-else construct
- conditional preprocessing block consists of following (in order)
- 1. #if, #ifdef, or #ifndef directive
- 2. optionally any number of #elif directives
- 3. at most one #else directive
- 4. #endif directive
- code in taken branch of if-elif-else construct passed to compiler, while code in other branches discarded
- example:

```
#if DEBUG_LEVEL == 1
// ...
#elif DEBUG_LEVEL == 2
// ...
#else
// ...
#endif
```

preprocessor predicate __has_include can be used in expressions for preprocessor to test for existence of header files

example:

```
#ifdef __has_include
#  if __has_include(<optional>)
#    include <optional>
#    define have_optional 1
#  elif __has_include(<experimental/optional>)
#    include <experimental/optional>
#    define have_optional 1
#    define experimental_optional
#  else
#    define have_optional 0
#  endif
#endif
```

## Section 2.3.2

## Objects, Types, and Values

- boolean type: **bool**
- character types:
  - char (may be signed or unsigned)
  - signed char
  - unsigned char
  - char16_t
  - char32_t
  - wchar_t
- **char** is distinct type from **signed char** and **unsigned char**
- standard signed integer types:
  - signed char
  - signed short int
  - signed int
  - signed long int
  - signed long long int
- standard unsigned integer types:
  - unsigned char
  - unsigned short int
  - unsigned int
  - unsigned long int
  - unsigned long long int

- "int" may be omitted from names of (non-character) integer types (e.g., "unsigned" equivalent to "unsigned int" and "signed" equivalent to "signed int")
- "signed" may be omitted from names of signed integer types, excluding signed char (e.g., "int" equivalent to "signed int")
- boolean, character, and (signed and unsigned) integer types collectively called integral types
- integral types must use binary positional representation; two's complement, one's complement, and sign magnitude representations permitted
- floating-point types:
  - float
  - double
  - long double
- void (i.e., incomplete/valueless) type: void
- null pointer type: `std::nullptr_t` (defined in header file `cstddef`)

## Literals

- literal (a.k.a. literal constant) is value written exactly as it is meant to be interpreted

examples of literals:
- "Hello, world"
- "Bjarne"
- 'a'
- 'A'
- 123
- 123U
- 1'000'000'000
- 3.1415
- 1.0L
- 1.23456789e-10

### Character Literals

- character literal consists of optional prefix followed by one or more characters enclosed in single quotes
- type of character literal determined by prefix (or lack thereof) as follows:

| Prefix | Literal | Type |
| :--- | :--- | :--- |
| None | ordinary | normally `char` (in special cases `int`) |
| u8 | UTF-8 | `char` |
| u | UCS-2 | `char16_t` |
| U | UCS-4 | `char32_t` |
| L | wide | `wchar_t` |

- special characters can be represented by escape sequence:

| Character | Escape Sequence |
| :--- | :--- |
| newline (LF) | \n |
| horizontal tab (HT) | \t |
| vertical tab (VT) | \v |
| backspace (BS) | \b |
| carriage return (CR) | \r |
| form feed (FF) | \f |
| alert (BEL) | \a |
| backslash (\) | \\ |

| Character | Escape Sequence |
| :--- | :--- |
| question mark (?) | \? |
| single quote (') | \' |
| double quote (") | \" |
| octal number ooo | \ooo |
| hex number hhh | \xhhh |
| code point nnnn | \unnnn |
| code point nnnnnnnn | \Unnnnnnnn |

examples of character literals:

'a' '1' '!' '\n' u'a' U'a' L'a' u8'a'

## Character Literals (Continued)

- decimal digit characters guaranteed to be consecutive in value (e.g., '1' must equal '0' + 1)
- in case of ordinary character literals, alphabetic characters are *not* guaranteed to be consecutive in value (e.g., 'b' is not necessarily 'a' + 1)
