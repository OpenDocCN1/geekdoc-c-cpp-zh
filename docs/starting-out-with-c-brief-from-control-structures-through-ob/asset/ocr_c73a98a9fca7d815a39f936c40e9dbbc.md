# Program 10-20

```
// This program lets the user enter a number. The
// dollarFormat function formats the number as
// a dollar amount.
#include <iostream>
#include <string>
using namespace std;

// Function prototype
void dollarFormat(string &);

int main ()
{
   string input;

   // Get the dollar amount from the user.
   cout << "Enter a dollar amount in the form nnnnn.nn : ";
   cin >> input;
   dollarFormat(input);
   cout << "Here is the amount formatted:\n";
   cout << input << endl;
   return 0;
}

/***************************************************************
 * Definition of the dollarFormat function. This function    *
 * accepts a string reference object, which is assumed       *
 * to hold a number with a decimal point. The function       *
 * formats the number as a dollar amount with commas and     *
 * a $ symbol.                                               *
 ***************************************************************/
void dollarFormat(string &currency)
{
   int dp;

   dp = currency.find('.'); // Find decimal point
   if (dp > 3)              // Insert commas
   {
      for (int x = dp - 3; x > 0; x -= 3)
         currency.insert(x, ","); // Insert dollar sign
   }
   currency.insert(0, "$"); // Insert dollar sign
}
```

# Program Output with Example Input Shown in Bold

Enter a dollar amount in the form nnnnn.nn: 1084567.89 [Enter]
Here is the amount formatted:
$1,084,567.89