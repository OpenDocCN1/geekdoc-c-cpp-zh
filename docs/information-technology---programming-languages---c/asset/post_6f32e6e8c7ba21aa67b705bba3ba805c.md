
[Example: if a pointer (8.3.1) p whose static type is “pointer to class B” is pointing to an object of class D, derived from B (Clause 10), the dynamic type of the expression *p is “D.” References (8.3.2) are treated similarly. — end example]

### 1.3.8 dynamic type [defns.dynamic.type.prvalue]
<prvalue> static type of the prvalue expression

### 1.3.9 ill-formed program [defns.ill.formed]
program that is not well-formed

### 1.3.10 implementation-defined behavior [defns.impl.defined]
behavior, for a well-formed program construct and correct data, that depends on the implementation and that each implementation documents

### 1.3.11 implementation limits [defns.impl.limits]
restrictions imposed upon programs by the implementation

### 1.3.12 locale-specific behavior [defns.locale.specific]
behavior that depends on local conventions of nationality, culture, and language that each implementation documents

### 1.3.13 multibyte character [defns.multibyte]
sequence of one or more bytes representing a member of the extended character set of either the source or the execution environment
[Note: The extended character set is a superset of the basic character set (2.3). — end note]

### 1.3.14 parameter [defns.parameter]
formal argument
formal parameter
<function or catch clause> object or reference declared as part of a function declaration or definition or in the catch clause of an exception handler that acquires a value on entry to the function or handler

### 1.3.15 parameter [defns.parameter.macro]
formal argument
formal parameter
<function-like macro> identifier from the comma-separated list bounded by the parentheses immediately following the macro name

§ 1.3

### 1.3.16 parameter [defns.parameter.templ]
formal argument
formal parameter
<template> template-parameter

### 1.3.17 signature [defns.signature]
<function> name, parameter type list (8.3.5), and enclosing namespace (if any)
[Note: Signatures are used as a basis for name mangling and linking. — end note]

### 1.3.18 signature [defns.signature.templ]
<function template> name, parameter type list (8.3.5), enclosing namespace (if any), return type, and template parameter list

### 1.3.19 signature [defns.signature.spec]
<function template specialization> signature of the template of which it is a specialization and its template arguments (whether explicitly specified or deduced)

### 1.3.20 signature [defns.signature.member]
<class member function> name, parameter type list (8.3.5), class of which the function is a member, cv-qualifiers (if any), and ref-qualifier (if any)

### 1.3.21 signature [defns.signature.member.templ]
<class member function template> name, parameter type list (8.3.5), class of which the function is a member, cv-qualifiers (if any), ref-qualifier (if any), return type, and template parameter list

### 1.3.22 signature [defns.signature.member.spec]
<class member function template specialization> signature of the member function template of which it is a specialization and its template arguments (whether explicitly specified or deduced)

### 1.3.23 static type [defns.static.type]
type of an expression (3.9) resulting from analysis of the program without considering execution semantics
[Note: The static type of an expression depends only on the form of the program in which the expression appears, and does not change while the program is executing. — end note]

### 1.3.24 undefined behavior [defns.undefined]
behavior for which this International Standard imposes no requirements
[Note: Undefined behavior may be expected when this International Standard omits any explicit definition of behavior or when a program uses an erroneous construct or erroneous data. Permissible undefined behavior ranges from ignoring the situation completely with unpredictable results, to behaving during translation or program execution in a documented manner characteristic of the environment (with or without the issuance of a diagnostic message), to terminating a translation or execution (with the issuance of a diagnostic message). Many erroneous program constructs do not engender undefined behavior; they are required to be diagnosed. — end note ]

### 1.3.25 unspecified behavior [defns.unspecified]
unspecified behavior, for a well-formed program construct and correct data, that depends on the implementation [Note: The implementation is not required to document which behavior occurs. The range of possible behaviors is usually delineated by this International Standard. — end note ]

### 1.3.26 well-formed program [defns.well.formed]
C++ program constructed according to the syntax rules, diagnosable semantic rules, and the One Definition Rule (3.2).

## 1.4 Implementation compliance [intro.compliance]

- 1 The set of diagnosable rules consists of all syntactic and semantic rules in this International Standard except for those rules containing an explicit notation that “no diagnostic is required” or which are described as resulting in “undefined behavior.” 1)

- 2 Although this International Standard states only requirements on C++ implementations, those requirements are often easier to understand if they are phrased as requirements on programs, parts of programs, or execution of programs. Such requirements have the following meaning:
  - If a program contains no violations of the rules in this International Standard, a conforming implementation shall, within its resource limits, accept and correctly execute2 that program.
  - If a program contains a violation of any diagnosable rule or an occurrence of a construct described in this Standard as “conditionally-supported” when the implementation does not support that construct, a conforming implementation shall issue at least one diagnostic message.
  - If a program contains a violation of a rule for which no diagnostic is required, this International Standard places no requirement on implementations with respect to that program.

- 3 For classes and class templates, the library Clauses specify partial definitions. Private members (Clause 11) are not specified, but each implementation shall supply them to complete the definitions according to the description in the library Clauses.

- 4 For functions, function templates, objects, and values, the library Clauses specify declarations. Implementations shall supply definitions consistent with the descriptions in the library Clauses.

- 5 The names defined in the library have namespace scope (7.3). A C++ translation unit (2.2) obtains access to these names by including the appropriate standard library header (16.2).

- 6 The templates, classes, functions, and objects in the library have external linkage (3.5). The implementation provides definitions for standard library entities, as necessary, while combining translation units to form a complete C++ program (2.2).

2) “Correct execution” can include undefined behavior, depending on the data being processed; see 1.3 and 1.9.

§ 1.4

Two kinds of implementations are defined: a hosted implementation and a freestanding implementation. For a hosted implementation, this International Standard defines the set of available libraries. A freestanding implementation is one in which execution may take place without the benefit of an operating system, and has an implementation-defined set of libraries that includes certain language-support libraries (17.6.1.3).

A conforming implementation may have extensions (including additional library functions), provided they do not alter the behavior of any well-formed program. Implementations are required to diagnose programs that use such extensions that are ill-formed according to this International Standard. Having done so, however, they can compile and execute such programs.

Each implementation shall include documentation that identifies all conditionally-supported constructs that it does not support and defines all locale-specific characteristics.³

## 1.5 Structure of this International Standard [intro.structure]

Clauses 2 through 16 describe the C++ programming language. That description includes detailed syntactic specifications in a form described in 1.6. For convenience, Annex A repeats all such syntactic specifications.

Clauses 18 through 30 and Annex D (the library clauses) describe the Standard C++ library. That description includes detailed descriptions of the templates, classes, functions, constants, and macros that constitute the library, in a form described in Clause 17.

Annex B recommends lower bounds on the capacity of conforming implementations.

Annex C summarizes the evolution of C++ since its first published description, and explains in detail the differences between C++ and C. Certain features of C++ exist solely for compatibility purposes; Annex D describes those features.

Throughout this International Standard, each example is introduced by “[Example:” and terminated by “ — end example]”. Each note is introduced by “[Note:” and terminated by “ — end note]”. Examples and notes may be nested.

## 1.6 Syntax notation [syntax]

In the syntax notation used in this International Standard, syntactic categories are indicated by italic type, and literal words and characters in constant width type. Alternatives are listed on separate lines except in a few cases where a long set of alternatives is marked by the phrase “one of”. If the text of an alternative is too long to fit on a line, the text is continued on subsequent lines indented from the first one. An optional terminal or non-terminal symbol is indicated by the subscript “opt”, so

```
{ expression_opt }
```

indicates an optional expression enclosed in braces.

- Names for syntactic categories have generally been chosen according to the following rules:
  - X-name is a use of an identifier in a context that determines its meaning (e.g., class-name, typedef-name).
  - X-id is an identifier with no context-dependent meaning (e.g., qualified-id).
  - X-seq is one or more X's without intervening delimiters (e.g., declaration-seq is a sequence of declarations).
  - X-list is one or more X's separated by intervening commas (e.g., expression-list is a sequence of expressions separated by commas).

(3) This documentation also defines implementation-defined behavior; see 1.9.
