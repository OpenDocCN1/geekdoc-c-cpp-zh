The preprocessor expands an #include directive by physically inserting the contents of the named file into your source program. A file whose name appears in an #include directive is called a header file. Header files contain constant, variable, data type, and function declarations needed by a program.

In the directives

```
#include <iostream> // For cout, endl
#include <string>
```

The angle brackets < > are required. They tell the preprocessor to look for the files in the standard include directory—which contains all the header files that are related to the C++ standard library. The file iostream contains declarations of input/output facilities, and the file string contains declarations for the string data type. In Chapter 3, we make use of header files other than iostream and string.4

# ## Using the std Namespace

In our HappyBirthday program, even if we add the preprocessor directive #include <iostream>, the program will not compile. The compiler still doesn't recognize the identifiers cout and endl. The problem is that the header file iostream (and, in fact, every standard header file) declares all of its identifiers to be in a namespace block called std:

```
namespace std
{
 : // Start of namespace block
 // declarations of variables, data types, and so forth
} // End of namespace block
```

Don't worry about writing namespace block declarations for now; the important point is that an identifier declared within a namespace block can be accessed directly only by statements within that same block. To access an identifier that is “hidden” inside a namespace, the programmer has several options. We describe the simplest one here. Chapter 8 describes namespaces in more detail.

If we insert a statement called a using directive

```
using namespace std;
```

near the top of the program before the main function, then we make all the identifiers in the std namespace accessible to our program.

![](bbox=[0.06, 0.67, 0.84, 0.89])