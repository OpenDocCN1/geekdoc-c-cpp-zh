2. The STL includes a class named exception that is the parent class for any exception thrown by an STL function. Modify the following code snippet from Display 16.2 to throw and handle an exception using this exception class.

```
#include <iostream>
#include <exception>// including the STL exception class
using namespace std;

int main()
{
    int donuts, milk;
    double dpg;

    try
    {
        cout << "Enter amount of donuts then milk:\n";
        cin >> donuts;
        cin >> milk;

        if (milk == 0)
            throw(donuts);

        dpg = donuts/static_cast<double>(milk);
        cout << "You have " << dpg << " donuts for each glass"
        of milk.\n";
    }
    catch(exception & e)
    {
        cout << "Exception caught: " <<e.what() << endl;
        cout << " No Milk!\n"<<endl;
    }
    return 0;
}
```

# PROGRAMMING PROJECTS

Programming Projects require more problem-solving than Practice Programs and can usually be solved many different ways.

+   1. Write a program that converts 24-hour time to 12-hour time. The following is a sample dialogue:
+   Enter time in 24-hour notation:
+   13:07
+   That is the same as
+   1:07 PM
+   Again? (y/n)
+   y