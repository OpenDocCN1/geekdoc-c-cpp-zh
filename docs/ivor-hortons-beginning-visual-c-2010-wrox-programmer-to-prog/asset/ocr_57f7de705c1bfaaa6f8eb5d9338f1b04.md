functions plus the Fun3() instance function for obj. You can now invoke the delegate with the statement:

```
handler(50);
```

This results in the following output:

```
Function1 called with value 50
Function2 called with value 50
Function3 called with value 51
```

As you see, invoking the delegate calls the two static functions plus the Fun3() member of obj, so you can combine static and non-static functions with a single invocation list for a delegate. Let's put some of the fragments together in an example to make sure it really does work.

# TRY IT OUT Creating and Calling Delegates

Here's a potpourri of what you have seen so far about delegates:

![](bbox=[0.04, 0.43, 0.08, 0.48])

```
// Ex9_17.cpp: main project file.
// Creating and calling delegates
#include "stdafx.h"

using namespace System;

public ref class HandlerClass
{
public:
    static void Fun1(int m)
    {
        Console::WriteLine(L"Function1 called with value {0}", m);
    }

    static void Fun2(int m)
    {
        Console::WriteLine(L"Function2 called with value {0}", m);
    }

    void Fun3(int m)
    {
        Console::WriteLine(L"Function3 called with value {0}", m+value);
    }

    void Fun4(int m)
    {
        Console::WriteLine(L"Function4 called with value {0}", m+value);
    }

    HandlerClass():value(1){}

    HandlerClass(int m):value(m)
    {
    protected:
        int value;
    };

public delegate void Handler(int value);    // Delegate declaration

int main(array<System::String ^> ^args)
{

```