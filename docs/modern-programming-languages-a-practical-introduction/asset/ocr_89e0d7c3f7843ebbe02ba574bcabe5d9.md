+   - References—Again, this is an imperative part of ML. References can be used to get the effect of assignable variables.

+   - Exception handling—ML uses pattern matching in its exception handling mechanism.

+   - Encapsulation—For larger programs, you want a way to build separate modules whose parts can be hidden from each other. This is a big part of ML (and of any modern language), though these small examples and exercises did not require it. ML supports _structures_, which are collections of datatypes, functions, and so on; _signatures_, which give a way of describing the interface of a structure, separate from its implementation; and _functors_, which are like functions that operate on whole structures.

+   - API—As always, the language libraries dwarf the language itself. The _standard basis_ defines the functions (not to mention type constructors, structures, signatures, functors, and so on) that are predefined in standard ML environments. Some of these are present in the _top-level_ environment and are referred to by their simple names, like `concat` and `explode`. Most, however, are in structures and are referred to by their full names, like `Int.maxInt`, `Real.Math.sqrt`, and `List.nth`. Many other popular libraries are not part of the standard basis. For example, a library called `cXene` is for developing ML applications that work in X Window System.

+   - Compilation Manager—A system for managing the many files that make up large ML applications. This serves some of the same purposes as the Unix `make` facility.

This book has used Standard ML, but there are several other dialects of ML. For example, OCaml is a dialect that adds class-based, object-oriented features, and OCaml in turn forms the basis of F#, a multi-paradigm language developed at Microsoft Research for the .NET platform.

ML supports a function-oriented style of programming. It favors a problem-solving approach that composes solutions to algorithmic problems using many small (usually side-effect-free) functions. That same general style is supported by other functional languages as well. If you find that this style suits you, you might want to look at other functional languages, like Lisp and Haskell. The "Further Reading" section at the end of this chapter includes a reference for each of them.

# # Exercises

+   - **Exercise 1** Write a `datatype` definition for a type `suit` whose values are the four suits of a deck of playing cards.