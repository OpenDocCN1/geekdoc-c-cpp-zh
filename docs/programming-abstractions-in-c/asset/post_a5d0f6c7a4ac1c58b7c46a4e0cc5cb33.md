
9. What are the two attributes that define a data type?

10. What is the difference between the types short, int, and long?

11. What does ASCII stand for?

12. List all possible values of type bool.

13. What statements would you include in a program to read a value from the user and store it in the variable x, which is declared as a double?

14. Suppose that a function contains the following declarations:

```
int i;
double d;
char c;
string s;
```

Write a statement that displays the values of each of these variables on the screen, along with the name of the variable so that you can tell which value is which.

15. Indicate the values and types of the following expressions:

| a. 2 + 3 | d. 3 * 6.0 |
| b. 19 / 5 | e. 19 % 5 |
| c. 19.0 / 5 | f. 2 % 7 |

16. What is the difference between the unary minus and the binary subtraction operator?

17. What does the term truncation mean?

18. Calculate the result of each of the following expressions:

- a. 6 + 5 / 4 - 3
- b. 2 + 2 * (2 * 2 - 2) % 2 / 2
- c. 10 + 9 * ((8 + 7) % 6) + 5 * 4 % 3 * 2 + 1
- d. 1 + 2 + (3 + 4) * ((5 * 6 % 7 * 8) - 9) - 10

19. How do you specify a shorthand assignment operation?

20. What is the difference between the expressions ++x and x++?

21. What is meant by short-circuit evaluation?

22. Write out the general syntactic form for each of the following control statements: `if`, `switch`, `while`, `for`.

23. Describe in English the operation of the `switch` statement, including the role of the `break` statement at the end of each `case` clause.

24. What is a sentinel?

25. What `for` loop control line would you use in each of the following situations?

- a. Counting from 1 to 100
- b. Counting by sevens starting at 0 until the number has more than two digits
- c. Counting backward by twos from 100 to 0

## Exercises

1. Write a program that reads in a temperature in degrees Celsius and displays the corresponding temperature in degrees Fahrenheit. The conversion formula is

F = 9/5 C + 32

2. Write a program that converts a distance in meters to the corresponding English distance in feet and inches. The conversion factors you need are

1 inch = 0.0254 meters
1 foot = 12 inches

3. As mathematical historians have told the story, the German mathematician Carl Friedrich Gauss (1777-1855) began to show his mathematical talent at a very early age. When he was in elementary school, Gauss was asked by his teacher to compute the sum of the numbers between 1 and 100. Gauss is said to have given the answer instantly: 5050. Write a program that computes the answer to the question Gauss's teacher posed.

4. Write a program that reads in a positive integer N and then calculates and displays the sum of the first N odd integers. For example, if N is 4, your program should display the value 16, which is 1 + 3 + 5 + 7.

5. Write a program that reads in a list of integers from the user until the user enters the value 0 as a sentinel. When the sentinel appears, your program should display the largest value in the list, as illustrated in the following sample run:

![](img/0b1a45d6f24e03accf8c3b950de16661_62_0.png)

Be sure to define the sentinel value as a constant in a way that makes it easy to change. You should also make sure that the program works correctly if all the input values are negative.

6. For a slightly more interesting challenge, write a program that finds both the largest and the second-largest number in a list, prior to the entry of a sentinel. Once again using 0 as the sentinel, a sample run of this program might look like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_62_1.png)

The values in this sample run are the number of pages in the British hardcover editions of J. K. Rowling's Harry Potter series. The output therefore tells us that the longest book (Harry Potter and the Order of the Phoenix) has 766 pages and the second-longest book (Harry Potter and the Goblet of Fire) weighs in at a mere 636 pages.

7. Using the AddIntegerList program from Figure 1-5 as a model, write a program AverageList that reads in a list of integers representing exam scores and then prints out the average. Because some unprepared student might actually get a score of 0, your program should use –1 as the sentinel to mark the end of the input.

8. Using the digitSum function from the section entitled “The while statement” as a model, write a program that reads in an integer and then displays the number that has the same digits in the reverse order, as illustrated by this sample run:

![](img/0b1a45d6f24e03accf8c3b950de16661_63_0.png)

9. Every positive integer greater than 1 can be expressed as a product of prime numbers. This factorization is unique and is called the *prime factorization*. For example, the number 60 can be decomposed into the factors 2 x 2 x 3 x 5, each of which is prime. Note that the same prime can appear more than once in the factorization.

Write a program to display the prime factorization of a number _n_, as illustrated by the following sample run:

![](img/0b1a45d6f24e03accf8c3b950de16661_63_1.png)

10. In 1979, Douglas Hofstadter, Professor of Cognitive Science at the University of Indiana, wrote *Gödel, Escher, Bach*, which he described as “a metaphorical fugue on minds and machines in the spirit of Lewis Carroll.” The book won the Pulitzer Prize for Literature and has over the years become one of the classics of computer science. Much of its charm comes from the mathematical oddities and puzzles it contains, many of which can be expressed in the form of computer programs. Of these, one of the most interesting concerns the sequence of numbers formed by repeatedly executing the following rules for some positive integer _n_:

- If _n_ is equal to 1, you’ve reached the end of the sequence and can stop.
- If _n_ is even, divide it by two.
- If _n_ is odd, multiply it by three and add one.

Although it also goes by several other names, this sequence is often called the *hailstone sequence* because the values tend to go up and down before coming back to 1, much as hailstones do in the clouds in which they form.

Write a program that reads in a number from the user and then generates the hailstone sequence from that point, as in the following sample run:

![](img/0b1a45d6f24e03accf8c3b950de16661_64_0.png)

As you can see, this program offers a narrative account of the process as it goes along, much as Hofstadter does in his book.

One of the fascinating things about the hailstone sequence is that no one has yet been able to prove that the process always stops. The number of steps in the process can get very large, but somehow, it always seems to climb back down to one.

11. The German mathematician Leibniz (1646–1716) discovered the rather remarkable fact that the mathematical constant \(\pi\) can be computed using the following mathematical relationship:

\(\frac{\pi}{4} = 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \frac{1}{9} - \frac{1}{11} + \cdots\)

The formula to the right of the equal sign represents an infinite series; each fraction represents a term in the series. If you start with 1, subtract one-third, add one-fifth, and so on, for each of the odd integers, you get a number that gets closer and closer to the value of \(\pi/4\) as you go along.

Write a program that calculates an approximation of \(\pi\) consisting of the first 10,000 terms in Leibniz's series.

12. You can also compute \(\pi\) by approximating the area bounded by a circular arc. Consider the following quarter circle:

![](img/0b1a45d6f24e03accf8c3b950de16661_65_0.png)

which has a radius r equal to two inches. From the formula for the area of a circle, you can easily determine that the area of the quarter circle should be \(\pi\) square inches. You can also approximate the area computationally by adding up the areas of a series of rectangles, where each rectangle has a fixed width and the height is chosen so that the circle passes through the midpoint of the top of the rectangle. For example, if you divide the area into 10 rectangles from left to right, you get the following diagram.

![](img/0b1a45d6f24e03accf8c3b950de16661_65_1.png)

The sum of the areas of the rectangles approximates the area of the quarter circle. The more rectangles there are, the closer the approximation.

For each rectangle, the width w is a constant derived by dividing the radius by the number of rectangles. The height h, on the other hand, varies depending on the position of the rectangle. If the midpoint of the rectangle in the horizontal direction is given by x, the height of the rectangle can be computed using the **sqrt** function to express the distance formula

```
h = \sqrt{r^2 - x^2}
```

The area of each rectangle is then simply h x w.

Write a program to compute the area of the quarter circle by dividing it into 10,000 rectangles.
