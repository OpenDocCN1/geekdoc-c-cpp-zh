
Constants also can specify their value using an = assignment operator:

```
enum Color { RED=100, BLUE, GREEN=500, WHITE, BLACK=700 };
```

This statement sets RED to 100, GREEN to 500, and BLACK to 700. The members of the set without assigned values will be 1 higher than the previous member, so BLUE equals 101 and WHITE equals 501.

The advantage of this technique is that you get to use a symbolic name such as BLACK or WHITE rather than a possibly meaningless number such as 1 or 700.

## Summary

This hour covered how to work with simple kinds of information in C++ such as integers, floating-point values, and characters. Variables are used to store values that can change as a program runs. Constants store values that stay the same—in other words, they are not variable.

The biggest challenge when using variables is choosing the proper type. If you’re working with signed integers that might go higher than 65,000, you should store them in a long rather than a short. If they might go higher than 2.1 billion, they’re too big for a long. If a numeric value contains decimal values, it must be either float or double, the two floating-point types in the C++ language.

Another thing to keep in mind when working with variables is the number of bytes they occupy, which can vary on different systems. The sizeof() function provided by the compiler returns the number of bytes any variable type requires.

## Q&A

- Q. If a short int can run out of room, why not always use long integers?
- A. Both short integers and long integers will run out of room, but a long integer will do so with a much larger number. On most computers, a long integer takes up twice as much memory, which has become less of a concern because of the memory available on modern PCs.

- Q. What happens if I assign a number with a decimal to an integer rather than a float or double? Consider the following line of code:

```
int rating = 5.4;
```

- A. Some compilers issue a warning, but the assignment of a decimal value to an integer type is permitted in C++. The number is truncated into an integer, so the statement assigns the rating integer the value 5. The more precise information is lost in the assignment, so if you tried to assign rating to a float variable, it would still equal 5.

- Q. Why should I bother using symbolic constants?
- A. When a constant is used in several places in a program, a symbolic constant enables all the values to change simply by changing the constant's initialization. Symbolic constants also serve an explanatory purpose like comments. If a statement multiplies a number by 360, it's less easily understood than multiplying it by a constant named degreesInACircle that equals 360.

- Q. Why did Jack Klugman have a 40-year feud with Norman Fell?
- A. Klugman, the star of the TV shows Quincy M.E. and The Odd Couple, had a well-publicized long-running spat with Fell, the star of Three's Company and the landlord on The Graduate. No one seems to know the cause, but it did not end until Fell's death in 1998.

The movie reference site IMDb quotes Fell as saying, “I could have killed as Oscar. I would have been great as Quincy. I wouldn’t have been so hammy. Klugman overacted every scene. You want the show to be good, pick me. You want a chain-smoking jackass who ruins any credibility for your project, I’ll give you Klugman’s number.”

IMDb quotes Klugman as saying after Fell's funeral, “Best funeral I’ve ever been to. I’ve never laughed so hard in years. I had the time of my life.”

The two actors, born in Philadelphia two years apart, bear some resemblance to each other and could have competed for the same roles over the decades they were acting in films and television. In reality, however, they were not enemies. As the blogger Tom Nawrocki found out in 2008, their feud was a shared joke they played on the media.

## Workshop

Now that you’ve learned about variables and constants, you can answer a few questions and do a couple of exercises to firm up your knowledge about them.

### Quiz

- 1. Why would you use unsigned over signed integers?
  - A. They hold more numbers.
  - B. They hold more positive numbers.
  - C. There's no reason to prefer one over the other.

- 2. Are the variables ROSE, rose, and Rose the same?
  - A. Yes
  - B. No
  - C. None of your business

- 3. What is the difference between a #define constant and const?
  - A. Only one is handled by the preprocessor.
  - B. Only one has a type.
  - C. Both a and b

### Answers

- 1. B. Unsigned integers hold more positive values and cannot be used to hold negative values. They hold the same number of values.

- 2. B. Because C++ is case sensitive, a ROSE is not a rose is not a Rose. Each reference is treated as a different variable by the compiler.

- 3. C. The preprocessor directive #define substitutes the specified value into your code every place it appears in code. It does not have a data type and is invisible to the compiler. A constant, created with the keyword const, has a data type and is handled by the compiler.

## Activities

- 1. Create a program that uses constants for a touchdown (6 points), field goal (3 points), extra point (1 point), and safety (2 points) and then adds them in the same order they were scored by the teams in the last Super Bowl. Display the final score. (For extra credit, make the Indianapolis Colts win.)

- 2. Expand the Rectangle program so that it determines the area of a three-dimensional rectangle that has width, length, and height. To determine the area, use the multiplication operator * to multiply all three values.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

## HOUR 4

## Using Expressions, Statements, and Operators

## What You'll Learn in This Hour:

- How to write statements
- How to create expressions
- How to run code if a condition is met
- What the different operators accomplish

### Statements

All C++ programs are made up of _statements_, which are commands that end with a semicolon. Each statement takes up one line by convention, but this is not a requirement—multiple statements could be put on a line as long as each ends with a semicolon. A statement controls the program’s sequence of execution, evaluates an expression, or can even do nothing (the null statement). A common statement is an assignment:
x = a + b;

```
x = a + b;
```

This statement assigns the variable x to equal the sum of a + b. The assignment operator = assigns the value on the right side of the operator to a variable on the left side. If a equals 4 and b equals 13, x will equal 17 after the statement is executed.

### Whitespace

In the source code of a C++ program, any spaces, tabs, and newline characters are called _whitespace_. The compiler generally ignores whitespace, which serves the purpose of making the code more readable to programmers.

The assignment statement could be written in the following two ways and still work the same way:

```
x=a+b;
```

```
x = a + b ;
```

The compiler ignores whitespace (or the lack of it). Whitespace cannot be used inside a variable name, so the variable playerScore could not be referred to as player Score.

The tabs or spaces that serve the purpose of indentation in programs is whitespace. Proper indentation makes it easier to see when a program block or function block begins and ends.

### Compound Statements

Several statements can be grouped together as a compound statement, which begins with an opening brace { and ends with a closing brace }. A compound statement can appear anywhere a single statement could.

Although every statement in a compound statement must end with a semicolon, the compound statement itself does not end with a semicolon. Here's an example:

```
{
 temp = a;
 a = b;
 b = temp;
}
```

This compound statement swaps the values in the variables a and b using a variable named temp as a temporary holding place for one value.

### Expressions

An expression is any part of a statement that returns a value, as in this simple example:

```
x = y + 13;
```

This statement makes the variable x equal to the variable y plus 13. So, if y equals 20, x equals 33. The entire statement also returns the final value of x, so it's also an expression. To understand this better, consider a more complex statement:

```
z = x = y + 13;
```

This statement consists of three expressions:

- The expression y + 13 is stored in the variable x.
