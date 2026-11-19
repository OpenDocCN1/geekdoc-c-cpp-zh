```
#include <iostream>
using namespace std;
int main () {
    cout << " Size in bytes of a double on this system is "
        << sizeof (double) << endl;
    return 0;
}
```

You should enter this program into a text file on your own system, then compile and run it to see how many bytes are used on your system to hold the value that is contained in a double-precision value.

# 2.6 The static qualifier

In their definition of the C language, Brian Kernighan and Dennis Ritchie Ritchie defined the static qualifier for variables and for the declaration of functions. The static qualifier indicated that the variable or function should occupy a fixed place in the compiled program's executable file. In the early days of computer programming, the programmers took a much more active part in building the executable versions of their programs. However, with the current sophistication of software-loading technology, we can totally allow the system's loader to determine the arrangement of variables and functions in the program's executable file. Consequently, we are strongly advised not to use the static qualifier when declaring a variable or a function of our own in a program. If the programmer feels strongly that the static qualifier is required in a particular executable, the programmer is advised to redesign the software so that static is not required.