
## EXERCISES

- 1. Mark the following statements as true or false.
  - a. The first device known to carry out calculations was the Pascaline.
  - b. Modern-day computers can accept spoken-word instructions, but cannot imitate human reasoning.
  - c. In Unicode, every character is coded as a sequence of sixteen bits.
  - d. The arithmetic operations are performed inside the CPU and, if an error is found, it outputs the logical errors.
  - e. A sequence of 0s and 1s is called a decimal code.
  - f. A Java compiler is a program that translates a Java program into bytecode.
  - g. Bytecode is the machine language of the JVM.
  - h. The CPU stands for command performing unit.
  - i. RAM stands for readily available memory.
  - j. A program written in a high-level programming language is called a source program.
  - k. ZB stands for zero byte.
  - l. The first step in the problem-solving process is to analyze the problem.

- 2. Name two input devices.

- 3. Name two output devices.

- 4. Why is secondary storage needed?

- 5. What is the function of an operating system?

- 6. What are the two types of programs?

- 7. What are the differences between machine languages and high-level languages?

- 8. What is a source program?

- 9. What kind of errors are reported by a compiler?

- 10. Why do you need to translate a program written in a high-level language into machine language?

- 11. Why would you prefer to write a program in a high-level language rather than a machine language?

- 12. What are the advantages of problem analysis and algorithm design over directly writing a program in a high-level language?

- 13. Design an algorithm to find the weighted average of four test scores. The four test scores and their respective weights are given in the following format:
  ...
  testScore1 weightTestScore1

  For example, a sample data is as follows:

| testScore | weight |
|-----------|--------|
| 75 | 0.20 |
| 95 | 0.35 |
| 85 | 0.15 |
| 65 | 0.30 |

- 14. Given the radius, in inches, and price of a pizza, design an algorithm and write the pseudocode to find the price of the pizza per square inch.

- 15. To make a profit, the prices of the items sold in a furniture store are marked up by 80%. After marking up the prices each item is put on sale at a discount of 10%. Design an algorithm to find the selling price of an item sold at the furniture store. What information do you need to find the selling price?

- 16. Suppose a, b, and c denote the lengths of the sides of a triangle. Then, the area of the triangle can be calculated using the formula:

  √(s(s-a)(s-b)(s-c))

  where s = (1/2)(a + b + c). Design an algorithm that uses this formula to find the area of a triangle. What information do you need to find the area?

- 17. Suppose that the cost of sending an international fax is calculated as follows: Service charges $3.00, $0.20 per page for the first 10 pages, and $0.10 for each additional page. Design an algorithm that asks the user to enter the number of pages to be faxed. The algorithm then uses the number of pages to be faxed to calculate the amount due.

- 18. You are given a list of students' names and their test scores. Design an algorithm that does the following:
  - a. Calculates the average test scores.
  - b. Determines and prints the names of all the students whose test score is below the average test score.
  - c. Determines the highest test score.
  - d. Prints the names of all the students whose test score is the same as the highest test score.

  (You must divide this problem into subproblems as follows: The first subproblem determines the average test score. The second subproblem determines and prints the names of all the students whose test score is below the average test score. The third subproblem determines the highest test score. The fourth subproblem prints the names of all the students whose test score is the same as the highest test score. The main algorithm combines the solutions of the subproblems.)

## Basic Elements of Java

### IN THIS CHAPTER, YOU WILL:

- Become familiar with the basic components of a Java program, including methods, special symbols, and identifiers
- Explore primitive data types
- Discover how to use arithmetic operators
- Examine how a program evaluates arithmetic expressions
- Explore how mixed expressions are evaluated
- Learn about type casting
- Become familiar with the String type
- Learn what an assignment statement is and what it does
- Discover how to input data into memory by using input statements
- Become familiar with the use of increment and decrement operators
- Examine ways to output results using output statements
- Learn how to import packages and why they are necessary
- Discover how to create a Java application program
- Learn how to understand and correct syntax errors
- Explore how to properly structure a program, including using comments to document a program
- Learn how to avoid bugs using consistent and proper formatting, and code walk-through
- Learn how to do a code walk-through

In this chapter, you will learn the basics of Java. As you begin to learn the Java programming language, two questions naturally arise: First, what is a computer program? Second, what is programming? A computer program, or a program, is a sequence of statements intended to accomplish a task. Programming is the process of planning and creating a program. These two definitions tell the truth, but not the whole truth, about programming. It might take an entire book to give a satisfactory definition of programming. An analogy might help you gain a better grasp of the nature of programming, so we’ll use a topic on which almost everyone has some knowledge—cooking. A recipe is also a program, and everyone with some cooking experience can agree on the following:

- 1. It is usually easier to follow a recipe than to create one.
- 2. There are good recipes and there are bad recipes.
- 3. Some recipes are easy to follow and some are difficult to follow.
- 4. Some recipes produce reliable results and some do not.
- 5. You must have some knowledge of how to use cooking tools to follow a recipe to completion.
- 6. To create good new recipes, you must have significant knowledge and understanding of cooking.

These same six points can also be applied to programming. Let us take the cooking analogy one step further. Suppose you want to teach someone how to become a chef. How would you go about it? Would you introduce the person to good food, hoping that the person develops a taste for it? Would you have the person follow recipe after recipe in the hope that some of the techniques rub off? Or, would you first teach the use of the tools, the nature of ingredients and foods and spices, and then explain how these concepts fit together?

Just as there are many ways to teach cooking, there are also different ways to teach programming. However, some fundamentals apply to programming, just as they do to cooking or other activities, such as music.

Learning a programming language is like learning to become a chef or learning to play a musical instrument. All three skills require direct interaction with the tools. You cannot become a good chef just by reading recipes. Similarly, you cannot learn to play musical instruments by reading books about musical instruments. The same is true of programming. You must have a fundamental knowledge of the language, and you must test your programs on the computer to make sure that each program does what it is supposed to do.

## A Java Program

In this and the next chapter, you will learn the basic elements and concepts of the Java programming language used to create a Java program. In addition to giving examples to illustrate various concepts, we also include Java programs to help clarify the concepts. This section gives an example of a Java program. At this point you need not be too concerned with the details of this program. You only need to understand the effect of an output statement, which is introduced in the program.

Consider the following Java (application) program:

```
// ********************************************************
// This is a simple Java program. It displays three lines
// of text, including the sum of two numbers.
// ********************************************************

public class ASimpleJavaProgram
{
   public static void main(String[] args)
   {
      System.out.println("My first Java program.");
      System.out.println("The sum of 2 and 3 = " + 5);
      System.out.println("7 + 8 = " + (7 + 8));
   }
}
```

Sample Run: (When you compile and execute this program, the following three lines are displayed on the screen.)

```
My first Java program.
The sum of 2 and 3 = 5
7 + 8 = 15
```

This output is displayed on the screen when the following three lines are executed:

```
System.out.println("My first Java program.");
System.out.println("The sum of 2 and 3 = " + 5);
System.out.println("7 + 8 = " + (7 + 8));
```

To explain how this happens, let's first consider the statement:

```
System.out.println("My first Java program.");
```

This is an example of a Java output statement. It causes the program to evaluate whatever is in the parentheses and display the result on the screen. Typically, anything in double quotation marks, called a string, evaluates to itself, that is, its value is the string itself. Therefore, the statement causes the system to display the following line on the screen:

```
My first Java program.
```

(In general, when a string is printed, it is printed without the double quotation marks.)

Now let's consider the statement:

```
System.out.println("The sum of 2 and 3 = " + 5);
```

In this output statement, the parentheses contain the string "The sum of 2 and 3 = ", + (the plus sign), and the number 5. Here the symbol + is used to concatenate (join) the operands. In this case, the system automatically converts the number 5 into a string, joins that string with the first string, and displays the following line on the screen:

```
The sum of 2 and 3 = 5
```
