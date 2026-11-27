NOTE: If an instance of a class with a static member function exists, the static member function can be called with the class object name and the dot operator, just like any other member function.

# 14.2 Friends of Classes

CONCEPT: A friend is a function or class that is not a member of a class, but has access to the private members of the class.

Private members are hidden from all parts of the program outside the class, and accessing them requires a call to a public member function. Sometimes you will want to create an exception to that rule. A friend function is a function that is not part of a class, but that has access to the class's private members. In other words, a friend function is treated as if it were a member of the class. A friend function can be a regular stand-alone function, or it can be a member of another class. (In fact, an entire class can be declared a friend of another class.)

In order for a function or class to become a friend of another class, it must be declared as such by the class granting it access. Classes keep a “list” of their friends, and only the external functions or classes whose names appear in the list are granted access. A function is declared a friend by placing the key word friend in front of a prototype of the function. Here is the general format:

```
friend ReturnType FunctionName ( ParameterTypeList )
```

In the following declaration of the Budget class, the addBudget function of another class, AuxiliaryOffice has been declared a friend. (This file is stored in the Student Source Code Folder Chapter 14\Budget Version 3.)

# Contents of Budget.h (Version 3)

```
1 #ifndef BUDGET_H
2 #define BUDGET_H
3
4 #include "Auxil.h"
5
6 // Budget class declaration
7 class Budget
8 {
9 private:
10 static double corpBudget; // Static member variable
11 double divisionBudget; // Instance member variable
12 public:
13 Budget()
14 { divisionBudget = 0; }
15
16 void addBudget(double b)
17 { divisionBudget += b;
18 corpBudget += b; }
```