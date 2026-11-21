
```
13 // the following scope creates and destroys
14 // Employee objects before main terminates
15 {
16 Employee e1( "Susan", "Baker" );
17 Employee e2( "Robert", "Jones" );
18
19 // two objects exist; call static member function getCount again
20 // using the class name and the scope resolution operator
21 cout << "Number of employees after objects are instantiated is "
22 << Employee::getCount();
23
24 cout << "\n\nEmployee 1: "
25 << e1.getFirstName() << " " << e1.getLastName()
26 << "\nEmployee 2: "
27 << e2.getFirstName() << " " << e2.getLastName() << "\n\n";
28 } // end nested scope in main
29
30 // no objects exist, so call static member function getCount again
31 // using the class name and the scope resolution operator
32 cout << "\nNumber of employees after objects are deleted is "
33 << Employee::getCount() << endl;
34
35 } // end main
```

```
Number of employees before instantiation of any objects is 0
Employee constructor for Susan Baker called.
Employee constructor for Robert Jones called.
Number of employees after objects are instantiated is 2
Employee 1: Susan Baker
Employee 2: Robert Jones
~Employee() called for Robert Jones
~Employee() called for Susan Baker
Number of employees after objects are deleted is 0
```

Fig. 9.29 | static data member tracking the number of objects of a class. (Part 2 of 2.)

A member function should be declared static if it does not access non-static data members or non-static member functions of the class. Unlike non-static member functions, a static member function does not have a this pointer, because static data members and static member functions exist independently of any objects of a class. The this pointer must refer to a specific object of the class, and when a static member function is called, there might not be any objects of its class in memory.

**Common Programming Error 9.6**
Using the this pointer in a static member function is a compilation error.

**Common Programming Error 9.7**
Declaring a static member function const is a compilation error. The const qualifier indicates that a function cannot modify the contents of the object on which it operates, but static member functions exist and operate independently of any objects of the class.

## 9.15 Wrap-Up

This chapter deepened our coverage of classes, using a Time class case study to introduce several new features. We used an include guard to prevent the code in a header (.h) file from being included multiple times in the same source code (.cpp) file. You learned how to use the arrow operator to access an object’s members via a pointer to the object’s class type. You learned that member functions have class scope—the member function’s name is known only to the class’s other members unless referred to by a client of the class via an object name, a reference to an object of the class, a pointer to an object of the class or the scope resolution operator. We also discussed access functions (commonly used to retrieve the values of data members or to test the truth or falsity of conditions) and utility functions (private member functions that support the operation of the class’s public member functions).

You learned that a constructor can specify default arguments that enable it to be called in a variety of ways. You also learned that any constructor that can be called with no arguments is a default constructor and that there can be at most one default constructor per class. We discussed destructors for performing termination housekeeping on an object of a class before that object is destroyed, and demonstrated the order in which an object’s constructors and destructors are called.

We demonstrated the problems that can occur when a member function returns a reference or a pointer to a private data member, which breaks the encapsulation of the class. We also showed that objects of the same type can be assigned to one another using default memberwise assignment—in Chapter 10, we’ll discuss how this can cause problems when an object contains pointer members.

You learned how to specify const objects and const member functions to prevent modifications to objects, thus enforcing the principle of least privilege. You also learned that, through composition, a class can have objects of other classes as members. We demonstrated how to use friend functions.

You learned that the this pointer is passed as an implicit argument to each of a class’s non-static member functions, allowing them to access the correct object’s data members and other non-static member functions. We used the this pointer explicitly to access the class’s members and to enable cascaded member-function calls. We motivated the notion of static data members and member functions and demonstrated how to declare and use them in your own classes.

In Chapter 10, we continue our study of classes and objects by showing how to enable C++ operators to work with class-type objects—a process called operator overloading. For example, you’ll see how to overload the << operator so it can be used to output a complete array without explicitly using a repetition statement.

## Summary

### Section 9.2 Time Class Case Study

- Preprocessing directives #ifndef (which means “if not defined”; p. 380) and #endif (p. 380) are used to prevent multiple inclusions of a header. If the code between these directives has not previously been included in an application, #define (p. 380) defines a name that can be used to prevent future inclusions, and the code is included in the source code file.

- Before C++11, only static const int data members could be initialized where they were declared in the class body. For this reason, data members typically should be initialized by the class’s constructor. As of C++11, you can now use an in-class initializer to initialize any data member where it's declared in the class definition.

- A class's functions can throw (p. 381) exceptions (such as invalid_argument; p. 381) to indicate invalid data.

- Stream manipulator setfill (p. 382) specifies the fill character (p. 382) that's displayed when an integer is output in a field that's wider than the number of digits in the value.

- If a member function defines a variable with the same name as a variable with class scope (p. 382), the class-scope variable is hidden in the function by the block-scope variable.

- By default, the fill characters appear before the digits in the number.

- Stream manipulator setfill is a “sticky” setting, meaning that once the fill character is set, it applies for all subsequent fields being printed.

- Even though a member function declared in a class definition may be defined outside that class definition (and “tied” to the class via the scope resolution operator), that member function is still within that class's scope.

- If a member function is defined in the body of a class definition, the member function is implicitly declared inline.

- Classes can include objects of other classes as members or they may be derived (p. 385) from other classes that provide attributes and behaviors the new classes can use.

### Section 9.3 Class Scope and Accessing Class Members

- A class's data members and member functions belong to that class's scope.

- Nonmember functions are defined at global namespace scope.

- Within a class's scope, class members are immediately accessible by all of that class's member functions and can be referenced by name.

- Outside a class's scope, class members are referenced through one of the handles on an object—an object name, a reference to an object or a pointer to an object.

- Variables declared in a member function have block scope and are known only to that function.

- The dot member selection operator (.) is preceded by an object's name or by a reference to an object to access the object's public members.

- The arrow member selection operator (->; p. 386) is preceded by a pointer to an object to access that object's public members.

### Section 9.4 Access Functions and Utility Functions

- Access functions (p. 386) read or display data. They can also be used to test the truth or falsity of conditions—such functions are often called predicate functions.

- A utility function (p. 386) is a private member function that supports the operation of the class's public member functions. Utility functions are not intended to be used by clients of a class.

### Section 9.5 Time Class Case Study: Constructors with Default Arguments

- Like other functions, constructors can specify default arguments.

### Section 9.6 Destructors

- A class's destructor (p. 393) is called implicitly when an object of the class is destroyed.

- The name of the destructor for a class is the tilde (~) character followed by the class name.

- A destructor does not release an object's storage—it performs termination housekeeping (p. 393) before the system reclaims an object's memory, so the memory may be reused to hold new objects.
