
- Testing and Debugging
- Summary
- Quick Check Answers
- Exam Preparation Exercises
- Programming Warm-Up Exercises
- Programming Problems
- Case Study Follow-Up

## 15 Inheritance, Polymorphism, and Object-Oriented Design

### 15.1 Object-Oriented Programming

### 15.2 Inheritance

- An Analogy
- Inheritance and the Object-Oriented Design Process
- Deriving One Class from Another Class
- Specification of the **ExpandedEntry** Class
- Implementation of the **ExpandedEntry** Class
- Constructor Execution Order

### Software Maintenance Case Study: Extending **TimeOfDay** with Support for a Time Zone

### 15.3 Dynamic Binding and Virtual Functions

- The Slicing Problem
- Virtual Functions

### 15.4 Object-Oriented Design

- Brainstorming
- Filtering
- Scenario Exploration
- Responsibility Algorithms
- A Final Word

### 15.5 Implementing a Design

### Problem-Solving Case Study: Creating an Appointment Calendar

- Testing and Debugging
- Summary
- Quick Check Answers
- Exam Preparation Exercises
- Programming Warm-Up Exercises
- Programming Problems
- Case Study Follow-Up

## 16 Templates, Operator Overloading, and Exceptions

### 16.1 Template Classes

- Defining a Class Template
- Instantiating a Class Template
- Another Way of Implementing Incoming Parameters: const
- References
- Organization of Program Code
- A Word of Caution

### 16.2 Generic Functions

- Function Overloading
- Defining a Function Template Outside a Class
- Instantiating a Function Template

### 16.3 Operator Overloading

- Using `this`

### 16.4 Exceptions

- The throw Statement
- The try-catch Statement
- Nonlocal Exception Handlers
- Rethrowing an Exception
- Standard Exceptions
- Software Maintenance Case Study: Adding Exceptions to the Date Class
- Problem-Solving Case Study: Starship Weight and Balance
- Testing and Debugging
- Summary
- Quick Check Answers
- Exam Preparation Exercises
- Programming Warm-Up Exercises
- Programming Problems
- Case Study Follow-Up

## 17 Introduction to Data Structures Using the Standard Template Library

### 17.1 Abstract Data Structures versus Implementations

### 17.2 Additional Linear Structures

- Stacks
- Queues
- Priority Queues

### 17.3 Bidirectional Linear Structures

- Bidirectional Lists
- Deques

### 17.4 An Introduction to the STL

- Iterators
- The vector Template
- The list Template
- The stack Template
- The queue Template
- The priority_queue Template
- The deque Template

### Software Maintenance Case Study: Appointment Calendar Using STL List

### 17.5 Nonlinear Structures

- Binary Trees
- Hash Tables

### 17.6 Associative Containers

- The set Template
- The map Template

### Problem-Solving Case Study: Creating a Deck of Cards

- Testing and Debugging
- Summary
- Quick Check Answers
- Exam Preparation Exercises
- Programming Warm-Up Exercises
- Programming Problems
- Case Study Follow-Up

## 18 Recursion

### 18.1 What Is Recursion?

### 18.2 Recursive Algorithms with Simple Variables

### 18.3 Towers of Hanoi

### 18.4 Recursive Algorithms with Structured Variables

- Software Maintenance Case Study: Substituting Binary Search for Linear Search

### 18.5 Recursion Using Pointer Variables

- Printing a Dynamic Linked List in Reverse Order
- Copying a Dynamic Linked List

### 18.6 Recursion or Iteration?

### Problem-Solving Case Study: Quicksort

- Testing and Debugging
- Summary
- Quick Check Answers
- Exam Preparation Exercises
- Programming Warm-Up Exercises
- Programming Problems
- Case Study Follow-Up

## Appendices

### Appendix A: Reserved Words

### Appendix B: Operator Precedence

### Appendix C: A Selection of Standard Library Routines

### Appendix D: Using This Book with a Prestandard Version of C++

### Appendix E: Character Sets

### Appendix F: Program Style, Formatting, and Documentation

### Appendix G: More on Floating-Point Numbers

### Appendix H: Using C Strings

### Appendix I: C++ char Constants

### Index

## Preface

## Introduction to the Comprehensive Sixth Edition

The first five editions of Programming and Problem Solving with C++ have consistently been among the best-selling computer science textbooks in the United States. These editions, as well as the Java, Ada, and Pascal versions, have been accepted widely as model textbooks for ACM/IEEE-recommended curricula for the CS1/C101 course, and for the Advanced Placement exam in computer science.

Throughout the successive editions of this book, one thing has not changed: our commitment to the student. As always, our efforts are directed toward making the sometimes difficult concepts of computer science more accessible to all students. This edition of Programming and Problem Solving with C++ continues to reflect our philosophy that a textbook should be like a guide, blazing a trail and leading its readers through territory that can initially seem difficult to navigate.

### Changes to the Sixth Edition

Programming and Problem Solving with C++, Comprehensive Sixth Edition continues to offer expanded coverage with the goal of making the book suitable for use across two terms, thereby providing greater value for students.

In this edition we have replaced the use of function-notation casting with the more modern static_cast<type> throughout the text. The Quick Check exercises now appear at the end of each section with their answers following the chapter summary. We have moved coverage of pointers so that Chapter 10 now introduces pointers and reference types, while Chapter 11 adds coverage of using pointers with arrays plus dynamic allocation and deallocation of memory. Also added in Chapter 11 is a new section on C strings and using them in combination with the C++ string class. We have not yet adopted features of the C++11 standard because many users are still working with C++03.

### Pedagogical Approach

Our approach, as always, is to provide a gradual layering of concepts, rather than piling on details and related alternatives that can be overwhelming. For example, many texts begin by introducing numeric types. Instead, we start with char and string types in Chapter 2 so that students can focus on the mechanics of constructing a C++ program that performs basic output and quickly get a working demonstration running. Once they are comfortable with the basics, in Chapter 3 we add numeric types. By separating the conceptual hurdles of statement and program syntax from the complexities of types that involve numeric precision, signedness, casting and precedence, we make it possible for more students to succeed early in the course.

Based on the research of Elliot Soloway with novice programmers, we continue to initially cover selection using only the If statement, and loops using only the While statement. However, because many instructors like to cover all selection control structures together and all looping control structures together, the chapter on additional control structures is directly after the chapters on selection and looping.

Similarly, students find it easier to comprehend the struct type, with its named fields that can mix types, than the array type with indexes that often involve arithmetic expressions for access. Thus, Chapter 10 introduces struct and union types, whereas arrays are deferred to Chapter 11. We also present simple uses of pointers and reference types in Chapter 10 and defer usage of pointers with arrays and dynamic allocation until Chapter 11 so that students can become comfortable with indirect access prior to working with values on the heap.

Recognizing that many students learn programming from mimicking existing solutions, we include numerous short example programs in every chapter. These programs illustrate chapter concepts in a more complete context than code segments and appear immediately after the introduction of new concepts. We have also organized chapters so that the discussion moves more quickly from a concept to its practical application early in the chapter, before moving on to related concepts. Chapters thus offer a series of concrete examples that serve as intermediate waypoints on the path to the major case studies.

### C++ and Object-Oriented Programming

Some educators reject C and C++ as too permissive and too conducive to writing
