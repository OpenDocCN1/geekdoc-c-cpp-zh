
If the error is a result of incorrect logic (such as an improperly stated math formula), you must correct the statement or statements involved in the logic. If the error is due to an incomplete understanding of the program requirements, then you must restate the program’s purpose and modify all affected charts, pseudocode, and source code. The program must then be saved, recompiled, relinked, and retested. This means steps 4 through 10 must be repeated until the program reliably produces satisfactory results.

### 11. Validate the results of the program.

When you believe you have corrected all errors, enter test data to verify that the program solves the original problem.

## What is Software Engineering?

The field of software engineering encompasses the complete process of crafting computer software. It includes designing, writing, testing, debugging, documenting, modifying, and maintaining complex software development projects. Like traditional engineers, software engineers use a number of tools in their craft. Here are a few examples:

- Program specifications
- Charts and diagrams of screen output
- Hierarchy charts
- Pseudocode
- Examples of expected input and desired output
- Special software designed for testing programs

Most commercial software applications are very large. In many instances one or more teams of programmers, not a single individual, develop them. It is important that the program requirements be thoroughly analyzed and divided into subtasks that are handled by individual teams or individuals within a team.

In step 3 of the programming process, you were introduced to the hierarchy chart as a tool for top-down design. When the subtasks identified in a top-down design are long or complex, they can be developed as modules, or separate components, of a program. If the program is very large or complex, a team of software engineers can be assigned to work on the individual modules. As the project develops, the modules are coordinated to become a single software application.

## Checkpoint

- 1.25 What four items should you identify when defining what a program is to do?
- 1.26 What does it mean to “visualize a program running”? What is the value of doing this?
- 1.27 What is a hierarchy chart?
- 1.28 What is pseudocode?
- 1.29 What is the difference between high level pseudocode and detailed pseudocode?
- 1.30 Describe what a compiler does with a program’s source code.
- 1.31 What is a logic error?
- 1.32 What is a run-time error?
- 1.33 Describe the process of desk-checking.

## 1.7 Tying It All Together: Hi! It's Me

Most programs, as you have learned, have three primary activities: input, processing, and output. But it is possible to write a program that has only output. Program 1-2, shown below, displays the message:

```
Hi! It's me.
I'm learning to program!
```

Program 1-2 can be found in the Chapter 1 folder on the book's companion website. Open the program in whatever C++ development environment your class is using. Then compile it and run it. Your instructor will show you how to do this.

### Program 1-2

```
//This program prints a message with your name in it.
#include <iostream>
using namespace std;

int main()
{
    cout << "Hi! It's me.\n";
    cout << "I'm learning to program!\n";
    return 0;
}
```

Once you have run it, change the word me on line 7 to your name to personalize the message. Then recompile and rerun the program.

In the next chapter you will learn what the ' and \n do.

## Review Questions and Exercises

### Fill-in-the-Blank and Short Answer

- 1. Computers can do many different jobs because they can be ______.
- 2. The job of the ______ is to fetch instructions, carry out the operations commanded by the instructions, and produce some outcome or resultant information.
- 3. Internally, the CPU consists of the ______ and the ______.
- 4. A(n) ______ is an example of a secondary storage device.
- 5. The two general categories of software are ______ and ______.
- 6. A program is a set of ______.
- 7. Since computers can't be programmed in natural human language, algorithms must be written in a(n) ______ language.
- 8. ______ is the only language computers really process.
- 9. ______ languages are close to the level of humans in terms of readability.
- 10. ______ languages are close to the level of the computer.
- 11. A program's ability to run on several different types of computer systems is called ______.
- 12. ______ words that have special meaning in a programming language are called ______ words.
- 13. Words or names defined by the programmer are called ______.
- 14. ______ are characters or symbols that perform operations on one or more operands.
- 15. ______ characters or symbols mark the beginning or ending of programming statements, or separate items in a list.
- 16. The rules that must be followed when constructing a program are called ______.
- 17. A(n) ______ is a named storage location.
- 18. A variable must be ______ before it can be used in a program.
- 19. The three primary activities of a program are ______, ______, and ______.
- 20. ______ is information a program gathers from the outside world.
- 21. ______ is information a program sends to the outside world.
- 22. A(n) ______ is a diagram that graphically illustrates the structure of a program.
- 23. Both main memory and secondary storage are types of memory. Describe the difference between the two.
- 24. What is the difference between system software and application software?
- 25. What is the difference between a syntax error and a logical error?

### Algorithm Workbench

- 26. Available Credit
  Design a hierarchy chart for a program that calculates a customer's available credit. The program should carry out the following steps:
  - 1. Display the message “Enter the customer’s maximum credit.”
  - 2. Wait for the user to enter the customer’s maximum credit.
  - 3. Display the message “Enter the amount of credit used by the customer.”
  - 4. Wait for the user to enter the customer’s credit used.
  - 5. Subtract the used credit from the maximum credit to get the customer’s available credit.
  - 6. Display a message that shows the customer’s available credit.

- 27. Account Balance
  Write high-level and detailed pseudocode for a program that calculates the current balance in a bank account. The program must ask the user for
  - The starting balance
  - The total dollar amount of deposits made
  - The total dollar amount of withdrawals made
  Once the program calculates the current balance, it should be displayed on the screen.

- 28. Sales Tax
  Write high-level and detailed pseudocode for a program that calculates the total of a retail sale. The program should ask the user for
  - The retail price of the item being purchased
  - The sales tax rate
  Once these items have been entered, the program should calculate and display
  - The sales tax for the purchase
  - The total of the sale

### Predict the Output

Questions 29–32 are programs expressed as English statements. What would each display on the screen if they were actual programs?

- 29. The variable sum starts with the value 0.
  Add 10 to sum.
  Add 15 to sum.
  Add 20 to sum.
  Display the value of sum on the screen.

![](img/9245f44394d422ccff065269d9e9978e_51_0.png)

- 30. The variable x starts with the value 0.
  The variable y starts with the value 5.
  Add 1 to x.
  Add 1 to y.
  Add x and y, and store the result in y.
  Display the value in y on the screen.

- 31. The variable j starts with the value 10.
  The variable k starts with the value 2.
  The variable i starts with the value 4.
  Store the value of j times k in j.
  Store the value of k times i in i.
  Add j and i, and store the result in k.
  Display the value in k on the screen.

- 32. The variable a starts with the value 1.
  The variable b starts with the value 10.
  The variable c starts with the value 100.
  The variable x starts with the value 0.
  Store the value of c times 3 in x.
  Add the value of b times 6 to the value already in x.
  Add the value of a times 5 to the value already in x.
  Display the value in x on the screen.
