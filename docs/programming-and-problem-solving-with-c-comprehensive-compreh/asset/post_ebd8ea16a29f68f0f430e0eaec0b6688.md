
can be passed by value. Because a struct is passed by value, when an array is a field within a struct, its values are copied along with all of the other members. The same is true when an array is passed as a member of a class.

## 12 Classes and Abstraction

### KNOWLEDGE GOALS

- To understand the difference between specification and implementation of an abstract data type.
- To understand the concepts of encapsulation and abstraction.
- To understand how control and data abstraction facilitate modifiability and reuse.
- To understand the basic class design principles.
- To understand how encapsulation and information hiding are enforced by the C++ compiler.

### SKILL GOALS

*To be able to:*

- Declare a C++ class type.
- Declare class objects, given the declaration of a class type.
- Write client code that invokes class member functions.
- Implement class member functions.
- Organize the code for a C++ class into two files: the specification (.h) file and the implementation file.
- Write a C++ class constructor.

Chapter 9 introduced the concept of control abstraction, in which the outward operation of a function is separated from its internal implementation. In the last two chapters, we learned how to define and use new data types. In this chapter, we add the analogous concept of data abstraction, the separation of a data type's logical properties from its implementation. Data abstraction, when combined with control abstraction, is embodied by the concept of the abstract data type.

We first revisit the idea of abstract data types, and then introduce the C++ language feature through which we can implement them: the class. Using classes, we bind data and actions together into self-contained entities called objects—which is the foundation of object-oriented programming.

### 12.1 Abstract Data Types

We live in a complex world. Throughout the course of each day, we are constantly bombarded with information, facts, and details. To cope with complexity, the human mind engages in abstraction—the act of separating the essential qualities of an idea or object from the details of how it works or is composed.

With abstraction, we focus on the what, not the how. For example, our understanding of automobiles is largely based on abstraction. Most of us know what the engine does (it propels the car), but fewer of us know—or want to know—precisely how the engine works internally. Abstraction allows us to discuss, think about, and use automobiles without having to know everything about how they work.

In the world of software design, it is now recognized that abstraction is an absolute necessity for managing immense, complex software projects. In introductory computer science courses, programs are usually small (perhaps 50 to 200 lines of code) and understandable in their entirety by one person. By comparison, large commercial software products composed of hundreds of thousands—even millions—of lines of code cannot be designed, understood, or tested thoroughly without abstraction in various forms. To manage complexity, software developers regularly use two important abstraction techniques: control abstraction and data abstraction.

In Chapter 9, we defined control abstraction as the separation of the logical properties of an action from its implementation. We engage in control abstraction whenever we write a function that reduces a complicated algorithm to an abstract action performed by a function call. By invoking a library function, as in the expression 4.6 + sqrt(x), we depend only on the function's specification, a written description of what it does. We can use the function without having to know its implementation (the algorithms that accomplish the result). By invoking the sqrt function, our program is less complex because all the details involved in computing square roots remain hidden.

Abstraction techniques also apply to data. Every data type consists of a set of values (the domain) along with a collection of allowable operations on those values. As we mentioned in the introduction to this chapter, data abstraction is the separation of a data type's logical properties from its implementation details. Data abstraction comes into play when we need a data type that is not built into the programming language. We then define the new type as an **abstract data type (ADT)**, concentrating only on its logical properties and deferring the details of its implementation.

> Abstract data type A data type whose properties (domain and operations) are specified independently of any particular implementation.

As with control abstraction, an abstract data type has both a specification (the *what*) and an implementation (the *how*). The specification of an ADT describes the characteristics of the data values as well as the behavior of each of the operations on those values. The user of the ADT needs to understand only the specification, not the implementation, to use it.

Here's a very informal specification of a list ADT that contains integer numbers:

```
TYPE
IntList
DOMAIN
Each IntList value is a collection of up to 100 separate integer numbers.
OPERATIONS
Create a list.
Insert an item into the list.
Delete an item from the list.
Search the list for an item.
Return the current length of the list.
Sort the list into ascending order.
Print the list.
```

Notice the complete absence of implementation details. We have not mentioned how the data might actually be stored in a program (it could be in an array, or on a file, or in a struct) or how the operations might be implemented (for example, the length operation could keep the number of elements in a variable, or it could count the elements each time it is called). Concealing the implementation details reduces complexity for the user and also shields the user from changes in the implementation.

Following is the specification of another ADT, one that might be useful for representing TimeOfDay in a program.

### TYPE

TimeOfDay

### DOMAIN

Each TimeOfDay value is a time of day in the form of hours, minutes, and seconds.

### OPERATIONS

- Create a time object.
- Print (or write) the time.
- Return an object containing the time, incremented by one second.
- Compare two times for equality.
- Determine if one time is “less than” (comes before) another.

Although we refer to “time” in our informal list of operations, we are careful to call this ADT “TimeOfDay” to differentiate it from elapsed time, which also might be a useful ADT.

The specification of an ADT defines data values and operations in an abstract form that can be given as documentation to both the user and the programmer. Ultimately, of course, the ADT must be implemented in program code. To implement an ADT, the programmer must do two things:

1. Choose a concrete **data representation** of the abstract data, using data types that already exist.

Data representation The concrete form of data used to represent the abstract values of an abstract data type.

2. Implement each of the allowable operations in terms of program instructions.

To implement the IntList ADT, we could choose a concrete data representation consisting of a record with two items: a 100-element array in which to store the items and an int variable that keeps track of the number of items in the list. To implement the IntList operations, we must create algorithms based on the chosen data representation.

To implement the TimeOfDay ADT, we might use three int variables for the data representation—one for the hours, one for the minutes, and one for the seconds. Alternatively, we might use three strings as the data representation. Or we might keep the TimeOfDay as seconds and convert the TimeOfDay to hours, minutes, and seconds as needed. The specification of the ADT does not confine us to any particular data representation. As long as we satisfy the specification, we are free to choose among the various alternative data representations and their associated algorithms. Our choice may be based on time efficiency (the speed at which the algorithms execute), space efficiency (the economical use of memory space), or simplicity and readability of the algorithms. Over time, you will acquire knowledge and experience that will help you decide which implementation is best for a particular context.

### THEORETICAL FOUNDATIONS

### Categories of Abstract Data Type Operations

![](img/bd41361c8cd4e736eeb035c1237fbe0f_803_0.png)

In general, the basic operations associated with an abstract data type fall into one of three categories: constructors, transformers, and observers.

- **Constructor** An operation that initializes a new instance (variable) of an ADT
- **Transformer** An operation that changes the value of the ADT; also known as a mutator.
- **Observer** An operation that allows us to observe the state of an instance of an ADT without changing it; also known as an accessor.
