
a member function then the accessibility level of that member of a class is private by default.

## The protected Access Modifier

The protected access modifier is similar to the private access modifier but the main difference is that when we declare a member of a class as a private then we cannot access that member outside from the class where we declared and its scope is only local to the class where we declared while when we declare a member of a class as a protected then we can access that member of a class inside in the current class where we declared that member and inside in all the derived classes derived from that class where we declared that protected member. When we declare a member of a class as a protected then that member of a class can be accessed only inside in a class where we declared and inside in all the derived classes we derived from that class but it cannot be accessed outside from the class where we declared that protected member and outside from its derived classes.

## The public Access Modifier

The public Access Modifier is called global access modifier that is available to the entire program. When we declare a member of a class as a public then we can access that member of a class anywhere in the entire program inside in any class and inside in any function and block without any restriction.

## The Declaration of Classes

The C++ programming language provides a built-in keyword class that is used to declare classes. The class declaration always starts with a built-in keyword class followed by a user-defined name of the class and the class body enclosed by a pair of curly braces. The body of a class is declared between the starting and ending curly braces of the class. The class declaration is always terminated with a semicolon that is placed after the ending curly brace of the class body. Following is the general declaration of a class:

```
class Class_Name
{
Access Modifier-1:
Member Data-1;
Access Modifier-2;
Member Data-2;
Access Modifier-3;
Member Data-3;
...............
Access Modifier-n:
Member Data-n;

Access Modifier-1:
Member Function-1
Access Modifier-2:
Member Function-2
Access Modifier-3
Member Function-3
...............
Access Modifier-n:
Member Function-n
};
```

In the above declaration of a class the Class_Name is a user-defined name of a class we want to declare. The user-defined name of a class is a valid identifier that must follows the variable naming convention of the C++ programming language. The body of a class declaration is enclosed within curly braces and it contains members. A class has two types of members such as variables and procedures or functions. The variables are called member data of a class and the functions are called member functions of a class. Each member of a class has its own access modifier that defines the access level or scope of a member. A full colon is used after each access modifier and a semicolon is used after the last brace of a class. It means that the class declaration is always finished with a semicolon. The member data of a class are usually ordinary variables such as int, float, double, long, char etc, and the member functions of a class are procedures or functions that are declared for specific tasks. Each member function of a class has its own purpose and when it is executed then it performs a specific task.

The class body looks like a separate C++ program but technically a class is not a separate program and it does not execute directly because a class is just a user-defined template that combines different ordinary variables and functions into a single entity and makes a blueprint for a user-defined data type that is used to declare objects. When we declare a class then it becomes a user-defined data type from which we can declare variables that are called objects. Following is an example of a class:

```
class myclass
{
private:
int x; //Declare an integer variable x as a private
public:
double y; //Declare a double variable y as a public
public:
void myfunc(void) //Declare a member function as a public
{
cout<<"Welcome to Object Oriented Programming in C++";
}
};
```

In the above declaration we declared a class. The name of the class is myclass and it contains one member function and two ordinary variables (member data), one variable is an integer variable and its access level is private while the second variable is a double variable and its access level is a public. The name of the integer variable is x and the name of the double variable is y. The name of the member function is myfunc() and its access level is public. When we declare an object from the above class then that object can access the double variable y and the member function myfunc() outside from this class directly and cannot access the integer variable x outside from this class because the access level of the integer variable x is a private and private members cannot be accessed outside from the class where they are declared.

## The Features of Classes

The C++ classes provide the following features:

- Constructor
- Objects
- Destructor
- Encapsulation / Data Hiding
- Inheritance
- Operator Overloading
- Function Overriding
- Polymorphism

## Constructor

A constructor is a special member function of a class with the same name as its class name. The constructors are used to declare and initialize objects of a class. A constructor is only a way through which we can declare and initialize the objects of a class. A constructor initializes all the member data or member variables of a class when an object of that class is declared. A constructor gets calls or invokes automatically when an object of that class is declared. When a constructor gets calls or invokes then it initializes all the contents of the declared object. A constructor is called constructor because it constructs the values of the data member of a class. A constructor is a member function of a class like ordinary functions but the main difference is that a constructor is used to declare and initialize objects of a class and unlike ordinary functions a constructor does not return any value. Therefore, we do not specify the return type for a constructor. When we set the return type of a constructor then it generates an error even we cannot set its return type as void. We cannot declare a constructor as a virtual or a static and also cannot declare a constructor as a const, volatile, or const volatile. There are the following three types of constructors:

- Default Constructors
- Parameterized Constructors
- Copy Constructors

## Default Constructors

The default constructor of a class is also called parameter less constructor. A default constructor is a type of constructor that has no parameters or arguments and it is automatically called or invoked when we create an object of a class.

## Parameterized Constructors

The parameterized constructor is a constructor of a class that takes one or more parameters or arguments. A parameterized constructor of a class is invoked when we declare an object and pass some arguments to it that matches with the arguments of that constructor. Following is the example of the default and parameterized constructors:

```
class myclass
{
public:
myclass()
{
cout<<"Welcome to Object Oriented Programming in C++"
<<"\n";
}
myclass(int x)
{
cout<<"The value of x = "<<x;
}
};
```

In the above class declaration we declared two constructors. The first constructor is a parameter less or default constructor that does not take any arguments or parameters while the second constructor is a parameterized constructor that takes one argument as an integer value. When we declare a parameter-less object from the above class then the default or first constructor will be invoked and will be displayed the text message on the screen while when we declare an object with one parameter then the second or parameterized constructor will be invoked and will be displayed the value of variable x.

## Copy Constructors

A copy constructor is a constructor that is used to declare an object of a class from an existing object of that class. When we create a new object of a class from an existing object of that class then we pass an existing object to the argument of the constructor of that class. The copy constructor makes a duplicate copy of an existing object and creates a new object of the same type and the same nature.

## Objects

An object is a user-defined variable that is declared from a class. An object is similar to the ordinary variables but the main difference between the ordinary variables and an object is that an ordinary variable is a variable that can store a single value at a time and it is declared for a single type of value while an object is a variable that contains one or more ordinary variables and one or more functions that are inherited from the class from which we declare that object. When we declare an object from a class then all the member data and all the member functions of that class are inherited into the declared object and a memory space is created for that object. The memory space of an object represents the complete structure of a class in the memory. When we declared more objects from a class then for each object a separate memory space is created and each memory space of an object represents the complete structure of a class. Therefore, we can say that an object is only a source that is used to access the member data and member functions of a class. The class member data and member functions are always hidden
