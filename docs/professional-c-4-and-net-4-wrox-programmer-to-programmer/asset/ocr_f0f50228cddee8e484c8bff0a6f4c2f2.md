If you want to declare more than one pointer, you can place multiple fixed statements before the same code block:

```
```csharp
Class1 myObject = new MyClass();
fixed (long* pX = &(myObject.X))
fixed (float* pF = &(myObject.F))
{
    // do something
}
```
```

You can nest entire fixed blocks if you want to fix several pointers for different periods:

```
```csharp
MyClass myObject = new MyClass();
fixed (long* pX = &(myObject.X))
{
    // do something with pX
    fixed (float* pF = &(myObject.F))
    {
        // do something else with pF
    }
}
```
```

You can also initialize several variables within the same fixed block, if they are of the same type:

```
```csharp
MyClass myObject1 = new MyClass();
MyClass myObject2 = new MyClass();
fixed (long* pX1 = &(myObject1.X), pX2 = &(myObject2.X))
{
    // etc.
}
```
```

In all these cases, it is immaterial whether the various pointers you are declaring point to fields in the same or different objects or to static fields not associated with any class instance.

# Pointer Example: PointerPlayground

This section presents an example that uses pointers. The following code is an example named PointerPlayground. It does some simple pointer manipulation and displays the results, allowing you to see what is happening in memory and where variables are stored:

```
```csharp
using System;

namespace PointerPlayground
{
    class MainEntryPoint
    {
        static unsafe void Main()
        {
            int x=0;
            short y = 1;
            Byte y2 = 4;
            double x2 = 5;
            int* px = &x;
            short* py = &y;
            double* pz = x2;

            Console.WriteLine(
                "Address of x is 0x{0:X}, size is {1}, value is {2}",
                (uint)&x, sizeof(int), x);
            Console.WriteLine(
                "Address of y is 0x{0:X}, size is {1}, value is {2}",
                (uint)&y, sizeof(short), y);
            Console.WriteLine(
                "Address of y2 is 0x{0:X}, size is {1}, value is {2}",
```
```