# Program 6-15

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
   cout << "Back in main, num is still " << num << endl;
   return 0;
}

/*************************************************************
 * anotherFunction                                         *
 * This function displays the value of its local variable num. *
 *************************************************************/
void anotherFunction()
{
   int num = 20; // Local variable

   cout << "In anotherFunction, num is " << num << endl;
}
```

# Program Output

In main, num is 1
In anotherFunction, num is 20
Back in main, num is still 1

Even though there are two variables named num, the program can only “see” one of them at a time because they are in different functions. When the program is executing in main, the num variable defined in main is visible. When anotherFunction is called, however, only variables defined inside it are visible, so the num variable in main is hidden. Figure 6-13 illustrates the closed nature of the two functions. The boxes represent the scope of the variables.

# Figure 6-13

![](bbox=[0.25, 0.8, 0.75, 0.95])