
## Array Program Example - Bubble Sort

This example demonstrates how we can sort an array using a very simple implementation of a common sorting algorithm — the Bubble Sort.

The idea of a Bubble Sort is to swap adjacent elements, if the elements are out of order. If you were to watch a graphical representation of the sorting occurring, you would see that the smallest element gets "bubbled" up to the top, while on each pass the largest element is sinking to the bottom.

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_158_0.png)

| i | value |
|---|---|
| 0 | 39 |
| 1 | 66 |
| 2 | 57 |
| 3 | 77 |
| 4 | 86 |
| 5 | 27 |
| 6 | 75 |
| 7 | 24 |
| 8 | 35 |
| 9 | 90 |
| 10 | 72 |
| 11 | 63 |
| 12 | 64 |
| 13 | 46 |
| 14 | 91 |
| 15 | 40 |
| 16 | 91 |
| 17 | 39 |
| 18 | 31 |
| 19 | 88 |

The comparing and swapping operation is handled inside the sort() function in the code. We pass to the function the array and the number of elements in the array. This makes it very easy to use the function on arrays of different sizes, which the program does, as it processes three different arrays, Data1, Data2, and Data3.

Data1 is loaded with data from inside the program; Data2 gets its data interactively from the user; and Data3 gets loaded with randomly chosen data values.

The generation of random values is handled with two special built-in C functions, srand() and rand().

Most computerized random number generators use a mathematical algorithm to calculate each new Random value. This method requires that the algorithm be initially seeded. This is handled with the srand() function. You pass to srand() a seed value. A common seed used is the current time. The time() function will return the current time in seconds.

To generate a new random value, the rand() function is used. It returns a calculated random value in the range of 0 to a predefined very large number. To get the value down within a more reasonable range (for this problem, we want a value between 0 and 100), we use the modulo operation (%).

Note that the sort() function is not the most efficient implementation of the Bubble Sort algorithm. Additional code would be required to speed up the process when the array is completely sorted before going through every pass of the for-loops.

### ArrayEx5.cpp

```
// Array Example 5 - Sorting an array

#include <iostream>
#include <cstdlib> // for srand() & rand()
#include <ctime> // for time()

// perform Bubble Sort on passed array
void sort (int array[], int size) {
    int x,y, temp;

    for (x = 0; x < size; x++)
        for (y = 0; y < size-1; y++)
            if (array[y] > array[y+1]) {
                // swap the two array elements
                temp = array[y+1];
                array[y+1] = array[y];
                array[y] = temp;
            } // sort
}

void print (int array[], int size) {
    int i;

    for (i=0; i < size; i++)
        cout << array[i] << " ";
    cout << endl << endl;
} // print

int main() {
    int Data1[5] = {5,10,2,6,3},
    Data2[10], Data3[30], i;

    sort (Data1,5);
    cout << "Sorted: ";
    print (Data1,5);

    cout << " Read 10 values: ";
    for (i=0; i < 10; i++)
        cin >> Data2[i];
    cout << endl;

    sort (Data2,10);
    cout << "Sorted: ";
    print (Data2,10);

    srand(time(NULL));
    for (i=0; i < 30; i++)
        Data3[i] = rand() % 100;

    cout << "Unsorted: ";
    print (Data3,30);

    sort (Data3,30);
    cout << "Sorted: ";
    print (Data3,30);

    return 0;
} // main
```

In this last array example, we demonstrate one use for a two-dimensional array (matrix). If you recall, in the loop section of these notes, we used a primitive text-based approach to drawing a cosine curve. One problem with the approach we used was that the curve was drawn down the page rather than across, like it is normally shown.

To draw the curve across the page, we need to remember multiple values that are displayed on the same line. We can do this by treating the output display as a matrix of individual characters. Using this approach, we can load individual positions in the matrix as necessary as the graph values are calculated. When all the values are calculated, we can display the entire matrix using a double for-loop.

To contrast the difference between the sine and cosine curves, the program below draws both curves at the same time, using asterisks (*) for the cosine curve and a pound-sign (#) for the sine curve.

```cpp
// Array Example - Display Sine and Cosine Curve
// using Two-Dimensional Array

#include <iostream>
#include <cmath>

int main ( )
{
    double range, value;
    int count, offset, sp, row, col;
    char screen[15][31]; // define screen matrix

    cout << " Array example: Sine/Cosine curve using Matrix"
         << endl << endl;

    // load screen matrix with blanks
    for (row=0; row < 15; row++)
        for (col=0; col < 31; col++)
            screen[row][col] = ' ';

    range = 0.0;
    for (count = 0; count < 31; count++) {
        value = cos(range); // calculate value

        // convert decimal value into integer to use
        // as offset in the matrix
        offset = (value + 1.0) * 7.0;

        // set the specified location in matrix to a star
        screen[offset][count] = '*';
    }

    // now do the same calculation for the sine function
    value = sin(range);
    offset = (value + 1.0) * 7.0;
    screen[offset][count] = '#';

    range += 0.5;
    }

    // now display the screen matrix
    for (row=0; row < 15; row++) {
        for (col=0; col < 31; col++)
            cout << screen[row][col] << " ";
        cout << endl;
    }

    return 0;
}
```

## Appendix

### Top Ten Most Common C Mistakes

- 10: Confusing &&, ||, &, and |
- 9: Either forgetting to declare a variable you are using, or spelling it differently than how it was defined
- 8: Passing incorrect number of parameters to a function
- 7: Forgetting to enclose multiple statements inside a { } block in if/else and looping commands
- 6: Improperly formatted cout or cin command
- 5: Using char when should be using string (or vice versa)
- 4: Forgetting to include the proper header file
- 3: Improperly formatted compound if logical expression
- 2: Passing incorrect type of parameter for a function
- 1: Using = instead of ==

## C Precedence Table

| OPERATOR | ASSOCIATIVITY |
| :--- | :--- |
| primary: ( ) [ ] -> . | left-to-right |
| unary: ! - ++ -- - (type) * & sizeof | right-to-left |
| multiplicative: * / % | left-to-right |
| additive: + - | left-to-right |
| shift: << >> | left-to-right |
| relational: < <= > >= | left-to-right |
| equality: == != | left-to-right |
| bitwise: & | left-to-right |
| bitwise: ^ | left-to-right |
| bitwise: \| | left-to-right |
| logical: && | left-to-right |
| logical: \|\| | left-to-right |
| conditional: ?: | right-to-left |
| assignment: = += -= etc. | right-to-left |
| comma: , | left-to-right |

## Common C Libraries

For each library entry listed below, along with the name of each function, the function's return type is indicated, along with the list of parameters and their types.

### <cmath>

double sin (double x)
sine of x

double cos (double x)
cosine of x

double tan (double x)
tangent of x

double asin (double x)
sin⁻¹(x)

double acos (double x)
cos⁻¹(x)

double atan (double x)
tan⁻¹(x)

double atan2 (double y, double x)
tan⁻¹(y/x)

double sinh (double x)
hyperbolic sine of x

double cosh (double x)
hyperbolic cosine of x

double tanh (double x)
hyperbolic tangent of x

double exp (double x)
exponential function eˣ

double log (double x)
natural logarithm ln(x), x > 0

double sqrt (double x)
square root of x, x >= 0

double ceil (double x)
smallest integer not less than x, as a double

double floor (double x)
largest integer not greater than x, as a double

### <ctype.h>

[All of these functions return nonzero (true) or zero (false).]

int isalnum (int c)
isalpha (c) or isdigit (c) is true

int isalpha (int c)
isupper (c) or islower (c) is true

int iscntrl (int c)
control character

int isdigit (int c)
decimal digit

int isgraph (int c)
printing character except space

int islower (int c)
lowercase letter

int isprint (int c)
printing character including space

int ispunct (int c)
printing character except space or letter or digit

int isspace (int c)
space, formfeed, newline, carriage return, tab, vertical tab
