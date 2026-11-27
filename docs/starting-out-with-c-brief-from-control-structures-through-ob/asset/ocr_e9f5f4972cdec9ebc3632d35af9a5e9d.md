# Program 2-7

```
// This program has a variable.
#include <iostream>
using namespace std;

int main()
{
   int number;

   number = 5;
   cout << "The value in number is " << number << endl;
   return 0;
}
```

# Program Output

```
The value in number is 5
```

> **NOTE:** You must have a definition for every variable you intend to use in a program. In C++, variable definitions can appear at any point in the program. Later in this chapter, and throughout the book, you will learn the best places to define variables.

Notice that variable definitions end with a semicolon. Now look at line 9:

```
number = 5;
```

This is called an assignment. The equal sign is an operator that copies the value on its right (5) into the variable named on its left (number). After this line executes, number will be set to 5.

> **NOTE:** This line does not print anything on the computer's screen. It runs silently behind the scenes, storing a value in RAM.

Look at line 10.

```
cout << "The value in number is " << number << endl;
```

The second item sent to cout is the variable name number. When you send a variable name to cout it prints the variable's contents. Notice there are no quotation marks around number. Look at what happens in Program 2-8.

# Program 2-8

```
// This program has a variable.
#include <iostream>
using namespace std;

int main()
{
   int number;
```