
Display "How many hours did you work?".
Input hours.
Display "How much do you get paid per hour?".
Input rate.
Store the value of hours times rate in the pay variable.
Display the value in the pay variable.

Notice the pseudocode contains statements that look more like commands than the English statements that describe the algorithm in Section 4 (What Is a Program Made of?). The pseudocode even names variables and describes mathematical operations.

- 4. Check the model for logical errors.

Logical errors are mistakes that cause the program to produce erroneous results. Once a hierarchy chart, flowchart, or pseudocode model of the program is assembled, it should be checked for these errors. The programmer should trace through the charts or pseudocode, checking the logic of each step. If an error is found, the model can be corrected before the next step is attempted.

- 5. Type the code, save it, and compile it.

Once a model of the program (hierarchy chart, flowchart, or pseudocode) has been created, checked, and corrected, the programmer is ready to write source code on the computer. The programmer saves the source code to a file and begins the process of translating it to machine language. During this step the compiler will find any syntax errors that may exist in the program.

- 6. Correct any errors found during compilation. Repeat Steps 5 and 6 as many times as necessary.

If the compiler reports any errors, they must be corrected. Steps 5 and 6 must be repeated until the program is free of compile-time errors.

- 7. Run the program with test data for input.

Once an executable file is generated, the program is ready to be tested for run-time errors. A run-time error is an error that occurs while the program is running. These are usually logical errors, such as mathematical mistakes.

Testing for run-time errors requires that the program be executed with sample data or sample input. The sample data should be such that the correct output can be predicted. If the program does not produce the correct output, a logical error is present in the program.

- 8. Correct any errors found while running the program. Repeat Steps 5 through 8 as many times as necessary.

When run-time errors are found in a program, they must be corrected. You must identify the step where the error occurred and determine the cause. Desk-checking is a process that can help locate run-time errors. The term desk-checking means the programmer starts reading the program, or a portion of the program, and steps through each statement. A sheet of paper is often used in this process to jot down the current contents of all variables and sketch what the screen looks like after each output operation. When a variable's contents change, or information is displayed on the screen, this is noted. By stepping through each statement, many errors can be located and corrected. If an error is a result of incorrect logic (such as an improperly stated math formula), you must correct the statement or statements involved in the logic. If an error is due to an incomplete understanding of the program requirements, then you must restate the program purpose and modify the hierarchy and/or flowcharts, pseudocode, and source code. The program must then be saved, recompiled and retested. This means Steps 5 through 8 must be repeated until the program reliably produces satisfactory results.

- 9. Validate the results of the program.

When you believe you have corrected all the run-time errors, enter test data and determine whether the program solves the original problem.

## What Is Software Engineering?

The field of software engineering encompasses the whole process of crafting computer software. It includes designing, writing, testing, debugging, documenting, modifying, and maintaining complex software development projects. Like traditional engineers, software engineers use a number of tools in their craft. Here are a few examples:

- Program specifications
- Charts and diagrams of screen output
- Hierarchy charts and flowcharts
- Pseudocode
- Examples of expected input and desired output
- Special software designed for testing programs

Most commercial software applications are very large. In many instances one or more teams of programmers, not a single individual, develop them. It is important that the program requirements be thoroughly analyzed and divided into subtasks that are handled by individual teams, or individuals within a team.

In Step 3 of the programming process, you were introduced to the hierarchy chart as a tool for top-down design. The subtasks that are identified in a top-down design can easily become modules, or separate components of a program. If the program is very large or complex, a team of software engineers can be assigned to work on the individual modules. As the project develops, the modules are coordinated to finally become a single software application.

## Procedural and Object-Oriented Programming

> CONCEPT: Procedural programming and object-oriented programming are two ways of thinking about software development and program design.

C++ is a language that can be used for two methods of writing computer programs: procedural programming and object-oriented programming. This text is designed to teach you some of both.

In procedural programming, the programmer constructs procedures (or functions, as they are called in C++). The procedures are collections of programming statements that perform a specific task. The procedures each contain their own variables and commonly share variables with other procedures. This is illustrated by Figure 13.

### Figure 13

![](img/ea048bc65e8ee21d98a0fbb890f80641_28_0.png)

Procedural programming is centered on the procedure, or function. Object-oriented programming (OOP), on the other hand, is centered on the object. An object is a programming element that contains data and the procedures that operate on the data. It is a self-contained unit. This is illustrated in Figure 14.

### Figure 14

![](img/ea048bc65e8ee21d98a0fbb890f80641_28_1.png)

The objects contain, within themselves, both information and the ability to manipulate the information. Operations are carried out on the information in an object by sending the object a message. When an object receives a message instructing it to perform some operation, it carries out the instruction.

## Checkpoint

- 25. What four items should you identify when defining what a program is to do?
- 26. What does it mean to “visualize a program running”? What is the value of such an activity?
- 27. What is a hierarchy chart?
- 28. Describe the process of desk-checking.

- 29. Describe what a compiler does with a program's source code.
- 30. What is a run-time error?
- 31. Is a syntax error (such as misspelling a key word) found by the compiler or when the program is running?
- 32. What is the purpose of testing a program with sample data or input?
- 33. Briefly describe the difference between procedural and object-oriented programming.

## Review Questions and Exercises

### Short Answer

- 1. Both main memory and secondary storage are types of memory. Describe the difference between the two.
- 2. What is the difference between system software and application software?
- 3. What type of software controls the internal operations of the computer's hardware?
- 4. Why must programs written in a high-level language be translated into machine language before they can be run?
- 5. Why is it easier to write a program in a high-level language than in machine language?
- 6. Explain the difference between an object file and an executable file.
- 7. What is the difference between a syntax error and a logical error?

### Fill-in-the-Blank

- 8. Computers can do many different jobs because they can be ______.
- 9. The job of the ______ is to fetch instructions, carry out the operations commanded by the instructions, and produce some outcome or resultant information.
- 10. Internally, the CPU consists of the ______ and the ______.
- 11. A(n) ______ is an example of a secondary storage device.
- 12. The two general categories of software are ______ and ______.
- 13. A program is a set of ______.
- 14. Since computers can't be programmed in natural human language, algorithms must be written in a(n) ______ language.
- 15. ______ is the only language computers really process.
- 16. ______ languages are close to the level of humans in terms of readability.
- 17. ______ languages are close to the level of the computer.
- 18. A program's ability to run on several different types of computer systems is called ______.
- 19. Words that have special meaning in a programming language are called ______.
- 20. Words or names defined by the programmer are called ______.
- 21. ______ are characters or symbols that perform operations on one or more operands.
