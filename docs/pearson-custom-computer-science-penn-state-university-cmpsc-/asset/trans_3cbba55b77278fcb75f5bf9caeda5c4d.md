

### 程序 15（续）

### 程序输出（示例输入以粗体显示）

Enter an integer and I will tell you if it is even or odd: 5 [Enter]

5 is odd.

The isEven function is called in line 18, in the following statement:

```
if (isEven(val))
```

When the if statement executes, isEven is called with val as its argument. If val is even, isEven returns true, otherwise it returns false.

### Checkpoint

- 11 How many return values may a function have?
- 12 Write a header for a function named distance. The function should return a double and have two double parameters: rate and time.
- 13 Write a header for a function named days. The function should return an int and have three int parameters: years, months, and weeks.
- 14 Write a header for a function named getKey. The function should return a char and use no parameters.
- 15 Write a header for a function named lightYears. The function should return a long and have one long parameter: miles.

## 10 局部变量和全局变量

CONCEPT: A local variable is defined inside a function and is not accessible outside the function. A global variable is defined outside all functions and is accessible to all functions in its scope.

### Local Variables

Variables defined inside a function are local to that function. They are hidden from the statements in other functions, which normally cannot access them. Program 16 shows that because the variables defined in a function are hidden, other functions may have separate, distinct variables with the same name.

### Program 16

```
// This program shows that variables defined in a function
// are hidden from other functions.
#include <iostream>
using namespace std;
void anotherFunction(); // Function prototype
int main()
{
    int num = 1; // Local variable

    cout << "In main, num is " << num << endl;
    anotherFunction();
    cout << "Back in main, num is " << num << endl;
    return 0;
}

//****************************************************************
// Definition of anotherFunction *
// It has a local variable, num, whose initial value *
// is displayed. *
//****************************************************************
void anotherFunction()
{
    int num = 20; // Local variable

    cout << "In anotherFunction, num is " << num << endl;
}
```

### Program Output

```
In main, num is 1
In anotherFunction, num is 20
Back in main, num is 1
```

Even though there are two variables named num, the program can only "see" one of them at a time because they are in different functions. When the program is executing in main, the num variable defined in main is visible. When anotherFunction is called, however, only variables defined inside it are visible, so the num variable in main is hidden. Figure 14 illustrates the closed nature of the two functions. The boxes represent the scope of the variables.

Figure 14

![](img/ea048bc65e8ee21d98a0fbb890f80641_340_0.png)

### Local Variable Lifetime

A function's local variables exist only while the function is executing. This is known as the lifetime of a local variable. When the function begins, its local variables and its parameter variables are created in memory, and when the function ends, the local variables and parameter variables are destroyed. This means that any value stored in a local variable is lost between calls to the function in which the variable is declared.

### Initializing Local Variables with Parameter Values

It is possible to use a parameter variable to initialize a local variable. Sometimes this simplifies the code in a function. For example, recall the first version of the sum function we discussed earlier:

```
int sum(int num1, int num2)
{
   int result;
   result = num1 + num2;
   return result;
}
```

In the body of the function, the result variable is defined and then a separate assignment statement assigns num1 + num2 to result. We can combine these statements into one, as shown in the following modified version of the function.

```
int sum(int num1, int num2)
{
   int result = num1 + num2;
   return result;
}
```

Because the scope of a parameter variable is the entire function in which it is declared, we can use parameter variables to initialize local variables.

### Global Variables

A global variable is any variable defined outside all the functions in a program. The scope of a global variable is the portion of the program from the variable definition to the end. This means that a global variable can be accessed by all functions that are defined after the global variable is defined. Program 17 shows two functions, main and anotherFunction, that access the same global variable, num.

### Program 17

```
// This program shows that a global variable is visible
// to all the functions that appear in a program after
// the variable's declaration.
#include <iostream>
using namespace std;

void anotherFunction(); // Function prototype
int num = 2;            // Global variable

int main()
{
   cout << "In main, num is " << num << endl;
   anotherFunction();
   cout << "Back in main, num is " << num << endl;
   return 0;
}
//******************************************************************
// Definition of anotherFunction
// This function changes the value of the
// global variable num.
//******************************************************************
void anotherFunction()
{
    cout << "In anotherFunction, num is " << num << endl;
    num = 50;
    cout << "But, it is now changed to " << num << endl;
}
```

### Program Output

```
In main, num is 2
In anotherFunction, num is 2
But, it is now changed to 50
Back in main, num is 50
```

In Program 17, num is defined outside of all the functions. Because its definition appears before the definitions of main and anotherFunction, both functions have access to it.

Unless you explicitly initialize numeric global variables, they are automatically initialized to zero. Global character variables are initialized to NULL.* The variable globalNum in Program 18 is never set to any value by a statement, but because it is global, it is automatically set to zero.

### Program 18

```
// This program has an uninitialized global variable.

#include <iostream>
using namespace std;

int globalNum; // Global variable, automatically set to zero

int main()
{
    cout << "globalNum is " << globalNum << endl;
    return 0;
}
```

### Program Output

```
globalNum is 0
```

> *The NULL character is stored as ASCII code 0.

Now that you've had a basic introduction to global variables, I must warn you to restrict your use of them. When beginning students first learn to write programs with multiple functions, they are sometimes tempted to make all their variables global. This is usually because global variables can be accessed by any function in the program without being passed as arguments. Although this approach might make a program easier to create, it usually causes problems later. The reasons are as follows:

- Global variables make debugging difficult. Any statement in a program can change the value of a global variable. If you find that the wrong value is being stored in a global variable, you have to track down every statement that accesses it to determine where the bad value is coming from. In a program with thousands of lines of code, this can be difficult.

- Functions that use global variables are usually dependent on those variables. If you want to use such a function in a different program, most likely you will have to redesign it so it does not rely on the global variable.

- Global variables make a program hard to understand. A global variable can be modified by any statement in the program. If you are to understand any part of the program that uses a global variable, you have to be aware of all the other parts of the program that access the global variable.

Because of this, you should not use global variables for the conventional purposes of storing, manipulating, and retrieving data. In most cases, you should declare variables locally and pass them as arguments to the functions that need to access them.

### Global Constants

Although you should try to avoid the use of global variables, it is generally permissible to use global constants in a program. A global constant is a named constant that is available to every function in a program. Because a global constant's value cannot be changed during the program's execution, you do not have to worry about the potential hazards that are associated with the use of global variables.

Global constants are typically used to represent unchanging values that are needed throughout a program. For example, suppose a banking program uses a named constant to represent an interest rate. If the interest rate is used in several functions, it is easier to create a global constant, rather than a local named constant in each function. This also simplifies maintenance. If the interest rate changes, only the declaration of the global constant has to be changed, instead of several local declarations.

Program 19 shows an example of how global constants might be used. The program calculates an employee's gross pay, including overtime. In addition to main, this program has two functions: getBasePay and getOvertimePay. The getBasePay function accepts the number of hours worked and returns the amount of pay for the non-overtime hours. The getOvertimePay function accepts the number of hours worked and returns the amount of pay for the overtime hours, if any.

### Program 19

```
1 // This program calculates gross pay.
2 #include <iostream>
3 #include <iomanip>
```

