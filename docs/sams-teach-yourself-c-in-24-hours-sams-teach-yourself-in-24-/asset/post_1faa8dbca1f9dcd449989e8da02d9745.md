
- 2. In the code template <class T>, what is the T?
  - A. The parameterized type
  - B. A member variable
  - C. A class identifier

- 3. In the ParamList program (Listing 23.1), how does the compiler know when to destroy the objects contained within the linked list?
  - A. It occurs automatically.
  - B. The linked lists fall out of scope.
  - C. The linked list must delete them.

## Answers

- 1. B. The compiler knows because the prefix template <class T> is used.

- 2. A. The T will appear in the class wherever a specific data type would have appeared in a normal class.

- 3. C. When the main function exits, the linked lists fall out of scope, and the destructor for that class is called. Because the individual (contained) objects are dynamically allocated, it is up to the linked list to delete them also.

## Activities

- 1. Compare the ParamList program in Listing 23.1 to the LinkedList program in Listing 19.1 and note all the differences.

- 2. Extend the ParamList program by adding a Dog class. Store it in a linked list and treat it just like Cat objects in the main() function.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

## Dealing with Exceptions and Error Handling

### What You'll Learn in This Hour:

- What exceptions are
- How exceptions are used and what issues they raise
- How to create bug-free code
- Where to go from here

## Bugs, Errors, Mistakes, and Code Rot

The code you've seen in this book was created for illustrative purposes. It has purposely not dealt with errors so you won't be distracted from the central issues being presented. Real-world programs, on the other hand, must take error conditions into consideration. In fact, in real-world programs, anticipating and handling errors can account for the largest part of the code!

It has been said that if cities were built like software is built, the first woodpecker to come along would level civilization. Too many commercial programs from some of the biggest vendors in the business have bugs. Serious bugs.

Although this is true, that does not make it acceptable. Writing robust, bug-free programs should be the number-one priority of anyone serious about programming. The biggest expense in many major programming efforts is testing, finding, and fixing bugs.

There are a number of discrete kinds of bugs that can trouble a program. The first is poor logic. The program does just what you asked, but you haven't thought through the algorithms properly. The second is syntactic: You used the wrong idiom, function, or structure. These two are the most common, and they are the ones most programmers are on the lookout for. Far harder to find are subtle bugs that pop up only when the user does something unexpected. These little logic bugs can lurk until they're finally encountered and the program blows up.

Research and real-world experience have consistently shown that the later in the development process you find a problem, the more it costs to fix it. The least expensive problems or bugs to fix are the ones you manage to avoid creating. The next cheapest are those that the compiler spots. The C++ standards force compilers to put a lot of energy into reporting more and more errors at compile time.

Bugs that are compiled but caught at the first test—those that crash every time—are less expensive to find and fix than those that are only crash once in a while.

A bigger problem than logic or syntactic bugs is unnecessary fragility: Your program works just fine if the user enters a number when you ask for one, but it crashes if the user enters letters. Other programs crash if they run out of memory, or if the floppy disk is left out of the drive, or if the modem drops the line.

To combat this kind of fragility, programmers strive to make their programs bulletproof. A bulletproof program is one that can handle anything that comes up at run-time, from bizarre user input to running out of memory. If you watch out and prepare for these things, you can avoid a crash.

It is important to distinguish among bugs. Some arise because the programmer made a mistake in syntax. There also are logic errors that arise because the programmer misunderstood the problem or how to solve it. Finally, other exceptions arise because of unusual but predictable problems such as running out of resources (memory or disk space).

## Handling the Unexpected

Programmers use design reviews and exhaustive testing to find logic errors.

Exceptions are different, however. You can't eliminate exceptional circumstances; you only can prepare for them. For example, user computers will run out of memory from time to time. That's not something a programmer can prevent. Programs only can respond to when it occurs, using one of these approaches:

- Crash the program.
- Inform the user and exit gracefully.
- Inform the user and allow the user to try to recover and continue.
- Take corrective action and continue without disturbing the user.

Although it is not necessary or even desirable for every program you write to automatically and silently recover from all exceptional circumstances, it is clear that you must do better than crashing.

C++ exception handling provides a type-safe, integrated technique for coping with the predictable but unusual conditions that arise while running a program.

## Exceptions

In C++, an exception is an object that is passed from the area of code where a problem occurs to the part of the code that is going to handle the problem. When an exception occurs it is said to be thrown. When an exception is handled, it is said to be caught.

The type of the exception determines which area of code will handle the problem; and the contents of the object thrown, if any, may be used to provide feedback to the user.

The basic idea behind exceptions is fairly straightforward:

- The actual allocation of resources (for example, the allocation of memory or the locking of a file) is usually done at a very low level in the program.
- The logic of what to do when an operation fails, memory cannot be allocated, or a file cannot be locked is usually high in the program, with the code for interacting with the user.
- Exceptions provide an express path from the code that allocates resources to the code that can handle the error condition. If there are intervening layers of functions, they are given an opportunity to clean up memory allocations, but are not required to include code whose only purpose is to pass along the error condition.

## How Exceptions Are Used

A try block is created to surround areas of code that might have a problem. It is a block, surrounded by braces, in which an exception might be thrown. For example:

```
try
{
    someDangerousFunction();
}
```

A catch block is the block immediately following a try block, in which exceptions are handled. For example:

```
try
{
    someDangerousFunction();
}
catch(outOfMemory)
{
    // take action to recover from low memory condition
}
catch(fileNotFound)
{
    // take action when a file is not found
}
```

The basic steps in using exceptions are these:

- 1. Identify those areas of the program in which you begin an operation that might raise an exception, and put them in try blocks.
- 2. Create catch blocks to catch the exceptions if they are thrown, to clean up allocated memory, and to inform the user as appropriate.

The Exception program in Listing 24.1 illustrates the use of both try blocks and catch blocks.

> By the Way
> When an exception is thrown (or raised), control transfers to the catch block immediately following the current try block.

## LISTING 24.1 The Full Text of Exception.cpp

```
1: #include <iostream>
2:
3: const int defaultSize = 10;
4:
5: // define the exception class
6: class XBoundary
7: {
8: public:
9:    XBoundary() {}
10:   ~XBoundary() {}
11: private:
12: };
13:
14: class Array
15: {
16: public:
17:   // constructors
18:   Array(int size = defaultSize);
19:   Array(const Array &rhs);
20:   ~Array() { delete [] pType; }
21:
22:   // operators
23:   Array& operator=(const Array&);
```
