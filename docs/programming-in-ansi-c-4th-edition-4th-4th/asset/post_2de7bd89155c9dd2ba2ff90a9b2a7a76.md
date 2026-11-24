
else
    high = low + 9;
    printf("%4d %3d to %3d %d\n",
    i+1, low, high, group[i]);

Output
43 65 51 27 79 11 56 61 82 09 25 36 07 04 59 55 63 74
81 49 37 40 49 16 75 87 81 33 24 58 78 65 56 76 67 (Input data)
45 54 86 63 12 21 73 49 51 19 34 99 68 93 85 59

| GROUP | RANGE | FREQUENCY |
|---|---|---|
| 1 | 0 to 9 | 2 |
| 2 | 10 to 19 | 4 |
| 3 | 20 to 29 | 4 |
| 4 | 30 to 39 | 5 |
| 5 | 40 to 49 | 8 |
| 6 | 50 to 59 | 8 |
| 7 | 60 to 69 | 6 |
| 8 | 70 to 79 | 6 |
| 9 | 80 to 89 | 4 |
| 10 | 90 to 99 | 2 |
| 11 | 100 to 100 | 0 |

## Fig. 7.2 Program for frequency counting

Note that we have used an initialization statement:

```
int group[COUNTER] = {0,0,0,0,0,0,0,0,0,0};
```

which can be replaced by

```
int group[COUNTER] = {0};
```

This will initialize all the elements to zero.

## Searching and Sorting

Searching and sorting are the two most frequent operations performed on arrays, Computer Scientists have devised several data structures and searching and sorting techniques that facilitate rapid access to data stored in lists.
Sorting is the process of arranging elements in the list according to their values, in ascending or descending order. A sorted list is called an ordered list. Sorted lists are especially important in list searching because they facilitate rapid search operations. Many sorting techniques are available. The three simple and most important among them are:

- Bubble sort
- Selection sort
- Insertion sort

Other sorting techniques include Shell sort, Merge sort and Quick sort.

Searching is the process of finding the location of the specified element in a list. The specified element is often called the search key. If the process of searching finds a match of the search key with a list element value, the search said to be successful; otherwise, it is unsuccessful. The two most commonly used search techniques are:

- Sequential search
- Binary search

A detailed discussion on these techniques is beyond the scope of this text. Consult any good book on data structures and algorithms.

## 7.5 TWO-DIMENSIONAL ARRAYS

So far we have discussed the array variables that can store a list of values. There could be situations where a table of values will have to be stored. Consider the following data table, which shows the value of sales of three items by four sales girls:

| | Item1 | Item2 | Item3 |
|---|---|---|---|
| Salesgirl #1 | 310 | 275 | 365 |
| Salesgirl #2 | 210 | 190 | 325 |
| Salesgirl #3 | 405 | 235 | 240 |
| Salesgirl #4 | 260 | 300 | 380 |

The table contains a total of 12 values, three in each line. We can think of this table as a matrix consisting of four rows and three columns. Each row represents the values of sales by a particular salesgirl and each column represents the values of sales of a particular item.

In mathematics, we represent a particular value in a matrix by using two subscripts such as v_ij. Here v denotes the entire matrix and v_ij refers to the value in the i-th row and j-th column. For example, in the above table v_23 refers to the value 325.

C allows us to define such tables of items by using two-dimensional arrays. The table discussed above can be defined in C as

```
v[4][3]
```

Two-dimensional arrays are declared as follows:

```
type array_name[row_size][column_size];
```

Note that unlike most other languages, which use one pair of parentheses with commas to separate array sizes, C places each size in its own set of brackets.

Two-dimensional arrays are stored in memory, as shown in Fig.7.3. As with the single-dimensional arrays, each dimension of the array is indexed from zero to its maximum size minus one, the first index selects the row and the second index selects the column within that row.

![](img/acff8e5ea467309778ced9af87769659_106_0.png)

## Fig. 7.3 Representation of a two-dimensional array in memory

### Example 7.3

Write a program using a two-dimensional array to compute and print the following information from the table of data discussed above:

- (a) Total value of sales by each girl.
- (b) Total value of each item sold.
- (c) Grand total of sales of all items by all girls.

The program and its output are shown in Fig. 7.4. The program uses the variable value[n] with two-dimensions with the index i representing girls and j representing items. The following equations are used in computing the results:

- (a) Total sales by mth girl = \sum_{j=0}^{2} value[m][j]
- (b) Total value of nth item = \sum_{i=0}^{3} value[i][n]
- (c) Grand total = \sum_{i=0}^{3} \sum_{j=0}^{2} value[i][j]

= \sum_{i=0}^{3} girl_total[i][j]
= \sum_{j=0}^{2} item_total[i][j]

```
#define MAXGIRLS 4
#define MAXITEMS 3
main()
{
    int value[MAXGIRLS][MAXITEMS];
    int girl_total[MAXGIRLS], item_total[MAXITEMS];
    int i, j, grand_total;
    /*...READING OF VALUES AND COMPUTING girl_total ...*/
    printf("Input data\n");
    printf("(Enter values, one at a time, row-wise\n\n");
    for (i = 0; i < MAXGIRLS; i++)
    {
        girl_total[i] = 0;
        for (j = 0; j < MAXITEMS; j++)
        {
            scanf("%d", &value[i][j]);
            girl_total[i] = girl_total[i] + value[i][j];
        }
    }
    /*...COMPUTING item_total.................*/
    for (j = 0; j < MAXITEMS; j++)
    {
        item_total[j] = 0;
        for (i = 0; i < MAXGIRLS; i++)
            item_total[j] = item_total[j] + value[i][j];
    }
    /*...COMPUTING grand_total.................*/
    grand_total = 0;
    for (i = 0; i < MAXGIRLS; i++)
        grand_total = grand_total + girl_total[i];
    /*...PRINTING OF RESULTS..................*/
    printf("\n GIRLS TOTALS\n\n");
    for (i = 0; i < MAXGIRLS; ++i)
        printf("Salesgirl[%d] = %d\n", i+1, girl_total[i]);
    printf("\nITEM TOTALS\n");
    for (j = 0; j < MAXITEMS; ++j)
        printf("Item[%d] = %d\n", j+1, item_total[j]);
    printf("\nGrand Total = %d\n", grand_total);
}
```

Output
Input data
Enter values, one at a time, row-wise
310 275 365
210 190 325
405 235 240
260 300 380
GIRLS TOTALS
Salesgirl[1] = 950
Salesgirl[2] = 725
Salesgirl[3] = 880
Salesgirl[4] = 940
ITEM TOTALS
Item[1] = 1185
Item[2] = 1000
Item[3] = 1310
Grand Total = 3495

## Fig. 7.4 Illustration of two-dimensional arrays

Example 7.4 Write a program to compute and print a multiplication table for numbers 1 to 5 as shown below.

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 4 | 5 |
| 2 | 2 | 4 | 6 | 8 | 10 |
| 3 | 3 | 6 | 9 | 12 | 15 |
| 4 | 4 | 8 | 12 | 16 | 20 |
| 5 | 5 | 10 | 15 | 20 | 25 |

The program shown in Fig. 7.5 uses a two-dimensional array to store the table values. Each value is calculated using the control variables of the nested loops as follows:
product[i][j] = row * column

where i denotes rows and j denotes columns of the product table. Since the indices i and j range from 0 to 4, we have introduced the following transformation:
row = i+1
column = j+1

```
#define ROWS 5
#define COLUMNS 5
main()
{
    int row, column, product[ROWS][COLUMNS];
    int i, j;
    printf("\n MULTIPLICATION TABLE\n\n");
    printf(" ");
    for (j = 1; j <= COLUMNS; j++)
        printf("%4d", j);
    printf("\n");
    for (i = 0; i < ROWS; i++)
    {
        row = i + 1;
        printf("%4d", row);
        for (j = 0; j < COLUMNS; j++)
        {
            column = j + 1;
            product[i][j] = row * column;
            printf("%4d", product[i][j]);
        }
        printf("\n");
    }
}
```

Output
MULTIPLICATION TABLE
1 2 3 4 5
1 1 2 3 4 5
2 2 4 6 8 10
3 3 6 9 12 15
4 4 8 12 16 20
5 5 10 15 20 25

## Fig. 7.5 Program to print multiplication table using two-dimensional array

## 7.6 INITIALIZING TWO-DIMENSIONAL ARRAYS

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
int table[][3] = {
{ 0, 0, 0 },
{ 0, 1, 1 }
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
int m[3][5] = { 0, 0, 0 };
```

### Example 7.5

A survey to know the popularity of four cars (Ambassador, Fiat, Dolphin and Maruti) was conducted in four cities (Bombay, Calcutta, Delhi and Madras). Each person surveyed was asked to give his city and the type of car he was using. The results, in coded form, are tabulated as follows:

| M | 1 | C | 2 | B | 1 | D | 3 | M | 2 | B | 4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| C | 1 | D | 3 | M | 4 | B | 2 | D | 2 | B | 4 |
| D | 4 | D | 4 | M | 1 | M | 1 | B | 1 | C | 3 |
| C | 1 | C | 1 | M | 2 | M | 4 | M | 3 | B | 3 |
| D | 1 | C | 2 | B | 3 | M | 1 | B | 4 | C | 2 |
| D | 3 | M | 4 | C | 1 | M | 2 | M | 3 | B | 4 |

- M - Madras 1 - Ambassador
- D - Delhi 2 - Fiat
- C - Calcutta 3 - Dolphin
- B - Bombay 4 - Maruti

Write a program to produce a table showing popularity of various cars in four cities.

A two-dimensional array frequency is used as an accumulator to store the number of cars used, under various categories in each city. For example, the element frequency[i][j] denotes the number of cars of type j used in city i. The frequency is declared as an array size 5 x 5 and all the elements are initialized to zero.

The program also initializes the city code and the car code, one set after another, from the terminal. Tabulation ends when the letter X is read in place of a city code.

```
Program
main()
{
 int i, j, car;
 int frequency[5][5] = {0};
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
