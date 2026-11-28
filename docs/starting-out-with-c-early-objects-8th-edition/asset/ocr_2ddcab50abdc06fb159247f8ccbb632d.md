# 6.26 What is the output of the following program?

```
#include <iostream>
using namespace std;
int manip(int);
int manip(int, int);
int manip(int, double);

int main()
{
    int x = 2, y= 4, z;
    double a = 3.1;

    z = manip(x) + manip(x, y) + manip(y, a);
    cout << z << endl;
    return 0;
}

int manip(int val)
{
    return val + val * 2;
}

int manip(int vall, int val2)
{
    return (vall + val2) * 2;
}

int manip(int vall, double val2)
{
    return vall * static_cast<int>(val2);
}
```

# 6.16 Stubs and Drivers

Stubs and drivers are very helpful tools for testing and debugging programs that use functions. They allow you to test the individual functions in a program, in isolation from the parts of the program that call the functions.

A stub is a dummy function that is called instead of the actual function it represents. It usually displays a test message acknowledging that it was called, and nothing more. For example, if a stub were used for the showFees function in Program 6-14 (the modular health club membership program), it might look like this:

```
// Stub for the showFees function
void showFees(string memberType, double rate, int months)
{
    cout << "The function showFees was called with arguments:\n"
         << "Member type: " << memberType << endl
         << "rate: " << rate << endl
         << "months: " << months << endl;
}
```