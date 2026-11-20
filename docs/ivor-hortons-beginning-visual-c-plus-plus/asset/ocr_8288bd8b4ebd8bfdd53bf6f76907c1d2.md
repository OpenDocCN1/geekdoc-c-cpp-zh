# TRY IT OUT A Variable Number of Function Arguments

Here's the code for this CLR project.

```
// Ex5_16.cpp: main project file.
// Passing a variable number of arguments to a function
#include "stdafx.h"

using namespace System;

double sum(... array<double>^ args)
{
    double sum(0.0);
    for each(double arg in args)
        sum += arg;
    return sum;
}

int main(array<System::String ^> ^args)
{
    Console::WriteLine(sum(2.0, 4.0, 6.0, 8.0, 10.0, 12.0));
    Console::WriteLine(sum(1.1, 2.2, 3.3, 4.4, 5.5, 6.6, 7.7, 8.8, 9.9));
    return 0;
}
```

code snippet Ex5_16.cpp

This example produces the following output:

```
42
49.5
```

# How It Works

The sum() function here has been implemented to accept arguments of type double. The ellipsis preceding the array parameter tells the compiler to expect an arbitrary number of arguments, and the argument values should be stored in an array of elements of type double. Of course, without the ellipsis, the function would expect just one argument when it was called that was a tracking handle for an array.

Compared with the native version in Ex5_11, the definition of the sum() function is remarkably simple. All the problems associated with the type and the number of arguments have disappeared in the C++/CLI version. The sum is accumulated in a simple for each loop that iterates over all the elements in the array.

# Arguments to main()

You can see from the previous example that there is only one parameter to the main() function in a C++/CLI program, and it is an array of elements of type String^. Accessing and processing