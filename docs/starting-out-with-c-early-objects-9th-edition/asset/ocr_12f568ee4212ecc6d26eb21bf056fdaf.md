These are also valid concerns in software development. A program is rarely written by only one person. Even the small programs you have created so far weren't written entirely by you. If you incorporated C++ library functions, or objects like cin and cout, you used code written by someone else. In the world of professional software development, programmers commonly work in teams, buy and sell their code, and collaborate on projects. With OOP, programmers can create objects with powerful engines tucked away “under the hood,” but simple interfaces that safeguard the object’s algorithms and data.

# 7.3 Introduction to Classes

CONCEPT: In C++, the class is the construct primarily used to create objects.

Before we can create and use an object, there must be a description of what member variables and member functions it will have. This is done by defining a class. A class is a programmer-defined data type that describes what objects of the class will look like when they are created. Shortly, you will see how to define your own classes, but first let’s look at a class you are already familiar with.

# Using a Class You Already Know

You have been using the string class to create and use string objects since almost the beginning of this book. Recall that you must have the following #include directive in any program that uses the string class:

```
#include <string>
```

This is necessary because the string header file is where the string class is defined. With this header file included in your program, you can now define as many string objects as you wish. To do this you simply name the class, followed by the names you wish to give the objects. Here is an example:

```
string city,
state;
```

This statement creates two string objects. One is named city and the other is named state. Both objects are instances of the string class, and although they can be assigned different data values, both objects essentially look the same. That is, both will have a member variable that can hold a string, and both will have the same set of functions that can operate on strings.

Once a string object has been created, you can store data in it. Because the string class is designed to work with the assignment operator, you can assign a string literal to a string object. Here is an example:

```
city = "Chicago";
state = "Illinois";
```

These statements store “Chicago” in the city object’s member variable and “Illinois” in the state object’s member variable.

The string class includes numerous member functions that perform operations on the data that a string object holds. In earlier chapters you were introduced to several of these.