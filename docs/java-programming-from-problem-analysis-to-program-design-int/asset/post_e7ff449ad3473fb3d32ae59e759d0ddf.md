
A class is a collection of a specific number of components. The components of a class are called the members of the class.

The general syntax for defining a class is:

```
modifier(s) class ClassIdentifier modifier(s)
{
	classMembers
}
```

where modifier(s) are used to alter the behavior of the class and, usually, classMembers consist of named constants, variable declarations, and/or methods, but can even include other classes. That is, usually, a member of a class can be a variable (to store data) or a method or an inner class. Some of the modifiers that we have encountered are public, private, and static.

- If a member of a class is a named constant, you declare it just like any other named constant.
- If a member of a class is a variable, you declare it just like any other variable.
- If a member of a class is a method, you define it just like any other method.
- If a member of a class is a method, it can (directly) access any member of the class—both data members and methods. Therefore, when you write the definition of a method, you can directly access any data member of the class (without passing it as a parameter).
- Later, we'll describe class members, which themselves are classes, called inner classes.

In Java, class is a reserved word. It only defines a data type and it announces the declaration of a class. In Java, the data members of a class are also called fields.

The members of a class are classified into four categories. The three typically used categories are private, public, and protected. (The fourth category is described in the next note.) This chapter discusses the private and public categories. Chapter 10 discusses protected members.

The following are some facts about private and public members of a class:

- If a member of a class is private, you cannot access it outside the class.
- If a member of a class is public, you can access it outside the class.

> NOTE Recall that a package is a collection of related classes. Appendix D describes how to create your own packages. If a class member is declared/defined without any modifiers, then that class member can be accessed from anywhere in the package. (This is the fourth category of class members and is called the default visibility of class members. However, this type of visibility should be avoided.)

In Java, private, protected, and public are reserved words.

Suppose that we want to define the class Clock to represent the time of day in a program. Further suppose that the time is represented as a set of three integers: one to represent the hours, one to represent the minutes, and one to represent the seconds. We also want to perform the following operations on the time:

- 1. Set the time.
- 2. Return the hours.
- 3. Return the minutes.
- 4. Return the seconds.
- 5. Print the time.
- 6. Increment the time by one hour.
- 7. Increment the time by one minute.
- 8. Increment the time by one second.
- 9. Compare the two times for equality.
- 10. Copy the time.
- 11. Return a copy of the time.

To implement these 11 operations, we write algorithms, which we implement as methods—11 methods to implement these 11 operations. So far, the class Clock has 14 members: 3 data members and 11 methods. Suppose that the 3 data members are hr, min, and sec, each of type int.

Some members of the class Clock will be private, others will be public. Deciding which members to make private and which to make public depends on the nature of each member. The general rule is that any member that needs to be accessed from outside the class is declared public; any member that should not be accessed directly by the user should be declared private. For example, the user should be able to set the time and print the time. Therefore, the methods that set the time and print the time should be declared public.

Similarly, the method to increment the time and compare the times for equality should be declared public. On the other hand, users should not control the direct manipulation of the data members hr, min, and sec, so we will declare them private. Note that if the user has direct access to the data members, methods such as setTime are not needed. (However, in general, the user should never be provided with direct access to the variables.)

The data members for the class Clock are:

```
private int hr; //store the hours
private int min; //store the minutes
private int sec; //store the seconds
```

The (non-static) data members—variables declared without using the modifier (reserved word) static—of a class are called instance variables. Therefore, the variables hr, min, and sec are the instance variables of the class Clock.

Suppose that the 11 methods to implement the 11 operations are as follows (we also specify the headings of the methods):

- 1. setTime sets the time to the time specified by the user. The method heading is: `public void setTime(int hours, int minutes, int seconds)`
- 2. getHours returns the hours. The method heading is: `public int getHours()`
- 3. getMinutes returns the minutes. The method heading is: `public int getMinutes()`
- 4. getSeconds returns the seconds. The method heading is: `public int getSeconds()`
- 5. printTime prints the time in the form hh:mm:ss. The method heading is: `public void printTime()`
- 6. incrementHours increments the time by one hour. The method heading is: `public void incrementHours()`
- 7. incrementMinutes increments the time by one minute. The method heading is: `public void incrementMinutes()`
- 8. incrementSeconds increments the time by one second. The method heading is: `public void incrementSeconds()`
- 9. equals compares two times to determine whether they are equal. The method heading is: `public boolean equals(Clock otherClock)`
- 10. makeCopy copies the time of one Clock object into another Clock object. The method heading is: `public void makeCopy(Clock otherClock)`
- 11. getCopy returns a copy of the time. A copy of the object's time is created and a reference to the copy is returned. The method heading is: `public Clock getCopy()`

The objective of the method setTime is to set the values of the instance variables. In other words, it changes the values of the instance variables. Such methods are called mutator methods. On the other hand, the method getHours only accesses the value of an instance variable; that is, it does not change the value of the instance variable. Such methods are called accessor methods. These methods are described in detail later in this chapter.

The (non-static) methods of a class are called the **instance methods** of the class.

> NOTE
> In the definition of the class Clock, all the data members are private and all the method members are public. However, a method can also be private. For example, if a method is only used to support other methods of the class, and the user of the class does not need to access this method, you make it private.

Notice that we have not yet written the definitions of the methods of the class Clock. (You will learn how to write them in the section Definitions of the Constructors and Methods of the class Clock.) Also notice that the method equals has only one parameter, although you need two things to make a comparison. Similarly, the method makeCopy has only one parameter. An example later in this chapter will help explain why.

Before giving the definition of the class Clock, we first introduce another important concept related to classes—constructors.

## Constructors

In addition to the methods necessary to implement operations, every class can have special types of methods called constructors. A constructor has the same name as the class, and it executes automatically when an object of that class is created. Constructors are used to guarantee that the instance variables of the class are initialized.

There are two types of constructors: those with parameters and those without parameters. The constructor without parameters is called the default constructor.

Constructors have the following properties:

- The name of a constructor is the same as the name of the class.
- A constructor, even though it is a method, has no return type. That is, it is neither a value-returning method nor a void method.
- A class can have more than one constructor. However, all constructors of a class have the same name. That is, the constructors of a class can be overloaded.
- If a class has more than one constructor, the constructors must have different signatures.
- Constructors execute automatically when class objects are instantiated. Because they have no types, they cannot be called like other methods.
- If there are multiple constructors, the constructor that executes depends on the type of values passed to the class object when the class object is instantiated.

For the class Clock, we will include two constructors: the default constructor and a constructor with parameters. The default constructor initializes the instance variables used to store the hours, minutes, and seconds, each to 0. Similarly, the constructor with parameters initializes the instance variables to the values specified by the user. We will illustrate shortly how constructors are invoked.
