
### Coding Guidelines

Any misconceptions about the white space will appear between preprocessing tokens that have been stringized is a developer education issue, not a coding guideline issue.

### Example

The following assigns the string literal "x y \\a+ 1" to p.

```
1 #define mkstr(a) #a
2
3 char *p = mkstr(x y \\a+
4 1);
```

Your author cannot think of a way to generate multiple, adjacent, space characters in a stringized sequence of preprocessing tokens.

White space before the first preprocessing token and after the last preprocessing token composing the argument is deleted.

### Commentary

This specification mirrors the one given for the replacement list and it is given for the same reasons.

Otherwise, the original spelling of each preprocessing token in the argument is retained in the character string literal, except for special handling for producing the spelling of string literals and character constants: a \\ character is inserted before each " and \\ character of a character constant or string literal (including the delimiting " characters), except that it is implementation-defined whether a \\ character is inserted before the \\ character beginning a universal character name.

### Commentary

This specification is intended to ensure that the output produced by passing the string produced by the stringize operator as an argument to printf(), for instance, is the same as the visible form (with white-space characters reduced to a single space character) of the preprocessing token sequence immediately prior to being stringized (although this sequence may not exist in the visible source). In the following example:

```
1 #define mkstr(s) #s
2
3 char *at = mkstr(\u0040);
```

if UCNs are mapped in translation phase 1 and @ is a supported character then the invocation of mkstr expands to "@". Otherwise the conversion occurs in translation phase 5 and the invocation expands to "\\u0040".

### C90

Support for universal character names is new in C99.

### C++

Support for universal character names is available in C++. However, wording for this clause of the C++ Standard was copied from C90, which did not support universal character names. The behavior of a C++ translator can be viewed as being equivalent to another C99 translator, in this regard. A C++ translator is not required to document its handling of a \\ character before a universal character name.

### Example

The # operator provides a mechanism for producing defined behavior from what appears to be a sequence of preprocessing tokens having no guaranteed interpretation within the C Standard.

```
1 #define mkstr(x) #x
2
3 char *p = mkstr('); /* A single quote might, subject to undefined behavior, be given a meaning. */
```

1955 If the replacement that results is not a valid character string literal, the behavior is undefined.

### Commentary

For instance, syntactically, occurrences of the backslash character in string literals are limited to escape sequences. In the following example:

```
#define mkstr(x) #x
char *p = mkstr(a \ b); /* "a \ b" violates the syntax of string literals */
```

the result of the # operator need not be "a \ b".

### Common Implementations

Most implementations simply create a sequence of characters. However, processing in subsequent phases of translation (e.g., conversion of escape sequences) may also result in undefined behavior.

1956 The character string literal corresponding to an empty argument is "".

### Commentary

This specification is more consistent than the stringize operator not returning any preprocessing token for this case.

### C90

An occurrence of an empty argument in C90 caused undefined behavior.

### C++

Like C90, the behavior in C++ is not explicitly defined (some implementations e.g., Microsoft C++, do not support empty arguments).

1957 The order of evaluation of # and ## operators is unspecified.

### Commentary

The C committee chose not to specify the relative precedence of these operators. In:

```
#define STR_GLUE(a, b) #a ## b
char *p = STR_GLUE(1, 2);
```

if [1] is glued to [2] and then stringized the resulting preprocessing token is defined. However, stringizing [1] and then attempting to glue it to [2] does not yield a defined preprocessing token (the behavior is undefined).

When both operators occur in a replacement list, performing token gluing first would appear to give the highest probability of having a defined result, when a stringize operator is also present. However, there is no requirement that implementations use this order. There is no need to specify an evaluation order for the # operator because it is unary (the evaluation order of the ## operator is discussed elsewhere).

### Coding Guidelines

An order dependency on the evaluation of the # and ## operators only exists when either of them could be applied to the same preprocessing token in a replacement list. Unlike full expression evaluation it is not possible to use parentheses to group operands with preprocessor operator. These operators have to be adjacent to the preprocessing tokens they operate on. However, this combination of events rarely occurs (there are no occurrences in the .c files) and thus a guideline recommendation is not considered worthwhile.

### Example

It is possible to specify an ordering by breaking the operations out into separate macro definitions.

```
1 #define MK_STR(a) #a
2 #define GLUE(a, b) a ## b
3
4 char *p1 = MK_STR(GLUE(1, 2));
5
6 #define STR_GLUE(a, b) MK_STR(a ## b)
7
8 char *p2 = STR_GLUE(1, 2);
```

## 6.10.3.3 The ## operator

### Constraints

A ## preprocessing token shall not occur at the beginning or at the end of a replacement list for either form of macro definition.

### Commentary

The ## preprocessing token is a binary operator, requiring two operands. This operator is often called the token gluing, glue, or token pasting operator. Unlike the # operator, there is no requirement that the ## operator only be applied to preprocessing tokens that are parameters.

### Common Implementations

gcc supports an additional use for the ## preprocessing operator. If a macro parameter accepting a variable number of arguments is passed no arguments and a ## appears before its use in the replacement list, the preceding comma punctuator is removed from the expanded replacement list. For instance, in:

```
1 #define eprintf(format, args...) \
2     fprintf(stderr, format , ## args)
3
4 /* The invocation */
5
6 eprintf("failure!\n");
7
8 /* is expanded to: */
9
10 *
11     fprintf(stderr, "failure!\n");
12 *
13     rather than to:
14 *
15     fprintf(stderr, "failure!\n" , );
16 */
```

The Plan 9 C compiler intentionally lacks support for the ## operator.[106]

### Example

Readers might like to work out which of the following two assignments to max relies on undefined behavior and which is strictly conforming

```
1 #define CONCAT_(A, B) A ## B file_1.c
2 #define CONCAT_U_(A) A ## u
3 #define ULONG32_C(c__) CONCAT_(CONCAT_U_(c__), 1)
4 #define ULONG32_MAX ULONG32_C(4294967295)
5
6 unsigned long max = ULONG32_MAX;
```

```
1 #define _XCONCAT_(A, B) A ## B
2 #define _CONCAT_(A, B) _XCONCAT_(A, B)
3
4 #define _XCONCAT_U_(A) A ## u
5 #define CONCAT_U_(A) _XCONCAT_U_(A)
6 #define ULONG32_X(_c) _CONCAT_( _CONCAT_U_( _c ), 1)
7 #define ULONG32_MAX ULONG32_X(ULONG32(0x7fffffff))
8
unsigned long max = ULONG32_MAX;
```

Table 1959.1: Occurrence of the ## preprocessor operator (as a percentage of all occurrences of that operator). The form, ## identifier is a gcc extension (described in the Common Implementations subclause). Based on the visible form of the .c and .h files.

| Preprocessing Token Sequence | % |
| :--- | :--- |
| identifier ## identifier | 70.2 |
| , ## identifier | 24.2 |
| identifier ## identifier ## identifier | 15.7 |
| others | 4.8 |
| integer-constant ## identifier | 1.8 |
| integer-constant ## identifier ## integer-constant | 1.0 |
| identifier ## integer-constant | 1.0 |

### Semantics

1959 If, in the replacement list of a function-like macro, a parameter is immediately preceded or followed by a ## preprocessing token, the parameter is replaced by the corresponding argument's preprocessing token sequence;

### Commentary

In this case the argument will not have been macro expanded before this replacement occurs (so if it consists of more than one preprocessing token only the first, and/or the last, are operated on).

Another facility relied on in much current practice but not specified in K&R is “token pasting” or building a new token by macro argument substitution. One pre-C89 implementation replaced a comment within a macro expansion by no characters instead of the single space called for in K&R. The C89 Committee considered this practice unacceptable.

As with “stringizing”, the facility was considered desirable, but not the extant implementation of this facility, so the C89 Committee invented another preprocessing operator. The ## operator within a macro expansion causes concatenation of the tokens on either side of it into a new composite token.

The specification of this pasting operator is based on these principles:

- Paste operations are explicit in the source.
- The ## operator is associative.
- A formal parameter as an operand for ## is not expanded before pasting. The actual parameter is substituted for the formal parameter; but the actual parameter is not replaced. Given, for example
  1 #define a(n) aaa ## n
  2 #define b 2
  the expansion of a(b) is aaa, not aaa2 or aaan.
- A normal operand for ## is not expanded before pasting.
