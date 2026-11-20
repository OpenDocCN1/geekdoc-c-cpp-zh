
The destructor automatically executes when the class object goes out of scope. The use of destructors is discussed in subsequent chapters.

## Data Abstraction, Classes, and Abstract Data Types

For the car that we drive, most of us want to know how to start the car and drive it. Most people are not concerned with the complexity of how the engine works. By separating the design details of a car's engine from its use, the manufacturer helps the driver focus on how to drive the car. Our daily life has other similar examples. For the most part, we are concerned only with how to use certain items, rather than how they work.

Separating the design details (that is, how the car's engine works) from its use is called abstraction. In other words, abstraction focuses on what the engine does and not on how it works. Thus, abstraction is the process of separating the logical properties from the implementation details. Driving the car is a logical property; the construction of the engine constitutes the implementation details. We have an abstract view of what the engine does but are not interested in the engine's actual implementation.

Abstraction can also be applied to data. Earlier sections of this chapter defined a data type clockType. The data type clockType has three member variables and the following basic operations:

- Set the time.
- Return the time.
- Print the time.
- Increment the time by one second.
- Increment the time by one minute.
- Increment the time by one hour.
- Compare two times to see whether they are equal.

The actual implementation of the operations, that is, the definitions of the member functions of the class clockType, was postponed.

Data abstraction is defined as a process of separating the logical properties of the data from its implementation. The definition of clockType and its basic operations are the logical properties; the storing of clockType objects in the computer and the algorithms to perform these operations are the implementation details of clockType.

**Abstract data type (ADT):** A data type that separates the logical properties from the implementation details.

Like any other data type such as `int`, an ADT has three things associated with it: the name of the ADT, called the **type name**; the set of values belonging to the ADT, called the **domain**; and the set of **operations** on the data. (For example, for the data type `int`, the type name is `int`, the domain is the set of integers between -2147483648 and 2147483647 (inclusive), and the operations on `int` type are +, -, *, /, and %.) Following these conventions, we can define the `clockType` ADT as follows:

```
dataTypeName
clockType
domain
Each clockType value is a time of day in the form of hours,
minutes, and seconds.
operations
Set the time.
Return the time.
Print the time.
Increment the time by one second.
Increment the time by one minute.
Increment the time by one hour.
Compare the two times to see whether they are equal.
```

## EXAMPLE 10-7

A list is defined as a set of values of the same type. Because all values in a list are of the same type, a convenient way to represent and process a list is to use an array. You can define a list as an ADT as follows:

```
dataTypeName
listType
domain
Every listType value is an array of, say, 1000 numbers
operations
Check to see whether the list is empty.
Check to see whether the list is full.
Search the list for a given item.
Delete an item from the list.
Insert an item in the list.
Sort the list.
Destroy the list.
Print the list.
```

The next obvious question is how to implement an ADT in a program. To implement an ADT, you must represent the data and write algorithms to perform the operations.

We previously used classes to group data and functions together. Furthermore, our definition of a class consisted only of the specifications of the operations; functions to implement the operations were written separately. Thus, we see that classes are a convenient way to implement an ADT. In fact, in C++, classes were specifically designed to handle ADTs.

Next, we define the class listType to implement a list as an ADT. Typically in a list, not only do we store the elements, but we also keep track of the number of elements in the list. Therefore, our class listType has two member variables: one to store the elements and another to keep track of the number of elements in the list. The following class, listType, defines the list as an ADT.

```
class listType
{
public:
    bool isEmptyList() const;
    bool isFullList() const;
    int search(int searchItem) const;
    void insert(int newElement);
    void remove(int removeElement);
    void destroyList();
    void printList() const;
    listType(); //constructor

private:
    int list[1000];
    int length;
};
```

Figure 10-10 shows the UML class diagram of the class listType.

![](img/aa84ba351d82a9d82a66bc1df372151c_732_0.png)

FIGURE 10-10 UML class diagram of the class listType

## A struct Versus a class

Chapter 9 defined a struct as a fixed collection of components, wherein the components can be of different types. This definition of components in a struct included only member variables. However, a C++ struct is very similar to a C++ class. As with a class, members of a `struct` can also be functions, including constructors and a destructor. The only difference between a `struct` and a `class` is that, by default, all members of a `struct` are public, and all members of a `class` are private. You can use the member access specifier `private` in a `struct` to make a member `private`.

In C, the definition of a `struct` is similar to the definition of a `struct` in C++, as given in Chapter 9. Because C++ evolved from C, the standard C-structs are perfectly acceptable in C++. However, the definition of a `struct` in C++ was expanded to include member functions and constructors and destructors. In the future, because a `class` is a syntactically separate entity, specially designed to handle an ADT, the definition of a `class` may evolve in a completely different way than the definition of a C-like `struct`.

Both C++ `classes` and `structs` have the same capabilities. However, most programmers restrict their use of structures to adhere to their C-like structure form and thus do not use them to include member functions. In other words, if all of the structure variables of a `class` are public and the `class` has no member functions, you typically use a `struct` to group these member variables. This is, in fact, how it is done in this book.

## Information Hiding

The previous section defined the `class clockType` to implement the time in a program. We then wrote a program that used the `class clockType`. In fact, we combined the `class clockType` with the function definitions to implement the operations and the function `main` so as to complete the program. That is, the specification and implementation details of the `class clockType` were directly incorporated into the program.

Is it a good practice to include the specification and implementation details of a class in the program? Definitely not. There are several reasons for not doing so. Suppose the definition of the class and the definitions of the member functions are directly included in the user's program. The user then has direct access to the definition of the class and the definitions of the member functions. Therefore, the user can modify the operations in any way the user pleases. The user can also modify the member variables of an object in any way the user pleases. Thus, in this sense, the `private` member variables of an object are no longer `private` to the object.

If several programmers use the same object in a project and if they have direct access to the internal parts of the object, there is no guarantee that every programmer will use the same object in exactly the same way. Thus, we must hide the implementation details. The user should know only what the object does, not how it does it. Hiding the implementation details frees the user from having to fit this extra piece of code in the program. Also, by hiding the details, we can ensure that an object will be used in exactly the same way throughout the project. Furthermore, once an object has been written, debugged, and tested properly, it becomes (and remains) error-free.
