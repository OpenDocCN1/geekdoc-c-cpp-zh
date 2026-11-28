
## CHAPTER 11 More About Classes and Object-Oriented Programming

### TOPICS
- 11.1 The this Pointer and Constant Member Functions
- 11.2 Member Functions
- 11.3 Static Members
- 11.4 Friends of Classes
- 11.5 Memberwise Assignment
- 11.6 Copy Constructors
- 11.7 Operator Overloading
- 11.8 Type Conversion Operators
- 11.8 Convert Constructors
- 11.9 Aggregation and Composition
- 11.10 Inheritance
- 11.11 Protected Members and Class Access
- 11.12 Constructors, Destructors, and Inheritance
- 11.13 Overriding Base Class Functions
- 11.14 Tying It All Together: Putting Data on the World Wide Web

### 11.1 The this Pointer and Constant Member Functions

**CONCEPT:** By default, the compiler provides each member function of a class with an implicit parameter that points to the object through which the member function is called. The implicit parameter is called `this`. A constant member function is one that does not modify the object through which it is called.

### The this Pointer

Consider the class

```cpp
class Example
{
    int x;
    public:
    Example(int a){ x = a;}
    void setValue(int);
    int getValue();
};
```

with the member function

```cpp
int Example::getValue()
{
    return x;
}
```

that simply returns the value in an object of the class. As an example, the getValue function might be invoked in a program such as

```cpp
int main()
{
    Example ob1(10), ob2(20);
    cout << ob1.getValue() << " " << ob2.getValue();
    return 0;
}
```

in which case the program would print out the values 10 20.

You learned in an earlier chapter that the different objects of a structure or class type are called instances of that class, and that each instance of a class has its own copy of the data members listed in the class. These data members, called instance members because they belong to instances of the class, can have different values in different objects. Thus in the preceding example, the instance member x in the ob1 object has a value of 10 while x in ob2 has a value of 20.

Now consider again the code for the member function

```cpp
int Example::getValue()
{
    return x;
}
```

This function is supposed to return the x member of some object of the Example class, but how does it know which object to use? What happens is that by default, the compiler provides each member function of every class with an implicit parameter that is a pointer to an object of the class. Thus for example, the getValue function is equipped with a single parameter of type pointer to Example. Similarly, the member function

```cpp
void Example::setValue(int a)
{
    x = a;
}
```

although written by the programmer to take a single parameter of type int, in reality has two parameters: a pointer to an object of the class Example, and the int a specified by the programmer. In all cases, the actual parameter for the implicit object parameter is the address of the object through which the member function is being called. Thus in the call

```cpp
ob1.getValue()
```

the implicit parameter passed to getValue is the address of ob1, whereas in the call

```cpp
ob2.setValue(78)
```

the implicit parameter passed to setValue is &ob2.

The implicit pointer passed by the compiler to a member function can be accessed by code inside that function by using the reserved keyword this. So for example, a member function of the Example class could access the object through which it is called by using the expression *this and it could also access any of the members of that object through the same pointer. Program 11-1 illustrates these concepts. It modifies the Example class to include a member function that uses the this pointer to print the address of the object through which it is called as well as the value of the instance member x in the same object.

### Program 11-1

```cpp
Contents of ThisExample.h
1 class Example
2 {
3 int x;
4 public:
5 Example(int a) { x = a; }
6 void setValue(int);
7 void printAddressAndValue();
8 };
```

```cpp
Contents of ThisExample.cpp
1 #include "ThisExample.h"
2 #include <iostream>
3 using namespace std;
4
5 //***************************************************************
6 // Set value of object. *
7 //***************************************************************
8 void Example::setValue(int a)
9 {
10 x = a;
11 }
12 //***************************************************************
13 // Print address and value. *
14 //***************************************************************
15 void Example::printAddressAndValue()
16 {
17 cout << "The object at address " << this << " has "
18 << "value " << (*this).x << endl;
19 }
```

```cpp
Contents of main program, pr11-1.cpp
1 // This program illustrates the this pointer.
2 #include <iostream>
3 #include "ThisExample.h"
4 using namespace std;
5
6 int main()
7 {
8 Example ob1(10), ob2(20);

// Print the addresses of the two objects
cout << "Addresses of objects are " << ob1
     << " and " << ob2 << endl;

// Print the addresses and values from within
// the member function
ob1.printAddressAndValue();
ob2.printAddressAndValue();

return 0;
}
```

### Program Output

Addresses of objects are 0x241ff5c and 0x241fff58
The object at address 0x241ff5c has value 10
The object at address 0x241ff58 has value 20

As an example of a common use of the this pointer, consider the member function

```cpp
void Example::setValue(int a)
{
    x = a;
}
```

It is natural to name the parameter to be used to set the value of the member x using an identifier that makes its connection to x explicit, perhaps xValue or even x itself. However, a formal parameter of a member function with the same identifier as a member of the class will hide the class member, making it inaccessible inside the function. The this pointer can be used to qualify the name of the class member and make it visible again. Here is the setValue member function rewritten in this manner:

```cpp
void Example::setValue(int x)
{
    this->x = x;
}
```

Recall from Chapter 10 that the notation this->x is equivalent to (*this).x.

### Constant Member Functions

A parameter that is passed to a function by reference or through a pointer may be modified by that function. The const keyword is used with a parameter to prevent the called function from modifying it. For example, a function declared as

```cpp
void fun(const string *str);
```

takes a pointer to a string object as a parameter, but will not be able to modify the object. There is a similar mechanism that can be used to protect the implicit parameter *this from being modified by a member function. When placed right after the parameter list in the definition of a member function, the const keyword serves as an indication to the compiler that the member function should not be allowed to modify its object. If the member function is defined outside the class, both the in-class declaration and the definition must have the const. Here is an example

```cpp
class ConstExample
{
   int x;
public:
   ConstExample(int a){ x = a;}
   void setValue(int);
   int getValue() const;
};
```

The definition of the getValue function would be

```cpp
int ConstExample::getValue() const
{
   return x;
}
```

A function with a constant parameter x cannot turn around and pass x as a non-constant parameter to another function. In other words, a function that promises not to modify x may not pass x to another function unless that second function also promises not to modify x. This can sometimes occur in ways that are not obvious. The following program uses a function with a constant parameter to print the first element of an array. It does not use a function with a constant parameter to print the first element of an array. It does not compile because it is not consistent in its use of const.

```cpp
#include <iostream>
using namespace std;

class K
{
public:
   void output() // Missing const!
   {
      cout << "Output of a K object " << endl;
   }
};

void outputFirst(const K arr[])
{
   arr[0].output();
}

int main(int argc, char** argv)
{
   K arr[] = { K() };
   outputFirst(arr);
   return 0;
}
```

The program does not compile because the compiler cannot guarantee that an element of the const array will not be modified when passed as the implicit this parameter to the output member function:

```cpp
arr[0].output();
```
