# Quick Check Answers

12.1.1 The characteristics of the data values as well as the behavior of each of the operations on those values. 12.1.2 (1) Choose a concrete data representation using existing data types and (2) implement each of the allowable operations in terms of program instructions. 12.1.2.1 The class 12.2.2 Its name is identical to the name of the class; it is not void, nor does it have a return value type. 12.2.3 One that contains both data and operations within a single, cohesive unit. 12.2.4 A client of the class X. 12.2.5 Date today; 12.2.6 today, GetDay() ; 12.3.1 It enables client code to see the implementation of the class, but none of the implementation details that the creator of the class wants to hide. 12.3.2 In the heading, between the class name and the name of the function. 12.3.3 The encapsulation and hiding of implementation details to keep the user from using an abstraction depending on or incorrectly manipulating details. 12.3.4 An object code file. 12.3.5 The specification file. 12.4.1 An object is a self-contained encapsulating data and operations on the data—an instance of an ADT. 12.4.2 When one object communicates to another object by invoking a method on that object. 12.5.1 The written description of a class is an interface to its class interface. 12.5.2 A transmission mechanism. 12.5.3 A class is immutable if there are no transmuters in its interface. 12.6.1 immutable. 12.6.2 GetName, GetMiddleName, GetLastName 12.7.1 The relationship between classes in which one class contains an instance of another class as one of its attributes. 12.7.2 No, you simply declare an object of one class to be one of the data members of another class. 12.7.3 We must use a constructor initializer to pass the information needed to properly construct the contained object. 12.7.4 Friend, Define, Friend 12.8.1 To diagram object-oriented applications. 12.8.2 + and -

# Exam Preparation Exercises

+   1. Dot notation is used only by class clients to refer to members. Other class members do not need to use dot notation. True or false?

+   2. Given the following declarations:

```
class Name
{
    public:
        string first;
        string middle;
        string last;
};

Name yourName;
Name myName;
```

What are the contents of the two Name variables after each of the following statements, assuming they are executed in the order listed?

+   a. yourName.first = "George";
+   b. yourName.last = "Smith";
+   c. myName = yourName;
+   d. myName.middle = "Nathaniel";
+   e. yourName.middle = myName.middle.at(0) + "."

+   3. What are the two major properties of an abstract data type that are defined in its specification?

+   4. How does the data representation differ from the domain of an abstract data type?

+   5. By default, are class members public or private?

+   6. Suppose you are given an object called current, of class Time: How would you write the call to its void member function, called plus, that adds an integer number of minutes to the current time? The number of minutes to add is found in variable period.