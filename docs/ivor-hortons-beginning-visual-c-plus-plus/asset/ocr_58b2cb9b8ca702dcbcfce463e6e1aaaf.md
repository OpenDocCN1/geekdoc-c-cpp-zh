Although the example shows a delegate that can contain pointers to functions with a single argument, a delegate can point to functions with as many arguments as you want. For example, you could declare a delegate type like this:

```
delegate void MyHandler(double x, String^ description);
```

This statement declares the MyHandler delegate type that can only point to functions with a void return type and two parameters, the first of type double and the second of type String^.

# Unbound Delegates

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
        Console::WriteLine(L"Sum result = {0}", value + n);
    }

    void Product(int n)
    {
        Console::WriteLine(L"Product result = {0}", value*n);
    }

    ThisClass(double v) : value(v) {}

private:
    double value;
};
```