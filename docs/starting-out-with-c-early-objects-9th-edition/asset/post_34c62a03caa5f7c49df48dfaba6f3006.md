
It causes the computer to display the message “How many hours did you work?” on the screen. Statements can be a combination of keywords, operators, and programmer-defined symbols. Statements usually occupy only one line in a program, but sometimes they are spread out over more than one line.

## Variables

A variable is a named storage location in the computer’s memory for holding a piece of data. The data stored in variables may change while the program is running (hence the name “variable”). Notice that in Program 1-1 the words hours, rate, and pay appear in several places. All three of these are the names of variables. The hours variable is used to store the number of hours the user worked. The rate variable stores the user’s hourly pay rate. The pay variable holds the result of hours multiplied by rate, which is the user’s gross pay.

NOTE: Notice the variables in Program 1-1 have names that reflect their purpose. This is considered good programming because it makes it easy to guess what each variable is being used for just by reading its name. This is discussed further in Chapter 2.

Variables are symbolic names that represent locations in the computer’s random-access memory (RAM). When information is stored in a variable, it is actually stored in RAM. Assume a program has a variable named length. Figure 1-8 illustrates the way the variable name represents a memory location.

## Figure 1-8

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
| 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 |

In Figure 1-8 the variable length is holding the value 72. The number 72 is actually stored in RAM at address 23, but the name length symbolically represents this storage location. You can think of a variable as a box that holds information. In Figure 1-8, the number 72 is stored in the box named length. Only one item may be stored in the box at any given time. If the program stores another value in this box, it will take the place of the number 72.

## Variable Definitions

In programming, there are two general types of data: numbers, such as 3, and characters, such as the letter ‘A’. Numbers are used to perform mathematical operations, and characters are used to print information on the screen or on paper.

Numeric data can be categorized even further. For instance, the following are all whole numbers, or integers:

- 5
- 7
- -129
- 32154

The following are real, or floating-point, numbers:

- 3.14159
- 6.7
- 1.0002

When you create a variable in a C++ program, you must know what type of data the program will be storing in it. Look at line 7 of Program 1-1:

```
double hours, rate, pay;
```

The word double in the statement indicates that the variables hours, rate, and pay will be used to hold double precision floating-point numbers. This statement is called a variable definition. In C++, all variables must be defined before they can be used because the variable definition is what causes the variables to be created in memory. If you review the listing of Program 1-1, you will see that the variable definitions come before any other statements using those variables.

## 1.5 Input, Processing, and Output

CONCEPT: The three primary activities of a program are input, processing, and output.

Computer programs typically perform a three-step process of gathering input, performing some process on the information gathered, and then producing output. Input is information a program collects from the outside world. It can be sent to the program by the user, who is entering data at the keyboard or using the mouse. It can also be read from disk files or hardware devices connected to the computer. Program 1-1 allows the user to enter two items of information: the number of hours worked and the hourly pay rate. Lines 11 and 15 use the cin (pronounced “see in”) object to perform these input operations:

```
cin >> hours;
cin >> rate;
```

Once information is gathered from the outside world, a program usually processes it in some manner. In Program 1-1, the hours worked and hourly pay rate are multiplied in line 18 to produce the value assigned to the variable pay:

```
pay = hours * rate;
```

Output is information that a program sends to the outside world. It can be words or graphics displayed on a screen, a report sent to the printer, data stored in a file, or information sent to any output device connected to the computer.

Lines 10, 14, and 21 in Program 1-1 all use the cout (pronounced “see out”) object to display messages on the computer’s screen.

```
cout << "How many hours did you work? ";
cout << "How much do you get paid per hour? ";
cout << "You have earned $ " << pay << endl;
```

You will learn more about objects later in the book and about the cout and cin objects in Chapters 2 and 3.

## Checkpoint

- 1.18 Describe the difference between a keyword and a programmer-defined symbol.
- 1.19 Describe the difference between operators and punctuation symbols.
- 1.20 Describe the difference between a program line and a statement.
- 1.21 Why are variables called “variable”?
- 1.22 What happens to a variable’s current contents when a new value is stored there?
- 1.23 What must take place in a program before a variable is used?
- 1.24 What are the three primary activities of a program?

## 1.6 The Programming Process

CONCEPT: The programming process consists of several steps, which include design, creation, testing, and debugging activities.

## Designing and Creating a Program

Now that you have been introduced to what a program is, it’s time to consider the process of creating a program. Quite often, when inexperienced students are given programming assignments, they have trouble getting started because they don’t know what to do first. If you find yourself in this dilemma, the steps listed in Figure 1-9 may help. These are the steps recommended for the process of writing a program.

## Figure 1-9

- 1. Define what the program is to do.
- 2. Visualize the program running on the computer.
- 3. Use design tools to create a model of the program.
- 4. Check the model for logical errors.
- 5. Write the program source code.
- 6. Compile the source code.
- 7. Correct any errors found during compilation.
- 8. Link the program to create an executable file.
- 9. Run the program using test data for input.
- 10. Correct any errors found while running the program.
  - Repeat steps 4 through 10 as many times as necessary.
- 11. Validate the results of the program.

The steps listed in Figure 1-9 emphasize the importance of planning. Just as there are good ways and bad ways to build a house, there are good ways and bad ways to create a program. A good program always begins with planning.

With the pay-calculating program as our example, let's look at each step in more detail.

### 1. Define what the program is to do.

This step requires that you clearly identify the purpose of the program, the information that is to be input, the processing that is to take place, and the desired output. Here are the requirements for the example program:

- Purpose: To calculate the user's gross pay.
- Input: Number of hours worked, hourly pay rate.
- Processing: Multiply number of hours worked by hourly pay rate. The result is the user's gross pay.
- Output: Display a message indicating the user's gross pay.

### 2. Visualize the program running on the computer.

Before you create a program on the computer, you should first create it in your mind. Step 2 is the visualization of the program. Try to imagine what the computer screen looks like while the program is running. If it helps, draw pictures of the screen, with sample input and output, at various points in the program. For instance, here is the screen produced by the pay-calculating program:

![](img/b0fd593dc94af7459b788a558d2ae110_53_0.png)

In this step, you must put yourself in the shoes of the user. What messages should the program display? What questions should it ask? By addressing these issues, you will have already determined most of the program's output.

### 3. Use design tools to create a model of the program.

While planning a program, the programmer uses one or more design tools to create a model of the program. Three common design tools are hierarchy charts, flowcharts, and pseudocode. A hierarchy chart is a diagram that graphically depicts the structure of a program. It has boxes that represent each step in the program. The boxes are connected in a way that illustrates their relationship to one another. Figure 1-10 shows a hierarchy chart for the pay-calculating program.

A hierarchy chart begins with the overall task and then refines it into smaller subtasks. Each of the subtasks is then refined into even smaller sets of subtasks, until each is small enough to be easily performed. For instance, in Figure 1-10, the overall task “Calculate Gross Pay” is listed in the top level box. That task is broken into three subtasks. The first subtask, “Get Payroll Data from User,” is broken further into two subtasks. This process of “divide and conquer” is known as top-down design.
