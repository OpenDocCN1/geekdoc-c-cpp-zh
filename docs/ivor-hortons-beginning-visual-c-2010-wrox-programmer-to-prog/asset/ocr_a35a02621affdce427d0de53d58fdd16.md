this example sets all the elements of the `samples` array to 0.0. If you apply the `Clear()` function to an array of tracking handles such as `String^`, the elements are set to `nullptr` and if you apply it to an array of `bool` elements they are set to `false`.

It's time to let a CLR array loose in an example.

# TRY IT OUT Using a CLR Array

In this example, you generate an array containing random values and then find the maximum value. Here's the code:

![](bbox=[0.03, 0.29, 0.1, 0.35])

```
// Ex4_13.cpp : main project file.
// Using a CLR array
#include "stdafx.h"

using namespace System;

int main(array<System::String ^> ^args)
{
    array<double>^ samples = gcnew array<double>(50);

    // Generate random element values
    Random^ generator = gcnew Random;
    for(int i = 0; i < samples->Length; i++)
        samples[i] = 100.0*generator->NextDouble();

    // Output the samples
    Console::WriteLine(L"The array contains the following values:");
    for(int i = 0; i < samples->Length; i++)
    {
        Console::Write(L"{0,10:F2}", samples[i]);
        if((i+1)%5 == 0)
            Console::WriteLine();
    }
    }

    // Find the maximum value
    double max = 0.0;
    for each(double sample in samples)
        if(max < sample)
            max = sample;

    Console::WriteLine(L"The maximum value in the array is {0:F2}", max);
    return 0;
}
```

Typical output from this example looks like this:

```
The array contains the following values:
   30.38   73.93   29.82   93.00   78.14
   89.53   75.87    5.98   45.29   89.83
```