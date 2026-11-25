# **LISTING 2.1 The Full Text of Motto.cpp**

```
1: #include <iostream>
2:
3: int main()
4: {
5:     std::cout << "Solidum petit in profundisi\n";
6:     return 0;
7: }
```

This program produces a single line of output, the motto of Aarhus University: Solidum petit in profundisi!

On line 1 of Listing 2.1 a file named iostream is included in the source code. This line causes the compiler to act as if the entire contents of the file were typed at that place in Motto.cpp.

# # Preprocessor Directives

A C++ compiler's first action is to call another tool called the preprocessor that examines the source code. This happens automatically each time the compiler runs.

The first character in line 1 is the # symbol, which indicates that the line is a command to be handled by the preprocessor. These commands are called preprocessor directives. The preprocessor's job is to read source code looking for directives and modify the code according to the indicated directive. The modified code is fed to the compiler.

The preprocessor serves as an editor of code right before it is compiled. Each directive is a command telling that editor what to do.

The #include directive tells the preprocessor to include the entire contents of a designated filename at that spot in a program. C++ includes a standard library of source code that can be used in your programs to perform useful functionality. The code in the iostream file supports input and output tasks such as displaying information onscreen and taking input from a user.

The < and > brackets around the filename iostream tell the preprocessor to look in a standard set of locations for the file. Because of the brackets, the preprocessor looks for the iostream file in the directory that holds header files for the compiler. These files also are called include files because they are included in a program's source code.

The full contents of iostream are included in place of line 1.