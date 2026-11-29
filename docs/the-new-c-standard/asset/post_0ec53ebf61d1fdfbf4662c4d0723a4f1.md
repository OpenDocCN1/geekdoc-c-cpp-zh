
- Pasting does not cross macro replacement boundaries.
- The token resulting from a paste operation is subject to further macro expansion.

These principles codify the essential features of prior art and are consistent with the specification of the stringizing operator.

## Example

```
#define GLUE(a, b) a ## b
double d = GLUE(3.4e, -3); /* surprise! -3 is two preprocessing tokens */
```

however, if an argument consists of no preprocessing tokens, the parameter is replaced by a placemarker preprocessing token instead.[148]

## Commentary

This defines the term *placemarker*. The standard uses placemarker preprocessing tokens to describe an effect, an implementation need not represent them internally. The need for a placemarker preprocessing token occurs because the ## operator does not cross replacement boundaries.

## C90

The explicit use of the concept of a placemarker preprocessing token is new in C99.

## C++

The explicit concept of a placemarker preprocessing token is new in C99 and is not described in C++.

## Coding Guidelines

In C90, an argument that consisted of no preprocessing tokens resulted in undefined behavior. The extent to which developers made use of such arguments and the behavior they expected from such usage is not known. Whether the definition of a behavior, in C99, and the introduction of the placemarker concept is something that developers need to be made aware of is not known.

For both object-like and function-like macro invocations, before the replacement list is reexamined for more macro names to replace, each instance of a ## preprocessing token in the replacement list (not from an argument) is deleted and the preceding preprocessing token is concatenated with the following preprocessing token.

## Commentary

The preprocessing token ## is only recognized as an operator when it appears in the replacement list of the macro definition. When it appears anywhere else it is a punctuator.

## Table 1961.1: Possible results of concatenating, using the ## operator, pairs of preprocessing tokens (the one appearing in the left column followed by the one appearing in the top row) where the result might be defined (undefined denotes undefined behavior).

| | identifier | pp-number | punctuator | string-literal | character-constant |
|---|---|---|---|---|---|
| identifier | identifier | identifier or undefined | undefined | string-literal or undefined | character-constant or undefined |
| pp-number | pp-number | pp-number or undefined | pp-number or undefined | undefined | undefined |
| punctuator | pp-number or undefined | pp-number or undefined | punctuator or undefined | undefined | undefined |
| everything else | undefined | undefined | undefined | undefined | undefined |

1962 Placemarker preprocessing tokens are handled specially: concatenation of two placemarkers results in a single placemarker preprocessing token, and concatenation of a placemarker with a non-placemarker preprocessing token results in the non-placemarker preprocessing token.

## Commentary

This specification handles the special case of an argument containing no preprocessing tokens.

## C90

The concept of placemarker preprocessing tokens is new in the C99 Standard. The behavior of concatenating an empty argument with preprocessing token was not explicitly defined in C90, it was undefined behavior.

## C++

Like C90, the behavior of concatenating an empty argument with preprocessing token is not explicitly defined in C++, it is undefined behavior.

## Example

```
N418.c
#define PI 3.1416
#define F f
#define D
#define ID D
#define glue(a, b) a ## b
#define xglue(a, b) glue(a, b)
/*
 * The following:
 */
float f = xglue(PI, F);
double d = xglue(PI, D);
long double ld = xglue(PI, LD);
/*
 * should expand into:
 */
float f = 3.1416f;
double d = 3.1416l;
long double ld = 3.1416l;
```

1963 If the result is not a valid preprocessing token, the behavior is undefined.

## Commentary

While behavior in later phases is also likely to be undefined (e.g., when the preprocessing token is converted to a token) and a constraint violation, this specification applies during preprocessing and removes the need to define the behavior of any subsequent operations involving the result.

## Common Implementations

Many implementations allow invalid preprocessing tokens to be created and to subsequently be operands of the ## operator. This behavior enables the creation of preprocessing tokens that need to be built out of three separate preprocessing tokens, where the result of concatenating any two of them is not a valid preprocessing token.

## Coding Guidelines

This situation is not sufficiently common for a guideline recommendation to be worthwhile.

## Example

```
#define GLUE(a, b, c) a ## b ## c
extern void f(int p, GLUE(..., ...));
#include GLUE(< , header, >)
```

The resulting token is available for further macro replacement.

## Commentary

However, it is not available for use as a preprocessing operator. The result of concatenating two preprocessing tokens is not treated any differently than other preprocessing tokens.

## Evaluation order

## Commentary

The order of evaluation of ## operators is unspecified.

## Commentary

If all intermediate results are defined for all orders of evaluation, the final result will always be the same. However, in some cases the result is not defined for some orders of evaluation.

## Coding Guidelines

It is not possible to use parentheses to define an order of evaluation (the operators have to be adjacent to the preprocessing tokens that they operate on). The only solution is to break the replacement list up into separate macro definitions, each performing a single operation.

## Example

```
#define GLUE_X(x, y, z) x ## y ## z
GLUE_3(>, , =>) /* Behavior defined for all orders of evaluation. */
GLUE_3(1, . . e10) /* Behavior only defined if left most ## performed first. */
/*
 * There is a single case where the behavior is only defined if right most ## performed first.
 */
#define in_between(x) mkstr(x)
#define mkstr(x) #x
char *p = in_between(GLUE_3(%, %, ;));
```

## EXAMPLE In the following fragment:

```
#define hash_hash ## ##
#define mkstr(a) # a
#define in_between(a) mkstr(a)
#define join(c, d) in_between(c hash_hash d)
char p[] = join(x, y); // equivalent to
// char p[] = "x ## y"
```

The expansion produces, at various stages:

```
join(x, y)
in_between(x hash_hash y)
in_between(x ## y)
mkstr(x ## y)
"x # y"
```

In other words, expanding `hash_hash` produces a new token, consisting of two adjacent sharp signs, but this new token is not the `##` operator.

## Commentary

This example was created by the response to DR #017q22.

## C++

This example is the response to a DR against C90. While there has been no such DR in C++, it is to be expected that WG21 would provide the same response.

1967 148) Placemarker preprocessing tokens do not appear in the syntax because they are temporary entities that exist only within translation phase 4.

## Commentary

The standard does not specify any formal syntax for function-like macro invocations, let alone placemarker preprocessing tokens.

## C90

Support for the concept of placemarker preprocessing tokens is new in C99.

## C++

Support for the concept of placemarker preprocessing tokens is new in C99 and they are not described in the C++ Standard.

## 6.10.3.4 Rescanning and further replacement

1968 After all parameters in the replacement list have been substituted and # and ## processing has taken place, all placemarker preprocessing tokens are removed.

## Commentary

The concept of placemarkers is only needed during the processing of the ## operator.

## C90

Support for the concept of placemarker preprocessing tokens is new in C99.

## C++

Support for the concept of placemarker preprocessing tokens is new in C99 and does not exist in C++.

1969 Then, the resulting preprocessing token sequence is rescanned, along with all subsequent preprocessing tokens of the source file, for more macro names to replace.

## Commentary

Unlike argument substitution, and # and ## operator processing, the replacement list is not processed in isolation from the rest of the source code. For instance, in:

```
1 #define M1(a) (a+1)
2 #define M2(b) b
3
4   int e1_1 = M2(M1)(17); /* becomes int e1_1 = (17+1); */
5   int e1_2 = (M2(M1))(17); /* becomes int e1_2 = (M1)(17); */
```
