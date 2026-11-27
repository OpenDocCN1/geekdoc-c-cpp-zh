
## Program 6-19 (continued)

```cpp
double getBasePay(double hoursWorked)
{
   double basePay; // To hold base pay
   // Determine base pay.
   if (hoursWorked > BASE_HOURS)
      basePay = BASE_HOURS * PAY_RATE;
   else
      basePay = hoursWorked * PAY_RATE;
   return basePay;
}
/**********************************************************************
 * The getOvertimePay function accepts the number *
 * of hours worked as an argument and returns the *
 * employee's overtime pay. *
 ************************************************************************/
double getOvertimePay(double hoursWorked)
{
   double overtimePay; // To hold overtime pay
   // Determine overtime pay.
   if (hoursWorked > BASE_HOURS)
      overtimePay = (hoursWorked - BASE_HOURS) *
                     PAY_RATE * OT_MULTIPLIER;
   else
      overtimePay = 0.0;
   return overtimePay;
}
```

## Program Output with Example Input Shown in Bold

How many hours did you work? 48 [Enter]
Base pay: $902.00
Overtime pay: $270.60
Total pay: $1172.60

Let's take a closer look at the program. Three global constants are defined in lines 7, 8, and 9. The PAY_RATE constant is set to the employee's hourly pay rate, which is 22.55. The BASE_HOURS constant is set to 40, which is the number of hours an employee can work in a week without getting paid overtime. The OT_MULTIPLIER constant is set to 1.5, which is the pay rate multiplier for overtime hours. This means that the employee's hourly pay rate is multiplied by 1.5 for all overtime hours.

Because these constants are global, and are defined before all of the functions in the program, all the functions may access them. For example, the getBasePay function accesses the BASE_HOURS constant in lines 57 and 58, and accesses the PAY_RATE constant in lines 58 and 60. The getOvertimePay function accesses the BASE_HOURS constant in lines 76 and 78, the PAY_RATE constant in line 79, and the OT_MULTIPLIER constant in line 79.

## Local and Global Variables with the Same Name

You cannot have two local variables with the same name in the same function. This applies to parameter variables as well. A parameter variable is, in essence, a local variable. So, you cannot give a parameter variable and a local variable in the same function the same name.

However, you can have a local variable or a parameter variable with the same name as a global variable, or a global constant. When you do, the name of the local or parameter variable shadows the name of the global variable or global constant. This means that the global variable or constant's name is hidden by the name of the local or parameter variable. For example, look at Program 6-20. This program has a global constant named BIRDS, set to 500. The california function has a local constant named BIRDS, set to 10000.

```cpp
// This program demonstrates how a local variable
// can shadow the name of a global constant.
#include <iostream>
using namespace std;

// Global constant.
const int BIRDS = 500;

// Function prototype
void california();

int main()
{
   cout << "In main there are " << BIRDS
        << " birds.\n";
   california();
   return 0;
}

//****************************************************************
 // california function
//****************************************************************
 void california()
{
   const int BIRDS = 10000;
   cout << "In california there are " << BIRDS
        << " birds.\n";
}
```

## Program Output

In main there are 500 birds.
In california there are 10000 birds.

When the program is executing in the main function, the global constant BIRDS, which is set to 500, is visible. The cout statement in lines 14 and 15 displays “In main there are 500 birds.” (My apologies to folks living in Maine for the difference in spelling.) When the program is executing in the california function, however, the local constant BIRDS shadows the global constant BIRDS. When the california function accesses BIRDS, it accesses the local constant. That is why the cout statement in lines 27 and 28 displays “In california there are 10000 birds.”

## 6.11 Static Local Variables

If a function is called more than once in a program, the values stored in the function's local variables do not persist between function calls. This is because the local variables are destroyed when the function terminates and are then re-created when the function starts again. This is shown in Program 6-21.

## Program 6-21

```cpp
// This program shows that local variables do not retain
// their values between function calls.
#include <iostream>
using namespace std;

// Function prototype
void showLocal();

int main()
{
   showLocal();
   showLocal();
   return 0;
}

//***************************************************************
// Definition of function showLocal. *
// The initial value of localNum, which is 5, is displayed. *
// The value of localNum is then changed to 99 before the *
// function returns. *
//***************************************************************
void showLocal()
{
   int localNum = 5; // Local variable

   cout << "localNum is " << localNum << endl;
   localNum = 99;
}
```

## Program Output

```
localNum is 5
localNum is 5
```

Even though in line 28 the last statement in the showLocal function stores 99 in localNum, the variable is destroyed when the function returns. The next time the function is called, localNum is re-created and initialized to 5 again.

Sometimes it's desirable for a program to “remember” what value is stored in a local variable between function calls. This can be accomplished by making the variable static.

Static local variables are not destroyed when a function returns. They exist for the lifetime of the program, even though their scope is only the function in which they are defined. Program 6-22 demonstrates some characteristics of static local variables:

## Program 6-22

```cpp
// This program uses a static local variable.
#include <iostream>
using namespace std;

void showStatic(); // Function prototype

int main()
{
   // Call the showStatic function five times.
   for (int count = 0; count < 5; count++)
      showStatic();
   return 0;
}

/***************************************************************
 * Definition of function showStatic. *
 * statNum is a static local variable. Its value is displayed *
 * and then incremented just before the function returns. *
 ***************************************************************/
void showStatic()
{
   static int statNum;

   cout << "statNum is " << statNum << endl;
   statNum++;
}
```

## Program Output

```
statNum is 0
statNum is 1
statNum is 2
statNum is 3
statNum is 4
```

In line 26 of Program 6-22, statNum is incremented in the showStatic function, and it retains its value between each function call. Notice that even though statNum is not explicitly initialized, it starts at zero. Like global variables, all static local variables are initialized to zero by default. (Of course, you can provide your own initialization value, if necessary.)

If you do provide an initialization value for a static local variable, the initialization only occurs once. This is because initialization normally happens when the variable is created, and static local variables are only created once during the running of a program. Program 6-23, which is a slight modification of Program 6-22, illustrates this point.

## Program 6-23

```cpp
// This program shows that a static local variable is only
// initialized once.
#include <iostream>
using namespace std;

void showStatic(); // Function prototype

int main()
{
   // Call the showStatic function five times.
   for (int count = 0; count < 5; count++)
      showStatic();
   return 0;
}

//***************************************************************
// Definition of function showStatic. *
// statNum is a static local variable. Its value is displayed *
// and then incremented just before the function returns. *
//***************************************************************
void showStatic()
{
   static int statNum = 5;
   cout << "statNum is " << statNum << endl;
   statNum++;
}
```

## Program Output

```
statNum is 5
statNum is 6
statNum is 7
statNum is 8
statNum is 9
```

Even though the statement that defines statNum in line 24 initializes it to 5, the initialization does not happen each time the function is called. If it did, the variable would not be able to retain its value between function calls.

## Checkpoint

- 6.16 What is the difference between a static local variable and a global variable?

- 6.17 What is the output of the following program?

```cpp
#include <iostream>
using namespace std;

void myFunc(); // Function prototype

int main()
{
```
