
Moreover, if an identifier declared with internal linkage is used in an expression (other than as a part of the operand of a sizeof operator whose result is an integer constant), there shall be exactly one external definition for the identifier in the translation unit.

## Commentary

This C sentence is referring to an external definition, as defined below, not an identifier declared with external linkage. An identifier may be declared with internal linkage and a function type. A definition for this function is only required (apart from the specified special case) if the identifier is used in an expression. If the result of the sizeof operator is an integer constant its evaluation can be performed during translation and there is no need for a definition to exist.

## C++

The C++ Standard does not specify any particular linkage:

> > Every program shall contain exactly one definition of every non-inline function or object that is used in that program; no diagnostic required.

The definition of the term used (3.2p2) also excludes operands of the sizeof operator.

## Other Languages

Some languages (e.g., Ada and Pascal) require a definition if there is a declaration of an identifier.

## Coding Guidelines

Function declarations, with internal linkage, that are not referenced within a translation unit are redundant. The issue of redundant code is discussed elsewhere.

## Semantics

As discussed in 5.1.1.1, the unit of program text after preprocessing is a translation unit, which consists of a sequence of external declarations.

## Commentary

Clause 5.1.1.1 defines the term translation unit as such. The use of the term external declarations here refers to the syntactic definition. These external declarations include declarations of identifiers that have internal linkage.

## C++

The C++ Standard does not make this observation.

These are described as “external” because they appear outside any function (and hence have file scope).

## Commentary

A term that is commonly used to refer to such declarations, by developers working in a variety of computer languages, is global.

## C++

The C++ Standard does not refer to them as “external” in the syntax.

## Coding Guidelines

Many developers intermix the terms external and global. There is no obvious benefit to be had in changing this practice (if this were at all possible).

As discussed in 6.7, a declaration that also causes storage to be reserved for an object or a function named by the identifier is a definition.

## Commentary

The discussion of this C behavior occurs elsewhere.

1817 An external definition is an external declaration that is also a definition of a function (other than an inline definition) or an object.

## Commentary

This defines the term external definition. The definition of an inline definition specifies that it does not provide an external definition.

## C90

Support for inline definitions new in C99.

## C++

The C++ Standard does not define the term external definition, or one equivalent to it.

## Coding Guidelines

While many developers intermix the terms external definition and external declaration, the distinction between them is significant. Coding guideline documents need to ensure that they use correct terminology.

1818 If an identifier declared with external linkage is used in an expression (other than as part of the operand of a sizeof operator whose result is an integer constant), somewhere in the entire program there shall be exactly one external definition for the identifier; otherwise, there shall be no more than one.137)

## Commentary

This requirement is the external linkage equivalent of the requirement given for identifiers having internal linkage. However, violation of this requirement causes undefined behavior, it is not a constraint violation. The reason for this difference in behavior is that the C committee wanted implementations to be able to use third-party (e.g., the host OS vendor) linkers provided as part of the translation host environment. Some of these linkers support more relaxed, Fortran style, linkage conventions, and it is not possible to guarantee that a diagnostic will be issued for a violation of this requirement.

## C90

Support for the sizeof operator having a result that is not a constant expression is new in C99.

## C++

The specification given in the C++ is discussed elsewhere.

## Other Languages

Some languages (e.g., Ada) have sophisticated separate compilation mechanisms that require specialist linker support, while the designers of other languages have been willing to live within the limitations of linkers that their implementations are likely to make use of.

## Common Implementations

Many linkers do not issue a diagnostic if more than one definition of the same identifier is contained within their input files. However, most linkers do issue a diagnostic if the program image they are asked to create includes a reference to an identifier for which there is no available definition.

Many linkers create identifiers for their own internal use. For instance some Unix linkers create the identifiers etext, edata, and end, to designate special addresses within a program's address space. These identifiers are used purely as symbols that represent an address, they occupy no storage. Some programs make use of the information provided by these addresses. Declarations, such as the following, can be used to provide an identifier that can be referenced in expressions (there is no definition of the object provided in the source program, it is provided by the linker).

```
extern const void end;
```

A fuller discussion of using such a declaration can be found in DR #012.

## Coding Guidelines

Following the guideline recommendation dealing with the textual placement of all identifiers, having external linkage, in a single header prevents the creation of multiple declarations that may be incompatible with each other. However, every object or function referenced, in a program, requires a unique definition. One translation unit needs to contain an identifier’s definition, while all the others only contain its declaration. There are a number of techniques for ensuring that declarations and their corresponding definition match. Two commonly seen techniques are:

- 1. using a macro, often called EXTERN, or EXTERNAL. For instance, consider a developer written header containing the following declaration:

```
extern int glob;
```

In every translation unit, except one, that includes this header, the identifier EXTERN is defined as an object-like macro that expands to the keyword **extern**. In one translation unit the macro name expands to nothing, causing that declaration to become a definition. Variations on this technique are used to handle explicit initialization (in fact if an explicit initializer is given the absence or presence of the **extern** storage-class specifier is irrelevant, a definition is always created).

- 2. placing a definition of the identifier, that is textually separate from the declaration in the header file, in one of the translation units. Use of this technique does violate the guideline recommendation specifying a single textual occurrence of a declaration (a definition is also a declaration). Recreating the problem of ensuring that both declarations are the same.

In the case of functions, their declarations and definitions have to be textually separate. The complexities of using preprocessor directives to enable one textual occurrence to be used both as the declaration and the definition has a much higher cost than benefit. A method of ensuring that the two textual occurrences are the same is needed. One solution, that can be applied to both object and function declarations, is to make use of a property of the C language. It is possible to have multiple declarations of the same identifier, in the same scope, with external linkage, provided their declarations are compatible (a slightly less restrictive requirement than being the same). Translators are required to issue a diagnostic if the types are not compatible, so automated checking is performed.

> Cg 1818.1
> A source file that contains a textual definition of an object or function, having external linkage, shall #include the header file that contains its textual declaration.

## Commentary

An identifier declared in a program may also be defined, even if it is not referenced in the program. However, whether such an identifier is referenced or not, the requirement on there being at most one definition is the same.

## C++

The C++ Standard does not permit more than one definition in any translation unit (3.2p1). However, if a non-inline function or an object is not used in a program it does not prohibit more than one definition in the set of translation units making up that program.

Source developed using a C++ translator may contain multiple definitions of objects that are not referred.
