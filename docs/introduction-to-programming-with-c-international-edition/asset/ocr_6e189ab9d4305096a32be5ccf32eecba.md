to the function, which is fine. However, the reference of variable y is passed to the function, which is wrong, since y and n are of different types.

```
#include <iostream>
using namespace std;

void increment(double& n)
{
    n++;
}

int main()
{
    double x = 1;
    int y = 1;

    increment(x);
    increment(y); // Cannot invoke increment(y) with an int argument

    cout << "x is " << x << endl;
    cout << "y is " << y << endl;

    return 0;
}
```

require variable When you pass an argument by reference, the argument must be a variable. When you pass an argument by value, the argument can be a literal, a variable, an expression, or even the return value of another function.

# 6.22 What is pass-by-value? What is pass-by-reference? Show the result of the following programs:

```
#include <iostream>
using namespace std;

void maxValue(int value1, int value2, int max)
{
    if (value1 > value2)
        max = value1;
    else
        max = value2;
}

int main()
{
    int max = 0;
    maxValue(1, 2, max);
    cout << "max is " << max << endl;

    return 0;
}
```

```
#include <iostream>
using namespace std;

void maxValue(int value1, int value2, int& max)
{
    if (value1 > value2)
        max = value1;
    else
        max = value2;
}

int main()
{
    int max = 0;
    maxValue(1, 2, max);
    cout << "max is " << max << endl;

    return 0;
}
```