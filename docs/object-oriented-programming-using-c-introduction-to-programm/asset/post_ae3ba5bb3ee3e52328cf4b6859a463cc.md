
You can argue that nothing *should* happen, because there is no valid price for part 200. However, a user who thinks there is a part number 200 will be frustrated by the lack of response from the program. To make the program more user-friendly, you can add a flag variable. A **flag variable** is one that you use to mark an occurrence; you do this by providing a value to it and changing it to a different value only when some condition changes. For example, you can initialize an integer flag variable to 0, and change its value to 1 when a specific event occurs, for example, when an item number is found while searching through the array. At the conclusion of the program, you can check this flag variable's value and determine whether you want to display a message for the user. Figure 5-20 shows the price-finding application with the addition of a flag variable named `isFound`. The changes from the application in Figure 5-17 are shaded in Figure 5-20:

- The flag variable `isFound` is declared and initialized to 0.
- The flag variable is set to 1 if the user's part number request matches a valid part number.
- After the part number array has been searched, if the flag variable has not been changed, the user sees an error message.

Figure 5-21 shows the improved output displayed when a user enters an invalid part number.

```cpp
#include<iostream>
using namespace std;
int main()
{
    const int NUM_PARTS = 4;
    int partNum[NUM_PARTS] = {210, 312, 367, 456};
    double partPrice[NUM_PARTS] = {11.29, 2.45, 5.99, 1.42};
    int isFound = 0;
    int neededPart;
    int x;
    cout << "Enter the part number you want ";
    cin >> neededPart;
    for (x = 0; x < NUM_PARTS; ++x)
        if (neededPart == partNum[x])
        {
            cout << "The price is " << partPrice[x] << endl;
            isFound = 1;
        }
    if(isFound == 0)
        cout << "Sorry - no such part number" << endl;
    return 0;
}
```

Figure 5-20 Price-finding program with a variable that flags invalid part numbers

![](img/931ae0131a3043a96531f0f62c6ccd8c_206_0.png)

Figure 5-21 Output of the program in Figure 5-20 when user enters 200

When you create parallel arrays, it is important that the values in the same positions in the array correspond to each other. For example, if your company added a new part number to the `partNum` array, it would be important that its price went into the same position in the `partPrice` array; otherwise, the wrong prices would display for some or all of the part numbers. An alternative to creating parallel arrays for the part numbers and their prices is to create a single array of part objects, and allow each part object to hold fields for part number and price. In the next section, you learn to create arrays of structure objects.

> In the price-finding program, you might prefer to declare a `bool` type variable instead of an `int` type variable named `found`. A `bool` variable contains one of two values, `true` or `false`.

> As you develop professional programs, you might discover that creating an array of complex data types is frequently a superior alternative to creating parallel arrays of primitive data types. Complex data types include `struct` types and `class` types. In Chapter 7, “Event-Driven Object-Oriented Programming,” you learn how to manipulate parallel arrays, you learn more about C++ in particular and how data items are stored in computer memory in general.

## TWO TRUTHS AND A LIE: USING PARALLEL ARRAYS

- Parallel arrays are arrays in which an element of one array corresponds to an element in the same relative position in the other array.
- A flag variable is one that you use to keep track of whether an event has occurred.
- When you modify parallel arrays, it is important that the new values be added to the ends of the arrays.

## CREATING ARRAYS OF STRUCTURE OBJECTS

Just as you can create arrays of simple types such as `int` and `double`, you can create arrays of structure objects. For example, consider the `Part` structure shown in the program in Figure 5-22. Each `Part` object you create has two public fields: a part number and a price. Instead of needing parallel arrays for part numbers and prices as you did in the program in Figure 5-20, you can create a single array of `Part` objects because each `Part` encompasses both needed fields.

You create an object array the same way you create any other array: you use the type name, the array name, and square brackets in which you place an integer value that indicates the number of memory locations to reserve. The program in Figure 5-22 creates an array of four Part objects, prompts the user for data values for them, and then displays them. The changes from the application in Figure 5-20 are shaded. A single array of Part objects is created and initialized with the same part numbers and prices as in the application in Figure 5-20, and the single array is used in the search. Figure 5-23 shows a typical execution.

```cpp
#include<iostream>
using namespace std;
struct Part
{
   int partNum;
   double partPrice;
};
int main()
{
   const int NUM_PARTS = 4;
   Part part[NUM_PARTS] = {{210, 1.29}, {312, 2.45},
                          {367, 5.99}, {456, 1.42}};
   int isFound = 0;
   int neededPart;
   int x;
   cout << "Enter the part number you want ";
   cin >> neededPart;
   for(x = 0; x < NUM_PARTS; ++x)
      if(neededPart == part[x].partNum)
      {
         cout << "The price is " <<
              part[x].partPrice << endl;
         isFound = 1;
      }
   if(isFound == 0)
      cout << "Sorry - no such part number" << endl;
   return 0;
}
```

Figure 5-22 Program that creates an array of four Part objects

![](img/931ae0131a3043a96531f0f62c6ccd8c_207_0.png)

Figure 5-23 Sample execution of the program in Figure 5-22

To access any individual object field, you use the object's identifier (the array name and the appropriate subscript), followed by a dot and the field name. For example, the part number of the first Part in the part array is part[0].partNum. Examine the program in Figure 5-22 to see how all the fields of each Part object are accessed and used.

## TWO TRUTHS AND A LIE: CREATING ARRAYS OF STRUCTURE OBJECTS

Assume you have created the following structure:
```cpp
struct Person {
  int idNum;
  int age;
};
```

Also suppose you have created the following array:
`Person myGroup[8];`

- You can access the first Person's idNum using the following: `myGroup[0].idNum`
- You can access the last Person's age using the following: `myGroup[7].age`
- You can access the second Person's idNum using the following: `myGroup[1].idNum`

## USING TWO-DIMENSIONAL ARRAYS

When you declare an array such as `int someVals[3];`, you can envision the three declared integers as a column of numbers in memory, as shown in Figure 5-24. In other words, you can picture the three declared numbers stacked one on top of the next. An array that you can picture as a column of values, and whose elements you can access using a single subscript, is a one-dimensional or single-dimensional array.

| someVals[0] |
| someVals[1] |
| someVals[2] |

Figure 5-24 View of a single-dimensional array in memory

> You can think of the single dimension of a single-dimensional array as the height of the array.

C++ also supports two-dimensional arrays. Two-dimensional arrays have two or more columns of values, as shown in Figure 5-25. Two-dimensional arrays have both rows and columns, and you must use two subscripts when you access an element in a two-dimensional array. When mathematicians use a two-dimensional array, they often call it a matrix or a table; you might have used a two-dimensional array called a spreadsheet.

> Technically, you can create a two-dimensional array with only one row or only one column, but you would have no reason to do so.

| someVals[0][0] | someVals[0][1] | someVals[0][2] | someVals[0][3] | someVals[0][4] |
|---|---|---|---|---|
| someVals[1][0] | someVals[1][1] | someVals[1][2] | someVals[1][3] | someVals[1][4] |
| someVals[2][0] | someVals[2][1] | someVals[2][2] | someVals[2][3] | someVals[2][4] |

Figure 5-25 View of a two-dimensional array in memory

When you declare a one-dimensional array, you type a set of square brackets after the array identifier. To declare a two-dimensional array, you type two sets of brackets after the array identifier. For example, the array in Figure 5-25 can be declared as the following, creating an array named someVals that holds three rows and four columns:

```cpp
int someVals[3][4];
```

> You can think of the two dimensions of a two-dimensional array as height and width.

Just as with a one-dimensional array, if you do not provide values for the elements in a two-dimensional numerical array, the values default to zero. You can assign other values to the array elements later. For example, someVals[0][0] = 14; assigns the value 14 to the element of the someVals array that is in the first column of the first row. Alternatively, you can initialize a two-dimensional array with values when it is created. For example, the following code assigns values to someVals when it is created:

```cpp
int someVals[3][4] = {{1, 2, 3, 4},
       {5, 6, 7, 8},
       {9, 10, 11, 12}};
```

The someVals array contains three rows and four columns. You enclose the entire set of values within an outer pair of curly braces. The first row of the array holds the four integers 1, 2, 3, and 4. Notice that these four integers are placed within their own set of inner curly braces to indicate that they constitute one row, or the first row, which is row 0. Similarly, 5, 6, 7, and 8 make up the second row (row 1), which you reference with the subscript 1; 9, 10, 11, and 12 are the values in the third row (row 2), which you reference with the subscript 2. For example:

- The value of someVals[0][0] is 1.
- The value of someVals[0][1] is 2.
- The value of someVals[2][3] is 12.

> You do not need to place each row of values for a two-dimensional array on its own line. However, doing so makes the positions of the values easier to understand.

The value within the first set of brackets following the array name always refers to the row; the value within the second brackets refers to the column.

As an example of how useful two-dimensional arrays can be, assume you own an apartment building with four floors, a basement, which you refer to as floor zero, and three other floors numbered one, two, and three. In addition, each of the floors has studio (with no bedroom) and one- and two-bedroom apartments. The monthly rent for each type of apartment is
