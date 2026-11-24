
c)puts("New Name:");
gets(name);
d)fputs(name, pt2);

- 2. Command Line argument is a parameter supplied to a program when the program is invoked. (Refer 13.7 for more details)

## 13.12 Exercises

- 1. Describe the use of functions getc() and putc().
- 2. What is meant by opening a data file? How is this accomplished?
- 3. Distinguish between the following functions:
  - a) getc and getchar
  - b) printf and fprintf
  - c) feof and ferror
- 4. Explain the general syntax of the fseek function.
- 5. Write a program to copy the contents of one file to another.
- 6. Two data files DATA1 and DATA2 contains sorted list of integers. Write a program to produce a third file DATA which holds the single sorted, merged list of these two lists. Use command line arguments to specify the file names.
- 7. The skeletal outline of a C program is shown below.

```
#include <stdio.h>
main()
{
FILE *pt1, *pt2;
int a;
float b;
char c;
pt1 = fopen("sample.old", "r");
pt2= fopen ("sample.new","w");
......
fclose(pt1);
fclose(pt2);
}
```

- a) Read the values of a, b and c from the data file sample.old.
- b) Display each value on the screen and enter an updated value.
- c) Write the new values to the data file sample.new. Format the floating point value so that not more than two decimals are written to sample.new.

## Unit 14 Advanced Data Representation

### Structure:

- Objectives
- 14.2 Exploring Data Representation
- 14.3 Abstract Data Types
- 14.4 Stack as an Abstract Data Type
- Array Implementation of a Stack
- Implementation of a Stack Using Linked Representation
- Applications of Stacks
- 14.5 Queue as an Abstract Data Type
- Array Implementation of a Queue
- Implementation of a Queue Using Linked List Representation
- Circular Queues
- Applications of Queues
- 14.6 Summary
- 14.7 Terminal Questions
- 14.8 Answers to Self Assessment Questions
- 14.9 Answers to Terminal Questions
- 14.10 Exercises

## 14.1 Introduction

Learning a computer language is like learning music, carpentry, or engineering. At first, you work with the tools of the trade, playing scales, learning which end of the hammer to hold and which end to avoid, solving countless problems involving falling, sliding, and balanced objects. Acquiring and practicing skills is what you've been doing so far in this book, learning to create variables, structures, functions, and the like. Eventually, however, you move to a higher level in which using the tools is second nature and the real challenge is designing and creating a project. You develop an ability to see the project as a coherent whole. This unit concentrates on that higher level. You may find the material covered here a little more challenging than the preceding units, but you may also find it more rewarding as it helps you move from the role of apprentice to the role of craftsperson.

We'll start by examining a vital aspect of program design: the way a program represents data. Often the most important aspect of program development is finding a good representation of the data manipulated by that program. Getting data representation right can make writing the rest of the program simple. By now you've seen C's built-in data types: simple variables, arrays, pointers, structures, and unions.

Finding the right data representation, however, often goes beyond simply selecting a type. You should also think about what operations will be necessary. That is, you should decide how to store the data, and you should define what operations are valid for the data type. For example, C implementations typically store both the C int type and the C pointer type as integers, but the two types have different sets of valid operations. You can multiply one integer by another, for example, but you can't multiply a pointer by a pointer. You can use the * operator to dereference a pointer, but that operation is meaningless for an integer. The C language defines the valid operations for its fundamental types. However, when you design a scheme to represent data, you might need to define the valid operations yourself. In C, you can do so by designing C functions to represent the desired operations. In short, then, designing a data type consists of deciding on how to store the data and of designing a set of functions to manage the data. You will also look at some algorithms, recipes for manipulating data. As a programmer, you will acquire a repertoire of such recipes that you apply over and over again to similar problems.

This unit looks into the process of designing data types, a process that matches algorithms to data representations. In it, you'll meet some common data forms, such as the stacks and queues.

You'll also be introduced to the concept of the abstract data type (ADT). An ADT packages methods and data representations in a way that is problem-oriented rather than language-oriented. After you've designed an ADT, you can easily reuse it in different circumstances. Understanding ADTs prepares you conceptually for entering the world of object-oriented programming (OOP) and the C++ language.

### Objectives:

- After studying this unit, you should be able to:
  - use C to represent a variety of data types
  - implement the new algorithms and increasing your ability to develop programs conceptually
  - implement abstract data types (ADTs)
  - implement two Abstract Data Types - stacks and queues; discuss the applications of stacks and queues

## 14.2 Exploring Data Representation

Let's begin by thinking about data. Suppose you had to create an address book program. What data form would you use to store information? Because there's a variety of information associated with each entry, it makes sense to represent each entry with a structure. How do you represent several entries? With a standard array of structures? With a dynamic array? With some other form? Should the entries be alphabetized? Should you be able to search through the entries by zip code? by area code? The actions you want to perform might affect how you decide to store the information. In short, you have a lot of design decisions to make before plunging into coding.

How would you represent a bitmapped graphics image that you want to store in memory? A bitmapped image is one in which each pixel on the screen is set individually. In the days of black-and-white screens, you could use one computer bit (1 or 0) to represent one pixel (on or off), hence the name bitmapped. With color monitors, it takes more than one bit to describe a single pixel. For example, you can get 256 colors if you dedicate 8 bits to each pixel. Now the industry has moved to 65,536 colors (16 bits per pixel), 16,777,216 colors (24 bits per pixel), 2,147,483,648 colors (32 bits per pixel), and even beyond. If you have 16 million colors and if your monitor has a resolution of 1024x768, you'll need 18.9 million bits (2.25 MB) to represent a single screen of bitmapped graphics. Is this the way to go, or can you develop a way of compressing the information? Should this compression be lossless (no data lost) or lossy (relatively unimportant data lost)? Again, you have a lot of design decisions to make before diving into coding. Let's tackle a particular case of representing data. Suppose you want to write a program that enables you to enter a list of all the movies (including videotapes) you've seen in a year. For each movie, you'd like to record a variety of information, such as the title, the year it was released, the director, the lead actors, the length, the kind of film (comedy, science fiction, romance, drivel, and so forth), your evaluation, and so on. That suggests using a structure for each film and an array of structures for the list. To simplify matters, let's limit the structure to two members: the film title and your evaluation, a ranking on a 0 to 10 scale. Program 6.1 shows a bare-bones implementation using this approach.

### Program 14.1: The films1.c Program

```
/* films1.c -- using an array of structures */
#include <stdio.h>
#define TSIZE 45 /* size of array to hold title */
#define FMAX 5 /* maximum number of film titles */
struct film {
char title[TSIZE];
```
