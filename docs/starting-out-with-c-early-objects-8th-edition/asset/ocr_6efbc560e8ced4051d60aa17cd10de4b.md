# ## 6.15 The exit() Function

**CONCEPT:** The `exit()` function causes a program to terminate, regardless of which function or control mechanism is executing.

A C++ program stops executing when a `return` statement in function `main` is encountered. When other functions end, however, the program does not stop. Control of the program goes back to the place immediately following the function call. Sometimes, however, rare circumstances make it necessary to terminate a program in a function other than `main`. To accomplish this, the `exit` function is used.

When the `exit` function is called, it causes the program to stop, regardless of which function contains the call. Program 6-29 demonstrates this.

# ### Program 6-29

```
// This program shows how the exit function causes a program
// to stop executing.
#include <iostream>
#include <cstdlib> // Needed to use the exit function
using namespace std;

// Function prototype
void someFunction();

int main()
{
   someFunction();
   return 0;
}

/**************************************************************
 * someFunction                                                 *
 * This function demonstrates that exit() can be used to end    *
 * a program from a function other than main. This is not       *
 * considered good programming practice and should normally     *
 * be done only to signal that an error condition has occurred. *
 ****************************************************************/
void someFunction()
{
   cout << "This program terminates with the exit function.\n";
   cout << "Bye!\n";
   exit(0);
   cout << "This message will never be displayed\n";
   cout << "because the program has already terminated.\n";
}
```

# ### Program Output

This program terminates with the exit function.
Bye!