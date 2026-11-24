
when it encounters a loop in a program.

A subprogram is a process that consists of multiple steps. Every day, for example, you follow a procedure to get from home to work. It makes sense, then, for someone to give you directions to a meeting by saying, “Go to the office, then go four blocks west” without specifying all the steps you have to take to get to the office. Subprograms allow us to write parts of our programs separately and then assemble them into final form. They can greatly simplify the task of writing large programs.

## What Is Software Maintenance?

In the life cycle of a program, the maintenance phase accounts for the majority of a typical program’s existence. As we said earlier, programs are initially written in a fairly short time span, and then are used for many years after. The original designers develop the program to meet a set of specifications, and they cannot possibly foresee all the ways that the program will be used in the future. Decisions that were made in the initial implementation may prove to be inadequate to support some future use, and a new team of programmers may then be called in to modify the program. After going through many modifications, the code may become so complicated that it is difficult to identify the purpose of some of the original instructions.

For example, at the turn of the millennium, the software industry faced a major maintenance effort known collectively as the “Y2K Problem.” For much of the preceding 50 years, programmers had been encoding dates with a two-digit integer representing the year, as shown here:

### SEQUENCE

![](img/bd41361c8cd4e736eeb035c1237fbe0f_52_0.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_52_1.png)

### SELECTION

(also called branch or decision) IF condition THEN statement1 ELSE statement2

![](img/bd41361c8cd4e736eeb035c1237fbe0f_52_2.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_52_3.png)

### LOOP

(also called repetition or iteration) WHILE condition DO statement1

![](img/bd41361c8cd4e736eeb035c1237fbe0f_52_4.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_52_5.png)

### SUBPROGRAM

(also called procedure, function, method, or subroutine)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_52_6.png)

SUBPROGRAM a meaningful collection of any of the above

![](img/bd41361c8cd4e736eeb035c1237fbe0f_52_7.png)

FIGURE 1.7 Basic Control Structures of Programming Languages

| Year Code | Actual Year |
| :--- | :--- |
| 00 | 1900 |
| 01 | 1901 |
| . | . |
| . | . |
| 64 | 1964 |
| . | . |
| . | . |
| 99 | 1999 |

There was no way for these programs to make the transition to the new millennium and be able to distinguish a year such as 2005 from 1905. There were dire predictions for the failure of much of our modern infrastructure, such as the shutdown of the electric power grid, telecommunication networks, and banking systems.

In the end, the software industry spent billions of dollars finding all of the places where programs used a two-digit year and changing the code to use four digits. Some of this code dated back to the 1960s, and the original programmers were not available to help with the conversion. A new generation of programmers had to read and understand the programs well enough to make the necessary changes.

While the rest of the world was celebrating New Year's Eve in 1999, many of these programmers were sitting at their computers, watching nervously as the date ticked over to 2000, just in case they had missed something. A few problems were encountered, but the vast majority of computers made the transition without skipping a beat.

In retrospect, it is easy to find fault with the decisions of the original programmers to use a two-digit date. But at the time, computers had very small memories (in the 1960s, a large computer had only 65,000 bytes of main memory), and saving even a byte or two in representing a date could make the difference between a working program and one that wouldn't fit in memory. None of those programmers expected their code to be used for 40 years. It is impossible to know which programming decisions are being made today that will turn out to be problematic in the future.

Successive attempts to extend the capabilities of a program will often produce errors because programmers fail to comprehend the ways that earlier changes to the program will interact with new changes. In some cases, testing fails to reveal those errors before the modified program is released, and it is the user who discovers the error. Then, fixing the bugs becomes a new maintenance task and the corrections are usually done hastily because users are clamoring for their software to work. The result is code that is even harder to understand. In time, the software grows so complex that attempts to fix errors frequently produce new errors. In some cases the only solution is to start over, rewriting much of the software anew with a clean design.

## SOFTWARE MAINTENANCE CASE STUDY: An Introduction to Software Maintenance

The preceding discussion is intended to illustrate the importance of developing skills not just in writing new code, but also in working with existing code. These Software Maintenance Case Study sections walk you through the process of typical maintenance tasks. Unlike the Problem-Solving Case Study sections, where we begin with a problem, solve it, and then code a program, here we begin with a program and see how to understand what it does before making some change.

Let's start with something extremely simple, just to get a sense of what we'll be doing in future Software Maintenance Case Study sections. We keep this example so simple that you don't even have to know anything about C++ to follow what's happening. But in following our steps through this process, you'll get a sense of what's involved in working with programs.

MAINTENANCE TASK: Enter the “Hello World” application program, changing it to output “Hello Universe” instead.

### EXISTING CODE

```
//****************************************************
// This program prints Hello World!
//****************************************************
#include <iostream>
using namespace std;
int main ()
{
    cout << "Hello World!";
    return 0;
}
```

DISCUSSION: The classic first application that is written by many beginners is generically known as “Hello World.” Its sole purpose is to print out a greeting from the computer to the programmer, and then quit. There are many variations of the message, but the traditional one is “Hello World!” Here, we are being asked to change the existing message to “Hello Universe!”

Looking at this code, you can immediately see the message, enclosed in quotes. Your first temptation would be to just change the word “World” to “Universe”. (Even without knowing any C++, you’re already programming!) In a simple case like this, that strategy may be adequate; with a larger application, however, such an approach could result in the creation of more problems. With any maintenance effort, we must first observe and record the current behavior of the application. If it isn’t working initially, you may think that your changes are the source of a preexisting problem and spend many hours in a futile attempt to fix the problem by correcting your changes.

Thus the first step in this maintenance task is to enter the application exactly as it is written and run it to ensure that it works. Unless you’ve written programs before, it is hard to appreciate how precisely you must type C++ code. Every letter, every capitalization, every punctuation mark is significant. There are exceptions, which we’ll see later, but for now, it is good practice to enter this application exactly as it appears here. For example, can you spot the error in the following version of the code that fails to run? All you have to do is compare it, letter by letter, with the preceding version, to find the difference.3

```
// ..........................................................
 // // This program prints Hello World!..
// ..........................................................
#include <iostream>
using namespace std;
int main ()
{
    cout << "Hello World!";
    return 0;
}
```

Once we are sure that the program works as claimed, we can change it with the knowledge that any new problems are associated with our modifications.

Entering an application involves typing it into the computer with an editor, which is just a program that lets us record our typing in a file. A word processor is an example of an editor. Most programming systems use a specialized code editor that has features to help us enter programs. For example, a code editor will indent the lines of an application automatically in a pattern similar to what is shown in the preceding example, and it may color-code certain elements of the program to help us locate them more easily.

Depending on the programming system that you are using, you may need to begin by creating a new “project,” which is the system’s way of organizing the information it keeps about your application. Typically, creating a new project involves selecting the “New Project” item from the File menu of the programming system, and then entering a name for the project in a dialog box that appears.
