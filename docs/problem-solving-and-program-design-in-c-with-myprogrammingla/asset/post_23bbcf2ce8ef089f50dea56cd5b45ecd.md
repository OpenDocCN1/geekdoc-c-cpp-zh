
## TESTING

Testing and verifying the program requires testing the completed program to verify that it works as desired. Don't rely on just one test case. Run the program several times using different sets of data to make sure that it works correctly for every situation provided for in the algorithm.

## MAINTENANCE

Maintaining and updating the program involves modifying a program to remove previously undetected errors and to keep it up-to-date as government regulations or company policies change. Many organizations maintain a program for five years or more, often after the programmers who originally coded it have left or moved on to other positions.

A disciplined approach is essential if you want to create programs that are easy to read, understand, and maintain. You must follow accepted program style guidelines (which will be stressed in this book) and avoid tricks and programming shortcuts.

## Caution: Failure Is Part of the Process

Although having a step-by-step approach to problem solving is helpful, we must avoid jumping to the conclusion that if we follow these steps, we are *guaranteed* a correct solution the first time, every time. The fact that verification is so important implies an essential truth of problem solving: The first (also the second, the third, or the twentieth) attempt at a solution *may be wrong*. Probably the most important distinction between outstanding problem solvers and less proficient ones is that outstanding problem solvers are not discouraged by initial failures. Rather, they see the faulty and near-correct early solutions as a means of gaining a better understanding of the problem. One of the most inventive problem solvers of all time, Thomas Edison, is noted for his positive interpretation of the thousands of failed experiments that contributed to his incredible record of inventions. His friends report that he always saw those failures in terms of the helpful data they yielded about what did *not* work.

## EXERCISES FOR SECTION 1.4

### Self-Check

- 1. List the steps of the software development method.
- 2. In which phase is the algorithm developed? In which phase do you identify the problem inputs and outputs?

## 1.5 Applying the Software Development Method

Throughout this book, we use the first five steps of the software development method to solve programming problems. These example problems, presented as Case Studies, begin with a problem statement. As part of the problem analysis, we identify the data requirements for the problem, indicating the problem inputs and the desired outputs. Next, we design and refine the initial algorithm. Finally, we implement the algorithm as a C program. We also provide a sample run of the program and discuss how to test the program.

We walk you through a sample case study next. This example includes a running commentary on the process, which you can use as a model in solving other problems.

### CASE STUDY Converting Miles to Kilometers

### PROBLEM

Your summer surveying job requires you to study some maps that give distances in kilometers and some that use miles. You and your coworkers prefer to deal in metric measurements. Write a program that performs the necessary conversion.

### ANALYSIS

The first step in solving this problem is to determine what you are asked to do. You must convert from one system of measurement to another, but you are supposed to convert from kilometers to miles, or vice versa? The problem states that you prefer to deal in metric measurements, so you must convert distance measurements in miles to kilometers. Therefore, the problem input is distance in miles and the problem output is distance in kilometers. To write the program, you need to know the relationship between miles and kilometers. Consulting a metric table shows that one mile equals 1.609 kilometers.

The data requirements and relevant formulas are listed below. miles identifies the memory cell that will contain the problem input and kms identifies the memory cell that will contain the program result, or the problem output.

### DATA REQUIREMENTS

### Problem Input

```
miles /* the distance in miles*/
```

### Problem Output

```
kms /* the distance in kilometers */
```

### Relevant Formula

1 mile = 1.609 kilometers

### DESIGN

Next, formulate the algorithm that solves the problem. Begin by listing the three major steps, or subproblems, of the algorithm.

### ALGORITHM

- 1. Get the distance in miles.
- 2. Convert the distance to kilometers.
- 3. Display the distance in kilometers.

Now decide whether any steps of the algorithm need further refinement or whether they are perfectly clear as stated. Step 1 (getting the data) and step 3 (displaying a value) are basic steps and require no further refinement. Step 2 is fairly straightforward, but some detail might help:

### Step 2 Refinement

2.1 The distance in kilometers is 1.609 times the distance in miles.

We list the complete algorithm with refinements below to show you how it all fits together. The algorithm resembles an outline for a term paper. The refinement of step 2 is numbered as step 2.1 and is indented under step 2.

### ALGORITHM WITH REFINEMENTS

- 1. Get the distance in miles.
- 2. Convert the distance to kilometers.
  - 2.1 The distance in kilometers is 1.609 times the distance in miles.
- 3. Display the distance in kilometers.

Let's desk check the algorithm before going further. If step 1 gets a distance of 10.0 miles, step 2.1 would convert it to 1.609 × 10.00 or 16.09 kilometers. This correct result would be displayed by step 3.

### IMPLEMENTATION

To implement the solution, you must write the algorithm as a C program. To do this, you must first tell the C compiler about the problem data requirements—that is, what memory cell names you are using and what kind of data will be stored in each memory cell. Next, convert each algorithm step into one or more C statements. If an algorithm step has been refined, you must convert the refinements, not the original step, into C statements.

### FIGURE 1.13 Miles-to-Kilometers Conversion Program

```
/*
* Converts distance in miles to kilometers.
*/
#include <stdio.h> /* printf, scanf definitions */
#define KMS_PER_MILE 1.609 /* conversion constant */

int
main(void)
{
 double miles, /* input - distance in miles. */
 kms; /* output - distance in kilometers */

/* Get the distance in miles. */
printf("Enter the distance in miles> ");
scanf("%lf", &miles);

/* Convert the distance to kilometers. */
kms = KMS_PER_MILE * miles;

/* Display the distance in kilometers. */
printf("That equals %f kilometers.\n", kms);

return (0);
}
```

```
Sample Run
Enter the distance in miles> 10.00
That equals 16.090000 kilometers.
```

Figure 1.13 shows the C program along with a sample execution or run. For easy identification, the program statements corresponding to algorithm steps are in color as is the input data typed in by the program user. Don't worry about understanding the details of this program yet. We explain the program in the next chapter.

### TESTING

How do you know the sample run is correct? You should always examine program results carefully to make sure that they make sense. In this run, a distance of 10.0 miles is converted to 16.09 kilometers, as it should be. To verify that the program works properly, enter a few more test values of miles. You don't need to try more than a few test cases to verify that a simple program like this is correct.

### EXERCISES FOR SECTION 1.5

### Self-Check

- 1. Change the algorithm for the metric conversion program to convert distance in kilometers to miles.
- 2. List the data requirements, formulas, and algorithm for a program that converts a volume from quarts to liters.

## 1.6 Professional Ethics for Computer Programmers

We end this introductory chapter with a discussion of professional ethics for computer programmers. Like other professionals, computer programmers and software system designers (called software engineers) need to follow certain standards of professional conduct.

### Privacy and Misuse of Data

As part of their jobs, programmers may have access to large data banks or databases containing sensitive information on financial transactions, personnel, or private health data, information that is classified as “secret” or “top secret.” Programmers should always behave in a socially responsible manner and not retrieve information that they are not entitled to see. They should not use information to which they are given access for their own personal gain, or doing anything that would be considered illegal, unethical, or harmful to others. Just as doctors and lawyers must keep patient information confidential, programmers must respect an individual’s rights to privacy.

A programmer who changes information in a database containing financial records for his or her own personal gain—for example, changes the amount of money in a bank account—is guilty of computer theft or computer fraud. This is a felony that can lead to fines and imprisonment.

computer theft (computer fraud) illegally obtaining money by falsifying information in a computer database
