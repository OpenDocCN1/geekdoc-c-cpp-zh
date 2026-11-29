3) This implies that a conforming implementation reserves no identifiers other than those explicitly reserved in this International Standard.

# Commentary

If an implementation did reserve such an identifier, then its declaration could clash with one appearing in a strictly conforming program (probably leading to a diagnostic message being generated). The issue of reserved identifiers is discussed in more detail in the library section.

# C++

The clauses 17.4.3.1, 17.4.4, and their associated subclauses list identifier spellings that are reserved, but do not specify that a conforming C++ implementation must not reserve identifiers having other spellings.

# Common Implementations

In practice most implementation’s system headers do define (and therefore could be said to reserve) identifiers whose spelling is not explicitly reserved for implementation use (see *Table 1897.1*). Many implementations that define additional keywords are careful to use the double underscore, __, prefix on their spelling. Such an identifier spelling is not always seen as being as readable as one without the double underscore. A commonly adopted renaming technique is to use a predefined macro name that maps to the double underscore name. The developer can always **#undef** this macro if its name clashes with identifiers declared in the source.

It is very common for an implementation to predefine several macros. These macros are either defined within the program image of the translator, or come into existence whenever one of the standard-defined headers is included. The names of the macros usually denote properties of the implementation, such as SYSTEME_BSD, WIN32, unix, hp9000s800, and so on.

Identifiers defined by an implementation are visible via headers, which need to be included, and via libraries linked in during the final phase of translation. Most linkers have an *only extract the symbols needed* mode of working, which enables the same identifier name to be externally visible in the developers’ translation unit and an implementation’s library. The developers’ translation unit is linked first, resolving any references to its symbol before the implementation’s library is linked.

# Coding Guidelines

Coding guidelines cannot mandate what vendors (translator, third-party library, or systems integrator) put in the system headers they distribute. Coding guideline documents need to accept the fact that almost no commercial implementations meet this requirement.

Requiring that all identifiers declared in a program first be **#undef** ed, on the basis that they may also be declared in a system header, would be overkill (and would only remove previously defined macro names). Most developers use a suck-it-and-see approach, changing the names of any identifiers that do clash.

Identifier name clashes between included header contents and developer written file scope declarations are likely to result in a diagnostic being issued during translation. Name usage clashes between header contents and block scope identifier definitions may sometimes result in a diagnostic; for instance, the macro replacement of an identifier in a block scope definition resulting in a syntax or constraint violation.

Measurements of code show (see *Table 98.1*) that most existing code often contains many declarations of identifiers whose spellings are reserved for use by implementations. Vendors are aware of this usage and often link against the translated output of developer written code before finally linking against implementation libraries (on the basis that resolving name clashes in favour of developer defined identifiers is more likely to produce the intended behavior).

Whether the cost of removing so many identifier spellings potentially having informative semantics, to readers of the source, associated with them is less than the benefit of avoiding possible name clash problems with implementation provided libraries is not known. No guideline recommendation is given here.