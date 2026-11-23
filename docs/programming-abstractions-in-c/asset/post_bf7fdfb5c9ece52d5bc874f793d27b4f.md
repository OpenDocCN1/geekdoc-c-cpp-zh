
The advantage of this strategy is that either region can grow as needed until all of the available memory is filled.

The ability to allocate memory from the heap when you need it turns out to be an extremely useful technique that has widespread application to programming. For example, all the collection classes use the heap to store their elements, because dynamic allocation is essential to creating data structures that can expand as needed. Later in this chapter, you’ll have a chance to build a simplified version of one of those collection classes. Before doing so, however, it is important to learn the underlying mechanics of dynamic allocation and how the process works.

## The new operator

C++ uses the **new** operator to allocate memory from the heap. In its simplest form, the **new** operator takes a type and allocates space for a variable of that type located in the heap. For example, if you want to allocate an integer in the heap, you call

```
int *ip = new int;
```

The call to the **new** operator returns the address of a storage location in the heap that has been set aside to hold an integer. If the first free word in the heap is located at address 1000, the variable **ip** in the current stack frame will be assigned the address of that memory word, as follows:

![](img/0b1a45d6f24e03accf8c3b950de16661_538_0.png)

Conceptually, the local variable **ip** on the stack points to the newly allocated word on the heap. That relationship becomes clearer if you indicate the relationship with an arrow rather than an address, as follows:

![](img/0b1a45d6f24e03accf8c3b950de16661_538_1.png)

The contents of the memory locations are the same. The only change is in how you draw the picture.

Once you have allocated the space for the integer value in heap memory, you can refer to that integer by dereferencing the pointer. For example, you can store the integer 42 into that word by executing the statement

```
*ip = 42;
```

which leaves memory looking like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_538_2.png)

You can also use the new operator to allocate objects on the heap. If you use only the class name, as in

```
Rational *rp = new Rational;
```

C++ allocates space for a Rational object on the heap and invokes the default constructor, creating the following state in memory:

![](img/0b1a45d6f24e03accf8c3b950de16661_539_0.png)

If you supply arguments after the type name, C++ will call the matching version of the constructor. The declaration

```
Rational *rp = new Rational(2, 3);
```

therefore creates the following state:

![](img/0b1a45d6f24e03accf8c3b950de16661_539_1.png)

## Dynamic arrays

The new operator also makes it possible to allocate space for an array in the heap, which is called a dynamic array. To allocate space for a dynamic array, you follow the type name with the desired number of elements enclosed in square brackets. Thus, the declaration

```
double *array = new double[3];
```

initializes array so that it points to a contiguous block of memory large enough to hold three doubles, like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_539_2.png)

The variable array is now a fully functioning array whose storage lives in the heap rather than on the stack. You can assign values to the elements of array, which are then stored in the appropriate cells in the heap.

## Freeing memory

Although they are getting larger all the time, computer memory systems are finite in size. As a result, the heap will eventually run out of space. When this occurs, the new operator will be unable to allocate a block of the requested size. Failure to fulfill an allocation request is such a serious error that there is usually nothing the program can do to recover.

The best strategy to ensure that you don't run out of memory is to free any heap storage when you are finished using it. To this end, C++ includes the operator delete, which takes a pointer previously allocated by new and frees the memory associated with that pointer. If, for example, you determine that you are completely finished using the storage allocated for ip, you can free that storage by calling

```
delete ip;
```

If the heap memory is an array, you need to add square brackets after the delete keyword. Thus, when you are finished using array in the earlier example, you can free its memory by executing the statement

```
delete[] array;
```

Knowing when to free a piece of memory is not an easy task, particularly as programs become large. If several parts of a program share some data structure that has been allocated in the heap, it may not be possible for any single part to recognize that the memory is no longer needed. For simple programs that run only until they produce the desired results, it is often a reasonable strategy to allocate whatever memory you need without bothering to free it again. Doing so, however, is likely to create a dangerous habit. If some other programmer tries to use your code in a long-running application, the fact that you were careless with memory will become a serious problem. It is therefore good practice to make sure that you at some point free any heap storage that you allocate. When a program fails to free its unused heap storage, that program is said to contain a memory leak.

Increasingly, programming languages are adopting garbage collection as a strategy for memory management. As a general principle, it is worth sacrificing some amount of processing time to save a lot of programmer time. Processors, after all, are cheap, and programmers are expensive. C++, however, dates from an earlier era. For better or worse, the designers of C++ decided to leave the responsibility for freeing heap memory in the hands of the programmers instead of delegating that task to an automatic process.

Fortunately, those designers made up for the lack of garbage collection by offering programmers a different strategy for memory management that simplifies the problem enormously. In C++, each class is allowed to specify what happens when an object of that class disappears. In well-designed C++ applications, each class takes responsibility for its own heap storage, thereby freeing clients from the nearly impossible task of remembering exactly what heap storage is currently active. Learning to use this strategy effectively is one of the most important techniques you need to master as a C++ programmer, so it is worth paying particular attention to the following section, which describes this approach in detail.

## Destructors

As you know from the examples you have already seen, C++ classes typically define one or more constructors that initialize an object. Each class can also define a destructor, which is called automatically when an object of that class disappears. This destructor can perform a variety of cleanup operations. It can, for example, close any files the object has opened. The most important role for a destructor, however, is freeing any heap memory created by that object.

In C++, the destructor has the same name as the class preceded by the tilde character ~. Thus, if you needed to define a destructor for a class named MyClass, the prototype in the interface would look like this:

```
~MyClass();
```

As with the constructors, the destructor does not include a result type. Unlike constructors, the destructor cannot be overloaded. Each class has only one destructor, which takes no arguments.

In C++, objects disappear in several different ways. In most cases, objects are declared as local variables within some function, which means that they are allocated on the stack. Those objects disappear when the function returns. That means that their destructor is automatically called at that same time, which gives the class definition the chance to free any heap memory that it allocated during that object's lifetime. In most C++ documentation, local variables that disappear when a function returns are said to go out of scope.
