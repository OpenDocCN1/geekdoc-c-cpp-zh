but does not say what those definitions are. The Fortran compiler must examine the compiled module.

It seems to be a trend in recent languages (and recent dialects of older languages) to have “separate compilation” be less and less separate. To handle modules, the Fortran compiler must at least examine the results of separate compilations. Java classes can depend on each other, even circularly, and a Java compiler may have to handle this by compiling many classes simultaneously. ML is not really suitable for separate compilation at all, although a separate tool for the SML language system (called CM, the Compilation Manager) makes separate compilation possible for most ML programs.

# 10.8 Conclusion

This chapter presented several common mechanisms for controlling the scopes of definitions: scoping with blocks, scoping with labeled namespaces, scoping with primitive namespaces, and dynamic scoping. It touched only on some highlights of scoping techniques. The techniques have many variations, and most languages use several different scoping mechanisms at once.

You may have noticed that the chapter never really gave a definition of scope. There is a reason for this. It defined what it means for an occurrence of a variable to be *in the scope of* a definition, and from that you can infer how the scope of a definition might be defined. But to give a direct definition of the scope of a definition is an interesting exercise—Exercise 1, to be precise.

The single most important thing to take away from this chapter is the ability to use the word *scope* correctly in a sentence. Be careful: names that do not have scopes, definitions do. Too many people say things like, “What is the scope of x?” That is sloppy usage and often reflects a poor understanding of scope. The name x is only a name, and occurrences of that name may be bound in many different ways in a program. The correct way to ask the question is, “What is the scope of *this definition* of x?”

# Exercises

**Exercise 1** Give a definition of the *scope of a definition*. Try to make it as concise as possible, but be careful not to define scope in a way that rules out dynamic scoping or any of the other scoping mechanisms in this chapter.