
```
case 'F': outfile << 'F';
    break;
}
outfile << endl;
}
```

This program was run with the same data set used previously. It is always comforting to get the same results.

## Indexes with Semantic Content

In some problems, an array index has meaning beyond simple position; that is, the index has *semantic content*. An example is the `salesAmt` array we showed earlier. This array is indexed by a value of enumeration type `Drink`. The index of a specific sales amount is the kind of soft drink sold; for example, `salesAmt[ROOT_BEER]` is the sales figure (in dollars) for root beer.

In the next section we will see some additional examples of indexes with semantic content.

- 11.3.1 Explain how the index of an array of 24 hourly temperature readings has semantic content, if the index is an integer ranging from 0 through 23. (p. 548)
- 11.3.2 Write a loop that reads values from file `indata` into the `temps` array of Exercise 11.1.3, until either the end-of-file is reached or 24 values are input. The loop should keep track of the number of values in the array in an `int` variable called `count`. (pp. 545–546)
- 11.3.3 At what time is the size of an array established? (p. 545)
- 11.3.4 How might we avoid processing empty positions in an array? (p. 545)

## 11.4 Two-Dimensional Arrays

A one-dimensional array is used to represent items in a list or sequence of values. In many problems, however, the relationships between data items are more complex than can be depicted by a simple list. A two-dimensional array is used to represent items in a table with rows and columns, provided each item in the table is of the same data type. Two-dimensional arrays are useful for representing board games, such as chess, tic-tac-toe, or Scrabble, and in computer graphics, where the screen is thought of as a two-dimensional array.

![](img/072322c3be4443731901ac3fb2a79d1a_575_0.png)

A component in a two-dimensional array is accessed by specifying the row and column indexes of the item in the array. This is a familiar task. For example, if you want to find a street on a map, you look up the street name on the back of a map to find the coordinates of the street, usually a letter and a number. You find the street where the row and column meet.

![](img/072322c3be4443731901ac3fb2a79d1a_576_0.png)

### FIGURE 11.9 A Two-Dimensional Array

FIGURE 11.9 shows a two-dimensional array with 100 rows and 9 columns. The rows are accessed by an integer ranging from 0 through 99; the columns are accessed by an integer ranging from 0 through 8. Each component is accessed by a row-column pair—for example, 0, 5.

A two-dimensional array is declared in exactly the same way as a one-dimensional array, except that sizes must be specified for both of the two dimensions. Here is the syntax template for declaring an array with more than one dimension:

### ArrayDeclaration

```
DataType ArrayName [ ConstIntExpression ] [ ConstIntExpression ] ... ;
```

The following example declares alpha to be a two-dimensional array, all of whose components are float values. The declaration creates the array that is pictured in Figure 11.9.

```
const int NUM_ROWS = 100;
const int NUM_COLS = 9;
float alpha[NUM_ROWS][NUM_COLS];
```

To access an individual component of the alpha array, two expressions (one for each dimension) are used to specify its position. Each expression appears in its own pair of brackets next to the name of the array:

```
alpha[0][5] = 36.4;
Row number
Column number
```

The syntax template for accessing an array component is

```
ArrayName [ IndexExpression ] [ IndexExpression ] ...
```

As with one-dimensional arrays, each index expression must result in an integer value.

Now let's look at some examples. Here is the declaration of a two-dimensional array with 364 integer components (52 X 7 = 364):

```
int hiTemp[52][7];
```

hiTemp is an array with 52 rows and 7 columns. Each place in the array (each component) can contain any int value. Our intention is that the array will hold high temperatures for each day in a year. Each row represents one of the 52 weeks in a year, and each column represents one of the 7 days in a week. (To keep the example simple, we ignore the fact that there are 365—and sometimes 366—days in a year.) The expression hiTemp[2][6] refers to the int value in the third row (row 2) and the seventh column (column 6). Semantically, hiTemp[2][6] is the temperature for the seventh day of the third week. The code fragment shown in FIGURE 11.10 would print the temperature values for the third week.

![](img/072322c3be4443731901ac3fb2a79d1a_577_0.png)

Another representation of the same data might be as follows:

```
enum DayType
{
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
};
int hiTemp[52][7];
```

Here hiTemp is declared the same as before, but now we can use an expression of type DayType for the column index. hiTemp[2][SUNDAY] corresponds to the same component as hiTemp[2][6] in the first example. (Recall that enumerators such as MONDAY, TUESDAY, ... are represented internally as the integers 0, 1, 2, ... .) If day is of type DayType and week is of type int, the code fragment shown in FIGURE 11.11 sets the entire array to 0. (Notice that by using DayType, the temperature values in the array begin with the first Monday of the year, which is not necessarily January 1.)

Another way of looking at a two-dimensional array is to see it as a structure in which each component has two features. Consider the following code:

```
enum Colors {RED, ORANGE, YELLOW, GREEN, BLUE, INDIGO, VIOLET};
enum Makes
{
    FORD, TOYOTA, HYUNDAI, JAGUAR, CITROEN, BMW, FIAT, SAAB
};
const int NUM_COLORS = 7;
const int NUM_MAKES = 8;
float sales[NUM_COLORS][NUM_MAKES]; // Percent of sales by color
// for each manufacturer
sales[BLUE][JAGUAR] = 0.23; // Blue cars make up 23% of
// Jaguar sales
sales[RED][FORD] = 0.19; // Red cars make up 19% of
// Ford sales
```

![](img/072322c3be4443731901ac3fb2a79d1a_578_0.png)

### FIGURE 11.11 hiTemp Array (Alternate Form)

```
// Initialize entire array to zero
for (week = 0; week < 52; week++)
    for (day = MONDAY; day <= SUNDAY;
         day = DayType(day + 1))
    hiTemp[week][day] = 0;
```

This data structure uses one dimension to represent the color and the other dimension to represent the make of automobile. In other words, both indexes have semantic content—a concept we discussed in the previous section.

- 11.4.1 How does a two-dimensional array differ syntactically from a one-dimensional array? (pp. 548–549)
- 11.4.2 Write the declaration for a two-dimensional array, called allTemps, that holds the 24 hourly readings for each day of a year (up to 366 days). (pp. 548–549)
- 11.4.3 What generic structure is a two-dimensional array typically used to represent? (p. 548)
- 11.4.4 Imagine we are using a two-dimensional array as the basis for the game battleship. In the game of battleship a “–” character entry in the array represents ocean (i.e., not a ship), a “#” character represents a place where part of a ship is present, and an “H” character represents a place in the ocean where part of a ship is present and has been hit by a torpedo. Thus, a ship with all “H” characters means the ship has been sunk. Declare a two-dimensional array that is 25 x 25 that represents the entire ocean and an if statement that prints “HIT” if a torpedo hits a ship given the coordinates X and Y. (pp. 548–551)

## 11.5 Passing Two-Dimensional Arrays as Arguments

Earlier in the chapter, we said that when one-dimensional arrays are declared as parameters in a function, the size of the array usually is omitted from the square brackets:

```
void SomeFunc(float alpha[], int size)
{
 :
}
```

If you include a size in the brackets, the compiler ignores it. As you learned, the base address of the caller’s argument (the memory address of the first array element) is passed to the function. The function works for an argument of any size. Because the function cannot know the size of the caller’s array, we either set the size as a constant, pass the size as an argument (as in SomeFunc), or better still, bind the array and the number of elements together into a record and pass the record to the function.

When a two-dimensional array is passed as an argument, the base address of the caller’s array is sent to the function. You cannot leave off the sizes of both the array dimensions, however. You can omit the size of the first dimension (the number of rows) but not the second (the number of columns). Here is the reason.

In the computer’s memory, C++ stores two-dimensional arrays in row order. If we think of memory as consisting of one long line of memory cells, the first row of the array is followed by the second row, which is followed by the third row, and so on (see **FIGURE 11.12**).

To locate beta[1][0] in Figure 11.12, a function that receives beta’s base address must be able to determine that there are four elements in each row—that is, that the array consists of four columns. Therefore, the declaration of a parameter must always state the number of columns:

```
void AnotherFunc(int beta[][4])
{
 :
}
```
