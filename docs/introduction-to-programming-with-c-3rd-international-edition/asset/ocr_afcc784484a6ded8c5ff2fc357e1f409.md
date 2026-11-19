# LISTING 16.4 QuotientWithFunction.cpp

```
#include <iostream>
using namespace std;
int quotient(int number1, int number2)
{
   if (number2 == 0)
      throw number1;
   return number1 / number2;
}
int main()
{
   // Read two integers
   cout << "Enter two integers: ";
   int number1, number2;
   cin >> number1 >> number2;
   try
   {
      int result = quotient(number1, number2);
      cout << number1 << " / " << number2 << " is "
         << result << endl;
   }
   catch (int ex)
   {
      cout << "Exception from function: an integer "
         << "cannot be divided by zero" << endl;
   }
   cout << "Execution continues ..." << endl;
   return 0;
}
```

![](bbox=[0.26, 0.62, 0.9, 0.69])

![](bbox=[0.26, 0.72, 0.9, 0.79])

Function quotient (lines 4–10) returns the quotient of two integers. If number2 is 0, it cannot return a value. So, an exception is thrown in line 7. The main function invokes the quotient function (line 21). If the quotient function executes normally, it returns a value to the caller. If the quotient function encounters an exception, it throws the exception back to its caller. The caller’s catch block handles the exception.

Now you see the advantages of using exception handling. It enables a function to throw an exception to its caller. Without this capability, a function must handle the exception or