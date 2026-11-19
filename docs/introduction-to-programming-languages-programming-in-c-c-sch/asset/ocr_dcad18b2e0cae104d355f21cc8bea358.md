6.1 Can a constant defined by `const` ever be modified? If yes, how and why? If no, why?

6.2 Can a constant defined by `#define` ever be modified? If yes, how and why? If no, why?

6.3 What are the advantages of defining an enumeration type instead of using an integer type directly?

7. What is the difference between a structure type and a union type? In what circumstances are union types useful?

# 8. Parameter passing

8.1 What is a formal parameter and what is an actual parameter?

8.2 What is the difference between call-by-value and call-by-alias?

8.3 Where do you need to use call-by-value and where do you need to use call-by-alias?

8.4 How do you use call-by-value and call-by-alias?

# 9. Structure type

9.1 How do you define a structure type? How do you declare a variable of a structure type? How do you declare a pointer to a structure type variable?

9.2 How do you obtain memory statically for a structure type variable? How do you create dynamic memory and link it to a pointer?

9.3 How do you use the name of a structure and a pointer to a structure to access the fields in the structure?

10. Programming exercise. This question gives you practice in using declarations, forward declarations and scopes of functions and variables, and type checking in C and C++.

Given the C program below, answer the following questions.

```
// This program shows function and variable declarations and their
scopes.
#include <stdio.h>
int keven = 0, kodd = 0;
long evennumber(short);
long oddnumber(short);
int even(int);
int evennumber(int a) {        // genuine declaration
    if (a == 2) {
        printf("keven = %d, kodd = %d\n", keven, kodd);
        return keven;
    }
    else {
        a = (int)a/2;
        if (even(a)) {   // Is an even?
            keven++;
            return evennumber(a);
        }
    }
}
```