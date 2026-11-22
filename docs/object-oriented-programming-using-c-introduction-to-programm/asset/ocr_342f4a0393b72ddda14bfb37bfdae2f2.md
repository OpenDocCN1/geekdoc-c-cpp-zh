```
#include<iostream>
#include<string>
#include<exception>
using namespace std;
int main()
{
   const double MILES_IN_HR = 60.0;
   const int MINS_IN_RACE = 26;
   double hours;
   int timeInMinutes;
   double mph = 0.0;
   try
   {
      timeInMinutes = getNonZeroValue
      ("Enter time in minutes to complete the race ");
      hours = timeInMinutes / MINS_IN_HR;
      mph = MILES_IN_RACE / hours;
   }
   catch (runtime_error e)
   {
      cout << "Error!" << endl;
      cout << e.what() << endl;
   }
   cout << "You ran at a rate of " << mph <<
      " miles per hour" << endl;
   return 0;
}
```

Figure 12-20 Program that tries and catches a runtime_error exception

> >>> You are not required to place the function call to getNonZeroValue() in a try block. If you do not, but the function throws an exception, it will be thrown to the operating system and you will receive an error message similar to "The application has requested the Runtime to terminate it in an unusual way."

Figures 12-21 and 12-22 show two executions of the program in Figure 12-20. In one figure, the user has entered a valid value and the program ends normally. In the other figure, the user has entered 0, the exception is caught, and the returned value of what() associated with the exception is displayed.

![](bbox=[0.015, 0.805, 0.51, 0.905])

Figure 12-21 Execution of program in Figure 12-20 when user enters a non-zero value