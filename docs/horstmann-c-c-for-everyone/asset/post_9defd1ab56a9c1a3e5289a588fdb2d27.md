
## Random Fact 6.2 The First Programmer

![](img/a735f9b626e35f219906b2e4385b73b7_317_0.png)

Before pocket calculators and personal computers existed, navigators and engineers used mechanical adding machines, slide rules, and tables of logarithms and trigonometric functions to perform complex calculations. Until recently, the tables—for which values had to be computed by hand—were notoriously inaccurate. The mathematician Charles Babbage (1791–1871) had the insight that if a machine could be constructed that produced printed tables automatically, both calculation and typesetting errors could be avoided. Babbage set out to develop a machine for this purpose, which he called a Difference Engine because it

![](img/a735f9b626e35f219906b2e4385b73b7_317_1.png)

Replica of Babbage's Difference Engine

used successive differences to compute polynomials. For example, consider the function f(x) = x³. Write down the values for f(1), f(2), f(3), and so on. Then take the differences between successive values:

| 1 |   |   |   |
|---|---|---|---|
| 8 | 7 |   |   |
| 27 | 19 | 12 |   |
| 64 | 37 | 18 | 6 |
| 125 | 61 | 24 | 6 |
| 216 | 91 | 30 | 6 |

Repeat the process, taking the difference of successive values in the difference column, and then repeat once again:

Now the differences are all the same. You can retrieve the function values by a pattern of additions—you need to know the values at the fringe of the pattern and the constant difference. You can try it out yourself: Write the highlighted numbers on a sheet of paper, and fill in the others by adding the numbers that are in the north and northwest positions.

This method was very attractive, because mechanical addition machines had been known for some time. They consisted of cog wheels, with 10 cogs per wheel, to represent digits, and mechanisms to handle the carry from one wheel to the next. Mechanical calculation machines, on the other hand, were fragile and unreliable. Babbage built a successful prototype of the Difference Engine and, with his own money and government grants, proceeded to build the table-printing machine. However, because of funding problems and the difficulty of building it to the required precision, it was never completed.

While working on the Difference Engine, Babbage conceived of a much grander vision that he called the Analytical Engine. The Difference Engine was designed to carry out a limited set of computations—it was no smarter than a pocket calculator is today. But Babbage’s Analytical Engine could be made programmable by storing programs as well as data. The internal storage of the Analytical Engine was to consist of 1,000 registers of 50 decimal digits each. Programs and constants were to be stored on punched cards—a technology that was, at that time, commonly used on looms for weaving intricate patterns.

Ada Augusta, Countess of Lovelace (1815–1852), the only child of Lord Byron, was a friend and sponsor of Charles Babbage. Ada Lovelace was one of the first people to realize the potential of such a machine, not just for computing mathematical tables but for processing data that were not numbers. She is considered by many to be the world’s first programmer.

## CHAPTER SUMMARY

### Use arrays for collecting values.

- Use an array to collect a sequence of values of the same type.
- Individual elements in an array values are accessed by an integer index i, using the notation values[i].
- An array element can be used like any variable.
- An array index must be at least zero and less than the size of the array.
- A bounds error, which occurs if you supply an invalid array index, can corrupt data or cause your program to terminate.
- With a partially filled array, keep a companion variable for the current size.

![](img/a735f9b626e35f219906b2e4385b73b7_318_0.png)

![](img/a735f9b626e35f219906b2e4385b73b7_318_1.png)

### Be able to use common array algorithms.

- To copy an array, use a loop to copy its elements to a new array.
- When separating elements, don't place a separator before the first element.
- A linear search inspects elements in sequence until a match is found.
- Before inserting an element, move elements to the end of the array starting with the last one.
- Use a temporary variable when swapping two elements.

![](img/a735f9b626e35f219906b2e4385b73b7_318_2.png)

![](img/a735f9b626e35f219906b2e4385b73b7_318_3.png)

### Implement functions that process arrays.

- When passing an array to a function, also pass the size of the array.
- Array parameters are always reference parameters.
- A function's return type cannot be an array.
- When a function modifies the size of an array, it needs to tell its caller.
- A function that adds elements to an array needs to know its capacity.

### Be able to combine and adapt algorithms for solving a programming problem.

- By combining fundamental algorithms, you can solve complex programming tasks.
- You should be familiar with the implementation of fundamental algorithms so that you can adapt them.

### Discover algorithms by manipulating physical objects.

- Use a sequence of coins, playing cards, or toys to visualize an array of values.
- You can use paper clips as position markers or counters.

![](img/a735f9b626e35f219906b2e4385b73b7_318_4.png)

### Use two-dimensional arrays for data that is arranged in rows and columns.

- Use a two-dimensional array to store tabular data.
- Individual elements in a two-dimensional array are accessed by using two subscripts, array[i][j].
- A two-dimensional array parameter must have a fixed number of columns.

![](img/a735f9b626e35f219906b2e4385b73b7_318_5.png)

### Use vectors for managing collections whose size can change.

![](img/a735f9b626e35f219906b2e4385b73b7_319_0.png)

- A vector stores a sequence of values whose size can change.
- Use the size member function to obtain the current size of a vector.
- Use the push_back member function to add more elements to a vector. Use pop_back to reduce the size.
- Vectors can occur as function arguments and return values.
- Use a reference parameter to modify the contents of a vector.
- A function can return a vector.

## REVIEW EXERCISES

R6.1 Write code that fills an array double values[10] with each set of values below.

- a. 1 2 3 4 5 6 7 8 9 10
- b. 0 2 4 6 8 10 12 14 16 18
- c. 1 4 9 16 25 36 49 64 81 100
- d. 0 0 0 0 0 0 0 0 0 0
- e. 1 4 9 16 9 7 4 9 11
- f. 0 1 0 1 0 1 0 1 0 1
- g. 0 1 2 3 4 0 1 2 3 4

R6.2 Consider the following array:

```
int a[] = { 1, 2, 3, 4, 5, 4, 3, 2, 1, 0 };
```

What is the value of total after the following loops complete?

- a. 
  ```
  int total = 0;
  for (int i = 0; i < 10; i++) { total = total + a[i]; }
  ```
- b. 
  ```
  int total = 0;
  for (int i = 0; i < 10; i = i + 2) { total = total + a[i]; }
  ```
- c. 
  ```
  int total = 0;
  for (int i = 1; i < 10; i = i + 2) { total = total + a[i]; }
  ```
- d. 
  ```
  int total = 0;
  for (int i = 2; i <= 10; i++) { total = total + a[i]; }
  ```
- e. 
  ```
  int total = 0;
  for (int i = 0; i < 10; i = 2 * i) { total = total + a[i]; }
  ```
- f. 
  ```
  int total = 0;
  for (int i = 9; i >= 0; i--) { total = total + a[i]; }
  ```
- g. 
  ```
  int total = 0;
  for (int i = 9; i >= 0; i = i - 2) { total = total + a[i]; }
  ```
- h. 
  ```
  int total = 0;
  for (int i = 0; i < 10; i++) { total = a[i] - total; }
  ```

R6.3 Consider the following array:

```
int a[] = { 1, 2, 3, 4, 5, 4, 3, 2, 1, 0 };
```

What are the contents of the array a after the following loops complete?

- a. 
  ```
  for (int i = 1; i < 10; i++) { a[i] = a[i - 1]; }
  ```
- b. 
  ```
  for (int i = 9; i > 0; i--) { a[i] = a[i - 1]; }
  ```
- c. 
  ```
  for (int i = 0; i < 9; i++) { a[i] = a[i + 1]; }
  ```
- d. 
  ```
  for (int i = 8; i >= 0; i--) { a[i] = a[i + 1]; }
  ```
- e. 
  ```
  for (int i = 1; i < 10; i++) { a[i] = a[i] + a[i - 1]; }
  ```
- f. 
  ```
  for (int i = 1; i < 10; i += 2) { a[i] = 0; }
  ```
- g. 
  ```
  for (int i = 0; i < 5; i++) { a[i + 5] = a[i]; }
  ```
- h. 
  ```
  for (int i = 1; i < 5; i++) { a[i] = a[9 - i]; }
  ```

**R6.4** Write a loop that fills an array int values[10] with ten random numbers between 1 and 100. Write code for two nested loops that fill values with ten different random numbers between 1 and 100.

**R6.5** Write C++ code for a loop that simultaneously computes both the maximum and minimum of an array.

**R6.6** What is wrong with the following loop?

```
int values[10];
for (int i = 1; i <= 10; i++)
{
values[i] = i * i;
}
```

Explain two ways of fixing the error.

**R6.7** What is an index of an array? What are the legal index values? What is a bounds error?

**R6.8** Write a program that contains a bounds error. Run the program. What happens on your computer?

**R6.9** Write a loop that reads ten numbers and a second loop that displays them in the opposite order from which they were entered.

**R6.10** Trace the flow of the element separator loop in Section 6.2.5 with the given example. Show two columns, one with the value of i and one with the output.

**R6.11** Trace the flow of the finding matches loop in Section 6.7.4, where values contains the elements 110 90 100 120 80. Show two columns, for i and matches.

**R6.12** Trace the flow of the linear search loop in Section 6.2.6, where values contains the elements 80 90 100 120 110. Show two columns, for pos and found. Repeat the trace when values contains 80 90 100 70.

**R6.13** Trace both mechanisms for removing an element described in Section 6.2.7. Use an array values with elements 110 90 100 120 80, and remove the element at index 2.

**R6.14** For the operations on partially filled arrays below, provide the header of a function.

- a. Sort the elements in decreasing order.
- b. Print all elements, separated by a given string.
- c. Count how many elements are less than a given value.
- d. Remove all elements that are less than a given value.
- e. Place all elements that are less than a given value in another array.

Do not implement the functions.
