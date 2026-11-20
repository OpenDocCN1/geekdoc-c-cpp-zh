
right side (HandlerClass::Fun1) from the list for the handler, and create a new object pointing to the functions that remain.

> NOTE The invocation list for a delegate must contain at least one function pointer. If you remove all the function pointers using the subtraction operator, then the result will be nullptr.

When you use the delegate constructor that has two parameters, the first argument is a reference to an object on the CLR heap, and the second object is the address of an instance function for that object’s type. Thus, this constructor creates a delegate that contains a pointer to the instance function specified by the second argument for the object specified by the first argument. Here’s how you can create such a delegate:

```
HandlerClass^ obj = gcnew HandlerClass;
Handler^ handler2 = gcnew Handler(obj, &HandlerClass::Fun3);
```

The first statement creates an object of type HandlerClass, and the second statement creates a delegate of type Handler pointing to the Fun3() function for the HandlerClass object obj.

The delegate expects an argument of type int, so you can invoke it with the statement:

```
handler2(70);
```

This results in Fun3() for obj being called with an argument value of 70, so the output is:

```
Function3 called with value 71
```

The value stored in the value field for obj is 1 because you create the object using the default constructor. The statement in the body of Fun3() adds the value field to the function argument — hence the 71 in the output.

Because they are both of the same type, you could combine the invocation list for handler with the list for the handler2 delegate:

```
Handler^ handler = gcnew Handler(HandlerClass::Fun1); // Delegate object
handler += gcnew Handler(HandlerClass::Fun2);
```

```
HandlerClass^ obj = gcnew HandlerClass;
Handler^ handler2 = gcnew Handler(obj, &HandlerClass::Fun3);
handler += handler2;
```

Here, you recreate handler to reference a delegate that contains pointers to the static functions plus the Fun3() instance function for obj. You can now invoke the delegate with the statement:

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

## TRY IT OUT Creating and Calling Delegates

Here's a potpourri of what you have seen so far about delegates:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_657_0.png)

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
    }

protected:
    int value;
};

public delegate void Handler(int value);    // Delegate declaration

int main(array<System::String ^> ^args)
{

Handler^ handler = gcnew Handler(HandlerClass::Fun1); // Delegate object
Console::WriteLine(L"Delegate with one pointer to a static function:*");
handler->Invoke(90);

handler += gcnew Handler(HandlerClass::Fun2);
Console::WriteLine(L"\nDelegate with two pointers to static functions:*");
handler->Invoke(80);

HandlerClass^ obj = gcnew HandlerClass;
Handler^ handler2 = gcnew Handler(obj, &HandlerClass::Fun3);
handler += handler2;
Console::WriteLine(L"\nDelegate with three pointers to functions:*");
handler(70);

Console::WriteLine(L"\nShortening the invocation list...*");
handler -= gcnew Handler(HandlerClass::Fun1);
Console::WriteLine(L"\nDelegate with pointers to one static and one instance function:*");
handler(60);

return 0;
}
```

This example produces the following output:

```
Delegate with one pointer to a static function:
Function1 called with value 90

Delegate with two pointers to static functions:
Function1 called with value 80
Function2 called with value 80

Delegate with three pointers to functions:
Function1 called with value 70
Function2 called with value 70
Function3 called with value 71

Shortening the invocation list...

Delegate with pointers to one static and one instance function:
Function2 called with value 60
Function3 called with value 61
```

## How It Works

You saw all the operations that appear in main() in the previous section. You invoke a delegate using the Invoke() function explicitly, and by just using the delegate handle followed by its argument list. You can see from the output that everything works as it should.

Although the example shows a delegate that can contain pointers to functions with a single argument, a delegate can point to functions with as many arguments as you want. For example, you could declare a delegate type like this:

```
delegate void MyHandler(double x, String^ description);
```

This statement declares the MyHandler delegate type that can only point to functions with a void return type and two parameters, the first of type double and the second of type String^.

## Unbound Delegates

The delegates you have seen up to now have been examples of bound delegates. They are called bound delegates because they each have a fixed set of functions in their invocation list. You can also create unbound delegates; an unbound delegate points to an instance function with a given parameter list and return type for a given type of object. Thus, the same delegate can invoke the instance function for any object of the specified type. Here's an example of declaring an unbound delegate:

```
public delegate void UBHandler(ThisClass^, int value);
```

The first argument specifies the type of the this pointer for which a delegate of type UBHandler can call an instance function; the function must have a single parameter of type int and a return type of void. Thus, a delegate of type UBHandler can only call a function for an object of type ThisClass, but for any object of that type. This may sound a bit restrictive but turns out to be quite useful; you could use the delegate to call a function for each element of type ThisClass^ in an array, for example.

You can create an unbound delegate of type UBHandler like this:

```
UBHandler^ ubh = gcnew UBHandler(ThisClass::Sum);
```

The argument to the constructor is the address of a function in the ThisClass class that has the required parameter list and return type.

Here's a definition for ThisClass:

```
public ref class ThisClass
{
public:
    void Sum(int n)
    {
        Console::WriteLine(L"Sum result = {0}", value + n); }
    void Product(int n)
    {
        Console::WriteLine(L"Product result = {0}", value*n); }
    ThisClass(double v) : value(v) {}

private:
    double value;
};
```

The Sum() function is a public instance member of the ThisClass class, so invoking the ubh delegate can call the Sum() function for any given object of this class type.

When you call an unbound delegate, the first argument is the object for which the functions in the invocation list are to be called, and the subsequent arguments are the arguments to those functions. Here's how you might call the ubh delegate:

```
ThisClass^ obj = gcnew ThisClass(99.0);
ubh(obj, 5);
```

The first argument is a handle to a ThisClass object that you created on the CLR heap by passing the value 99.0 to the class constructor. The second argument to the ubh call is 5, so it results in the Sum() function being called with an argument of 5 for the object referenced by obj.

You can combine unbound delegates using the + operator to create a delegate that calls multiple functions. Of course, all the functions must be compatible with the delegate, so for ubh, they must be instance functions in the ThisClass class that have one parameter of type int and a void return type. Here's an example:

```
ubh += gcnew UBHandler(&ThisClass::Product);
```

Invoking the new delegate referenced by ubh calls both the Sum() and Product() functions for an object of type ThisClass. Let's see it in action.

## TRY IT OUT Using an Unbound Delegate

This example uses the code fragments from the previous section to demonstrate the operation of an unbound delegate:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_660_0.png)

// Ex9_18.cpp : main project file.
// Using an unbound delegate

#include "stdafx.h"

using namespace System;

public ref class ThisClass
{
public:
    void Sum(int n)
    { Console::WriteLine(L"Sum result = {0} ", value+n); }

    void Product(int n)
    { Console::WriteLine(L"product result = {0} ", value*n); }

    ThisClass(double v) : value(v) {}

private:
    double value;
};
