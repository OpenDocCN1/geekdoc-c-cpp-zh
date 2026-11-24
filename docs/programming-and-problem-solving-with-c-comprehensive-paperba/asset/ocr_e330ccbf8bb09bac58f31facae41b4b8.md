# SOFTWARE MAINTENANCE CASE STUDY: An Introduction to Software Maintenance

The preceding discussion is intended to illustrate the importance of developing skills not just in writing new code, but also in working with existing code. These Software Maintenance Case Study sections walk you through the process of typical maintenance tasks. Unlike the Problem-Solving Case Study sections, where we begin with a problem, do solve it, and then code a program, here we begin with a program and see how to understand what it does before making some change.

Let's start with something extremely simple, just to get a sense of what we'll be doing in future Software Maintenance Case Study sections. We keep this example so simple that you don't even have to know anything about C++ to follow what's happening. But in following our steps through this process, you'll get a sense of what's involved in working with programs.

**MAINTENANCE TASK:** Enter the "Hello World" application program, changing it to output "Hello Universe" instead.

# EXISTING CODE

```
```cpp
//********************************************************
// This program prints Hello World!.
//********************************************************
#include <iostream>
using namespace std;
int main ()
{
   cout << "Hello World!";
   return 0;
}
```
```

# DISCUSSION:

The classic first application that is written by many beginners is generically known as "Hello World." Its sole purpose is to print out a greeting from the computer to the programmer, and then quit. There are many variations of the message, but the traditional one is "Hello World!" Here, we are being asked to change the existing message to "Hello Universe".

Looking at this code, you can immediately see the message, enclosed in quotes. Your first temptation would be to just change the word "World" to "Universe". (Even without knowing any C++, you're already programming!) In a simple case like this, that strategy may be adequate; with a larger application, however, such an approach could result in the creation of more problems. With any maintenance effort, we must first observe and record the current behavior of the application. It isn't working initially, you may think that your changes are the source of a preexisting problem and spend many hours in a futile attempt to fix the problem by correcting your changes.

Thus the first step in this maintenance task is to enter the application exactly as it is written and run it to ensure that it works. Unless you've written programs before, it is hard to appreciate how precisely you must type C++ code. Every letter, every capitalization, every punctuation mark is significant. There are exceptions, which we'll see later, but for now, it is good practice to enter this application exactly as it appears here. All you have to do is compare it, letter by letter, with the preceding version, to find the difference.

+   3. In the fifth line, the word "cout" has been capitalized instead of being typed entirely in lowercase.