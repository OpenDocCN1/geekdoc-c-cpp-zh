
2. Name some commonly used GUI components and their uses.

3. Name a GUI component that can be used for both input and output.

4. Name two input GUI components.

5. Why do you need labels in a GUI program?

6. Why would you prefer a GUI program over a non-GUI version?

7. What are the advantages of problem analysis, GUI design, and algorithm design over directly writing a program?

8. Modify the temperature conversion program to convert centimeters to inches, and vice versa.

9. Modify the program to compute the area and perimeter of a rectangle so that your new program will compute the sum and product of two numbers.

10. Fill in the blanks in each of the following:
a. A(n) ______ places GUI components in a container.
b. Clicking a button is a(n) ______.
c. The method ______ is invoked when a button is pressed and a(n) ______ is registered to handle the event.
d. A ______ operator is needed to instantiate an object.
e. A class has two types of members: ______ and ______.
f. To create a window, you extend the ______ class.
g. Every GUI program is a(n) ______ program.
h. The method ______ gets the string in the JTextField and the method ______ changes the string displayed in a JTextField.
i. If Student is a class and you create a new class GradStudent by extending Student, then Student is a(n) ______ and GradStudent is a(n) ______.
j. Event and event listener classes are contained in the package ______.
k. The unit of measure of length in a window is ______.

11. Write necessary statements to create the following GUI components:
a. A JLabel with the text string "Enter the number of courses"
b. A JButton with the text string "Run"
c. A JTextField that can display 15 characters
d. A window with the title "Welcome Home!"
e. A window with a width of 200 pixels and a height of 400 pixels
f. A JTextField that displays the string "Apple tree"

12. Correct the syntax errors in the following program and add any additional statements necessary to make the program work:

```java
import javax.swing.*;
public class ROne extends JFrame
{
    static private final int WIDTH = 400;
    static private final int HEIGHT = 300;
    public RectangleProgramOne()
    {
        setTitle("Welcome");
        setSize(WIDTH, HEIGHT);
        SetVisible(true);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
    }
    public static void main(String args[])
    {
        ROne r1 = r1();
    }
}
```

13. Correct the syntax errors in the following program:

```java
public class RTwo extends JFrame
{
    public RTwoProgram()
    {
        private JLabel length, width, area;
        setTitle("Good Day Area");
        length = JLabel("Enter the length);
        width = JLabel("Enter the width);
        area = JLabel("Area: ");
        containerPane = ContentPane();
        pane.setLayout(GridLayout(4,1));
        setSize(WIDTH, HEIGHT);
        setVisible();
        setDefaultCloseOperation(EXIT_ON_CLOSE);
    }
    public static void main(String args[])
    {
        RTwoProgram R2 = new RTwoProgram();
    }
}
```

14. Consider a common DVD player. What are the methods of a DVD player?

15. What are the methods of an ATM?

16. Do an OOD analysis of the following problem: Write a program to input the dimensions of a cylinder, and calculate and print the surface area and volume.

17. Lead County Credit Union (LCCU) has recently upgraded its software systems to an OOD design. List at least five classes that you think should be included in this design. For each class, identify some of the data members and methods.

18. Your local public library wants to design new software to keep track of patrons, books, and lending activity. List at least three classes you think should be in the design. For each class, identify some data members and methods.

19. The Custom Consulting Company (CCC) places temporary computer professionals in companies that request such employees. CCC's business can be explained as follows:

CCC keeps a list of professionals willing to work or currently working on a temporary assignment. A professional may have up to three qualifications, including programmer, senior programmer, analyst, tester, designer, and so on. A company always requests a professional with a single specific qualification. CCC keeps a list of all its clients (that is, a list of other companies) and their current needs. If CCC can find a match, a professional with the required qualification is assigned to a specific opening at one of CCC's clients.

Identify at least five classes and, for each class, list possible data members and methods.

## PROGRAMMING EXERCISES

- 1. Design a GUI program to find the weighted average of four test scores. The four test scores and their respective weights are given in the following format:
  testscore1 weight1
  ...
  For example, the sample data is as follows:
  75 0.20
  95 0.35
  85 0.15
  65 0.30
  The user is supposed to enter the data and press a Calculate button. The program must display the weighted average.

- 2. Write a GUI program that converts seconds to years, weeks, days, hours, and minutes. For this problem, assume 1 year is 365 days.

- 3. Design and implement a GUI program to compare two strings and display the larger one.

4. Write a GUI program to convert a character to a corresponding integer, and vice versa.

5. Write a GUI program to convert all letters in a string to uppercase letters. For example, `A1b34eRt` will be converted to `A1B34ERT`.

6. Write a GUI program to convert all lowercase letters in a string to uppercase letters, and vice versa. For example, `A1b34eRt` will be converted to `a1B34ErT`.

7. Write a GUI program to compute the amount of a certificate of deposit on maturity. The sample data follows:

```
Amount deposited: 80000.00
Years: 15
Interest rate: 7.75
```

Hint: To solve this problem, compute 80000.00 (1 + 7.75 / 100)^15.

8. Write a GUI program that will accept three (integer) input values, say, x, y, and z, and then verify whether or not x * x + y * y = z * z.

9. Design and implement a GUI program to convert a positive number given in one base to another base. For this problem, assume that both bases are less than or equal to 10. Consider the sample data:

```
number = 2010, base = 3, and new base = 4.
```

In this case, first convert 2010 in base 3 into the equivalent number in base 10 as follows:

```
2 * 3^3 + 0 * 3^2 + 1 * 3 + 0 = 54 + 0 + 3 + 0 = 57
```

To convert 57 to base 4, you need to find the remainders obtained by dividing by 4, as shown in the following:

```
57 % 4 = 1, quotient = 14
14 % 4 = 2, quotient = 3
3 % 4 = 3, quotient = 0.
```

Therefore, 57 in base 4 is 321.

## User-Defined Methods

### IN THIS CHAPTER, YOU WILL:

- Understand how methods are used in Java programming
- Explore predefined methods and how to use them in a program
- Learn about user-defined methods
- Examine value-returning methods
- Understand actual and formal parameters
- Explore how to construct and use a value-returning, user-defined method in a program
- Learn how to construct and use user-defined void methods in a program
- Explore variables as parameters
- Learn about the scope of an identifier
- Become acquainted with method overloading
- Learn how to avoid bugs by using stubs and drivers
- Learn how to avoid bugs by doing one-piece-at-a-time coding

In Chapter 2, you learned that a Java application program is a collection of classes, and that a class is a collection of methods and data members. One such method is main. The programs in Chapters 2 through 5 use only the method main; all the programming instructions are packed into one method. This technique, however, is appropriate only for short programs. For large programs, it is not practical (although it is possible) to put the entire programming instructions into one method, as you will soon discover. You must learn to break the problem into manageable pieces. This chapter first discusses previously defined methods and then user-defined methods.

Let's imagine an automobile factory. When an automobile is manufactured, it is not made from basic raw materials; it is put together from previously manufactured parts. Some parts are made by the company itself, others are manufactured by different companies at different locations.

Methods in Java are like automobile parts; they are building blocks. Methods are used to divide complicated programs into manageable pieces. There are both **predefined methods**, methods that are already written and provided by Java, and **user-defined methods**, methods that you create.

Using methods has several advantages:

- While working on one method, you can focus on just that part of the program and construct it, debug it, and perfect it.
- Different people can work on different methods simultaneously.
- If a method is needed in more than one place in a program, or in different programs, you can write it once and use it many times.
- Using methods greatly enhances the program's readability because it reduces the complexity of the method main.

Methods are often called **modules**. They are like miniature programs; you can put them together to form a larger program. When user-defined methods are discussed, you will see that this is the case. This ability is less apparent with predefined methods because their programming code is not available to us. However, because predefined methods are already written, you will learn these first so that you can use them when needed. To include a predefined method in your program(s), you only need to know how to use it.

## Predefined Methods

Before formally discussing Java's predefined methods, let's review a concept from college algebra. In algebra, a function can be considered a rule or correspondence between values—called the function's arguments—and the unique value of the function associated with the arguments. Thus, if f(x) = 2x + 5, then f(1) = 7, f(2) = 9, and f(3) = 11, where 1, 2, and 3 are arguments of f, and 7, 9, and 11 are the corresponding values of the function f.
