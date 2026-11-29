
146) Since, by macro-replacement time, all character constants and string literals are preprocessing tokens, not sequences possibly containing identifier-like subsequences (see 5.1.1.2, translation phases), they are never scanned for macro names or parameters.

### Commentary

This issue is discussed in more detail elsewhere.

### Other Languages

Some early implementations had preprocessors that were character based and scanned character constants and string literals for macro names to expand.

### Example

```
#define X marks the spot

char *str = "Xmas"; /* Not expanded to "marks the spotmas". */
```

147) Despite the name, a non-directive is a preprocessing directive.

### Commentary

This footnote was added by the response to DR #250. In the following example #nonstandard has the status of a preprocessing directive and the behavior is undefined:

```
#define nothing(x)

nothing (
nothing
#nonstandard
)
```

## 6.10.3.1 Argument substitution

After the arguments for the invocation of a function-like macro have been identified, argument substitution takes place.

### Commentary

The term argument substitution is also commonly used by developers to refer to this process. How a sequence of preprocessing tokens within a source file are split into the arguments that belong to a particular function-like macro invocation is discussed elsewhere.

### Coding Guidelines

Experience suggests that many developers do not have accurate knowledge of the sequence of operations that occur during argument substitution. In many cases this lack of knowledge is not significant because the final result is as expected. In more subtle cases the results may be surprising. However, your author is not aware of any pattern to these developer misconceptions and so is unable to word any guideline recommendation. Given that there are few cases where a detailed knowledge of the sequence of operations is needed education may not help (i.e., without practice developers are unlikely to remember what they learned some time ago). Developer uncertainty about the sequence of events may lead them to select the most likely behavior from among a range of possibilities they consider to be plausible in the given context. There are no obvious guideline recommendations covering this pattern of usage.

1946 A parameter in the replacement list, unless preceded by a # or ## preprocessing token or followed by a ## preprocessing token (see below), is replaced by the corresponding argument after all macros contained therein have been expanded.

### Commentary

That is, parameters occurring in the replacement list are replaced after their corresponding arguments have been macro expanded. The # and ## operator contexts are the only situations where any macros appearing in a parameter's corresponding argument are not considered for replacement. In the following the expanded form of PARAM is not examined for preprocessing tokens that have the same spelling as a parameter of F.

```
#define PARAM param
#define F(param) param + PARAM

int glob = F(1); /* Expands to 1param, rather than 1+1 */
```

1947 Before being substituted, each argument's preprocessing tokens are completely macro replaced as if they formed the rest of the preprocessing file;

### Commentary

Each argument is expanded in isolation (i.e., there is no interaction between arguments or any other preprocessing tokens in the source file).

### Example

In the following the argument in the invocation of FM2 is expanded to the two tokens {FM1} and {(}.

```
#define L_PAREN (
#define FM1(a) a
#define FM2(b) b 23

void f1(void)
{
    FM2(FM1 L_PAREN);
}
```

Completely expanding the argument requires that FM1 then be expanded (it is followed by an opening parentheses). However, this expansion does not succeed because there is no matching closing parentheses, in the sequence of preprocessing tokens for that argument. The behavior is undefined. Continuing on from the above source:

```
void f2(void)
{
    FM2(FM1(L_PAREN));
}
```

FM2 expands to (23). The following definition achieves what may have been intended:

```
#define FM3(c, d) c d 23)

void f3(void)
{
    FM3(FM1, L_PAREN);
}
```

the invocation of FM3 expands to 23 (the argument FM1 is not expanded further, as an argument, because it is not followed by an opening parentheses).

no other preprocessing tokens are available.

### Commentary

In particular any subsequent preprocessing tokens from the source file, or any preprocessing tokens following the parameter in the replacement list.

An identifier __VA_ARGS__ that occurs in the replacement list shall be treated as if it were a parameter, and the variable arguments shall form the preprocessing tokens used to replace it.

### Commentary

This is a requirement on the implementation.

This is replaced by all the arguments that match the ellipsis, including the commas between them.

The extent to which the arguments corresponding to the parameter __VA_ARGS__ are replaced may be affected by the presence of commas. For instance, in:

```
#define LPAREN (
#define RPAREN ) x y
#define FUNC(x, y) ... __VA_ARGS__
#define ELLIPSE_FUNC(...) ... __VA_ARGS__

ELLIPSE_FUNC(F, LPAREN, 'a', 'b', RPAREN); /* 1st invocation */
ELLIPSE_FUNC(F LPAREN 'a', 'b' RPAREN); /* 2nd invocation */
```

the argument in the second invocation of ELLIPSE_FUNC expands to F('a', 'b') which in turn expands to 'a' + 'b'. This expansion sequence does not occur in the first invocation because of the comma separating F from ( (and other preprocessing tokens).

### C99

Support for __VA_ARGS__ is new in C99.

### C++

Support for __VA_ARGS__ is new in C99 and is not specified in the C++ Standard.

## 6.10.3.2 The # operator

### Constraints

Each # preprocessing token in the replacement list for a function-like macro shall be followed by a parameter as the next preprocessing token in the replacement list.

### Commentary

Within a replacement list the # preprocessing token is a unary operator. It is commonly called the stringize operator.

This operator is intended to be applied to the unexpanded form of the corresponding argument. Other preprocessing tokens in the replacement list can be stringized by simply delimiting them in double-quotes. Occurrences of a # preprocessing token that are not followed by a parameter are probable unintended and this constraint requirement ensures that translators will issue a diagnostic.

### Usage

Based on the visible form of the .c files 0.26% (0.09% .h files) of the replacement lists of macro definitions contained a # operator. There were no obvious patterns to the usage.

### Semantics

1951 If, in the replacement list, a parameter is immediately preceded by a # preprocessing token, both are replaced by a single character string literal preprocessing token that contains the spelling of the preprocessing token sequence for the corresponding argument.

### Commentary

Some pre-C89 implementations decided to replace identifiers found within a string literal if they matched a macro argument name. The replacement text is a "stringized" form of the actual argument token sequence. This practice appears to be contrary to K&R's definition of preprocessing in terms of token sequences. The C89 Committee declined to elaborate the syntax of string literals to the point where this practice could be condoned; however, since the facility provided by this mechanism seems to be widely used, the C89 Committee introduced a more tractable mechanism of comparable power.

In the following example:

```
#define HASH #
#define M(a) HASH a /* Expands to # a */
```

the # preprocessing token exists in the expanded replacement list, rather than the replacement list and is considered to be a punctuator rather than an operator.

### Common Implementations

Microsoft C supports the preprocessor operator ## (called the charizing operator) as an extension. It converts its operand to a character constant.

### Example

```
#define mkstr(a) # a

char *p1 = mkstr("mpa"); /* Assigns "\"mpa\"\a" */
char *p2 = mkstr(000); /* Assigns "000" */
char *p3 = mkstr(0); /* Assigns "0" */
char *p4 = mkstr(0004); /* Assigns "0004" */
char *p5 = mkstr(0.001E+000); /* Assigns "0.001E+000" */
char *p6 = mkstr(x)
/* No new-line in created string, i.e., "xyz" */
char
y;
char *p7 = mkstr(
K); /* Assigns "0 K" */
```

1952 Each occurrence of white space between the argument's preprocessing tokens becomes a single space character in the character string literal.

### Commentary

Whether multiple white space between preprocessing tokens has already been converted to a single white space before this conversion is discussed elsewhere. Also there is no white space added where none existed in the source file.

One problem with defining the effect of stringizing is the treatment of white space occurring in macro definitions. Where this could be discarded in the past, now upwards of one logical line may have to be retained. As a compromise between token-based and character-based preprocessing disciplines, the C89 Committee decided to permit white space to be retained as one bit of information: none or one. Arbitrary white space is replaced in the string by one space character.
