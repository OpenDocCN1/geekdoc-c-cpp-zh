
```
protected:
    std::string mPassengerName;
    int     mNumberOfMiles;
    bool    mHasEliteSuperRewardsStatus;
};

*Code snippet from AirlineTicket/AirlineTicket.h*

The method that has the same name as the class with no return type is a constructor. It is automatically called when an object of the class is created. The method with a tilde (~) character followed by the class name is a destructor. It is automatically called when the object is destroyed.

> To follow the const-correctness principle, it’s always a good idea to declare member functions that do not change any data member of the object as being const. These member functions are also called “inspectors,” compared to “mutators” for non-const member functions.

The sample program that follows makes use of the class declared in the previous example. This example shows the creation of a stack-based AirlineTicket object as well as a heap-based object.

```
AirlineTicket myTicket; // Stack-based AirlineTicket
myTicket.setPassengerName("Sherman T. Socketwrench");
myTicket.setNumberOfMiles(700);
int cost = myTicket.calculatePriceInDollars();
cout << "This ticket will cost $" << cost << endl;

// heap-based AirlineTicket with smart pointer
shared_ptr<AirlineTicket> myTicket2(new AirlineTicket());
myTicket2->setPassengerName("Laudimore M. Hallidue");
myTicket2->setNumberOfMiles(2000);
myTicket2->setHasEliteSuperRewardsStatus(true);
int cost2 = myTicket2->calculatePriceInDollars();
cout << "This other ticket will cost $" << cost2 << endl;
// No need to delete myTicket2, happens automatically

// heap-based AirlineTicket without smart pointer
AirlineTicket* myTicket3 = new AirlineTicket();
... // Use ticket 3
delete myTicket3; // delete the heap object
```

*Code snippet from AirlineTicket/AirlineTicketTest.cpp*

The definitions of the AirlineTicket class methods are shown below.

```
AirlineTicket::AirlineTicket()
{
    // Initialize data members
    mHasEliteSuperRewardsStatus = false;
    mPassengerName = "Unknown Passenger";
    mNumberOfMiles = 0;
}
AirlineTicket::~AirlineTicket()
{
    // Nothing much to do in terms of cleanup
}
int AirlineTicket::calculatePriceInDollars() const
{
    if (getHasEliteSuperRewardsStatus()) {
        // Elite Super Rewards customers fly for free!
        return 0;
    }
    // The cost of the ticket is the number of miles times
    // 0.1. Real airlines probably have a more complicated formula!
    return static_cast<int>(getNumberOfMiles() * 0.1);
}
string AirlineTicket::getPassengerName() const
{
    return mPassengerName;
}
void AirlineTicket::setPassengerName(string inName)
{
    mPassengerName = inName;
}
// Other get and set methods omitted for brevity.
```
Code snippet from AirlineTicket\AirlineTicket.cpp

The preceding example exposes you to the general syntax for creating and using classes. Of course, there is much more to learn. Chapters 6 and 7 go into more depth about the specific C++ mechanisms for defining classes.

## THE STANDARD LIBRARY

C++ comes with a standard library, which contains a lot of useful classes that can easily be used in your code. The benefit of using classes from the standard library is that you don't need to reinvent certain classes and you don't need to waste time on implementing things that have already been implemented for you. Another benefit is that the classes available in the standard library are heavily tested and verified for correctness by thousands of users. The standard library classes are also tuned for high performance, so using them will most likely result in better performance compared to making your own implementation.

The amount of functionality available to you in the standard library is pretty big. Chapter 11 and later chapters provide more details about the standard library. When you start working with C++ it is a good idea to grasp immediately what the standard library can do for you. This is especially important if you are a C programmer. As a C programmer, you might try to solve problems in C++ the same way you would solve them in C. However, in C++ there is probably an easier and safer solution to the problem by using standard library classes.

You already saw some standard library classes earlier in this chapter; for example, the `std::string` and `std::cout` classes. Another example of functionality provided by the standard library is the concept containers, which will be used further in this chapter. Take the `std::vector`, as an example. The `vector` replaces the concept of C arrays with a much more flexible and safer mechanism. As a user, you need not worry about memory management, as the `vector` will automatically allocate enough memory to hold its elements. A `vector` is dynamic, meaning that elements can be added and removed at run time. To make it easy to loop over the contents of containers, the standard library provides a concept called _iterators_. Chapter 12 goes into more details regarding containers and iterators.

The following example demonstrates the basic functionality of the `std::vector` class and the concept of iterators.

![](img/54b594caaf7430c479dc1b5dd490a4e6_67_0.png)

```
#include <string>
#include <vector>
#include <iostream>
using namespace std;

int main()
{
    // Create a vector of strings, using C++11 uniform initialization
    vector<string> myVector = {"A first string", "A second string"};
    // Add some strings to the vector using push_back
    myVector.push_back("A third string");
    myVector.push_back("The last string in the vector");
    // Iterate over the elements in the vector and print them
    // (auto iterator = myVector.cbegin();
    //  iterator != myVector.cend(); ++iterator) {
    //      cout << *iterator << endl;
    // }

    // Print the elements again using C++11 range-based for loop
    for (auto str : myVector)
        cout << str << endl;

    return 0;
}
```

Code snippet from vectortest/vectortest.cpp

As you can see, `myVector` is declared as `vector<string>`. The angled brackets are required to specify the template parameters. A `vector` is a generic container. It can contain almost any kind of object, but you have to specify the type of object you want in your `vector` between those brackets. Templates are discussed in more detail in Chapters 19 and 20.

To add elements to the `vector`, you can use the `push_back()` method and the C++11 uniform initialization.

The preceding example uses a new C++11 feature called auto type deduction using the `auto` keyword to let the compiler automatically decide the type of the variable `iterator`. If your compiler does not yet understand this new feature, you can write the `for` loop as follows:

```
for (vector<string>::const_iterator iterator = myVector.begin();
    iterator != myVector.end(); ++iterator) {
    cout << *iterator << endl;
}
```

## YOUR FIRST USEFUL C++ PROGRAM

The following program builds on the employee database example used earlier when discussing structs. This time, you will end up with a fully functional C++ program that uses many of the features discussed in this chapter. This real-world example includes the use of classes, exceptions, streams, vectors, iterators, namespaces, references, and other language features.

## An Employee Records System

A program to manage a company's employee records needs to be flexible and have useful features. The feature set for this program includes the following.

- The ability to add an employee
- The ability to fire an employee
- The ability to promote an employee
- The ability to view all employees, past and present
- The ability to view all current employees
- The ability to view all former employees

The design of this program divides the code into three parts. The Employee class encapsulates the information describing a single employee. The Database class manages all the employees of the company. A separate UserInterface file provides the interactivity of the program.

## The Employee Class

The Employee class maintains all the information about an employee. Its methods provide a way to query and change that information. Employees also know how to display themselves on the console. Methods also exist to adjust the employee's salary and employment status.

## Employee.h

The Employee.h file declares the behavior of the Employee class. The sections of this file are described individually in the material that follows.

The first few lines of the file include a comment indicating the name of the file and the inclusion of the string functionality.

This code also declares that the subsequent code, contained within the curly braces, will live in the Records namespace. Records is the namespace that is used throughout this program for application-specific code.

```
// Employee.h
//
#include <string>
namespace Records {
```
