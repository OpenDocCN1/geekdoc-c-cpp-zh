
## Constructors and Default Parameters

A constructor can also have default parameters. In such cases, the rules for declaring formal parameters are the same as those for declaring default formal parameters in a function. Moreover, actual parameters to a constructor with default parameters are passed according to the rules for functions with default parameters. (Chapter 6 discusses functions with default parameters.) Using the rules for defining default parameters, in the definition of the class clockType, you can replace both constructors

```cpp
clockType(int, int, int);
clockType();
```

using the following statement. (Recall that in the function prototype, the name of a formal parameter is optional.)

```cpp
clockType(int = 0, int = 0, int = 0); // Line 1
```

In the implementation file, the definition of this constructor is the same as the definition of the constructor with parameters.

If you replace the constructors of the class clockType with the constructor in Line 1 (the constructor with the default parameters), then you can declare clockType objects with zero, one, two, or three arguments, as follows:

```cpp
clockType clock1; // Line 2
clockType clock2(5); // Line 3
clockType clock3(12, 30); // Line 4
clockType clock4(7, 34, 18); // Line 5
```

The member variables of clock1 are initialized to 0. The member variable hr of clock2 is initialized to 5, and the variables min and sec of clock2 are initialized to 0. The member variable hr of clock3 is initialized to 12, the member variable min of clock3 is initialized to 30, and the member variable sec of clock3 is initialized to 0. The member variable hr of clock4 is initialized to 7, the member variable min of clock4 is initialized to 34, and the member variable sec of clock4 is initialized to 18.

Using these conventions, we can say that a constructor that has no parameters, or has all default parameters, is called the default constructor.

## Classes and Constructors: A Precaution

As discussed in the preceding section, constructors provide guaranteed initialization of the object's member variables. Typically, the default constructor is used to initialize the member variables to some default values, and this constructor has no parameters. A constructor with parameters is used to initialize the member variables to some specific values.

We have seen that if a class has no constructor(s), then the object created is uninitialized because C++ does not automatically initialize variables when they are declared. In reality, if a class has no constructor(s), then C++ automatically provides the default constructor. However, this default constructor does not initialize the object being declared.

The important things to remember about classes and constructors are the following:

- If a class has no constructor(s), C++ automatically provides the default constructor. However, the object declared is still uninitialized.

- On the other hand, suppose a class, say, dummyClass, includes constructor(s) with parameter(s) and does not include the default constructor. In this case, C++ does not provide the default constructor for the class dummyClass. Therefore, when an object of the class dummyClass is declared, we must include the appropriate arguments in its declaration.

The following code further explains this. Consider the definition of the following class:

```cpp
class dummyClass
{
public:
    void print() const;
    dummyClass(int dX, int dY);

private:
    int x;
    int y;
};
```

The class dummyClass has a constructor with parameters. It does not have a default constructor written for it and C++ will not provide one automatically because at least one constructor has been written for it. Given this definition of the class dummyClass, the following object declaration is legal:

```cpp
dummyClass myObject(10, 25); // object declaration is legal
```

However, because the class dummyClass does not contain the default constructor, the following declaration is incorrect and would generate a syntax error:

```cpp
dummyClass dummyObject; // incorrect object declaration
```

Therefore, to avoid such pitfalls, if a class has constructor(s), the class should also include the default constructor.

## In-line Initialization of Data Members and the Default Constructor

C++11 standard allows the initialization of data members when they are declared in a class. For example, the definition of the class clockType can also be written as follows:

```cpp
class clockType
{
public:
    void setTime(int, int, int);
    void getTime(int&, int&, int&) const;
    void printTime() const;
    void incrementSeconds();
    void incrementMinutes();
    void incrementHours();
    bool equalTime(const clockType&) const;
    clockType(int, int, int); //constructor with parameters
private:
    int hr = 0;
    int min = 0;
    int sec = 0;
};
```

In this class definition, the data members hr, min, and sec are declared as well as initialized. This is called in-line initialization of the data members and in many situations eliminates the declaration of the default constructor. When an object of the class clockType is declared without parameters, then the object is initialized using the in-line initialized values. If an object is declared with parameters, then the default values are overridden by the constructor with the parameters. For example, consider the following statements:

```cpp
clockType myTime;
clockType yourTime(3, 40, 18);
```

The hr, min, and sec of myTime are each set to 0, while the hr, min, and sec of yourTime are set to 3, 40, and 18, respectively.

At the time of the writing of this book, the compiler that we used to create and test code had not implemented this feature of C++11. Therefore, we will continue to include the default constructor in the definition of a class.

## Arrays of Class Objects (Variables) and Constructors

If a class has constructors and you declare an array of that class's objects, the class should have the default constructor. The default constructor is typically used to initialize each (array) class object.

For example, if you declare an array of 100 class objects, then it is impractical (if not impossible) to specify different constructors for each component. (We will further clarify this at the end of this section.)

Suppose that you have 100 employees who are paid on an hourly basis, and you need to keep track of their arrival and departure times. You can declare two arrays—arrivalTimeEmp and departureTimeEmp—of 100 components each, wherein each component is an object of type clockType.

Consider the following statement:

```cpp
clockType arrivalTimeEmp[100];      // Line 1
```

The statement in Line 1 creates the array of objects arrivalTimeEmp[0], arrivalTimeEmp[1], ..., arrivalTimeEmp[99], as shown in Figure 10-8.

![](img/aa84ba351d82a9d82a66bc1df372151c_728_0.png)

You can now use the functions of the class clockType to manipulate the time for each employee. For example, the following statement sets the arrival time, that is, hr, min, and sec, of the 50th employee to 8, 5, and 10, respectively (see Figure 10-9).

```cpp
arrivalTimeEmp[49].setTime(8, 5, 10); // Line 2
```

![](img/aa84ba351d82a9d82a66bc1df372151c_728_1.png)

To output the arrival time of each employee, you can use a loop, such as the following:

```cpp
for (int j = 0; j < 100; j++) // Line 3
{
   cout << "Employee " << (j + 1)
        << " arrival time: ";
   arrivalTimeEmp[j].printTime(); // Line 4
   cout << endl;
}
```

The statement in Line 4 outputs the arrival time of an employee in the form hr:min:sec.

To keep track of the departure time of each employee, you can use the array departureTimeEmp.

Similarly, you can use arrays to manage a list of names or other objects.

Before leaving our discussion of arrays of class objects, we would like to point out the following. The beginning of this section stated that if you declare an array of class objects and the class has constructor(s), then the class should have the default constructor. The compiler uses the default constructor to initialize the array of objects. If the array size is large, then it is impractical to specify a different constructor with parameters for each object. For a small-sized array, we can manage to specify a different constructor with parameters.

For example, the following statement declares clocks to be an array of two components. The member variables of the first component are initialized to 8, 35, and 42, respectively. The member variables of the second component are initialized to 6, 52, and 39, respectively.

```cpp
clockType clocks[2] = {clockType(8, 35, 42), clockType(6, 52, 39)};
```

In fact, the expression clockType (8, 35, 42) creates an anonymous object of the class clockType; initializes its member variables to 8, 35, and 42, respectively; and then uses a member-wise copy to initialize the object clocks[0].

Consider the following statement, which creates the object myClock and initializes its member variables to 10, 45, and 38, respectively. This is how we have been creating and initializing objects. In fact, the statement:

```cpp
clockType myClock(10, 45, 38);
```

is equivalent to the statement:

```cpp
clockType myClock = clockType(10, 45, 38);
```

However, the first statement is more efficient. It does not first require that an anonymous object be created and then member-wise copied in order to initialize myClock.

The main point that we are stressing here, and that we discussed in the preceding section, is the following: To avoid any pitfalls, if a class has constructor(s), it should also have the default constructor.

## Destructors

Like constructors, destructors are also functions. Moreover, like constructors, a destructor does not have a type. That is, it is neither a value-returning function nor a void function. However, a class can have only one destructor, and the destructor has no parameters. The name of a destructor is the tilde character (~), followed by the name of the class. For example, the name of the destructor for the class clockType is:

```cpp
~clockType();
```
