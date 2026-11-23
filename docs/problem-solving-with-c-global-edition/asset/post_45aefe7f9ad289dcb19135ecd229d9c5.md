
## Chapter 15 Inheritance 863

### 15.1 INHERITANCE BASICS 864
- Derived Classes 867
- Constructors in Derived Classes 875
- Pitfall: Use of Private Member Variables from the Base Class 878
- Pitfall: Private Member Functions Are Effectively Not Inherited 880
- The protected Qualifier 880
- Redefinition of Member Functions 883
- Redefining Versus Overloading 886
- Access to a Redefined Base Function 888

### 15.2 INHERITANCE DETAILS 889
- Functions That Are Not Inherited 889
- Assignment Operators and Copy Constructors in Derived Classes 890
- Destructors in Derived Classes 891

### 15.3 POLYMORPHISM 892
- Late Binding 893
- Virtual Functions in C++ 894
- Virtual Functions and Extended Type Compatibility 899
- Pitfall: The Slicing Problem 903
- Pitfall: Not Using Virtual Member Functions 904
- Pitfall: Attempting to Compile Class Definitions Without Definitions for Every Virtual Member Function 905
- Programming Tip: Make Destructors Virtual 905

- Chapter Summary 907
- Answers to Self-Test Exercises 907
- Practice Programs 911
- Programming Projects 914

## Chapter 16 Exception Handling 923

### 16.1 EXCEPTION-HANDLING BASICS 925
- A Toy Example of Exception Handling 925
- Defining Your Own Exception Classes 934
- Multiple Throws and Catches 934
- Pitfall: Catch the More Specific Exception First 938
- Programming Tip: Exception Classes Can Be Trivial 939
- Throwing an Exception in a Function 939
- Exception Specification 941
- Pitfall: Exception Specification in Derived Classes 943

### 16.2 PROGRAMMING TECHNIQUES FOR EXCEPTION HANDLING 944
- When to Throw an Exception 944
- Pitfall: Uncaught Exceptions 946
- Pitfall: Nested try-catch Blocks 946
- Pitfall: Overuse of Exceptions 946
- Exception Class Hierarchies 947
- Testing for Available Memory 947
- Rethrowing an Exception 948
- Chapter Summary 948
- Answers to Self-Test Exercises 948
- Practice Programs 950
- Programming Projects 951

## Chapter 17 Templates 955

### 17.1 TEMPLATES FOR ALGORITHM ABSTRACTION 956
- Templates for Functions 957
- Pitfall: Compiler Complications 961
- Programming Example: A Generic Sorting Function 963
- Programming Tip: How to Define Templates 967
- Pitfall: Using a Template with an Inappropriate Type 968

### 17.2 TEMPLATES FOR DATA ABSTRACTION 969
- Syntax for Class Templates 969
- Programming Example: An Array Class 972
- Chapter Summary 979
- Answers to Self-Test Exercises 979
- Practice Programs 983
- Programming Projects 983

## Chapter 18 Standard Template Library 987

### 18.1 ITERATORS 989
- using Declarations 989
- Iterator Basics 990
- Programming Tip: Use auto to Simplify Variable Declarations 994
- Pitfall: Compiler Problems 994
- Kinds of Iterators 996
- Constant and Mutable Iterators 1000
- Reverse Iterators 1001
- Other Kinds of Iterators 1002

### 18.2 CONTAINERS 1003
- Sequential Containers 1004
- Pitfall: Iterators and Removing Elements 1008
- Programming Tip: Type Definitions in Containers 1009
- Container Adapters stack and queue 1009
- Associative Containers set and map 1013
- Programming Tip: Use Initialization, Ranged For, and auto with Containers 1020
- Efficiency 1020

### 18.3 GENERIC ALGORITHMS 1021
- Running Times and Big-O Notation 1022
- Container Access Running Times 1025
- Nonmodifying Sequence Algorithms 1027
- Container Modifying Algorithms 1031
- Set Algorithms 1033
- Sorting Algorithms 1034
- Chapter Summary 1035
- Answers to Self-Test Exercises 1035
- Practice Programs 1037
- Programming Projects 1038

## APPENDICES

- 1 C++ Keywords 1045
- 2 Precedence of Operators 1046
- 3 The ASCII Character Set 1048
- 4 Some Library Functions 1049
- 5 Inline Functions 1056
- 6 Overloading the Array Index Square Brackets 1057
- 7 The this Pointer 1059
- 8 Overloading Operators as Member Operators 1062
- INDEX 1064
- CREDITS 1085

## Introduction to Computers and C++ Programming 1

### 1.1 COMPUTER SYSTEMS 32
- Hardware 32
- Software 37
- High-Level Languages 38
- Compilers 39
- History Note 42

### 1.2 PROGRAMMING AND PROBLEM-SOLVING 42
- Algorithms 42
- Program Design 45
- Object-Oriented Programming 46
- The Software Life Cycle 47

### 1.3 INTRODUCTION TO C++ 48
- Origins of the C++ Language 48
- A Sample C++ Program 49
- Pitfall: Using the Wrong Slash in \n 53
- Programming Tip: Input and Output Syntax 53
- Layout of a Simple C++ Program 54
- Pitfall: Putting a Space Before the #include File Name 56
- Compiling and Running a C++ Program 56
- Pitfall: Compiling a C++11 Program 57
- Programming Tip: Getting Your Program to Run 57

### 1.4 TESTING AND DEBUGGING 59
- Kinds of Program Errors 60
- Pitfall: Assuming Your Program Is Correct 61

> The whole of the development and operation of analysis are now capable of being executed by machinery. . . . As soon as an Analytical Engine exists, it will necessarily guide the future course of science.
> CHARLES BABBAGE (1792–1871)

## INTRODUCTION

In this chapter we describe the basic components of a computer, as well as the basic technique for designing and writing a program. We then show you a sample C++ program and describe how it works.

### 1.1 COMPUTER SYSTEMS

A set of instructions for a computer to follow is called a program. The collection of programs used by a computer is referred to as the **software** for that computer. The actual physical machines that make up a computer installation are referred to as **hardware**. As we will see, the hardware for a computer is conceptually very simple. However, computers now come with a large array of software to aid in the task of programming. This software includes editors, translators, and managers of various sorts. The resulting environment is a complicated and powerful system. In this book we are concerned almost exclusively with software, but a brief overview of how the hardware is organized will be useful.

#### Hardware

There are three main classes of computers: PCs, **workstations**, and **mainframes**. A **PC (personal computer)** is a relatively small computer designed to be used by one person at a time. Most home computers are PCs, but PCs are also widely used in business, industry, and science. A **workstation** is essentially a larger and more powerful PC. You can think of it as an “industrial-strength” PC. A **mainframe** is an even larger computer that typically requires some support staff and generally is shared by more than one user. The distinctions between PCs, workstations, and mainframes are not precise, but the terms are commonly used and do convey some very general information about a computer.

A **network** consists of a number of computers connected so that they may share resources such as printers and may share information. A network might contain a number of workstations and one or more mainframes, as well as shared devices such as printers.

For our purposes in learning programming, it will not matter whether you are working on a PC, a mainframe, or a workstation. The basic configuration of the computer, as we will view it, is the same for all three types of computers.

The hardware for most computer systems is organized as shown in Display 1.1. The computer can be thought of as having five main components: the input device(s), the output device(s), the processor (also called the CPU, for central processing unit), the main memory, and the secondary memory. The processor, main memory, and secondary memory are normally housed in a single cabinet. The processor and main memory form the heart of a computer and can be thought of as an integrated unit. Other components connect to the main memory and operate under the direction of the processor. The arrows in Display 1.1 indicate the direction of information flow.

An input device is any device that allows a person to communicate information to the computer. Your primary input devices are likely to be a keyboard and a mouse.

An output device is anything that allows the computer to communicate information to you. The most common output device is a display screen, referred to as a monitor. Quite often, there is more than one output device. For example, in addition to the monitor, your computer probably is connected to a printer for producing output on paper. The keyboard and monitor are sometimes thought of as a single unit called a terminal.

#### DISPLAY 1.1 Main Components of a Computer

![](img/c90b04008604404dac5baf37159858ca_34_0.png)
