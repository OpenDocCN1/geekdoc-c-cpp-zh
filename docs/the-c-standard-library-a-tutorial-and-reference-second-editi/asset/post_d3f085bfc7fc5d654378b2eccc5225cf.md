
## 17 Numerics

- 17.1 Random Numbers and Distributions
  - 17.1.1 A First Example
  - 17.1.2 Engines
  - 17.1.3 Engines in Detail
  - 17.1.4 Distributions
  - 17.1.5 Distributions in Detail
- 17.2 Complex Numbers
  - 17.2.1 Class complex<> in General
  - 17.2.2 Examples Using Class complex<>
  - 17.2.3 Operations for Complex Numbers
  - 17.2.4 Class complex<> in Detail
- 17.3 Global Numeric Functions
- 17.4 Valarrays

## 18 Concurrency

- 18.1 The High-Level Interface: async() and Futures
  - 18.1.1 A First Example Using async() and Futures
  - 18.1.2 An Example of Waiting for Two Tasks
  - 18.1.3 Shared Futures
- 18.2 The Low-Level Interface: Threads and Promises
  - 18.2.1 Class std::thread
  - 18.2.2 Promises
  - 18.2.3 Class packaged_task<>
  - 18.2.4 Starting a Thread in Detail
- 18.3.1 async() in Detail
- 18.3.2 Futures in Detail
- 18.3.3 Shared Futures in Detail
- 18.3.4 Class std::promise in Detail
- 18.3.5 Class std::packaged_task in Detail
- 18.3.6 Class std::thread in Detail
- 18.3.7 Namespace this_thread
- 18.4 Synchronizing Threads, or the Problem of Concurrency
  - 18.4.1 Beware of Concurrency!
  - 18.4.2 The Reason for the Problem of Concurrent Data Access
  - 18.4.3 What Exactly Can Go Wrong (the Extent of the Problem)
  - 18.4.4 The Features to Solve the Problems

### 18.5 Mutexes and Locks 989

- 18.5.1 Using Mutexes and Locks 989
- 18.5.2 Mutexes and Locks in Detail 998
- 18.5.3 Calling Once for Multiple Threads 1000

### 18.6 Condition Variables 1003

- 18.6.1 Purpose of Condition Variables 1003
- 18.6.2 A First Complete Example for Condition Variables 1004
- 18.6.3 Using Condition Variables to Implement a Queue for Multiple Threads 1006
- 18.6.4 Condition Variables in Detail 1009

### 18.7 Atomics 1012

- 18.7.1 Example of Using Atomics 1012
- 18.7.2 Atomics and Their High-Level Interface in Detail 1016
- 18.7.3 The C-Style Interface of Atomics 1019
- 18.7.4 The Low-Level Interface of Atomics 1019

## 19 Allocators 1023

- 19.1 Using Allocators as an Application Programmer 1023
- 19.2 A User-Defined Allocator 1024
- 19.3 Using Allocators as a Library Programmer 1026

## Bibliography 1031

- Newsgroups and Forums 1031
- Books and Web Sites 1032

## Index 1037

## Preface to the Second Edition

I never thought that the first edition of this book would sell so long. But now, after twelve years, it’s time for a new edition that covers C++11, the new C++ standard.

Note that this means more than simply adding new libraries. C++ has changed. Almost all typical applications of parts of the library look a bit different now. This is not the result of a huge language change. It’s the result of many minor changes, such as using rvalue references and move semantics, range-based for loops, auto, and new template features. Thus, besides presenting new libraries and supplementary features of existing libraries, almost all of the examples in this book were rewritten at least partially. Nevertheless, to support programmers who still use “old” C++ environments, this book will describe differences between C++ versions whenever they appear.

I learned C++11 the hard way. Because I didn’t follow the standardization as it was happening I started to look at C++11 about two years ago. I really had trouble understanding it. But the people on the standardization committee helped me to describe and present the new features as they are intended to be used now.

Note, finally, that this book now has a problem: Although the book’s size grew from about 800 to more than 1,100 pages, I still can’t present the C++ standard library as a whole. The library part of the new C++11 standard alone now has about 750 pages, written in very condensed form without much explanation. For this reason, I had to decide which features to describe and in how much detail. Again, many people in the C++ community helped me to make this decision. The intent was to concentrate on what the average application programmer needs. For some missing parts, I provide a supplementary chapter on the Web site of this book, http://www.cppstdlib.com, but you will find all details not mentioned here in the standard.

The art of teaching is not the art of presenting everything. It’s the art of separating the wheat from the chaff so that you get the most out of it. May the exercise succeed.

## Preface to the First Edition

In the beginning, I only planned to write a small German book (400 pages or so) about the C++ standard library. That was in 1993. Now, in 1999 you see the result — a book in English with more than 800 pages of facts, figures, and examples. My goal is to describe the C++ standard library so that all (or almost all) your programming questions are answered before you think of the question. Note, however, that this is not a complete description of all aspects of the C++ standard library. Instead, I present the most important topics necessary for learning and programming in C++ by using its standard library.

Each topic is described based on the general concepts; this discussion then leads to the specific details needed to support everyday programming tasks. Specific code examples are provided to help you understand the concepts and the details.

That's it — in a nutshell. I hope you get as much pleasure from reading this book as I did from writing it. Enjoy!

## Chapter 1

### 1.1 Why This Book

Soon after its introduction, C++ became a de facto standard in object-oriented programming. This led to the goal of standardization. Only by having a standard could programs be written that would run on different platforms — from PCs to mainframes. Furthermore, a standard library would enable programmers to use general components and a higher level of abstraction without losing portability rather than having to develop all code from scratch.

Now, with the second standard, called C++11 (see Section 2.1, page 7, for the detailed history of C++ standards), we have a huge C++ standard library whose specification requires more than double the size of the core language features. The library enables the use of

- Input/output (I/O) classes
- String types and regular expressions
- Various data structures, such as dynamic arrays, linked lists, binary trees, and hash tables
- Various algorithms, such as a variety of sorting algorithms
- Classes for multithreading and concurrency
- Classes for internationalization support
- Numeric classes
- Plenty of utilities

However, the library is not self-explanatory. To use these components and to benefit from their power, you need an introduction that explains the concepts and the important details instead of simply listing the classes and their functions. This book is written exactly for that purpose. First, it introduces the library and all its components from a conceptual point of view. Next, the book describes the details needed for practical programming. Examples are included to demonstrate the exact use of the components. Thus, this book is a detailed introduction to the C++ library for both the beginner and the practicing programmer. Armed with the data provided herein, you should be able to take full advantage of the C++ standard library.
