| DO | DON'T |
| :--- | :--- |
| DO use templates for the implementation of generic concepts.<br>DO choose templates over macros. | DON'T forget to use the principles of const correctness when programming template functions and classes.<br>DON'T forget that a static member contained within a template class is static for every type specialization of the class. |

# ## Summary

In this lesson, you learned more details about working with the preprocessor. Each time you run the compiler, the preprocessor runs first and translates directives such as `#define`.

The preprocessor does text substitution, although with the use of macros, substitutions can be somewhat complex. Macro functions provide complex text substitution based on arguments passed at compile time to the macro. It is important to put parentheses around every argument in a macro to ensure that the correct substitution takes place.

Templates help you write reusable code that supplies a developer with a pattern that can be used for a variety of data types. They also make for a type-safe replacement of macros. With the knowledge of templates gained in this lesson, you are now poised to learn to use the STL.

# ## Q&A

**Q. Why should I use inclusion guards in my header files?**

**A.** Inclusion guards using `#ifndef`, `#define`, and `#endif` protect a header from multiple or recursive inclusion errors, and in some cases they even speed up compilation.

**Q. When should I favor macro functions over templates if the functionality in question can be implemented in both?**

**A.** Ideally, you should always favor templates as they allow for generic implementation that is also type safe. Macros don't allow for type-safe implementations and are best avoided.

**Q. Do I need to specify template arguments when invoking a template function?**