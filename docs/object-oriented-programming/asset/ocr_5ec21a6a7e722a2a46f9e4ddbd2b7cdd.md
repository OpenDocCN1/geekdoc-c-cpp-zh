the use of comma operator in the CommaEx.cpp file (you can find the CommaEx.cpp file on the CD in code/chapter 2 folder).

# ▶ Listing 23: Using the comma Operator

```
#include <iostream.h>
int main()
{
    int a=10, b=20;
    int x;
    x =(a, b, a+b);
    cout << x << endl;
    return 0;
}
```

Output:

30

In Listing 23, the operands of the comma operators are enclosed within parentheses. In parentheses, operands a and b represent values 10 and 20, respectively. Both these operands are added and the value is assigned to the variable x.

Let's learn about the scope resolution operator in the next subsection.

# The Scope Resolution Operator

Scope resolution operator allows you to access the global variables in a C++ program in case the program contains local and global variables with the same names. The scope resolution operator indicates to the compiler that you want to access a global variable instead of a local variable with the same name. The symbol representing the scope resolution operator is ::. If you do not use :: with a global variable having same name as local variable, the compiler gives preference to the local variable. Listing 24 shows the use of the global variable in a C++ in the ScopeEx.cpp file (you can find the ScopeEx.cpp file on the CD in the code/chapter 2 folder):

# ▶ Listing 24: Using the :: operator

```
#include <iostream.h>
int x = 5; // global variable
int main ()
{
    int x = 6; // local variable
    cout << "Value of local variable x is " << x << endl;
    cout << "Value of global variable x is " << :: x << endl;
    return 0;
}
```

Output:

Value of local variable x is 6
Value of global variable x is 5