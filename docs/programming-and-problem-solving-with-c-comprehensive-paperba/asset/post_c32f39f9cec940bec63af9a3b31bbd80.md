
## SOFTWARE ENGINEERING TIP Changing English Statements into Logical Expressions

In most cases, you can write a logical expression directly from an English statement or mathematical term in an algorithm. But you have to watch out for some tricky situations. Remember our sample logical expression:

```
midtermGrade == 'A' || finalGrade == 'A'
```

In English, you would be tempted to write this expression: “Midterm grade or final grade equals A.” In C++, you can’t write the expression as you would in English. That is,

```
midtermGrade || finalGrade == 'A'
```

won’t work because the || operator is connecting a char value (midtermGrade) and a logical expression (finalGrade == 'A'). The two operands of || should be logical expressions. (Note that this expression is wrong in terms of logic, but it isn’t “wrong” to the C++ compiler. Recall that the || operator may legally connect two expressions of any data type, so this example won’t generate a syntax error message. The program will run, but it won’t work the way you intended.) A variation of this mistake is to express the English assertion “y equals either 3 or 4” as follows:

```
y == 3 || 4
```

Again, the syntax is correct but the semantics are not. This expression always evaluates to true. The first subexpression, y == 3, may be true or false. But the second subexpression, 4, is nonzero and, therefore, is coerced to the value true. Thus the || operator causes the entire expression to be true. We repeat: Use the || operator (and the && operator) only to connect two logical expressions. Here’s what we want:

```
y == 3 || y == 4
```

In math books, you might see a notation like this:

```
12 < y < 24
```

which means “y is between 12 and 24.” This expression is legal in C++ but gives an unexpected result. First, the relation 12 < y is evaluated, giving the result true or false. The computer then coerces this result to 1 or 0 to compare it with the number 24. Because both 1 and 0 are less than 24, the result is always true. To write this expression correctly in C++, you must use the && operator as follows:

```
12 < y && y < 24
```

## Relational Operators with Floating-Point Types

So far, we’ve talked about comparing int, char, and string values. Here we look at float values.

Do not compare floating-point numbers for equality. Because small errors in the rightmost decimal places are likely to arise when calculations are performed on floating-point numbers, two float values rarely are exactly equal. For example, consider the following code that uses two float variables named oneThird and x:

```
oneThird = 1.0 / 3.0;
x = oneThird + oneThird + oneThird;
```

We would expect x to contain the value 1.0, but it probably doesn't. The first assignment statement stores an approximation of 1/3 into oneThird, perhaps 0.333333. The second statement stores a value like 0.999999 into x. If we now ask the computer to compare x with 1.0, the comparison yields false.

Instead of testing floating-point numbers for equality, we test for near equality. To do so, we compute the difference between the two numbers and test whether the result is less than some maximum allowable difference. For example, we often use comparisons like this:

```
fabs(r - s) < 0.00001
```

where fabs is the floating-point absolute value function from the C++ standard library. The expression fabs(r - s) computes the absolute value of the difference between two float variables r and s. If the difference is less than 0.00001, the two numbers are close enough to call them equal.

- **5.5.1** What are the C++ boolean operators that correspond to the logical operators AND, OR, and NOT? (p. 207)
- **5.5.2** Write an equivalent boolean expression for (a != b && c < d) that uses the operators == and > and !. (p. 208)
- **5.5.3** Write a single assignment statement that corresponds to the following if statement (assuming that grade is type float and failed is type bool): (p. 209)
  if (grade <= 50.0)
      failed = true;
  else
      failed = false;
- **5.5.4** Which direction is a logical expression evaluated in C++? (p. 211)
- **5.5.5** Write a boolean expression such that it demonstrates short-circuit evaluation. Highlight the part of the expression that is not executed. (p. 211)

## 5.6 Testing the State of an I/O Stream

In Chapter 4, we talked about the concept of input and output streams in C++. As part of that discussion, we introduced the classes istream, ostream, fstream, and ofstream. We said that any of the following can cause an input stream to enter the fail state:

- Invalid input data
- An attempt to read beyond the end of a file
- An attempt to open a nonexistent file for input

C++ provides a way to check whether a stream is in the fail state. In a logical expression, you simply use the name of the stream object (such as cin) as if it were a Boolean variable:

```
if (cin)
```

Testing the state of a stream
The act of using a C++ stream object in a logical expression as if it were a Boolean variable, the result is true if the last I/O operation on that stream succeeded, and false otherwise.

When you do this, you are said to be testing the state of the stream. The result of the test is either true (meaning the last I/O operation on that stream succeeded) or false (meaning the last I/O operation failed). Conceptually, you want to think of a stream object in a logical expression as being a Boolean variable with a value true (the stream state is okay) or false (the state isn’t okay). In an if statement, the way you phrase the logical expression depends on what you want the then-clause to do. The statement

```
if (inFile)
. . .
```

executes the then-clause if the last I/O operation on inFile succeeded. The statement

```
if (!inFile)
. . .
```

executes the then-clause if inFile is in the fail state. (Remember that once a stream is in the fail state, it remains so. Any further I/O operations on that stream are null operations.) Here’s an example that shows how to check whether an input file was opened successfully:

![](img/072322c3be4443731901ac3fb2a79d1a_243_0.png)

In this program, we begin by attempting to open the file measures.dat for input. Immediately, we check whether the attempt succeeded. If it was successful, the value of the expression !infile in the if statement is false and the then-clause is skipped. The program proceeds to read data from the file and then perform a computation. It concludes by executing the statement return 0;

With this statement, the main function returns control to the operating system. Recall that the function value returned by main is known as the exit status. The value 0 signifies normal completion of the program. Any other value (typically 1, 2, 3, ...) means that something went wrong.

Let's trace through the program again, assuming we weren't able to open the input file. Upon return from the open function, the stream infile is in the fail state. In the if statement, the value of the expression !infile is true. Thus the then-clause is executed. The program prints an error message to the user and then terminates, returning an exit status of 1 to inform the operating system of an abnormal termination of the program. (Our choice of the value 1 for the exit status is purely arbitrary. System programmers sometimes use several different values in a program to signal different reasons for program termination. But most people just use the value 1.) Whenever you open a data file for input, be sure to test the stream state before proceeding. If you forget to do so, and the computer cannot open the file, your program quietly continues executing, and ignores any input operations on the file.

- 5.6.1 Write an if statement that tests if the standard input stream is in the fail state. (pp. 215–217)
- 5.6.2 What terminology is used when you are trying to determine if a stream is in the fail state? (p. 216)
- 5.6.3 What happens if you do not test the state of a file input stream before using it? (p. 216)

## Problem-Solving Case Study

### BMI Calculator

PROBLEM: A great deal has been said about how overweight much of the American population is today. You can't pick up a magazine that doesn't have an article on the health problems caused by obesity. Rather than looking at a chart that shows the average weight for a particular height, a measure called the body mass index (BMI), which computes a ratio of your weight and height, has become a popular tool to determine an appropriate weight. The formula for nonmetric values is

```
BMI = weight x 703 / height^2
```

BMI correlates with the amount of body fat, which can be used to determine whether a weight is unhealthy for a certain height. Although the discussion of the BMI in the media is a fairly recent phenomenon, the formula was actually developed by Adolphe Quetelet, a nineteenth-century Belgian statistician. Do a search of the Internet for
