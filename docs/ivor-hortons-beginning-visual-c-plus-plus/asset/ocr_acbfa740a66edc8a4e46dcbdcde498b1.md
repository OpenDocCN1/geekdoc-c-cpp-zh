on the heap using the gcnew operator, in which case, the variable that you use to access the value class object must be a handle. For example:

```
```cpp
double pi(3.142);    // pi is stored on the stack
int* lucky(gcnew int(7)); // lucky is a handle and 7 is stored on the heap
double^ two(2.0);    // two is a handle, and 2.0 is stored on the heap
```
```

You can use any of these variables in an arithmetic expression but you must use the * operator to dereference the handle to access the value. For example:

```
```cpp
Console::WriteLine(L"2pi = {0}", *two*pi);
```
```

Note that you could write the product as pi**two and get the right result, but it is better to use parentheses in such instances and write pi*(*two), as this makes the code clearer.

# # Defining Value Class Types

I won't discuss value struct types separately from value class types as the only difference is that the members of a value struct type are public by default, whereas value class members are private by default. A value class is intended to be a relatively simple class type that provides the possibility for you to define new primitive types that can be used in a similar way to the fundamental types; however, you won't be in a position to do this fully until you learn about a topic called operator overloading in the next chapter. A variable of a value class type is created on the stack and stores the value directly, but as you have already seen, you can also use a tracking handle to reference a value class type stored on the CLR heap.

Take example of a simple value class definition:

```
```cpp
// Class representing a height
value class Height
{
private:
    // Records the height in feet and inches
    int feet;
    int inches;

public:
    // Create a height from inches value
    Height(int ins)
    {
        feet = ins/12;
        inches = ins%12;
    }

    // Create a height from feet and inches
    Height(int ft, int ins) : feet(ft), inches(ins) ()
};
```
```

This defines a value class type with the name Height. It has two private fields that are both of type int that record a height in feet and inches. The class has two constructors — one to create a Height