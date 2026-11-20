of these lines; no semicolon (“;” is required to complete them.

Preprocessor directives are commonly used to define macros, evaluate conditional statements, include source files, use the pragma directive, regulate line length, and identify errors.

We’ll go through some additional preprocessor directives in the sections below:

+   • Compilation with conditions

+   • Line control

+   • Error directive

+   • Conditional Compilation: Conditional compilation directives assist in compiling a specified piece of a program or allow us to forgo compiling a certain part of the program based on certain criteria. We examined two of these directives in our last article: #ifdef and #endif. We’ll talk about #ifdef, #if, #else, and #elif in this post.

+   1. #ifdef The simplest conditional directive is #ifdef. A conditional group is the name for this type of block. If the macroname is specified, the controlled text will be included in the preprocessing output. Preprocessing instructions will be included in the controlled text of a conditional. Only if the conditional successes are they performed. These can be stacked in several levels, but they must be fully nested in several words, the closest “#ifdef” (or “#ifndef”, or “#if”) is always matched by “#endif”.