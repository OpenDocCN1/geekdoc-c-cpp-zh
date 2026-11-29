
## Example

```
#include <stdio.h>

wchar_t *wp = L"My ascii friend said: " "Hello " L"Tamai San";
```

otherwise, it is treated as a character string literal.

## Commentary

There is no reason to treat it otherwise.

## Example

```
char *long_string = "Strings that span more than one"
"line are best split up to make"
"them more readable.";
```

In translation phase 7, a byte or code of value zero is appended to each multibyte character sequence that results from a string literal or literals.66

## Commentary

This zero value byte specifies how string literals are delimited in C. An alternative specification would have been to specify that a length byte, or word, should be placed before the first character of the string literal. This byte becomes part of the value of the string literal. It is always added, even if the multibyte character sequence already contains a byte with value zero anywhere within itself. However, there is a special case involving initializations where this byte is not added.

## Other Languages

Few languages specify the representation of string literals. Many implementations of Pascal originally used a byte at the front of the string to hold the number of characters in the literal. Using of a length byte limits the maximum length of a string literal. A number of Pascal implementations subsequently migrated to the null termination representation (which also provided compatibility with C).

## Coding Guidelines

Experience has shown that developers regularly fail to take this zero value appearing at the end of a string literal into account. For instance, when allocating storage for a copy of a string literal, forgetting to add one to the value returned by the strlen function.

## Example

```
char sa[4] = "abc"; /* sa[3] initialized with the value zero. */
char *two_strings = "abc" "def"; /* Zero value appended to the concatenated string literal. */
char *two_zeros = "1\000"; /* A zero byte is still appended. */
```

The multibyte character sequence is then used to initialize an array of static storage duration and length just sufficient to contain the sequence.

## Commentary

This initialization occurs during program startup. The array of static storage duration is the sequence of storage locations used to hold the individual multibyte characters. Note that this storage area is not const qualified. Modifying a string literal is not prohibited, but it may have unexpected effects. Unlike the specification for compound literals, this array is not referred to as an unnamed object (although it is effectively one).

## Other Languages

Most languages treat string literals as if they had static storage duration, but do not always explicitly call out this fact. Few languages discuss the underlying representation details of how string literals are allocated storage.

## Common Implementations

Some freestanding implementations place string literals in read-only memory, often in the same storage area as the executable code. The reasons for this are economic as well as technical, read-only storage being cheaper than read/write storage. This usage also occurs on some hosted implementations, but is becoming rarer as vendors don't always want to give users read access to storage containing executable code (usually for security reasons).

A few hosted implementations mark the storage used for string literals as read-only. Such usage requires hardware support and only a few hosts provide such fine-grain memory management of program data.

904 For character string literals, the array elements have type char, and are initialized with the individual bytes of the multibyte character sequence;

## Commentary

A character string literal is thus indistinguishable in storage from an array of char that had each element assigned the appropriate character value, the last array element being assigned the value zero.

## C++

> An ordinary string literal has type “array of n const char” and static storage duration (3.7), where n is the size of the string. ...

```
char *g_p = "abc"; /* const applies to the array, not the pointed-to type. */
void f(void)
{
    "xyz"[1] = 'Y'; /* relies on undefined behavior, need not be diagnosed */
    "xyz"[1] = 'Y'; // ill-formed, object not modifiable lvalue
}
```

## Example

If the identifier anonymous denotes the arrays of static storage duration allocated by the implementation to hold string literals, then the following initializers are equivalent:

```
static char anonymous_a[] = "aXf";
static char anonymous_b[] = {(char)'a', (char)0xff, 0};
```

905 for wide string literals, the array elements have type wchar_t, and are initialized with the sequence of wide characters corresponding to the multibyte character sequence, as defined by the mbstowcs function with an implementation-defined current locale.

## Commentary

The mbstowcs function maps from the representation used in the wide string to the wide character representation used for the type wchar_t. This function maps a sequence of such multibyte characters, while the mbtowc function specified for wide character constants operates on a single multibyte character. A developer-defined typedef whose name is wchar_t does not have any effect on the type of a wide character constant, as per the behavior for wide character constants.

## C90

The specification that mbstowcs be used as an implementation-defined current locale is new in C99.

## C++

> 2.13.4p1 An ordinary string literal has type “array of n const char” and static storage duration (3.7), where n is the size of the string. ...

The C++ Standard does not specify that mbstowcs be used to define how multibyte characters in a wide string literal be mapped:

> 2.13.4p5 The size of a wide string literal is the total number of escape sequences, universal-character-names, and other characters, plus one for the terminating L'\0'.

The extent to which the C library function mbstowcs will agree with the definition given in the C++ Standard will depend on its implementation-defined behavior in the current locale.

## Coding Guidelines

The issue of ensuring consistency of locales is discussed elsewhere.

66) A character string literal need not be a string (see 7.1.1), because a null character may be embedded in it by a \0 escape sequence.

## Commentary

This footnote is highlighting an important distinction—a string is terminated by the first null character in a sequence of characters, while a character string literal is simply a sequence of characters enclosed between double-quote characters. A translator will still append a zero to a string literal, even if it already contains one.

## C++

This observation is not made in the C++ document.

## Other Languages

Many languages do not specify how strings are to be represented, but their implementations do need to select some method. Any implementation that chooses to indicate the end of a string by using a value that could be contained within a string literal will encounter this issue.

## Coding Guidelines

The usual method of finding the end of a string literal is to search for the terminating null character. If a string literal contains more than one such byte, some other method of knowing the number of bytes may be needed. Such usage is certainly unusual and runs counter to common developer expectations (always a potential source of faults). However, there is little evidence to show that faults are introduced into programs because of the presence of multiple null characters in string literals.

## Example

```
1 char *seven_nulls = "\0\0\0\0\0\0\0"; /* 7th added by translator. */
2 char *packed_alphabet = "a\bilities\bility\bable\about";
```

907 The value of a string literal containing a multibyte character or escape sequence not represented in the execution character set is implementation-defined.

## Commentary

A string literal is the sum of its parts. This specification of behavior mimics that given for character constants.

## C90

This specification of behavior is new in C99.

## C++

Like C90, there is no such explicit specification in the C++ Standard.

## Common Implementations

Most implementations map octal and hexadecimal escape sequences to their numeric value and copy this into the program image.

## Usage

In the visible form of the .c files 2.1% (.h 2.9%) of characters in string literals are not in the basic execution character set (the value of escape sequences were compared using the values of the Ascii character set).

908 It is unspecified whether these arrays are distinct provided their elements have the appropriate values.

## Commentary

A translator may assign string literals that contain the same values to the same storage locations. This has the advantage of reducing the total amount of storage required for static data. It is also possible to overlay string literals with characters at the end of other string literals. However, there is a possible interaction here with the **restrict** qualifier. Passing a string literal as an argument to a function whose parameter is a pointer to restrict-qualified type could be undefined behavior, if the storage used to hold the string literal was shared by more than one reference to that literal. There is a similar statement for string literals associated with compound literals.

## C++

Clause 2.13.4p4 specifies that the behavior is implementation-defined.

## Other Languages

Most languages do not permit the contents of string literals to be modified, so whether they share the same storage locations is not an issue.

## Coding Guidelines

The developer does not usually have any control over how string literals are allocated in storage; but the developer can choose not to modify them.

## Example

In the following code do p1 and p2 both initially point to the same static array? Does p3 == (p1 + 6)?

```
char *p1 = "Hello World";
char *p2 = "Hello World";
char *p3 = "World";
```
