Obviously, in a real situation, you would use the break and continue statements with some condition-testing logic to determine when the loop should be exited, or when an iteration of the loop should be skipped. You can also use the break and continue statements with the other kinds of loop, which I’ll discuss later on in this chapter, where they work in exactly the same way.

# TRY IT OUT Using Other Types in Loops

So far, you have only used integers to count loop iterations. You are in no way restricted as to what type of variable you use to count iterations. Look at the following example:

```
// Ex3_11.cpp
// Displaying ASCII codes for alphabetic characters
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;
using std::hex;
using std::dec;
using std::setw;
int main()
{
   for(char capital { 'A' }, small { 'a' }; capital <= 'Z'; capital++, small++)
   {
      cout << endl
         << "\t" << capital            // Output capital as a character
         << hex << setw(10) << static_cast<int>(capital)   // and as hexadecimal
         << dec << setw(10) << static_cast<int>(capital)   // and as decimal
         << "\t" << small             // Output small as a character
         << hex << setw(10) << static_cast<int>(small)     // and as hexadecimal
         << dec << setw(10) << static_cast<int>(small);    // and as decimal
   }
   cout << endl;
   return 0;
}
```

# How It Works

Here we have using declarations for the names of some new manipulators that are used in the program to affect how the output is presented.

The loop in this example is controlled by the char variable capital, which you declare along with the variable small in the initializing expression. You increment both variables in the third control expression for the loop, so that the value of capital varies from 'A' to 'Z', and the value of small correspondingly varies from 'a' to 'z'.

The loop contains just one output statement spread over seven lines. The first line is:

```
cout << endl;
```

This starts a new line on the screen.