
## Coding Guidelines

It is possible to completely change the meaning of some C constructs, compared to the behavior that would be deduced purely from their visual appearance in the source code. Constructs can be added, deleted, and modified. All without any indication that these operations will occur, in the source code (or at least the .c files). While various criticisms are made about the behavior of the preprocessor (e.g., it performs no semantic checks on the substitutions it makes. The actual problem lies with the people who use it. The preprocessor might be likened to a sharp knife (some people might say a large hammer), being sharp makes the job of cutting easy but don't complain if sloppy results in the user being cut (or objects near to the hammer being crushed through poor aiming).

In some cases it is possible to provide guideline recommendations that prevent problems occurring; in other cases complexity is intrinsic to the problem being handled. For instance, the heavy use of #if/#endif may be the result of having a successful product that runs in many different environments. While some coding guideline documents recommend that preprocessor usage be minimized, such recommendations are really a design issue and as such are outside the scope of these coding guidelines.

## preprocessing

These capabilities are called preprocessing, because conceptually they occur before translation of the resulting translation unit.

### Commentary

This defines the term preprocessing (the term macro processing is sometimes used by developers, perhaps because macro substitution is felt to have the largest impact on the visible form of the source). This is also a generally used term within software engineering that refers to any set of operations that are performed on the input prior to what are considered to be the main operations (in C's case the subsequent phases of translation). Any later operations are sometimes referred to as post processing. The component of the translator that performs these operations (independent of whether it is a stand-alone program or an integrated part of a larger program) is universally known as the preprocessor.

## translation unit

The output of preprocessing is a translation unit.

The C preprocessor is sometimes used to provide macro processing and conditional compilation in non-C language contexts (e.g., other languages and text processing tasks). Members of the C committee have at times borne this usage in mind when considering how the preprocessor should behave.

footnote 93

## Common Implementations

In many implementations preprocessing is carried out by a stand-alone program, usually known as the preprocessor.

### Coding Guidelines

Developers often think of the output of translation stage four as being the output from the preprocessor. In fact the preprocessor is really only translation phase 4, phases 1–3 would need to be performed even if C did not include a preprocessor (the operations these phases perform are performed by languages that do not include a preprocessor).

Many guideline recommendations are driven by how developers visually process source code. The recommendations that involve preprocessor constructs are often made because the processing that occurs (e.g., macro expansion) is not directly visible to readers of the source.

### tokens in directives not otherwise stated

The preprocessing tokens within a preprocessing directive are not subject to macro expansion unless otherwise stated.

### Commentary

Requiring that macro expansion unconditionally occur within preprocessing directives is not necessarily a desirable requirement (it would also be a change to existing translator behavior that could break existing code). Many preprocessing directives have a form in which macro expansion could occur.

macro defined 416
macro expanded 921
macro expanded 921
macro expanded 921
macro expanded 921
macro expanded 921
macro expanded 921
macro expanded 921
macro expanded 921
macro expanded 921
macro expanded 921

### Example

```
1 #define X Y
2
3 #undef X /* X is not scanned for replacement */
```

### 1868 EXAMPLE IN:

```
#define EMPTY
#EMPTY # include <file.h>
```

the sequence of preprocessing tokens on the second line is _not_ a preprocessing directive, because it does not begin with a `#` at the start of translation phase 4, even though it will do so after the macro `EMPTY` has been replaced.

### Commentary

This behavior simplifies the job of tools that scan C source (in that they only need to check the first two preprocessing tokens at the start of a line). However, occurrences of `EMPTY` in other contexts, within a preprocessing directive, may cause complications.

```
1 #define EMPTY
2
3 #include EMPTY <stdio.h>
4 #include <stdio.h> EMPTY
```

### C90

This example was not in the C90 Standard and was added by the response to DR #144.

### C++

This example does not appear in the C++ Standard.

## 6.10.1 Conditional inclusion

### Constraints

The expression that controls conditional inclusion shall be an integer constant expression except that: it shall not contain a cast;

1870 it shall not contain a cast;

### Commentary

An expression occurring in this context has to be evaluated during translation, hence the need for it to be a constant. The additional constraints are designed to allow the preprocessor to operate independently of the subsequent phases of translation.

### Coding Guidelines

Developers do not commonly refer to this construct using the term _conditional inclusion_ (which is suggestive of source file inclusion, i.e., the `#include` directive). Some of the terms that are commonly used by developers include _hash if_ and _conditionally compiled_. There does not appear to be a worthwhile benefit in attempting to change existing developer use of terminology. However, coding guideline documents still need to make it clear what any terms they use might use, refer to.

### Commentary

This constraint is redundant for the reasons pointed out in footnote 1414 (there is no constraint given here against **sizeof** appearing in this context). While it is possible to write a cast that will evaluate to a constant expression under the rules applied to conditional inclusion expressions (e.g., `(int * const)+1` will evaluate to `1`), in the majority of cases any occurring in this context will result in a syntax violation. The preprocessor is not required to have any knowledge of the representation used for any scalar types by subsequent phases of translation. The type of the operands of the constant expression are all defined to have the same rank.

footnote 1414

footnote 1480

identifiers (including those lexically identical to keywords) are interpreted as described below;[141]

### Commentary

Identifiers are either subject to macro expansion, treated as an operator (see next sentence), or replaced by 0.

footnote 1476

footnote 1478

and it may contain unary operator expressions of the form

```
defined identifier
```

or

```
defined ( identifier )
```

which evaluate to 1 if the identifier is currently defined as a macro name (that is, if it is predefined or if it has been the subject of a **#define** preprocessing directive without an intervening **#undef** directive with the same subject identifier), 0 if it is not.

### Commentary

> The operator **defined** was added to C89 to make possible writing boolean combinations of defined flags with one another and with other inclusion conditions.

The **defined** operator allows more than one test to be made in a single expression. Without this operator it would be necessary to use nested **#ifdef** or **#ifndef** directives, for instance:

```
#ifdef ...
   #ifdef ...
      #ifdef ...
```

### Coding Guidelines

boolean expression 1413

The result of the **defined** operator has a boolean role.

shall be parenthesized 1413

The rationale for using the parenthesized form of the **sizeof** operator is not applicable to the **defined** operator. However, existing practice is to use the parenthesized form (see Table 1872.1). The most common usage of the **defined** operator, in the .c files, is equivalent to using the **#ifdef** preprocessing directive.

#ifdef 1484

### Example

```
#define X Y
#if defined(X) /* Checks that X is defined, not Y */
#endif
