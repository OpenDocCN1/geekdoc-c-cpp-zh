
#define EXPR(x, y) x * y

int glob = EXPR( a - b, c == d );

The ) preprocessing token is searched for in the source file without performing macro expansion (DR #017621):

```
#define i(x) 3
#define a i(yz
#define b )

a b ) ;
/*
 * Expands via the following stages:
 i(yz b )   delimits the argument list before b is expanded
 i(yz )     the argument to i is the two preprocessing tokens yz )
 3
 */
```

Within the sequence of preprocessing tokens making up an invocation of a function-like macro, new-line is considered a normal white-space character.

## Commentary

This specification only applies outside of preprocessing directives. The intent is for function-like macro invocations to have the same flexibility in their visual layout as function calls.

## Coding Guidelines

The issues associated with laying out source code are driven by its visible form, not its expanded form.

The sequence of preprocessing tokens bounded by the outside-most matching parentheses forms the list of arguments for the function-like macro.

## Commentary

This introduces the common usage term arguments to refer to these preprocessing token sequences. Limits on the number of arguments that may appear in an invocation of function-like macro are discussed elsewhere.

The individual arguments within the list are separated by comma preprocessing tokens, but comma preprocessing tokens between matching inner parentheses do not separate arguments.

## Commentary

The syntax of function-like macros does not specify which commas delimit the arguments. Hence the need for this wording. Skipping macros occurring between matched parentheses preprocessing tokens allows function call, which may themselves contain arguments, to be passed as arguments.

## Coding Guidelines

An argument whose evaluation causes a side effect can sometimes result in program behavior that is surprising to developers (because they failed to take account of the argument being evaluated more than once). For instance, in the following fragment:

```
#define M(a, b) ((a)>(b) + (a))

int glob = M(i++, j);
```

the object i is incremented twice. There are a number of possible guideline recommendations that prevent these surprises occurring, these include recommending that:

- The evaluation of arguments to macros not have side effects. Such a recommendation would require that developers be aware of whether an identifier followed by a left parentheses results in a macro replacement or a function call. At some future time a function call may be replaced by a macro invocation, which could then require that existing code be changed to ensure that arguments did not cause side effects (this goes against the aim that adherence to guideline recommendations not require an amount of effort that is out of proportion to the changes made to existing source). Side effect related issues in other language constructs are discussed elsewhere.

- The expansion of a macro not result in a sequence of tokens that evaluate any of its arguments more than once. Syntactically it is possible to create a replacement list that follows this recommendation. However, semantically temporary variables of the correct type need to be visible and invoking the same macro twice in the same full expression is likely to result in undefined behavior.

```
#define M(a, b) (t1=(a), t2=(b), (t1)>(t2) + (t1))

int glob = M(i++, j + M(k, 1));
```

When using gcc this problem can be solved by making use of two extensions, (1) the **typeof** operator and (2) using the **{ {} }** punctuators to create an expression from a sequence of declarations and statements. For instance:

```
#define min(X, Y) \
({\
typeof (X) __x = (X), \
typeof (Y) __y = (Y); \
__x < __y ? __x : __y; \
})
```

The costs associated with both of these possible recommendations would be incurred for all function-like macros, while a benefit would only be obtained for a few uses. It would seem that neither of them has sufficient cost/benefit to make a guideline recommendation worthwhile.

Both of the previous possible recommendations treated the macro definition and its invocation in isolation. Recommending that an argument causing a side effect not be passed to a macro whose corresponding parameter is evaluated more than once is equivalent to one recommending that programs not contain faults, an issue that is discussed elsewhere.

## Example

```
#define M(x, y) /* ... */
M(f(1, 2), g(xs++, y)))
M {a=1 ; b=2;} ) / A semicolon is not a comma /
MC { } / Passes the arguments < and [
MC (,, ...) / Passes the arguments (,) and (...) /
#define START_END(start, end) start c=3; end
START_END( {a=1 ; b=2} ) / braces are not parentheses /
/*
* To pass a comma token as an argument it is
* necessary to write:
*/
#define COMMA ,
M(a COMMA b, a, b))
```

If there are sequences of preprocessing tokens within the list of arguments that would otherwise act as preprocessing directives [47], the behavior is undefined.

## Commentary

In the following code fragment:

```
#define FUNC_MACRO(x) /* ... */
FUNC_MACRO(
#define M 44
#if VAL == 1
    3
#else
    4
#endif
)
```

possible behaviors include:

- Treating the sequence of preprocessing tokens between the matching parentheses treated as its argument.
- Treating those sequences of preprocessing tokens that have the form of a preprocessing directive as such a directive, i.e., defining M an object-like macro and passing either 3 or 4 as the argument to FUNC_MACRO.
- Issuing a diagnostic and failing to translate the source file.

Preprocessing directives can occur within the list of arguments in automatically generated, or processed, code. For instance, an expression originally written by a developer may be expanded or split over several lines (source is often emailed and some email programs have a lower limit on the number of characters on a line than the C Standard).

Suppose line number 123 of a source file contained

```
dgay(some_very_long_and_complicated_expression_that_I + will_not_provide_in_full_detail, but_you_can_well_im
```

a tool that converted C source into a form suitable for emailing might convert this to one of several forms:

- Splitting long lines is the simplest approach:

```
#line 123
dgay(some_very_long_and_complicated_expression_that_I
+ will_not_provide_in_full_detail,
but_you_can_well_imagine_that_such_messy_things_ +
can_easily_arise + in_scientific_computation);
```

Using line splicing would not help because the method of counting line numbers is not altered by the presence of line splices.

- Splitting long lines and adding #line directives so that any diagnostic messages can be related back to the original source might be more developer friendly:

```
#line 123
dgay(some_very_long_and_complicated_expression_that_I
#line 123
will_not_provide_in_full_detail,
#line 123
but_you_can_well_imagine_that_such_messy_things_ +
#line 123
can_easily_arise + in_scientific_computation);
```

However, if dgay is defined as a macro the behavior will be undefined.

A new proposal for C99 to allow the #line directive to appear within macro invocations was considered. The Committee decided to not allow any preprocessor directives to be recognized as such inside of macros.

This C specification covers preprocessing directives, not preprocessing operators (such as defined, which is discussed elsewhere).

This footnote was added by the response to DR #250.

## Common Implementations

As of version 3.3, gcc treats directives within arguments the same as if they had not occurred within macro arguments.

## Coding Guidelines

Measurements and experience show that this usage is rare and consequently no guideline recommendations is discussed here.

1941 If there is a ... in the identifier-list in the macro definition, then the trailing arguments, including any separating comma preprocessing tokens, are merged to form a single item: the variable arguments.

## Commentary

This defines the term variable arguments. The same term is also used to refer to the arguments corresponding to the ellipsis notation in a function definition. It would be more exact for the specification to say “after the” rather than “in the”.

The C preprocessor model of macro expansion is one of performing (potentially recursive) token substitution, not of interpreting sequences of commands (e.g., there is no model of iterating). This model has no existing framework for walking through a list of variable arguments, like statements in a function definition. Without completely rewriting the preprocessor specification there is little scope for anything other than solution adopted by the C Committee. Because all of the variable arguments are formed into a single item they can be used in a context that treats them as a single sequence of preprocessing tokens.

## C90

Support for ... in function-like macro definitions is new in C99.

## C++

Support for ... in function-like macro definitions is new in C99 and is not specified in the C++ Standard.

## Coding Guidelines

These guideline recommendations are driven by common developer behaviors in dealing with constructs. This construct is new in C99 and as yet no significant experience has been gained about how developers interact with it. The specification behavior is sufficiently different from the use of ellipsis in function prototype definitions that drawing parallels, with the aim of framing an applicable guideline recommendation does not look possible.

1942 The number of arguments so combined is such that, following merger, the number of arguments is one more than the number of parameters in the macro definition (excluding the ...).

## Commentary

This argument specification differs from that for function definitions, in that for macros at least one argument is required to match the ... notation. If it is possible that a single argument may be passed then the definition of the macro needs to include ... as the only parameter in its definition.

- 1 #define ONE(...)
- 2 #define TWO(p1, ...)

The function-like macro ONE requires at least one argument and the macro TWO requires at least two arguments.
