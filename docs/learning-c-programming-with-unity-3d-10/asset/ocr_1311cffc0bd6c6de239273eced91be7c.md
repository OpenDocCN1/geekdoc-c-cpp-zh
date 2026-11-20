Classes are flexible and easily changed, but this flexibility is not without some complexity. As we've seen before, the class declaration can contain a lot more than the following example. However, much of the complexity comes later in this book, when needed.

When you approach a game or any sort of programming task it's important to first collect data, and then figure out how to use the data. In most programming paradigms it's best to start off with variables at the beginning of your new class. For instance, in this pseudo code we might want to know what day it is before going out:

```
Time day = today;
if (day == Friday)
{
    PartyTonight = true;
}
```

We start off with getting a day, and then deciding what to do tonight based on the day. We should refrain from partying and then checking what the day is unless we want to show up for work late. We'll go into more detail on this topic later on, after we've learned about how to use a variable in a class properly.

# 3.8.1 Objects

Object oriented programming (OOP) was invented to associate data and logic into nicely packaged bundles of code. When you write a class in C# you're creating blueprints and instructions for a new object. Any number of objects can then be constructed based on your blueprints. Programmers use the term instantiate when talking about creating an object from the class blueprint.

Each instantiated object is an instance of the class from which it was constructed. The class is not itself one of the instances created by it. The newly created object contains all of the functions and data written into the class.

To make this clear, a class in of itself is not an object, just a plan for making objects. We start with a C# class which contains instructions to build an object.

![](bbox=[0.2, 0.5, 0.8, 0.66])

Classes can be simple, or complex. A class might be nothing more than a container for some data. On the other hand a class can also contain behaviors for a complex boss who plans to crash a comet into the earth, or any other instruction for world domination.

![](bbox=[0.18, 0.71, 0.82, 0.92])