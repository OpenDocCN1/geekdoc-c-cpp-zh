
We have seen that an enumerated type variable can be used as the controlling expression of a switch statement. Such a variable can also be used as a loop counter:

```
for (today = monday; today <= friday; ++today) {
    ...
}
```

This loop will execute for each value of today from monday through friday.

### Array with Enumerated Type Subscript

The next example uses an array with an enumerated type subscript.

### EXAMPLE 7.13

The #define directives and type and variable declaration sections for a grading program follow:

```
#define NUM_QUEST    10 /* number of questions on daily quiz */
#define NUM_CLASS_DAYS 5 /* number of days in a week of class */
typedef enum
    {monday, tuesday, wednesday, thursday, friday}
    weekday_t;
...
char answer[NUM_QUEST];   /* correct answers for one quiz */
int score[NUM_CLASS_DAYS]; /* one student's quiz scores for each
                            day */
```

Array answer is declared with ten elements; each element can store a single character. We can use this array to store the ten answers for a true-false quiz (e.g., answer[0] is 'T', answer[1] is 'F'). Array score has five elements corresponding to the five class days listed in the weekday_t type declaration. Since the enumeration constants monday through friday are represented by the integers 0 through 4, we can use them as subscripts on array score. Sample arrays are illustrated in Fig. 7.19.

For array score the assignment statements

```
score[monday] = 9;
score[tuesday] = 7;
score[wednesday] = 5;
score[thursday] = 3;
score[friday] = 1;
```

assign the values shown in Fig. 7.19 to score. Assuming that today is type weekday_t and ascore is type int, the following statements have the same effect.

### FIGURE 7.19 Arrays answer and score

![](img/e2e5ec857f54673e4aa2136a3f11f564_435_0.png)

```
ascore = 9;
for (today = monday; today <= friday; ++today) {
  score[today] = ascore;
  ascore -= 2;
}
```

## EXERCISES FOR SECTION 7.7

### Self-Check

- 1. Evaluate each of the following expressions, assuming before each operation that the value of variable today (type day_t) is thursday.
  - a. (int)monday
  - b. (int)today
  - c. today < tuesday
  - d. (day_t)(today + 1)
  - e. (day_t)(today - 1)
  - f. today >= thursday

- 2. Indicate whether each of the following type definition groups is valid or invalid. Explain the flaws in invalid definitions.
  - a. typedef enum {int, double, char} type_t;
  - b. typedef enum {p, q, r} letters_t;
     typedef enum {o, p} more_letters_t;
  - c. typedef enum {'X', 'Y', 'Z'} alpha_t;

- 3. Declare parallel arrays for storing information about 10 employees. One array will store the hours each person worked for a week and a second array will store each person's hourly pay rates.

### Programming

- 1. Declare an enumerated type month_t and rewrite the following if statement, assuming that cur_month is type month_t instead of type int. Also, write the equivalent switch statement.

```
if (cur_month == 1)
    printf("Happy New Year\n");
else if (cur_month == 6)
    printf("Summer begins\n");
else if (cur_month == 9)
    printf("Back to school\n");
else if (cur_month == 12)
    printf("Happy Holidays\n");
```

- 2. Write a function print_day for enumerated type day_t that displays its argument as a string.

```
void print_day(day_t day);
```

Hint: Use a switch statement to select the appropriate printf statement.

- 3. Write a program fragment that fills the two arrays in Self-Check Exercise 3 with data and then calculates and displays each person's salary for the week.

## 7.8 Multidimensional Arrays

multidimensional array an array with two or more dimensions

In this section, we introduce multidimensional arrays, that is, arrays with two or more dimensions. We will use two-dimensional arrays to represent tables of data, matrices, and other two-dimensional objects. A two-dimensional array object that many are familiar with is a tic-tac-toe board. The array declaration

```
char tictac[3][3];
```

allocates storage for a two-dimensional array (tictac) with three rows and three columns. This array has nine elements, each of which must be referenced by specifying a row subscript (0, 1, or 2) and a column subscript (0, 1, or 2). Each array element contains a character value. The array element tictac[1][2] marked in Fig. 7.20 is in row 1, column 2 of the array; the element contains the character o. The diagonal line consisting of array elements tictac[0][0], tictac[1][1], and tictac[2][2] represents a win for player X because each cell contains the character X.

FIGURE 7.20 A Tic-tac-toe Board Stored as Array tictac

| | Column 0 | Column 1 | Column 2 |
|---|---|---|---|
| Row 0 | X | O | X |
| Row 1 | O | X | O |
| Row 2 | O | X | X |

multidimensional array parameter declaration only the first dimension can be omitted.

A function that takes a tic-tac-toe board as a parameter will have a declaration similar to this in its prototype:
char tictac[3][3]

In the declaration of a multidimensional array parameter, only the first dimension, the number of rows, can be omitted. Including both dimensions is also permissible. Because tic-tac-toe boards do not vary in size, using the declaration that follows would probably make more sense.
char tictac[3][3]

### Multidimensional Array Declaration

```
SYNTAX: element-type aname [size] [size] ... [size]; /* storage allocation */
           element-type aname[] [size] ... [size]; /* parameter in prototype */
EXAMPLES: double table[NROWS][NCOLS]; /* storage allocation */
          void process_matrix(int in[][4], /* input parameter */
                              int out[][4], /* output parameter */
                              int nrows); /* input number of rows */
```

INTERPRETATION: The first form shown allocates storage space for an array aname consisting of size × size × ... × size, memory cells. Each memory cell can store one data item whose data type is specified by element-type. The individual array elements are referenced by the subscripted variables aname[0][0]...[0] through aname[size-1][size-1]...[size-1]. An integer constant expression is used to specify each size.

The second declaration form is valid only when declaring a multidimensional array parameter in a function prototype. The size of the first dimension (the number of rows) is the only size that can be omitted. As for one-dimensional arrays, the value actually stored in an array formal parameter is the address of the initial element of the actual argument.

Note: ANSI C requires that an implementation allow multidimensional arrays of at least six dimensions.

### EXAMPLE 7.14

The array table
double table[7][5][6];
consists of three dimensions: The first subscript may take on values from 0 to 6; the second, from 0 to 4; and the third, from 0 to 5. A total of 7 × 5 × 6, or 210, type double values may be stored in the array table. All three subscripts must be specified in each reference to array table in order to access a single number (e.g., table[2][3][4]).

### FIGURE 7.21 Function to Check Whether Tic-tac-toe Board Is Filled

```
/* Checks whether a tic-tac-toe board is completely filled. */
int
filled(char ttt_brd[3][3]) /* input - tic-tac-toe board */
{
    int r, c, /* row and column subscripts */
        ans; /* whether or not board filled */
/* Assumes board is filled until blank is found */
ans = 1;
/* Resets ans to zero if a blank is found */
for (r = 0; r < 3; ++r)
    for (c = 0; c < 3; ++c)
        if (ttt_brd[r][c] == ' ')
            ans = 0;
return (ans);
}
```

### EXAMPLE 7.15

Function filled checks whether a tic-tac-toe board is completely filled (see Fig. 7.21). If the board contains no cells with the value ' ', the function returns 1 for true; otherwise, it returns 0 for false.

### Initialization of Multidimensional Arrays

You can initialize multidimensional arrays in their declarations just like you initialize one-dimensional arrays. However, instead of listing all table values in one list, the values are usually grouped by rows. For example, the following statement would declare a tic-tac-toe board and initialize its contents to blanks.

```
char tictac[3][3] = { { ' ', ' ', ' ', }, { ' ', ' ', ' ', }, { ' ', ' ', ' ', } };
```

### Arrays with Several Dimensions

The array enroll declared here

```
int enroll[MAXCRS][5][4];
```

and pictured in Fig. 7.22 is a three-dimensional array that may be used to store the enrollment data for a college. We will assume that the college offers 100 (MAXCRS)
