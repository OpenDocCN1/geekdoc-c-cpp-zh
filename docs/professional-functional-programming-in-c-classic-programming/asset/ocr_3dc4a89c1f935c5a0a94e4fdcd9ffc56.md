# Functions, Delegates, and Lambda Expressions

# WHAT'S IN THIS CHAPTER?

+   - Functions and methods
+   - Considerations for reuse
+   - Anonymous functions and lambda expressions
+   - Extension methods
+   - Referential transparency

Almost all programming languages have a means of defining blocks of code and of declaring certain execution sequences as belonging together, usually for the purpose of reusability as well as for structural and maintenance reasons. The details of these mechanisms vary considerably between languages.

# FUNCTIONS AND METHODS

C# is an object oriented language. Not just that, it's a comparatively pure object oriented language. The degree of object orientation can't really be measured, but different programming languages adhere to the ideas of certain programming philosophies to a certain extent, and rarely do they go all the way. In this case the interesting point is that C# doesn't allow any functions outside of classes. This is a big difference compared to C++ -- the first object oriented programming language for many "mainstream" programmers -- which allows functions to live outside of classes, mainly for backward compatibility with C code. It can be argued that since C# supports classes with static members, and even fully static classes are supported since version 3.0, imperative code is simply hidden behind object oriented terminology as needed. However, looking at the