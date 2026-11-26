header2.h looks similar, but with a different macro definition, and it includes <header1.h>:

```
#ifndef HEADER2_H_ //multiple inclusion guard
#define HEADER2_H_
#include <header1.h>
class Class2
{
// class members
};
#endif // end of header2.h
```

# Note

#ifndef can be read as “if-not-defined.” It is a conditional processing command that instructs the preprocessor to continue only if the identifier has not been defined. This check ensures that the preprocessor works on the lines that follow only once.

#endif marks the end of this conditional processing instruction for the preprocessor.

Thus, when the preprocessor enters header1.h in the first run and encounters the #ifndef statement, it notices that the macro HEADER1_H_ has not been defined and proceeds. The first line following #ifndef defines the macro HEADER1_H_, ensuring that a second preprocessor run of this file terminates at the first line containing #ifndef, as that condition now evaluates to false. The same is true for header2.h. This simple mechanism is arguably one of the most frequently used macro-based functionalities in the world of C++ programming.

# Tip

C++20 introduces modules. Modules provide a modern way of reusing code that was previously contained in header (.h) files. Modules don’t need multiple inclusion guards and drastically reduce the time required for compilation of particularly large code bases. They are introduced in Lesson 31, “C++20 Modules and C++23.”

# Using #define to Write Macro Functions

A preprocessor can simply replace text elements identified by a macro, and so a preprocessor is often used to write simple functions, as in this example:

```
#define SQUARE(x) ( (x) * (x) )
```