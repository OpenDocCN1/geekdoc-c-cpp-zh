
## Secure C++ Programming

It's difficult to build industrial-strength systems that stand up to attacks from viruses, worms, and other forms of “malware.” Today, via the Internet, such attacks can be instantaneous and global in scope. Building security into software from the beginning of the development cycle can greatly reduce vulnerabilities.

The CERT® Coordination Center (www.cert.org) was created to analyze and respond promptly to attacks. CERT—the Computer Emergency Response Team—is a government-funded organization within the Carnegie Mellon University Software Engineering Institute™. CERT publishes and promotes secure coding standards for various popular programming languages to help software developers implement industrial-strength systems that avoid the programming practices that leave systems open to attacks.

We’d like to thank Robert C. Seacord, Secure Coding Manager at CERT and an adjunct professor in the Carnegie Mellon University School of Computer Science. Mr. Seacord was a technical reviewer for our book, C How to Program, 7/e, where he scrutinized our C programs from a security standpoint, recommending that we adhere to the CERT C Secure Coding Standard.

We’ve done the same for C++ How to Program, 9/e, adhering to the CERT C++ Secure Coding Standard, which you can find at:

```
www.securecoding.cert.org
```

We were pleased to discover that we’d already been recommending many of these coding practices in our books. We upgraded our code and discussions to conform to these practices, as appropriate for an introductory/intermediate-level textbook. If you’ll be building industrial-strength C++ systems, consider reading Secure Coding in C and C++, Second Edition (Robert Seacord, Addison-Wesley Professional).

## Online Content

The book’s Companion Website, which is accessible at

```
www.pearsonhighered.com/deitel
```

(see the inside front cover of the book for an access code) contains the following chapters and appendices in searchable PDF format:

- Chapter 24, C++11 Additional Topics
- Chapter 25, ATM Case Study, Part 1: Object-Oriented Design with the UML
- Chapter 26, ATM Case Study, Part 2: Implementing an Object-Oriented Design
- Appendix F, C Legacy Code Topics
- Appendix G, UML 2: Additional Diagram Types
- Appendix H, Using the Visual Studio Debugger
- Appendix I, Using the GNU C++ Debugger
- Appendix J, Using the Xcode Debugger
- Appendix K, Test Driving a C++ Program on Mac OS X. (The test drives for Windows and Linux are in Chapter 1.)

The Companion Website also includes:

- Extensive VideoNotes—watch and listen as co-author Paul Deitel discusses key code examples in the core chapters of the book.
- Building Your Own Compiler exercise descriptions from Chapter 19 (posted at the Companion Website and at www.deitel.com/books/cpphtp9).
- Chapter 1 test-drive for Mac OS X.

## Dependency Chart

The chart in Fig. 6 shows the dependencies among the chapters to help instructors plan their syllabi. C++ How to Program, 9/e is appropriate for CS1 and many CS2 courses. The chart shows the book’s modular organization.

## Teaching Approach

C++ How to Program, 9/e, contains a rich collection of examples. We stress program clarity and concentrate on building well-engineered software.

Live-code approach. The book is loaded with “live-code” examples—most new concepts are presented in complete working C++ applications, followed by one or more executions showing program inputs and outputs. In the few cases where we use a code snippet, to ensure that it’s correct we tested it in a complete working program, then copied and pasted it into the book.

Syntax coloring. For readability, we syntax color all the C++ code, similar to the way most C++ integrated-development environments and code editors syntax color code. Our coloring conventions are as follows:

```
comments appear like this
keywords appear like this
constants and literal values appear like this
all other code appears in black
```

Code highlighting. We place light-blue shaded rectangles around key code segments.

Using fonts for emphasis. We color the defining occurrence of each key term in bold blue text for easy reference. We emphasize on-screen components in the bold Helvetica font (e.g., the File menu) and C++ program text in the Lucida font (for example, int x = 5;).

Objectives. The opening quotes are followed by a list of chapter objectives.

Programming tips. We include programming tips to help you focus on key aspects of program development. These tips and practices represent the best we’ve gleaned from a combined seven decades of teaching and industry experience.

### Good Programming Practices

The Good Programming Practices call attention to techniques that will help you produce programs that are clearer, more understandable and more maintainable.

### Common Programming Errors

Pointing out these Common Programming Errors reduces the likelihood that you’ll make them.

## Fig. 6 Chapter Dependency Chart

[Note: Arrows pointing into a chapter indicate that chapter's dependencies]

| Category | Chapters |
|---|---|
| Introduction | 1 Introduction to computers and C++ |
| Intro to Programming, Classes and Objects | 2 Intro to C++ Programming, Input/Output and Operators<br>3 Intro to Classes, Objects and Strings |
| Control Statements, Methods and Arrays | 4 Control Statements: Part 1; Assignment, ++ and -- Operators<br>5 Control Statements: Part 2; Logical Operators<br>6 Functions and an Intro to Recursion<br>7 Class Templates array and vector; Catching Exceptions<br>8 Pointers |
| Legacy C Topics | 22 Bits, Characters, C-Strings and structs |
| Object-Oriented Programming | 9 Classes: A Deeper Look; Throwing Exceptions<br>10 Operator Overloading; Class string<br>11 OOP: Inheritance<br>12 OOP: Polymorphism<br>17 Exception Handling: A Deeper Look |
| Object-Oriented Design with the UML | 25 (Optional) Object-Oriented Design with the UML<br>26 (Optional) Implementing an Object-Oriented Design |
| Data Structures | 15 Standard Library Containers and Iterators<br>16 Standard Library Algorithms<br>6.20-6.22 Recursion<br>18 Intro to Custom Templates<br>19 Custom Templatized Data Structures<br>20 Searching and Sorting |
| Streams, Files and Strings | 13 Stream Input/Output: A Deeper Look.<br>14 File Processing<br>21 Class string and Stream Processing: A Deeper Look |
| Other Topics and C++11 Features | 23 Other Topics<br>24 C++11: Additional Features |

### Error-Prevention Tips

These tips contain suggestions for exposing and removing bugs from your programs; many describe aspects of C++ that prevent bugs from getting into programs in the first place.

### Performance Tips

These tips highlight opportunities for making your programs run faster or minimizing the amount of memory that they occupy.

### Portability Tips

The Portability Tips help you write code that will run on a variety of platforms.

### Software Engineering Observations

The Software Engineering Observations highlight architectural and design issues that affect the construction of software systems, especially large-scale systems.

**Summary Bullets.** We present a section-by-section, bullet-list summary of the chapter. We include the page number of each term’s defining occurrence in the chapter for easy reference.

**Index.** We’ve included an extensive index, with defining occurrences of key terms highlighted with a **bold blue** page number.

## Obtaining the Software Used in C++ How to Program, 9/e

We wrote the code examples in C++ How to Program, 9/e using the following C++ development tools:

- • Microsoft’s free Visual Studio Express 2012 for Windows Desktop, which includes Visual C++ and other Microsoft development tools. This runs on Windows 7 and 8 and is available for download at

```
www.microsoft.com/visualstudio/eng/downloads#d-express-windows-desktop
```

- • GNU’s free GNU C++ (gcc.gnu.org/install/binaries.html), which is already installed on most Linux systems and can also be installed on Mac OS X and Windows systems.

- • Apple’s free Xcode, which OS X users can download from the Mac App Store.

## Instructor Supplements

The following supplements are available to *qualified instructors only* through Pearson Education’s Instructor Resource Center (www.pearsonhighered.com/irc):

- • **Solutions Manual** contains solutions to *most* of the end-of-chapter exercises. We’ve added many *Making a Difference* exercises, most with solutions. Please do not write to us requesting access to the Pearson Instructor’s Resource Center. Access is restricted to college instructors teaching from the book. Instructors may obtain access only through their Pearson representatives. If you’re not a registered faculty member, contact your Pearson representative or visit www.pearsonhighered.com/educator/replocator/. Exercise Solutions are *not* provided for “project” exercises.
