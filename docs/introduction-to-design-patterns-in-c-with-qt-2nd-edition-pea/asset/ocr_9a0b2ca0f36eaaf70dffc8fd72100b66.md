# Initialization of Basic-Typed Variables

When a variable is of a basic type, it must be initialized. Uninitialized variables of basic types have undefined values on program startup. They may have initial value 0 when running in a debugger and have garbage values when run in other environments.

# 1.13.1 main and Command-Line Arguments

main() is a function that is called at program startup. If you want the program to accept command-line arguments, you must define main with its full parameter list.
C and C++ permit some flexibility in the way that arguments are defined in main(), so you may see it defined in a variety of ways:

```
int main(int argc, char* argv[])
int main(int argCount, char ** argValues)
int main(int argc, char * const argv[])
```

All these forms are valid, and they each define two parameters: an int to contain the number of command-line arguments and an array of C-style strings to contain the actual arguments. These parameters contain enough information to reconstruct the command-line arguments passed into the program from the parent process.24 Example 1.19 is a simple main program that prints its command-line arguments.

# EXAMPLE 1.19 src/cargs/clargs-iostream/clargs.cpp

```
#include <iostream>
#include <cstdlib>

int main (int argc, char* argv[]) {
    using namespace std;
    cout << "argc = " << argc << endl;
    for (int i = 0; i < argc; ++i) {
        cout << "argv#" << i << " is " << argv[i] << endl;
    }
    int num = atoi(argv[argc - 1]);
    cout << num * 2 << endl;
    return 0;
}
```

24 The process that called main() (e.g, a command-line shell, a window manager, etc).