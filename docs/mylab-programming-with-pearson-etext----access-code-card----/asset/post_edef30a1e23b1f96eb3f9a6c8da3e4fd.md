

- b) Nine.

```
c) for ( size_t row = 0; row < table.size(); ++row )
   for ( size_t column = 0; column < table[ row ].size(); ++column )
      table[ row ][ column ] = row + column;

d) cout << " [0] [1] [2]" << endl;

   for ( size_t i = 0; i < arraySize; ++i ) {
      cout << " [" << i << "] ";
      for ( size_t j = 0; j < arraySize; ++j )
         cout << setw( 3 ) << table[ i ][ j ] << " ";
      cout << endl;
   }
```

| | [0] | [1] | [2] |
|---|---|---|---|
| [0] | 1 | 2 | 3 |
| [1] | 4 | 5 | 6 |
| [2] | 7 | 8 | 9 |

- a) Error: Semicolon at end of #include preprocessing directive.
  Correction: Eliminate semicolon.

- b) Error: Assigning a value to a constant variable using an assignment statement.
  Correction: Initialize the constant variable in a const size_t arraySize declaration.

- c) Error: Referencing an array element outside the bounds of the array (b[10]).
  Correction: Change the loop-continuation condition to use < rather than <=.

- d) Error: Array subscripting done incorrectly.
  Correction: Change the statement to a[ 1 ][ 1 ] = 5;

## Exercises

- (Fill in the Blanks) Fill in the blanks in each of the following:

  - a) The names of the four elements of array p are ______, ______, ______ and ______.

  - b) Naming an array, stating its type and specifying the number of elements in the array is called ______ the array.

  - c) When accessing an array element, by convention, the first subscript in a two-dimensional array identifies an element’s ______ and the second subscript identifies an element’s ______.

  - d) An m-by-n array contains ______ rows, ______ columns and ______ elements.

  - e) The name of the element in row 3 and column 5 of array d is ______.

- (True or False) Determine whether each of the following is true or false. If false, explain why.

  - a) To refer to a particular location or element within an array, we specify the name of the array and the value of the particular element.

  - b) An array definition reserves space for an array.

  - c) To reserve 100 locations for integer array p, you write p[ 100 ];

  - d) A for statement must be used to initialize the elements of a 15-element array to zero.

  - e) Nested statements must be used to total the elements of a two-dimensional array.

- (Write C++ Statements) Write C++ statements to accomplish each of the following:

  - a) Display the value of element 6 of character array alphabet.
  - b) Input a value into element 4 of one-dimensional floating-point array grades.
  - c) Initialize each of the 5 elements of one-dimensional integer array values to 8.
  - d) Total and display the elements of floating-point array temperatures of 100 elements.
  - e) Copy array a into the first portion of array b. Assume that both arrays contain doubles and that arrays a and b have 11 and 34 elements, respectively.
  - f) Determine and display the smallest and largest values contained in 99-element floating-point array w.

## 7.9 (Two-Dimensional array Questions) Consider a 2-by-3 integer array t.

- a) Write a declaration for t.
- b) How many rows does t have?
- c) How many columns does t have?
- d) How many elements does t have?
- e) Write the names of all the elements in row 1 of t.
- f) Write the names of all the elements in column 2 of t.
- g) Write a statement that sets the element of t in first row and second column to zero.
- h) Write a series of statements that initialize each element of t to zero. Do not use a loop.
- i) Write a nested counter-controlled for statement that initializes each element of t to zero.
- j) Write a nested range-based for statement that initializes each element of t to zero.
- k) Write a statement that inputs the values for the elements of t from the keyboard.
- l) Write a series of statements that determine and display the smallest value in array t.
- m) Write a statement that displays the elements in row 0 of t.
- n) Write a statement that totals the elements in column 2 of t.
- o) Write a series of statements that prints the array t in tabular format. List the column subscripts as headings across the top and list the row subscripts at the left of each row.

## 7.10 (Salesperson Salary Ranges) Use a one-dimensional array to solve the following problem.

A company pays its salespeople on a commission basis. The salespeople each receive $200 per week plus 9 percent of their gross sales for that week. For example, a salesperson who grosses $5000 in sales in a week receives $200 plus 9 percent of $5000, or a total of $650. Write a program (using an array of counters) that determines how many of the salespeople earned salaries in each of the following ranges (assume that each salesperson’s salary is truncated to an integer amount):

- a) $200–299
- b) $300–399
- c) $400–499
- d) $500–599
- e) $600–699
- f) $700–799
- g) $800–899
- h) $900–999
- i) $1000 and over

## 7.11 (One-Dimensional array Questions) Write single statements that perform the following one-dimensional array operations:

- a) Initialize the 10 elements of integer array counts to zero.
- b) Add 1 to each of the 15 elements of integer array bonus.
- c) Read 12 values for the array of doubles named monthlyTemperatures from the keyboard.
- d) Print the 5 values of integer array bestScores in column format.

## 7.12 (Find the Errors) Find the error(s) in each of the following statements:

- a) Assume that t is an array of three ints.

  ```
  cout << "a [ 1 ] " << "a [ 2 ] " << "a [ 3 ] << endl;
  ```

- b) array< double, 3 > f = { 1.1, 10.01, 100.001, 1000.0001 };

- c) Assume that d is an array of doubles with two rows and 10 columns.

  d{ 1, 9 } = 2.345;

## 7.13 (Duplicate Elimination with array)

Use a one-dimensional array to solve the following problem. Read in 20 numbers, each of which is between 10 and 100, inclusive. As each number is read, validate it and store it in the array only if it’s not a duplicate of a number already read. After reading all the values, display only the unique values that the user entered. Provide for the “worst case” in which all 20 numbers are different. Use the smallest possible array to solve this problem.

## 7.14 (Duplicate Elimination with vector)

Reimplement Exercise 7.13 using a vector. Begin with an empty vector and use its push_back function to add each unique value to the vector.

## 7.15 (Two-Dimensional Array Initialization)

Label the elements of a 3-by-5 two-dimensional array sales to indicate the order in which they’re set to zero by the following program segment:

```
for ( size_t row = 0; row < sales.size(); ++row )
    for ( size_t column = 0; column < sales[ row ].size(); ++column )
        sales[ row ][ column ] = 0;
```

## 7.16 (Dice Rolling)

Write a program that simulates the rolling of two dice. The sum of the two values should then be calculated. [Note: Each die can show an integer value from 1 to 6, so the sum of the two values will vary from 2 to 12, with 7 being the most frequent sum and 2 and 12 being the least frequent sums.] Figure 7.26 shows the 36 possible combinations of the two dice. Your program should roll the two dice 36,000 times. Use a one-dimensional array to tally the numbers of times each possible sum appears. Print the results in a tabular format. Also, determine if the totals are reasonable (i.e., there are six ways to roll a 7, so approximately one-sixth of all the rolls should be 7).

![](img/0310f3cd20c160f0738f75124d000f05_362_0.png)

Fig. 7.26 | The 36 possible outcomes of rolling two dice.

## 7.17 (What Does This Code Do?)

What does the following program do?

```
// Ex. 7.17: Ex07_17.cpp
// What does this program do?
#include <iostream>
#include <array>
using namespace std;

const size_t arraySize = 10;
int whatIsThis( const array< int, arraySize > &, size_t ); // prototype

int main()
{
    array< int, arraySize > a = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
```

