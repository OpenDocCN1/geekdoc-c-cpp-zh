# 7.6 INITIALIZING TWO-DIMENSIONAL ARRAYS

Like the one-dimensional arrays, two-dimensional arrays may be initialized by following their declaration with a list of initial values enclosed in braces. For example,

```
int table[2][3] = { 0,0,0,1,1,1 };
```

initializes the elements of the first row to zero and the second row to one. The initialization is done row by row. The above statement can be equivalently written as

```
int table[2][3] = {{0,0,0}, {1,1,1}};
```

by surrounding the elements of the each row by braces.

We can also initialize a two-dimensional array in the form of a matrix as shown below:

```
int table[2][3] = { {0,0,0},
{1,1,1}
};
```

Note the syntax of the above statements. Commas are required after each brace that close off a row, except in the case of the last row.

When the array is completely initialized with all values, explicitly, we need not specify the size of the first dimension. That is, the statement

```
int table [ ] [3] = {
{ 0, 0, 0,
{ 0, 1, 1, 1 }
};
```

is permitted.

If the values are missing in an initializer, they are automatically set to zero. For instance the statement

```
int table[2][3] = {
{1,1},
{2}
};
```

will initialize the first two elements of the first row to one, the first element of the second row to two, and all other elements to zero.

When all the elements are to be initialized to zero, the following short-cut method may used.

```
int m[3][5] = { {0}, {0}, {0} };
```

The first element of each row is explicitly initialized to zero while other elements automatically initialized to zero. The following statement will also achieve the same result.

```
int m [3] [5] = { 0, 0, 0 };
```

# Example 7.5

A survey to know the popularity of four cars (Ambassador, Fiat, Dolphin and Maruti) was conducted in four cities (Bombay, Calcutta, Delhi and Madras). Each person surveyed was asked to give his city and the type of car he was using. The results, in coded form, are tabulated as follows:

| M | 1 | C | 2 | B | 1 | D | 3 | M | 2 | B | 4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| C | 1 | D | 3 | M | 4 | B | 2 | D | 2 | B | 4 |
| D | 4 | D | 4 | M | 1 | M | 1 | B | 1 | C | 3 |
| C | 1 | C | 1 | M | 2 | M | 4 | M | 3 | B | 3 |
| D | 1 | C | 2 | B | 3 | M | 1 | B | 4 | C | 2 |
| D | 3 | M | 4 | C | 1 | M | D | 2 | M | 3 | B | 4 |

+   M - Madras 1 - Ambassador
+   D - Delhi 2 - Fiat
+   C - Calcutta 3 - Dolphin
+   B - Bombay 4 - Maruti

Write a program to produce a table showing popularity of various cars in four cities.

A two-dimensional array frequency is used as an accumulator to store the number of cars used, under various categories in each city. For example, the element frequency [i][j] denotes the number of cars of type j used in city i. The frequency is declared as an array size 5 x 5 and all the elements are initialized to zero.

The program also initializes the zero code and the car code, one set after another, from the terminal. Tabulation ends when the letter X is read in place of a city code.

```
Program
main()
{
 int i, j, car;
 int frequency[5][5] = { (0,0),(0,0),(0,0),(0,0),(0,0) };
 char city;
 printf("for each person, enter the city code \n");
 printf("followed by the car code.\n");
 printf("Enter the letter X to indicate end.\n");
 /* TABULATION BEGINS .... */
 for( i = 0 ; i < 100 ; i++ )
 {
 scanf("%c", &city );
 if( city == 'X' )
 break;
 scanf("%d", &car );
 switch(city)
 {
 case 'B' : frequency[1][car]++;
 break;
 case 'C' : frequency[2][car]++;
 break;
 case 'D' : frequency[3][car]++;
 break;
 case 'M' : frequency[4][car]++;
```