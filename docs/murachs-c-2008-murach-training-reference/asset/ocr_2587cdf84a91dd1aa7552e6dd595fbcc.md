# Code that compares the efficiency of a managed and an unmanaged loop

```
// ManagedVersusUnmanagedCode.cpp

#include <math.h>
#using <system.dll>
using namespace System;

double managedLoop();
double unmanagedLoop();

void main()
{
    double start;
    double end;
    double result;

    start = Environment::TickCount;
    result = managedLoop();
    end = Environment::TickCount;
    Console::WriteLine("managedLoop(): {0} seconds, result = {1:f6}",
        (end-start)/1000.0, result);

    start = Environment::TickCount;
    result = unmanagedLoop();
    end = Environment::TickCount;
    Console::WriteLine("unmanagedLoop(): {0} seconds, result = {1:f6}",
        (end-start)/1000.0, result);
}

double managedLoop()
{
    double total = 0;
    for (long long loop = 0; loop < 1000000; loop++)
    {
        total = total + sqrt(1e-12);
    }
    return total;
}

#pragma unmanaged
double unmanagedLoop()
{
    double total = 0;
    for (long long loop = 0; loop < 1000000; loop++)
    {
        total = total + sqrt(1e-12);
    }
    return total;
}
```

# The output

managedLoop():  0.062 seconds, result = 1.000000
unmanagedLoop():  0.031 seconds, result = 1.000000

# Description

+   You can use the #pragma unmanaged directive to cause the code in a function to be compiled to native code, which executes more quickly than MSIL code.