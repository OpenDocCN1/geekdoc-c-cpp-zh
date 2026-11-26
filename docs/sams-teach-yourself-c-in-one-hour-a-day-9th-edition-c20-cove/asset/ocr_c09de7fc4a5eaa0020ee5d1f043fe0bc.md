# Analyzing Errors and Debugging

Applications rarely compile and execute as intended on the first run. A huge or complex application programmed in any language—C++ included—needs many runs as part of a testing effort to identify errors in code, called bugs. After the bugs are fixed, the executable is rebuilt, and the testing process continues. Thus, in addition to the three steps—programming, compiling, and linking—software development also involves a step called debugging, in which the programmer analyzes errors in code and fixes them. Good development environments supply tools and features that help with debugging.

# Integrated Development Environments

Programmers often use an integrated development environment (IDE) that integrates programming, compiling, linking, and debugging in a unified user interface.

If you wish to program C++ using an IDE, you can install one of the many freely available C++ IDEs and compilers to get your learning started. Some popular IDEs are Eclipse and Code::Blocks for Linux, Xcode for macOS, and Microsoft Visual Studio for Windows.

| DO | DON'T |
| :--- | :--- |
| DO save your C++ files with the .cpp extension. DO use a simple text editor, a code editor, or an IDE to program code. | DON'T use a .c extension for C++ file because some compilers compile such files as C rather than C++ programs. |
| | DON'T use word processors to write code because autocorrect and text formatting can cause compiler errors. |

# Programming Your First C++ Application

Now that you know the tools and the steps involved, it is time to program your first C++ application. You will follow tradition and have your first program display “Hello World!” on the screen.