
- Synthesized Accessor Methods
- Accessing Properties Using the Dot Operator
- Multiple Arguments to Methods
- Methods without Argument Names
- Operations on Fractions
- Local Variables
- Method Arguments
- The static Keyword
- The self Keyword
- Allocating and Returning Objects from Methods
- Extending Class Definitions and the Interface File
- Exercises

## 8 Inheritance

- It All Begins at the Root
- Finding the Right Method
- Extension through Inheritance: Adding New Methods
- A Point Class and Object Allocation
- The @class Directive
- Classes Owning Their Objects
- Overriding Methods
- Which Method Is Selected?
- Abstract Classes
- Exercises

## 9 Polymorphism, Dynamic Typing, and Dynamic Binding

- Polymorphism: Same Name, Different Class
- Dynamic Binding and the id Type
- Compile Time Versus Runtime Checking
- The id Data Type and Static Typing
- Argument and Return Types with Dynamic Typing
- Asking Questions about Classes
- Exception Handling Using @try
- Exercises

## 10 More on Variables and Data Types

- Initializing Objects
- Scope Revisited

- More on Properties, Synthesized Accessors, and Instance Variables
- Global Variables
- Static Variables
- Enumerated Data Types
- The `typedef` Statement
- Data Type Conversions
- Conversion Rules
- Bit Operators
- The Bitwise AND Operator
- The Bitwise Inclusive-OR Operator
- The Bitwise Exclusive-OR Operator
- The Ones Complement Operator
- The Left-Shift Operator
- The Right-Shift Operator
- Exercises

## 11 Categories and Protocols

- Categories
- Class Extensions
- Some Notes about Categories
- Protocols and Delegation
- Delegation
- Informal Protocols
- Composite Objects
- Exercises

## 12 The Preprocessor

- The `#define` Statement
- More Advanced Types of Definitions
- The `#import` Statement
- Conditional Compilation
- The `#ifdef`, `#endif`, `#else`, and `#ifndef` Statements
- The `#if` and `#elif` Preprocessor Statements
- The `#undef` Statement
- Exercises

## 13 Underlying C Language Features

- Arrays
- Initializing Array Elements
- Character Arrays
- Multidimensional Arrays

### Functions

- Arguments and Local Variables
- Returning Function Results
- Functions, Methods, and Arrays

### Blocks

### Structures

- Initializing Structures
- Structures within Structures
- Additional Details about Structures
- Don't Forget about Object-Oriented Programming!

### Pointers

- Pointers and Structures
- Pointers, Methods, and Functions
- Pointers and Arrays
- Operations on Pointers
- Pointers and Memory Addresses

### They're Not Objects!

### Miscellaneous Language Features

- Compound Literals
- The goto Statement
- The Null Statement
- The Comma Operator
- The sizeof Operator
- Command-Line Arguments

### How Things Work

- Fact 1: Instance Variables Are Stored in Structures
- Fact 2: An Object Variable Is Really a Pointer
- Fact 3: Methods Are Functions, and Message Expressions Are Function Calls
- Fact 4: The id Type Is a Generic Pointer Type

### Exercises

## II: The Foundation Framework

## 14 Introduction to the Foundation Framework

### Foundation Documentation

## 15 Numbers, Strings, and Collections

- Number Objects
- String Objects
- More on the NSString Function
- The description Method
- Mutable Versus Immutable Objects
- Mutable Strings
- Array Objects
- Making an Address Book
- Sorting Arrays
- Dictionary Objects
- Enumerating a Dictionary
- Set Objects
- NSIndexSet
- Exercises

## 16 Working with Files

- Managing Files and Directories: NSFileManager
- Working with the NSData Class
- Working with Directories
- Enumerating the Contents of a Directory
- Working with Paths: NSPathUtilities.h
- Common Methods for Working with Paths
- Copying Files and Using the NSProcessInfo Class
- Basic File Operations: NSFileHandle
- The NSURL Class
- The NSBundle Class
- Exercises

## 17 Memory Management and Automatic Reference Counting

- Automatic Garbage Collection
- Manual Reference Counting
- Object References and the Autorelease Pool
- The Event Loop and Memory Allocation
- Summary of Manual Memory Management Rules
- Automatic Reference Counting
- Strong Variables
- Weak Variables
- @autoreleasepool Blocks
- Method Names and Non-ARC Compiled Code

## 18 Copying Objects

- The copy and mutableCopy Methods
- Shallow Versus Deep Copying
- Implementing the <NSCopying> Protocol
- Copying Objects in Setter and Getter Methods
- Exercises

## 19 Archiving

- Archiving with XML Property Lists
- Archiving with NSKeyedArchiver
- Writing Encoding and Decoding Methods
- Using NSData to Create Custom Archives
- Using the Archiver to Copy Objects
- Exercises

## III: Cocoa, Cocoa Touch, and the iOS SDK

## 20 Introduction to Cocoa and Cocoa Touch

- Framework Layers
- Cocoa Touch

## 21 Writing iOS Applications

- The iOS SDK
- Your First iPhone Application
- Creating a New iPhone Application Project
- Entering Your Code
- Designing the Interface
- An iPhone Fraction Calculator
- Starting the New Fraction_Calculator Project
- Defining the View Controller
- The Fraction Class
- A Calculator Class That Deals with Fractions
- Designing the User Interface
- Summary
- Exercises
- Appendixes
- A Glossary
- B Address Book Example Source Code
- Index

## About the Author

Stephen Kochan is the author and coauthor of several bestselling titles on the C language, including Programming in C (Sams, 2004), Programming in ANSI C (Sams, 1994), and Topics in C Programming (Wiley, 1991), and several UNIX titles, including Exploring the Unix System (Sams, 1992) and Unix Shell Programming (Sams, 2003). He has been programming on Macintosh computers since the introduction of the first Mac in 1984, and he wrote Programming C for the Mac as part of the Apple Press Library. In 2003, Kochan wrote Programming in Objective-C (Sams, 2003), and followed that with another Mac-related title, Beginning AppleScript (Wiley, 2004).

## About the Technical Reviewers

**Michael Trent** has been programming in Objective-C since 1997—and programming Macs since well before that. He is a regular contributor to programming websites, a technical reviewer for numerous books and magazine articles, and an occasional dabbler in Mac OS X open-source projects. Currently, he is using Objective-C and Apple’s Cocoa frameworks to build professional video applications for Mac OS X. He holds a Bachelor of Science degree in computer science and a Bachelor of Arts degree in music from Beloit College of Beloit, Wisconsin. He lives in Santa Clara, California, with his lovely wife, Angela.

**Wendy Mui** is a programmer and software development manager in the San Francisco Bay Area. After learning Objective-C from the second edition of Steve Kochan’s book, she landed a job at Bump Technologies, where she put her programming skills to good use working on the client app and the API/SDK for Bump’s third-party developers. Prior to her iOS experience, she spent her formative years at Sun and various other tech companies in Silicon Valley and San Francisco. She got hooked on programming while earning a Bachelor of Arts degree in mathematics from the University of California Berkeley.

## We Want to Hear from You!

As the reader of this book, *you* are our most important critic and commentator. We value your opinion and want to know what we’re doing right, what we could do better, what areas you’d like to see us publish in, and any other words of wisdom you’re willing to pass our way.

You can email or write directly to let us know what you did or didn’t like about this book—as well as what we can do to make our books stronger.

*Please note that we cannot help you with technical problems related to the topic of this book, and that due to the high volume of mail we receive, we might not be able to reply to every message.*

When you write, please be sure to include this book’s title and author, as well as your name and phone or email address.

- **Email:** feedback@developers-library.info
- **Mail:** Reader Feedback
  Addison-Wesley Developer's Library
  800 East 96th Street
  Indianapolis, IN 46240 USA
