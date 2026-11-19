# 1.31 Show the output of the following code:

```
#include <iostream>
using namespace std;

int main()
{
    cout << "3.5 * 4 / 2 - 2.5 = " << (3.5 * 4 / 2 - 2.5) << endl;
    return 0;
}
```

# 1.32 Show the output of the following code:

```
#include <iostream>
using namespace std;

int main()
{
    cout << "C++" << "Java" << endl;
    cout << "C++" << endl << "Java" << endl;
    cout << "C++, " << "Java, " << "and C#" << endl;
    return 0;
}
```

# 1.7 C++ Program-Development Cycle

The C++ program-development process consists of creating/modifying source code, compiling, linking and executing programs.

You have to create your program and compile it before it can be executed. This process is repetitive, as shown in Figure 1.11. If your program has compile errors, you have to modify it to fix them and then recompile it. If your program has runtime errors or does not produce the correct result, you have to modify it, recompile it, and execute it again.

The C++ compiler command performs three tasks in sequence: preprocessing, compiling, and linking. Precisely, a C++ compiler contains three separate programs: preprocessor, compiler, and linker. For simplicity, we refer to all three programs together as a C++ compiler.

+   preprocessor: A preprocessor is a program that processes a source file before it is passed down to the compiler. The preprocessor processes the directives. The directives start with the # sign. For example, #include in line 1 of Listing 1.1 is a directive to tell the compiler to include a library. The preprocessor produces an intermediate file.

+   object file: The compiler then translates the intermediate file into a machine-code file. The machine-code file is also known as an object file. To avoid confusion with C++ objects, we will not use this terminology in the text.

+   linker: The linker links the machine-code file with supporting library files to form an executable file. On Windows, the machine-code file is stored on disk with an .obj extension, and the executable files are stored with an .exe extension. On UNIX, the machine-code file has an .o extension and the executable files do not have file extensions.

Note: A C++ source file typically ends with the extension .cpp. Some compilers may accept other file name extensions (e.g., .c, .cp, or .c), but you should stick with the .cpp extension to be compliant with all C++ compilers.