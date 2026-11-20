# Generic Methods

While most developers will usually use the existing generic types within the base class libraries, it is certainly possible to build your own generic members and custom generic types. The main objective of this example is to build a swap method that can operate on any possible data type (value-based or reference-based) using a single type parameter. Due to the nature of swapping algorithms, the incoming parameters will be sent by reference via ref keyword:

```
using System;
using System.Collections.Generic;
namespace GenericApp
{
    class Program
    {
        //Generic method
        static void Swap<T>(ref T a, ref T b)
        {
            T temp;
            temp = a;
            a = b;
            b = temp;
        }
        static void Main(string[] args)
        {
            // Swap of two integers.
            int a = 40, b = 60;
            Console.WriteLine("Before swap:
{0}, {1}", a, b);
            Swap<int>(ref a, ref b);
            Console.WriteLine("After
swap: {0}, {1}", a, b);
```