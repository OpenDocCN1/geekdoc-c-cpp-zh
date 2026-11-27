```
// This program demonstrates the IntRange class.
#include <iostream>
#include "IntRange.h"
using namespace std;

int main()
{
   int userValue;

   IntRange range(5, 10);

   cout << "Enter a value in the range 5 - 10: ";
   try
   {
      userValue = range.getInput();
      cout << "You entered " << userValue << endl;
   }
   catch (IntRange::outOfRange)
   {
      cout << "That value is too low.\n";
   }
   catch (IntRange::outOfRange)
   {
      cout << "That value is too high.\n";
   }
   cout << "End of the program.\n";
   return 0;
}
```

Program Output with Example Input Shown in Bold
Enter a value in the range 5 - 10: [Enter]
That value is too low.
End of the program.

# Extracting Information from the Exception Class Objects

Sometimes we might want an exception to pass information back to the exception handler. For example, suppose we would like the InRange class not only to signal when an invalid value has been entered, but also to pass back this information. This can be accomplished by giving the exception class members in which information can be stored.

InRange3, our next modification of the InRange class, adds such a capability. Program 16-13 shows this version of OutOfRangeLow. However, it has a member variable and a