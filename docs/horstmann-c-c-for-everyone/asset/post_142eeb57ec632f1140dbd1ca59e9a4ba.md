
int n = 0;
a += c;
if (n < c)
{
    n = a + b;
}
return n;
}

int g(int c)
{
    int n = 0;
    if (a = c);
    if (n < f(c))
    {
    n = a + b;
    }
    return n;
}

int main()
{
    int i = 1;
    int b = g(i);
    cout << a << b + i << endl;
    return 0;
}

### R5.9 We have seen three kinds of variables in C++: global variables, parameter variables, and local variables. Classify the variables of Exercise R5.8 according to these categories.

### R5.10 Use the process of stepwise refinement to describe the process of making scrambled eggs. Discuss what you do if you do not find eggs in the refrigerator.

### R5.11 How many parameters does the following function have? How many return values does it have? Hint: The C++ notions of “parameter” and “return value” are not the same as the intuitive notions of “input” and “output”.

```
void average(double& avg)
{
    cout << "Please enter two numbers: ";
    double x;
    double y;
    cin >> x >> y;
    avg = (x + y) / 2;
}
```

### R5.12 Perform a walkthrough of the int_name function with the following arguments:
- a. 5
- b. 12
- c. 21
- d. 301
- e. 324
- f. 0
- g. -2

### R5.13 Consider the following function:

```
int f(int n)
{
    if (n <= 1) { return 1; }
    if (n % 2 == 0) // n is even
        return f(n / 2);
    else { return f(3 * n + 1); }
}
```

Perform traces of the computations f(1), f(2), f(3), f(4), f(5), f(6), f(7), f(8), f(9),
and f(10).

### R5.14 Eliminate the global variable in the code at the end of Section 5.8 by
- a. passing the balance to the withdraw function and returning the updated balance.
- b. passing the balance as a reference parameter to the withdraw function.

### R5.15 Given the following functions, trace the function call print_roots(4).

```
int i;

int isqrt(int n)
{
    i = 1;
    while (i * i <= n) { i++; }
    return i - 1;
}

void print_roots(int n)
{
    for (i = 0; i <= n; i++) { cout << isqrt(i) << " "; }
}
```

How can you fix the code so that the output is as expected (that is, 0 1 1 1 2)?

### R5.16 Consider the following function that is intended to swap the values of two integers:

```
void false_swap(int a, int b)
{
    a = b;
    b = a;
}

int main()
{
    int x = 3;
    int y = 4;
    false_swap(x, y);
    cout << x << " " << y << endl;
    return 0;
}
```

Why doesn't the function swap the contents of x and y? How can you rewrite the
function to work correctly?

### R5.17 Consider the following function that is intended to swap the values of two integers:

```
void false_swap2(int a, int b)
{
    int temp = a;
    a = b;
    b = temp;
}

int main()
{
    int x = 3;
    int y = 4;
    false_swap2(x, y);
    cout << x << " " << y << endl;
    return 0;
}
```

Why doesn't the function swap the contents of x and y? How can you rewrite the function to work correctly?

### R5.18 The following function swaps two integers, without requiring a temporary variable:

```
void tricky_swap(int& a, int& b)
{
    a = a - b;
    b = a + b;
    a = b - a;
}
```

However, it fails in one important case, namely when calling tricky_swap(x, x). Explain what should happen and what actually happens.

### R5.19 Give pseudocode for a recursive function for printing all substrings of a given string. For example, the substrings of the string "rum" are "rum", "ru", "um", "r", "u", "m", and the empty string. You may assume that all letters of the string are different.

### R5.20 Give pseudocode for a recursive function that sorts all letters in a string. For example, the string "goodbye" would be sorted into "bdegooy".

## PROGRAMMING EXERCISES

### P5.1 The max function that is declared in the <algorithm> header returns the larger of its two arguments. Write a program that reads three floating-point numbers, uses the max function, and displays
- the larger of the first two inputs.
- the larger of the last two inputs.
- the largest of all three inputs.

### P5.2 Write a function that computes the balance of a bank account with a given initial balance and interest rate, after a given number of years. Assume interest is compounded yearly.

### P5.3 Write the following functions and provide a program to test them.
- a. double smallest(double x, double y, double z), returning the smallest of the arguments
- b. double average(double x, double y, double z), returning the average of the arguments

### P5.4 Write the following functions:
- a. bool all_the_same(double x, double y, double z), returning true if the arguments are all the same
- b. bool all_different(double x, double y, double z), returning true if the arguments are all different
- c. bool sorted(double x, double y, double z), returning true if the arguments are sorted, with the smallest one coming first

Provide a program that tests your functions.

### P5.5 Write the following functions:
- a. int first_digit(int n), returning the first digit of the argument
- b. int last_digit(int n), returning the last digit of the argument
- c. int digits(int n), returning the number of digits of the argument

For example, first_digit(1729) is 1, last_digit(1729) is 9, and digits(1729) is 4. Provide a program that tests your functions.

### P5.6 Write a function

```
string middle(string str)
```

that returns a string containing the middle character in str if the length of str is odd, or the two middle characters if the length is even. For example, middle("middle") returns "dd".

### P5.7 Write a function

```
string repeat(string str, int n)
```

that returns the string str repeated n times. For example, repeat("ha", 3) returns "hohoho".

### P5.8 Write a function

```
int count_vowels(string str)
```

that returns a count of all vowels in the string str. Vowels are the letters a, e, i, o, and u, and their uppercase variants.

### P5.9 Write a function

```
int count_words(string str)
```

that returns a count of all words in the string str. Words are separated by spaces. For example, count_words("Mary had a little lamb") should return 5.

### P5.10 It is a well-known phenomenon that most people are easily able to read a text whose words have two characters flipped, provided the first and last letter of each word are not changed. For example:

> I dn't oivde a admn for a man taht can olny spell a wrod one way. (Mrak Tawin)

Write a function string scramble(string word) that constructs a scrambled version of a given word, randomly flipping two characters other than the first and last one. Then write a program that reads words from cin and prints the scrambled words.

### P5.11 Write functions

```
double sphere_volume(double r)
double sphere_surface(double r)
double cylinder_volume(double r, double h)
double cylinder_surface(double r, double h)
double cone_volume(double r, double h)
double cone_surface(double r, double h)
```

that compute the volume and surface area of a sphere with radius r, a cylinder with a circular base with radius r and height h, and a cone with a circular base with radius r and height h. Then write a program that prompts the user for the values of r and h, calls the six functions, and prints the results.

### P5.12 Write functions

```
void distance(double x1, double x2, double y1, double y2)
void midpoint(double x1, double x2, double y1, double y2, double& xmid, double& ymid)
void slope(double x1, double x2, double y1, double y2, bool& vertical, double& s)
```

that compute the distance, midpoint, and slope of the line segment joining the points (x1, y1) and (x2, y2). The slope function should either set vertical to true and not set s, or set vertical to false and set s to the slope.

### P5.13 Write a function

double read_double(string prompt)

that displays the prompt string, followed by a space, reads a floating-point number in, and returns it. Here is a typical usage:

salary = read_double("Please enter your salary: ");
perc_raise = read_double("What percentage raise would you like?");

### P5.14 Write a function void sort2(int& a, int& b) that swaps the values of a and b if a is greater than b and otherwise leaves a and b unchanged. For example,

```
int u = 2;
int v = 3;
int w = 4;
int x = 1;
sort2(u, v); // u is still 2, v is still 3
sort2(w, x); // w is now 1, x is now 4
```

### P5.15 Write a function sort3(int& a, int& b, int& c) that swaps its three arguments to arrange them in sorted order. For example,

```
int v = 3;
int w = 4;
int x = 1;
sort3(v, w, x); // v is now 1, w is now 3, x is now 4
```

Hint: Use sort2 of Exercise P5.14.

### P5.16 Enhance the int_name function so that it works correctly for values < 1,000,000,000.

### P5.17 Enhance the int_name function so that it works correctly for negative values and zero. Caution: Make sure the improved function doesn't print 20 as "twenty zero".

### P5.18 For some values (for example, 20), the int_name function returns a string with a leading space (" twenty"). Repair that blemish and ensure that spaces are inserted only when necessary. Hint: There are two ways of accomplishing this. Either ensure that leading spaces are never inserted, or remove leading spaces from the result before returning it.
