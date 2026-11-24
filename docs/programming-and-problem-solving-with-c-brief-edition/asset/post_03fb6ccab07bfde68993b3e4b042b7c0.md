
More often, it is not just constants but entire expressions that are involved in type coercion. Both of the assignments

```
someFloat = 3 * someInt + 2;
someInt = 5.2 / someFloat - anotherFloat;
```

lead to type coercion. Storing the result of an int expression into a float variable generally doesn't cause loss of information; a whole number such as 24 can be represented in floating-point form as 24.0. However, storing the result of a floating-point expression into an int variable can cause loss of information because the fractional part is truncated. It is easy to overlook the assignment of a floating-point expression to an int variable when we try to discover why our program is producing the wrong answers.

To make our programs as clear (and error free) as possible, we can use explicit type casting (or type conversion). A C++ cast operation consists of a data type name and then, within parentheses, the expression to be converted:

![](img/2f70687b46b1c97cd2f65c31b526af4b_130_0.png)

```
someFloat = float(3 * someInt + 2);
someInt = int(5.2 / someFloat - anotherFloat);
```

Both of the statements

```
someInt = someFloat + 8.2;
someInt = int(someFloat + 8.2);
```

produce identical results. The only difference is in clarity. With the cast operation, it is perfectly clear to the programmer and to others reading the program that the mixing of types is intentional, not an oversight. Countless errors have resulted from unintentional mixing of types.

There is a nice way to round off rather than truncate a floating-point value before storing it into an int variable. Here is the way to do it:

```
someInt = int(someFloat + 0.5);
```

With pencil and paper, see for yourself what gets stored into someInt when someFloat contains 4.7. Now try again, assuming someFloat contains 4.2. (This technique of rounding by adding 0.5 assumes that someFloat is a positive number.)

## Arithmetic Expressions

So far we have been talking about mixing data types across the assignment operator (=). It's also possible to mix data types within an expression:

```
someInt + someFloat
4.8 + someInt - 3
```

Such expressions are called mixed type (or mixed mode) expressions.

![](img/2f70687b46b1c97cd2f65c31b526af4b_130_1.png)

Whenever an integer value and a floating-point value are joined by an operator, implicit type coercion occurs:

- 1. The integer value is temporarily coerced to a floating-point value.
- 2. The operation is performed.
- 3. The result is a floating-point value.

Let's examine how the machine evaluates the expression 4.8 + someInt - 3, where someInt contains the value 2. First, the operands of the + operator have mixed types, so the value of someInt is coerced to 2.0. (This conversion is only temporary; it does not affect the value that is stored in someInt.) The addition takes place, yielding a value of 6.8. Next, the subtraction (-) operator joins a floating-point value (6.8) and an integer value (3). The value 3 is coerced to 3.0, the subtraction takes place, and the result is the floating-point value 3.8.

Just as with assignment statements, you can use explicit type casts within expressions to lessen the risk of errors. Writing expressions such as

```
float(someInt) * someFloat
4.8 + float(someInt - 3)
```

makes it clear what your intentions are.

Explicit type casts are not only valuable for program clarity, but are also mandatory in some cases for correct programming. Given the declarations

```
int sum;
int count;
float average;
```

suppose that sum and count currently contain 60 and 80, respectively. If sum represents the sum of a group of integer values and count represents the number of values, let's find the average value:

```
average = sum / count; // Wrong
```

Unfortunately, this statement stores the value 0.0 into average. Here's why: The expression to the right of the assignment operator is not a mixed type expression. Both operands of the / operator are of type int, so integer division is performed. When 60 is divided by 80, it yields the integer value 0. Next, the machine implicitly coerces 0 to the value 0.0 before storing it into average.

Here is the way to find the average correctly, as well as clearly:

```
average = float(sum) / float(count);
```

This statement gives us floating-point division instead of integer division. As a result, the value 0.75 is stored into average.

As a final remark about type coercion and type conversion, you may have noticed that we have concentrated on the int and float types. It is also possible to stir char values, short values, and double values into the pot. The results can be confusing and unexpected. In Chapter 10, we return to this topic with a more detailed discussion. In the meantime, you should avoid mixing values of these types within an expression.

## SOFTWARE MAINTENANCE CASE STUDY: Precedence Error

PROBLEM: Numerous programming errors result from writing expressions that fail to take the precedence rules into account. For example, take a look at the following program, which is supposed to compute the radius of a circle from its circumference.

```
// *******************************************************
// This program computes the radius of a circle
// *******************************************************

#include <iostream>
using namespace std;

int main ()
{
   const double CIRCUMFERENCE = 10.0;
   double radius;
   radius = CIRCUMFERENCE / 2 * 3.14159265;
   cout << "The radius is " << radius;
   return 0;
}
```

The problem is that, given a circumference of 10, for which the radius is approximately 1.59, the program outputs 15.707963265. What's wrong? Because the circumference is stored as a constant, the only remaining potential source of error must be the expression that computes the radius.

We know that to get the radius from the circumference, we divide the circumference by 2 times pi, which is what the statement does. Or does it? Division and multiplication have the same precedence, so they are evaluated from left to right. The expression is really computing

```
radius = (circumference / 2) * 3.14159265;
```

In our test case, the application divides 10 by 2, giving 5, which is then multiplied by pi to get 15.707963265. What we really want is this:

```
radius = circumference / (2 * 3.14159265);
```

Whenever you face a debugging task, take the time first to narrow down your search for the bug by a process of elimination. Once you isolate the section of code that is the most likely source of the error, consider the common mistakes associated with those kinds of statements. Efficient debugging is not a hit-or-miss process. It takes careful thought and organization to zero in on a bug.

## MAY WE INTRODUCE Blaise Pascal

![](img/2f70687b46b1c97cd2f65c31b526af4b_133_0.png)

One of the great historical figures in the world of computing was the French mathematician and religious philosopher Blaise Pascal (1623–1662), the inventor of one of the earliest known mechanical calculators.

Pascal's father, Etienne, was a noble in the French court, a tax collector, and a mathematician. Pascal's mother died when Pascal was 3 years old. Five years later, the family moved to Paris and Etienne took over the education of the children. Pascal quickly showed a talent for mathematics. When he was only 17, he published a mathematics essay that earned him the jealous envy of René Descartes, one of the founders of modern geometry. (Pascal's essay had already been completed before he was 16.) It was based on a theorem now called the hexagrammum mysticum, or mystic hexagram, that describes the intersection of hexagons in conic sections (parabolas, hyperbolas, and ellipses). In addition to the theorem (now called Pascal's theorem), his essay included more than 400 corollaries.

When Pascal was about 20, he constructed a mechanical calculator that performed addition and subtraction of eight-digit numbers. The calculator required the user to dial in the numbers to be added or subtracted; the sum or difference then appeared in a set of windows. It is believed that his motivation for building this machine was to aid his father in collecting taxes. The earliest version of the machine did, indeed, split the numbers into six decimal digits and two fractional digits, as would be used for calculating sums of money. The machine was hailed by his contemporaries as a great advance in mathematics, and Pascal built several more in different forms. It achieved such popularity that many fake, nonfunctional copies were built by others and displayed as novelties. Several of Pascal's calculators are now exhibited in various museums.

Pascal's box, as it is called, was long believed to be the first mechanical calculator. However, in 1950, a letter from Wilhelm Schickard to Johannes Kepler, written in 1624, was discovered. This letter described an even more sophisticated calculator built by Schickard 20 years prior to Pascal's box. Unfortunately, the machine was destroyed in a fire and never rebuilt.

During his twenties, Pascal solved several difficult problems related to the cycloid curve, indirectly contributing to the development of differential calculus. Working with Pierre de Fermat, he laid the foundation of the calculus of probabilities and combinatorial analysis. One of the results of this work came to be known as Pascal's triangle, which simplifies the calculation of the coefficients of the expansion of (x + y)n, where n is a positive integer.

Pascal also published a treatise on air pressure and conducted experiments showing that barometric pressure decreases with altitude, which helped to confirm theories that had been proposed by Galileo and Torricelli. His work on fluid dynamics forms a significant part of the foundation of that field. Among the most famous of his contributions is Pascal's law, which states that pressure applied to a fluid in a closed vessel is transmitted uniformly throughout the fluid.

When Pascal was 23, his father became ill, and the family was visited by two disciples of Jansenism, a reform movement in the Catholic Church that had begun six years earlier. The family converted, and five years later one of his sisters entered a convent. Initially, Pascal was not so taken with the new movement, but by the time he was 31, his sister had persuaded him to abandon the world and devote himself to religion.

Pascal's religious works are considered no less brilliant than his mathematical and scientific writings. Some consider Provincial Letters, his series of 18 essays on various aspects of religion, to mark the beginning of modern French prose.
