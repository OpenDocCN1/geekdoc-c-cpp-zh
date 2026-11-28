
## Figure 1-10

![](img/b0fd593dc94af7459b788a558d2ae110_54_0.png)

A flowchart is a diagram that shows the logical flow of a program. It is a useful tool for planning each operation a program must perform and the order in which the operations are to occur.

> NOTE: Information on creating flowcharts can be found in Appendix N on this book's companion website at pearsonhighered.com/gaddis.

Pseudocode is a cross between human language and a programming language. Although the computer can't understand pseudocode, programmers often find it helpful to write an algorithm using it. This is because pseudocode is similar to natural language, yet close enough to programming language that it can be easily converted later into program source code. By writing the algorithm in pseudocode first, the programmer can focus on just the logical steps the program must perform, without having to worry yet about syntax or about details such as how output will be displayed.

Pseudocode can be written at a high level or at a detailed level. Many programmers use both forms. High-level pseudocode simply lists the steps a program must perform. Here is high-level pseudocode for the pay-calculating program.

```
Get payroll data
Calculate gross pay
Display gross pay
```

High-level pseudocode can be expanded to produce detailed pseudocode. Here is the detailed pseudocode for the same program. Notice that it even names variables and tells what mathematical operations to perform.

```
Ask the user to input the number of hours worked
Input hours
Ask the user to input the hourly pay rate
Input rate
Set pay equal to hours times rate
Display pay
```

![](img/b0fd593dc94af7459b788a558d2ae110_54_1.png)

## 4. Check the model for logical errors.

Logical errors, also called logic errors, are mistakes that cause a program to produce erroneous results. Examples of logical errors would be using the wrong variable's value in a computation or performing order-dependent actions in the wrong order. Once a model of the program has been created, it should be checked for logical errors. The programmer should trace through the charts or pseudocode, checking the logic of each step. If an error is found, the model can be corrected before the actual program source code is written. In general, the earlier an error is detected in the programming process, the easier it is to correct.

## 5. Write the program source code.

Once a model of the program (hierarchy chart, flowchart, or pseudocode) has been created, checked, and corrected, the programmer is ready to write the source code, using an actual computer programming language, such as C++. Most programmers write the code directly on the computer, typing it into a text editor. Some programmers, however, prefer to write the program on paper first, then enter it into the computer. Once the program has been entered, the source code is saved to a file.

## 6. Compile the source code.

Next the saved source code is ready to be compiled. The compiler will translate the source code to machine language.

## 7. Correct any errors found during compilation.

If the compiler reports any errors, they must be corrected and the code recompiled. This step is repeated until the program is free of compile-time errors.

## 8. Link the program to create an executable file.

Once the source code compiles with no errors, it can be linked with the libraries specified by the program #include statements to create an executable file. If an error occurs during the linking process, it is likely that the program has failed to include a needed library file. The needed file must be included and the program relinked.

## 9. Run the program using test data for input.

Once an executable file is generated, the program is ready to be tested for run-time and logic errors. A run-time error occurs when the running program asks the computer to do something that is impossible, such as divide by zero. Normally a run-time error causes the program to abort. If the program runs, but fails to produce correct results, it likely contains one or more logic errors. To help identify such errors, it is important that the program be executed with carefully selected sample data that allows the correct output to be predicted.

## 10. Correct any errors found while running the program.

When run-time or logic errors occur in a program, they must be corrected. You must identify the step where the error occurred and determine the cause.

Desk-checking is a process that can help locate these types of errors. The term desk-checking means the programmer starts reading the program, or a portion of the program, and steps through each statement. A sheet of paper is often used in this process to jot down the current contents of all variables and sketch what the screen looks like after each output operation. When a variable's contents change, or information is displayed on the screen, this is noted. By stepping through each statement in this manner, many errors can be located and corrected.

If the error is a result of incorrect logic (such as an improperly stated math formula), you must correct the statement or statements involved in the logic. If the error is due to an incomplete understanding of the program requirements, then you must restate the program's purpose and modify all affected charts, pseudocode, and source code. The program must then be saved, recompiled, relinked, and retested. This means steps 4 through 10 must be repeated until the program reliably produces satisfactory results.

## 11. Validate the results of the program.

When you believe you have corrected all errors, enter test data to verify that the program solves the original problem.

## What Is Software Engineering?

The field of software engineering encompasses the complete process of crafting computer software. It includes designing, writing, testing, debugging, documenting, modifying, and maintaining complex software development projects. Like traditional engineers, software engineers use a number of tools in their craft. Here are a few examples:

- Program specifications
- Charts and diagrams of screen output
- Hierarchy charts
- Pseudocode
- Examples of expected input and desired output
- Special software designed for testing programs

Most commercial software applications are very large. In many instances one or more teams of programmers, not a single individual, develop them. It is important that the program requirements be thoroughly analyzed and divided into subtasks that are handled by individual teams or individuals within a team.

In step 3 of the programming process, you were introduced to the hierarchy chart as a tool for top-down design. When the subtasks identified in a top-down design are long or complex, they can be developed as modules, or separate components, of a program. If the program is very large or complex, a team of software engineers can be assigned to work on the individual modules. As the project develops, the modules are coordinated to become a single software application.

![](img/b0fd593dc94af7459b788a558d2ae110_56_0.png)

## Checkpoint

- 1.25 What four items should you identify when defining what a program is to do?
- 1.26 What does it mean to “visualize a program running”? What is the value of doing this?
- 1.27 What is a hierarchy chart?
- 1.28 What is pseudocode?
- 1.29 What is the difference between high-level pseudocode and detailed pseudocode?
- 1.30 Describe what a compiler does with a program's source code.
- 1.31 What is a logic error?
- 1.32 What is a run-time error?
- 1.33 Describe the process of desk-checking.

## 1.7 Tying It All Together: Hi! It's Me

Most programs, as you have learned, have three primary activities: input, processing, and output. But it is possible to write a program that has only output. Program 1-2, shown below, displays the message:

```
Hi! It's me.
I'm learning to program!
```

Program 1-2 can be found in the Chapter 1 programs folder on the book's companion website. Open the program in whatever C++ development environment your class is using. Then compile it and run it. Your instructor will show you how to do this.

## Program 1-2

```
1 //This program prints a message with your name in it.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7     cout << "Hi! It's me.\n";
8     cout << "I'm learning to program!\n";
9     return 0;
10 }
```

Once you have run the program, change the word me on line 7 to your name to personalize the message. Then recompile and rerun the program.

In the next chapter you will learn what the \' and \n do.

## Review Questions and Exercises

### Fill-in-the-Blank and Short Answer

- 1. Computers can do many different jobs because they can be ______.
- 2. The job of the ______ is to fetch instructions, carry out the operations commanded by the instructions, and produce some outcome or resultant information.
- 3. Internally, the CPU consists of the ______ and the ______.
- 4. A(n) ______ is an example of a secondary storage device.
- 5. The two general categories of software are ______ and ______.
