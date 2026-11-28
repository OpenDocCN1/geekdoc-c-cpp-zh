
```cpp
35   for (int index = 0; index < arraySize; index++)
36   {
37       aPtr[index] = obj.aPtr[index];
38   }
39 }
40
41 //***************************************************************
42 // Constructor.
43 //***************************************************************
44 NumberArray::NumberArray(int size1, double value)
45 {
46     cout << "Regular constructor running\n";
47     arraySize = size1;
48     aPtr = new double[arraySize];
49     setValue(value);
50 }
51
52 //***************************************************************
53 // Default Constructor.
54 //***************************************************************
55 NumberArray::NumberArray()
56 {
57     cout << "Default constructor running\n";
58     arraySize = 2;
59     aPtr = new double[arraySize];
60     setValue(0.0);
61 }
62
63 //***************************************************************
64 // Sets the value stored in all entries of the array. *
65 //***************************************************************
66 void NumberArray::setValue(double value)
67 {
68     for (int index = 0; index < arraySize; index++)
69     {
70         aPtr[index] = value;
71     }
72 }
73
74 //***************************************************************
75 // Print out all entries in the array. *
76 //***************************************************************
77 void NumberArray::print() const
78 {
79     for (int index = 0; index < arraySize; index++)
80     {
81         cout << aPtr[index] << " ";
82     }
83 }
84
85 //***************************************************************
86 // Destructor.
87 //***************************************************************
88 NumberArray::~NumberArray()
89 {
90     cout << "Destructor running\n";
if (arraySize > 0)
{
    delete[] aPtr;
}
//**********************************************************************
// Move assignment operator. *
//**********************************************************************
NumberArray& NumberArray::operator=(NumberArray&& right)
{
    cout << "Move assignment is running\n"; // Trace
    if (this != &right)
    {
        swap(arraySize, right.arraySize);
        swap(aPtr, right.aPtr);
    }
    return *this;
}
//**********************************************************************
// Move constructor. *
//**********************************************************************
NumberArray::NumberArray(NumberArray && temp)
{
    // "Steal" the resource from the temp object
    this->arraySize = temp.arraySize;
    this->aPtr = temp.aPtr;
    // Put the temp object in a safe state
    // for its destructor to run
    temp.arraySize = 0;
    temp.aPtr = nullptr;
}
}
```

### Program 11-15

```cpp
// This program demonstrates move constructor
// the move assignment operator.
#include <iostream>
#include "overload3.h"
using namespace std;
NumberArray makeArray(); //Prototype
int main()
{
    NumberArray first;
    first = makeArray();
    NumberArray second = makeArray();
    cout << endl << "The object's data is ";
    first.print();
    cout << endl;

    return 0;
}

//******************************************************************
// Creates a local object and returns it by value. *
//******************************************************************
NumberArray makeArray()
{
NumberArray nArr(5, 10.5);
return nArr;
}
```

(1)Default constructor running
(2)Regular constructor running
(3)Destructor running
(4)Move assignment is running
(4)Destructor running
(5)Regular constructor running
(6)Destructor running
(7)The object's data is 10.5 10.5 10.5 10.5 10.5
(8)Destructor running
(9)Destructor running

By examining line (4) of the program output, you can see that the move assignment is called when the source of the assignment is a temporary object, at line 12 of the program listing. Line 13 of the program uses a temporary object to initialize a NumberArray object and so should have resulted in a call to the move constructor. However, there is no sign of this in the program output. This is because compilers sometimes use optimization techniques to avoid calls to copy or move constructors.

### When Does the Compiler Use Move Operations?

Like the copy constructor and assignment operator, move operations are called by the compiler when appropriate. Specifically, the compiler uses a move operation when

- 1. a function returns a result by value, or
- 2. an object is being assigned to and the right-hand side is a temporary object, or
- 3. an object is being initialized from a temporary object.

Although most move operations are used to transfer a resource from a temporary object, this is not always the case. An example of this is the unique_ptr class discussed in Chapter 10: One unique_ptr may need to transfer its managed object to another unique_ptr object. If the source is not a temporary object, the compiler cannot tell on its own that it should use a move. In such cases, the std::move() library function can be used. The effect of this function is to make its argument look like an rvalue and allow it to be moved from. You can see an example of the use of move() in Chapter 10.

### Default Operations

The class copy operations, move operations, and destructor are related in the sense that they are all concerned with the proper management and disposal of resources. Writing all of these operations for each class can be tedious, so the compiler tries to help out by generating default implementations for them. For a class MyClass, the compiler can generate

- a default constructor MyClass()
- a copy constructor MyClass(const MyClass &)
- a copy assignment operator MyClass & operator=(const MyClass &)
- a move constructor MyClass(MyClass &&)
- a destructor ~MyClass()

Two rules govern the default generation of these operations:

- 1. If you declare any constructor, the compiler will assume that objects of your class require special initialization and will not provide a default constructor.
- 2. If you provide a nondefault implementation of any of these operations, the compiler will not generate implementations for any of them. This means, for example, that if you define a copy constructor for your class, then you should also define copy assignment, both move operations, and a destructor. Similarly, if you define a destructor for your class, then you should also define all copy and move operations.

> NOTE: Rule 2 is not completely enforced by current compilers, which generate default copy constructors and copy assignments even if a destructor has been defined. A future standard of C++ will completely enforce this rule.

## 11.8 Function Objects and Lambda Expressions

CONCEPT: A function object is an object of a class that overloads the function call operator. Function objects behave just like functions and can be passed as parameters to other functions. A lambda expression is a convenient way of creating a function object.

An instance of a class that overloads the function call operator () is called a function object, or sometimes, a functor. A function object can be called just as if it were a function. As a simple example, let us create a function object which, when called with two integer parameters, returns the sum of those integers. What we want is a function object that behaves just like the function

```cpp
int sum(int a, int b)
{
    return a + b;
}
```

We begin by writing a class that overloads the function call operator ().

```cpp
class SumFunction
{
public:
    int operator() (int a, int b)
    {
        return a + b;
    }
};
```

Notice that overloading the function call operator is very similar to overloading the array subscript operator [], the main difference being that the function call operator can take any number of arguments. The following code illustrates how to create SumFunctor function objects and call them to print sums of pairs of numbers.

```cpp
SumFunctor summer1;
SumFunctor summer2;
SumFunctor summer3 = SumFunctor();

cout << summer1(1, 2) << " " << summer2(3, 4) << " "
     << summer3(10, 5) << endl;
```

This code will print the numbers 3, 7, and 15.

In the above example, we assigned the identifiers summer1, summer2, and summer3 to the created function objects, and then we used these names to call the function objects. But function objects can be called at the point of their creation, without ever being given a name. For example, the following code creates a SumFunctor function object, calls it with arguments 12 and 5, and prints the result without ever giving the function object a name.

```cpp
cout << SumFunctor()(12, 5) << endl;
```

Objects that are created and used without being given a name are said to be anonymous.

### Predicates

A predicate is a function that returns a Boolean value, and a unary predicate is one that takes a single argument. You use a unary predicate to determine whether a given object has a certain characteristic. For example, you can use the following class to create function objects that are unary predicates capable of determining whether an integer is even.

```cpp
class IsEven
{
public:
    bool operator()(int x)
    {
        return x % 2 == 0;
    }
};
```

The following code shows how to use a predicate function object created from this class.

```cpp
int number;
cout << "Enter an integer: ";
cin >> number;
if (IsEven()(number))
{
    cout << "Even";
}
else
{
    cout << "Odd";
}
```

A binary predicate is a predicate that takes two parameters. You use a binary predicate to determine whether two objects are related in some way. For example, you can use the following class to create a predicate that determines whether one integer is less than another.
