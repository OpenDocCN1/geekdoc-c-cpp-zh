when you have to upgrade functionality of an existing type. For instance, all .NET classes inherit from the System.Object class, so a class can hold new functionality as well as use the existing object's class functions and features.

# Polymorphism

Polymorphism is a feature that allows one interface to be used for a general class of action. This concept is at times defined as “one interface, multiple actions.” The specific action is determined by the exact nature of circumstances.

# Reusability

Once a class has been scripted and debugged, it can be shared with other programmers for use in their own programs. This is called reusability. A programmer can use an existing class and, without optimizing it, add additional features if necessary.

This simple one-class console “Hello world” program elaborate many fundamental concepts:

```
using System;
namespace oops
{
    //class definition
    public class SimpleHelloWorld
    {
        //Entry point of the program
        static void Main(string[] args)
        {
            //print Hello world"
```