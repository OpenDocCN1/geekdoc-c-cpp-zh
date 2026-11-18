
noexcept-specifier:
noexcept ( constant-expression )
noexcept
throw ( )

## A.14 Preprocessing directives

preprocessing-file:
group_opt

group:
group-part
group group-part

group-part:
control-line
if-section
text-line
# conditionally-supported-directive

control-line:
# include       pp-tokens new-line
# define        identifier replacement-list new-line
# define        identifier lparen identifier-list_opt ) replacement-list new-line
# define        identifier lparen ... ) replacement-list new-line
# define        identifier lparen identifier-list , ... ) replacement-list new-line
# undef         identifier new-line
# line          pp-tokens new-line
# error         pp-tokens_opt new-line
# pragma        pp-tokens_opt new-line
# new-line

if-section:
if-group elif-groups_opt else-group_opt endif-line

if-group:
# if      constant-expression new-line group_opt
# ifdef   identifier new-line group_opt
# ifndef  identifier new-line group_opt

elif-groups:
elif-group
elif-groups elif-group

elif-group:
# elif    constant-expression new-line group_opt

else-group:
# else    new-line group_opt

endif-line:
# endif   new-line

text-line:
pp-tokens_opt new-line

conditionally-supported-directive:
pp-tokens new-line

lparen:
a ( character not immediately preceded by white-space

```
identifier-list:
  identifier
  identifier-list , identifier
replacement-list:
  pp-tokens_opt
pp-tokens:
  preprocessing-token
  pp-tokens preprocessing-token
new-line:
  the new-line character
defined-macro-expression:
  defined identifier
  defined ( identifier )
h-preprocessing-token:
  any preprocessing-token other than >
h-pp-tokens:
  h-preprocessing-token
  h-pp-tokens h-preprocessing-token
has-include-expression:
  __has_include ( < h-char-sequence > )
  __has_include ( " q-char-sequence " )
  __has_include ( string-literal )
  __has_include ( < pp-tokens > )
```

## Annex B (informative) Implementation quantities [implimits]

1 Because computers are finite, C++ implementations are inevitably limited in the size of the programs they can successfully process. Every implementation shall document those limitations where known. This documentation may cite fixed limits where they exist, say how to compute variable limits as a function of available resources, or say that fixed limits do not exist or are unknown.

2 The limits may constrain quantities that include those described below or others. The bracketed number following each quantity is recommended as the minimum for that quantity. However, these quantities are only guidelines and do not determine compliance.

- (2.1) — Nesting levels of compound statements, iteration control structures, and selection control structures [256].
- (2.2) — Nesting levels of conditional inclusion [256].
- (2.3) — Pointer, array, and function declarators (in any combination) modifying a class, arithmetic, or incomplete type in a declaration [256].
- (2.4) — Nesting levels of parenthesized expressions within a full-expression [256].
- (2.5) — Number of characters in an internal identifier or macro name [1 024].
- (2.6) — Number of characters in an external identifier [1 024].
- (2.7) — External identifiers in one translation unit [65 536].
- (2.8) — Identifiers with block scope declared in one block [1 024].
- (2.9) — Structured bindings introduced in one declaration [256].
- (2.10) — Macro identifiers simultaneously defined in one translation unit [65 536].
- (2.11) — Parameters in one function definition [256].
- (2.12) — Arguments in one function call [256].
- (2.13) — Parameters in one macro definition [256].
- (2.14) — Arguments in one macro invocation [256].
- (2.15) — Characters in one logical source line [65 536].
- (2.16) — Characters in a string literal (after concatenation) [65 536].
- (2.17) — Size of an object [262 144].
- (2.18) — Nesting levels for #include files [256].
- (2.19) — Case labels for a switch statement (excluding those for any nested switch statements) [16 384].
- (2.20) — Data members in a single class [16 384].
- (2.21) — Lambda-captures in one lambda-expression [256].
- (2.22) — Enumeration constants in a single enumeration [4 096].
- (2.23) — Levels of nested class definitions in a single member-specification [256].
- (2.24) — Functions registered by atexit() [32].
- (2.25) — Functions registered by at_quick_exit() [32].
- (2.26) — Direct and indirect base classes [16 384].
- (2.27) — Direct base classes for a single class [1024].
- (2.28) — Members declared in a single class [4096].
- (2.29) — Final overriding virtual functions in a class, accessible or not [16 384].
- (2.30) — Direct and indirect virtual bases of a class [1024].
- (2.31) — Static members of a class [1024].
- (2.32) — Friend declarations in a class [4096].
- (2.33) — Access control declarations in a class [4096].
- (2.34) — Member initializers in a constructor definition [6 144].
- (2.35) — initializer-clauses in one braced-init-list [16 384].
- (2.36) — Scope qualifications of one identifier [256].
- (2.37) — Nested external specifications [1 024].
- (2.38) — Recursive constexpr function invocations [512].
- (2.39) — Full-expressions evaluated within a core constant expression [1 048 576].
- (2.40) — Template arguments in a template declaration [1 024].
- (2.41) — Recursively nested template instantiations, including substitution during template argument deduction (17.8.2) [1 024].
- (2.42) — Handlers per try block [256].
- (2.43) — Number of placeholders (23.14.11.4) [10].

## Annex C (informative) Compatibility [diff]

### C.1 C++ and ISO C [diff.iso]

1 This subclause lists the differences between C++ and ISO C, by the chapters of this document.

### C.1.1 Clause 5: lexical conventions [diff.lex]

#### 5.11

**Change:** New Keywords

New keywords are added to C++; see 5.11.

**Rationale:** These keywords were added in order to implement the new semantics of C++.

**Effect on original feature:** Change to semantics of well-defined feature. Any ISO C programs that used any of these keywords as identifiers are not valid C++ programs.

**Difficulty of converting:** Syntactic transformation. Converting one specific program is easy. Converting a large collection of related programs takes more work.

**How widely used:** Common.

#### 5.13.3

**Change:** Type of character literal is changed from `int` to `char`.

**Rationale:** This is needed for improved overloaded function argument type matching. For example:

```
int function( int i );
int function( char c );
function( 'x' );
```

It is preferable that this call match the second version of function rather than the first.

**Effect on original feature:** Change to semantics of well-defined feature. ISO C programs which depend on `sizeof('x') == sizeof(int)` will not work the same as C++ programs.

**Difficulty of converting:** Simple.

**How widely used:** Programs that depend upon `sizeof('x')` are probably rare.

**Subclause 5.13.5:**

**Change:** String literals made const.

The type of a string literal is changed from "array of `char`" to "array of `const char`". The type of a `char16_t` string literal is changed from "array of `some-integer-type`" to "array of `const char16_t`". The type of a `char32_t` string literal is changed from "array of `some-integer-type`" to "array of `const char32_t`". The type of a wide string literal is changed from "array of `wchar_t`" to "array of `const wchar_t`".

**Rationale:** This avoids calling an inappropriate overloaded function, which might expect to be able to modify its argument.

**Effect on original feature:** Change to semantics of well-defined feature.

**Difficulty of converting:** Syntactic transformation. The fix is to add a cast:

```
char * p = "abc";       // valid in C, invalid in C++
void f(char*) { }
char* p = (char*)"abc"; // OK: cast added
f(p);
f((char*)"def");        // OK: cast added
```

```
}
```

**How widely used:** Programs that have a legitimate reason to treat string literals as pointers to potentially modifiable memory are probably rare.

### C.1.2 Clause 6: basic concepts [diff.basic]

#### 6.1

**Change:** C++ does not have “tentative definitions” as in C.

E.g., at file scope,

```
int i;
int i;
```

is valid in C, invalid in C++. This makes it impossible to define mutually referential file-local static objects, if initializers are restricted to the syntactic forms of C. For example,

```
struct X { int i; struct X* next; };
static struct X a;
static struct X b = { 0, &a };
static struct X a = { 1, &b };
```

**Rationale:** This avoids having different initialization rules for fundamental types and user-defined types.

**Effect on original feature:** Deletion of semantically well-defined feature.

**Difficulty of converting:** Semantic transformation. In C++, the initializer for one of a set of mutually-referential file-local static objects must invoke a function call to achieve the initialization.

**How widely used:** Seldom.

#### 6.3

**Change:** A struct is a scope in C++, not in C.

**Rationale:** Class scope is crucial to C++, and a struct is a class.

**Effect on original feature:** Change to semantics of well-defined feature.

**Difficulty of converting:** Semantic transformation.

**How widely used:** C programs use struct extremely frequently, but the change is only noticeable when struct, enumeration, or enumerator names are referred to outside the struct. The latter is probably rare.

#### 6.5 [also 10.1.7]

**Change:** A name of file scope that is explicitly declared const, and not explicitly declared extern, has internal linkage, while in C it would have external linkage.

**Rationale:** Because const objects may be used as values during translation in C++, this feature urges programmers to provide an explicit initializer for each const object. This feature allows the user to put const objects in source files that are included in more than one translation unit.

**Effect on original feature:** Change to semantics of well-defined feature.

**Difficulty of converting:** Semantic transformation.

**How widely used:** Seldom.

#### 6.6.1

**Change:** The main function cannot be called recursively and cannot have its address taken.

**Rationale:** The main function may require special actions.

**Effect on original feature:** Deletion of semantically well-defined feature.

**Difficulty of converting:** Trivial: create an intermediary function such as mymain(argc, argv).

**How widely used:** Seldom.

#### 6.9

**Change:** C allows “compatible types” in several places, C++ does not.
