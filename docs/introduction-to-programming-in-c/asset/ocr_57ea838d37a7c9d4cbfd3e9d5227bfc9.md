An alternate example program for this design is shown below. We see that the mechanism of setting up and invoking the appropriate Area() method by delegation is exactly the same as in the previous example, although it is embedded in a different program context. Also, a method named getUserInputs() is added to all three classes and thereby is added to the interface. The purpose of this method is to acquire the user input values for the selected figure. If the user inputs a valid value or values as requested by the specific method, the execution continues. Otherwise, the execution is terminated.

```
```cpp
#include <iostream>
#include <cstdlib>
#include <cmath>
#include <cstdlib>
using namespace std;

class Figure { // setup Base class which is “interface” class
public:
    virtual double Area () = 0; // Define ADT
    virtual void getUserInputs () = 0;
    // no requirement for non-ADT’s in this class
};

class Rectangle : public Figure {
public:
    Rectangle ()
    { side_a = side_b = 0; }
    virtual void getUserInputs () { // Rectangle requires two inputs
        double a, b;
        cout << "Enter lengths of the two sides followed by <Enter>"
        << endl;
        cin >> a >> b;
        if (!cin.good () )
        {
            cout << "Program terminating" << endl;
            exit (0);
        }
        if (!cin.good () || ! (a > 0) || ! (b > 0))
        {
            cout << "Invalid input."
            << "Program terminating." << enu;
            exit(0);
        }
    }
}
```
```