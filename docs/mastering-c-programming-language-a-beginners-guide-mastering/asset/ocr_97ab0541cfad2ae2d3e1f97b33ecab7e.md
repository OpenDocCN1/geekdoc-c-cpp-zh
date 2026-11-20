```
int main()
{
    HiWorld hello;

    hello.PrintHiWorld();

    return 0;
}
```

The main.cpp, HiWorld.h, and HelloWorld.cpp files in the preceding code are all extremely basic programs. Our HelloWorld header file provides a single method PrintHiWorld(), which is implemented in HelloWorld.cpp, with main.cpp handling the actual construction of the HelloWorld object and invoking its function.

+   Compiling: We just use the cl command followed by all of the .cpp files we want to build to compile and link our application. We may use the command cl/c to compile without linking.

+   Linking: In order to generate the final executable, we must link our object files in this final stage. To do so, we utilize the LINK command, followed by the newly generated object files.

# PREPROCESSOR DIRECTIVES IN C++

Preprocessor Directives

A few lines at the start of nearly every C/C++ program preceded by a hash (#) sign are preprocessor directives. The compiler preprocesses these lines before starting the real compilation. The newline letter "\n" signifies the end