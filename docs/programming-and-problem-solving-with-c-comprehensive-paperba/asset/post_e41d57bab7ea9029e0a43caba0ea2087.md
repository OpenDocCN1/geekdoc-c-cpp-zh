
```
{
   TimeOfDay time(hours, minutes, seconds);
   TimeOfDay timeInc = time.Increment();
   cout << "Incremented TimeOfDay is: ";
   cout << timeInc.GetHours() << ':' << timeInc.GetMinutes() << ':'
      << timeInc.GetSeconds() << endl;
   cout << endl;
   cout << "Enter a TimeOfDay (use hours < 0 to quit): " << endl;
   cin >> hours >> minutes >> seconds;
}
return 0;
}
```

For input data, we supply at least the four test cases discussed earlier. The program's output should match the desired results—and it does. Notice that, because we are interested in checking the actual values by the observer methods, we do not have our driver apply output formatting to ensure that minutes and seconds have two digits when their values are less than ten.

![](img/072322c3be4443731901ac3fb2a79d1a_681_0.png)

Now that we have tested the Increment function, we can apply the same steps to the remaining class member functions. We can create a separate test driver for each function, or we can write just one driver that tests all of the functions. The disadvantage of writing just one driver is that devising different combinations of input values to test several functions at once can quickly become complicated.

Before leaving the topic of testing a class, we must emphasize an important point: Even though a class has been tested thoroughly, it is still possible for errors to arise. Let's look at two examples using the TimeOfDay class. The first example is the client statement

```
TimeOfDay time1( 24, 0, 0 );
```

The precondition on the parameterized constructor requires the first argument to have a value from 0 through 23. We don't prevent an erroneous time from being constructed when the client ignores the precondition. The second example is the comparison

```
if (time1.CompareTo(time2))
.
.
.
```

where the programmer intends time1 to be 11:00:00 on a Wednesday and time2 to be 1:20:00 on a Thursday. (The result of the test is AFTER, not BEFORE as the programmer expects.) The implicit precondition of CompareTo requires the two times to be on the same day, not on two different days. This implicit precondition should be made explicit.

Do you see the common problem? In each example, the client has violated the function precondition. If a class has been well tested but errors occur when the client code uses the class, always check the member function preconditions. You can waste many hours trying to debug a class member function when, in fact, the function is correct but the error lies in the client code.

## Testing and Debugging Hints

- 1. The declaration of a class within the specification header file must end with a semicolon.
- 2. Be sure to specify the full member selector when referencing a component of a class object.
- 3. Regarding semicolons, the declarations and definitions of class member functions are treated the same as any C++ function. The member function prototype, which is located in the class declaration, ends with a semicolon. The function heading—the part of the function definition preceding the body—does not end with a semicolon.
- 4. When implementing a class member function, don't forget to prefix the function name with the name of the class and the scope resolution operator (::).

```
TimeOfDay TimeOfDay::Increment() const
{
.
.
.
}
```

- 5. For now, the only built-in operations that we apply to class objects are member selection (.) and assignment (=). To perform other operations, such as comparing two class objects, you must write class member functions.
- 6. If a class member function inspects but does not modify the private data, it is a good idea to make it a const member function.
- 7. A class member function does not use dot notation to access private members of the class object for which the function is invoked. In contrast, a member function must use dot notation to access the private members of a class object that is passed to it as an argument.
- 8. A class constructor is declared without a return value type and cannot return a function value.
- 9. If a client of a class has errors that seem to be related to the class, start by checking the preconditions of the class member functions. The errors may reside in the client, not the class.
- 10. If a class has a member that is an object of another class and this member object's constructor requires arguments, you must pass these arguments using a constructor initializer:

```
SomeClass::SomeClass( . . . ) : memberObject(arg1, arg2)
{
.
.
.
}
```

If there is no constructor initializer, the member object's default constructor is invoked.

## Summary

Abstraction is a powerful technique for reducing the complexity and increasing the reliability of programs. Separating the properties of a data type from the details of its implementation frees the user of the type from having to write code that depends on a particular implementation of the type. This separation also assures the implementer of the type that client code cannot accidentally compromise a correct implementation.

An abstract data type (ADT) is a type whose specification is separate from its implementation. The specification announces the abstract properties of the type. The implementation consists of (1) a concrete data representation and (2) the implementations of the ADT operations. In C++, an ADT can be realized by using the class mechanism. Class members can be designated as public or private. Most commonly, the private members are the concrete data representation of the ADT, and the public members are the functions corresponding to the ADT operations.

In object-oriented terminology, instances of ADTs are objects. That is, a class defines a pattern for instantiating an object. Among the public member functions of a class, the programmer often includes one or more class constructors—functions that are invoked automatically whenever a class object is created. When designing a class, the principles of abstraction, encapsulation, modifiability, and reuse must be considered. An immutable class provides no public function that changes a data value in the object; a mutable class does provide such a function.

Separate compilation of program units is central to the separation of specification from implementation. The declaration of a C++ class is typically placed in a specification (.h) file, and the implementations of the class member functions reside in the implementation file. The client code is compiled separately from the class implementation file, and the two resulting object code files are linked together to form an executable file. Through separate compilation, the user of an ADT can treat the ADT as an off-the-shelf component without ever seeing how it is implemented.

## Quick Check Answers

- 12.1.1 The characteristics of the data values as well as the behavior of each of the operations on those values.
- 12.1.2 (1) Choose a concrete data representation using existing data types and (2) implement each of the allowable operations in terms of program instructions.
- 12.1.2.1 The class
- 12.2.2 Its name is identical to the name of the class; it is not void, nor does it have a return value type.
- 12.2.3 One that contains both data and operations within a single, cohesive unit.
- 12.2.4 A client of the class X.
- 12.2.5 Date today;
- 12.2.6 today, GetDay();
- 12.3.1 It enables client code to see the implementation of the class, but none of the implementation details that the creator of the class wants to hide.
- 12.3.2 In the heading, between the class name and the name of the function.
- 12.3.3 The encapsulation and hiding of implementation details to keep the user from using an abstraction depending on or incorrectly manipulating details.
- 12.3.4 An object code file.
- 12.3.5 The specification file.
- 12.4.1 An object is a self-contained encapsulating data and operations on the data—an instance of an ADT.
- 12.4.2 When one object communicates to another object by invoking a method on that object.
- 12.5.1 The written description of a class is an interface to its class interface.
- 12.5.2 A transmission mechanism.
- 12.5.3 A class is immutable if there are no transmuters in its interface.
- 12.6.1 immutable.
- 12.6.2 GetName, GetMiddleName, GetLastName
- 12.7.1 The relationship between classes in which one class contains an instance of another class as one of its attributes.
- 12.7.2 No, you simply declare an object of one class to be one of the data members of another class.
- 12.7.3 We must use a constructor initializer to pass the information needed to properly construct the contained object.
- 12.7.4 Friend, Define, Friend
- 12.8.1 To diagram object-oriented applications.
- 12.8.2 + and -

## Exam Preparation Exercises

- 1. Dot notation is used only by class clients to refer to members. Other class members do not need to use dot notation. True or false?

- 2. Given the following declarations:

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

  - a. yourName.first = "George";
  - b. yourName.last = "Smith";
  - c. myName = yourName;
  - d. myName.middle = "Nathaniel";
  - e. yourName.middle = myName.middle.at(0) + "."

- 3. What are the two major properties of an abstract data type that are defined in its specification?

- 4. How does the data representation differ from the domain of an abstract data type?

- 5. By default, are class members public or private?

- 6. Suppose you are given an object called current, of class Time: How would you write the call to its void member function, called plus, that adds an integer number of minutes to the current time? The number of minutes to add is found in variable period.
