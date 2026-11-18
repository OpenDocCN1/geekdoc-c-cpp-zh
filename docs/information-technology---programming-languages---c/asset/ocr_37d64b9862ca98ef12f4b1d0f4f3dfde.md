2 A function declaration (8.3.5, 9.3, 11.3) with an `inline` specifier declares an _inline function_. The inline specifier indicates to the implementation that inline substitution of the function body at the point of call is to be preferred to the usual function call mechanism. An implementation is not required to perform this inline substitution at the point of call; however, even if this inline substitution is omitted, the other rules for inline functions defined by 7.1.2 shall still be respected.

3 A function defined within a class definition is an inline function. The `inline` specifier shall not appear on a block scope function declaration.90) If the `inline` specifier is used in a friend declaration, that declaration shall be a definition or the function shall have previously been declared inline.

4 An inline function shall be defined in every translation unit in which it is odr-used and shall have exactly the same definition in every case (3.2). [_Note:_ A call to the inline function may be encountered before its definition appears in the translation unit. —_end note_] If the definition of a function appears in a translation unit before its first declaration as inline, the program is ill-formed. If a function with external linkage is declared inline in one translation unit, it shall be declared inline in all translation units in which it appears; no diagnostic is required. An _inline function_ with external linkage shall have the same address in all translation units. A `static` local variable in an `extern inline` function always refers to the same object. A string literal in the body of a `extern inline` function is the same object in different translation units. [_Note:_ A string literal appearing in a default argument is not in the body of an inline function merely because the expression is used in a function call from that inline function. —_end note_] A type defined within the body of an `extern inline` function is the same type in every translation unit.

5 The `virtual` specifier shall be used only in the initial declaration of a non-static class member function; see 10.3.

6 The `explicit` specifier shall be used only in the declaration of a constructor or conversion function within its class definition; see 12.3.1 and 12.3.2.

# 7.1.3 The typedef specifier [dcl.typedef]

1 Declarations containing the `decl-specifier` `typedef` declare identifiers that can be used later for naming fundamental (3.9.1) or compound (3.9.2) types. The `typedef` specifier shall not be combined in a `decl-specifier-seq` with any other kind of specifier except a `type-specifier`, and it shall not be used in the `decl-specifier-seq` of a parameter-declaration (8.3.5) nor in the `decl-specifier-seq` of a `function-definition` (8.4).

```
typedef-name:
    identifier
```

A name declared with the `typedef` specifier becomes a _typedef-name_. Within the scope of its declaration, a `typedef-name` is syntactically equivalent to a keyword and names the type associated with the identifier in the way described in Clause 8. A `typedef-name` is thus a synonym for another type. A `typedef-name` does not introduce a new type the way a class declaration (9.1) or enum declaration does. [_Example:_ after `typedef int MILES, *KLICKSP;`

```
typedef int MILES, *KLICKSP;
```

the constructions

```
MILES distance;
extern KLICKSP metricp;
```

are all correct declarations; the type of `distance` is `int` and that of `metricp` is “pointer to `int`.” —_end example_]

2 A `typedef-name` can also be introduced by an _alias-declaration_. The identifier following the `using` keyword becomes a `typedef-name` and the optional _attribute-specifier-seq_ following the _identifier_ appertains to that

(90) The inline keyword has no effect on the linkage of a function.

§ 7.1.3