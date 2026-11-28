
## 8.11 Arrays with Three or More Dimensions

### CONCEPT: C++ permits arrays to have multiple dimensions.

C++ allows you to create arrays with virtually any number of dimensions. Here is an example of a three-dimensional (3D) array definition:

```
double seat[3][5][8];
```

This array can be thought of as three sets of five rows, with each row having eight elements. The array might be used, for example, to store the price of seats in an auditorium that has three sections of seats, with five rows of eight seats in each section.

### Figure 8-17

![](img/b0fd593dc94af7459b788a558d2ae110_594_0.png)

Arrays with more than three dimensions are difficult to visualize but can be useful in some programming problems.

When writing functions that accept multidimensional arrays as arguments, you must explicitly state all but the first dimension in the parameter list. If the seat array, defined here, were passed to a displaySeats function, its prototype and function header might look like the following:

```
// Function prototype
void displaySeats(double [][5][8], int);
```

```
// Function header
void displaySeats(double array[][5][8], int numGroups);
```

As with one-dimensional and two-dimensional arrays, the parameter lists can be simplified if a typedef statement is used to create an alias for the array type. This is demonstrated in Program 8-23, which uses the seat array to store theater seat prices. The information to populate the array is read in from a file. The information on number of sections, number of rows in a section, and number of seats in a row is stored in global constants, rather than being passed to the functions.

### Program 8-23

```
1 // This program stores and displays theater seat prices.
2 // It demonstrates how to pass a 3-dimensional array to
3 // a function. The data is read in from a file.
4 #include <iostream>
5 #include <fstream>
6 #include <iomanip>
7 using namespace std;
8
9 const int NUM_SECTIONS = 3,
10 ROWS_IN_SECTION = 5,
11 SEATS_IN_ROW = 8;
12
13 typedef double seatTable[][ROWS_IN_SECTION][SEATS_IN_ROW];
14
15 // Function prototypes
16 void fillArray(seatTable);
17 void showArray(const seatTable);
18
19 int main()
20 {
21 // Define 3-D array to hold seat prices
22 double seats[NUM_SECTIONS][ROWS_IN_SECTION][SEATS_IN_ROW];
23
24 fillArray(seats);
25 showArray(seats);
26 return 0;
27 }
28
29 /********************************************************************
30 * fillArray
31 * This function receives the address of a 3-D array *
32 * and fills it with data read in from a file. *
33 ********************************************************************/
34 void fillArray(seatTable array)
35 {
36 ifstream dataIn;
37 dataIn.open("seats.dat");
38
39 if (!dataIn)
40 cout << "Error opening file.\n";
41 else
42 { for (int section = 0; section < NUM_SECTIONS; section++)
43 for (int row = 0; row < ROWS_IN_SECTION; row++)
44 for (int seat = 0; seat < SEATS_IN_ROW; seat++)
45 dataIn >> array[section][row][seat];
46
47 dataIn.close();
48 }
49 }
```

### Program 8-23 (continued)

```
/********************************************************************
*
* showArray
*
* This function displays the contents of the 3-D
* array of doubles whose address is passed to it.
********************************************************************/
void showArray(const seatTable array)
{
    cout << fixed << showpoint << setprecision(2);

    for (int section = 0; section < NUM_SECTIONS; section++)
    {
        cout << "\nInSection" << (section+1);
        for (int row = 0; row < ROWS_IN_SECTION; row++)
        {
            cout << "\nRow " << (row+1) << ": ";
            for (int seat = 0; seat < SEATS_IN_ROW; seat++)
                cout << setw(7) << array[section][row][seat];
        }
    }
    cout << endl;
}
```

### Program Output

InSection1
Row 1: 18.00 18.00 18.00 18.00 18.00 18.00 18.00 18.00
Row 2: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 3: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 4: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 5: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
InSection2
Row 1: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 2: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 3: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 4: 10.00 10.00 10.00 10.00 10.00 10.00 10.00 10.00
Row 5: 10.00 10.00 10.00 10.00 10.00 10.00 10.00 10.00
InSection3
Row 1: 8.00 8.00 10.00 10.00 10.00 10.00 8.00 8.00
Row 2: 8.00 8.00 10.00 10.00 10.00 10.00 8.00 8.00
Row 3: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
Row 4: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
Row 5: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00

### Checkpoint

- 8.19 Define a two-dimensional array of ints named grades. It should have 30 rows and 10 columns.

- 8.20 How many elements are in the following array?
- double sales[6][4];

- 8.21 Write a statement that assigns the value 56893.12 to the first column of the first row of the sales array defined in question 8.20.

- 8.22 Write a statement that displays the contents of the last column of the last row of the sales array defined in question 8.20.

- 8.23 Define a two-dimensional array named settings large enough to hold the table of information below. Initialize the array with the values in the table.

| 12 | 24 | 32 | 21 | 42 |
|---|---|---|---|---|
| 14 | 67 | 87 | 65 | 90 |
| 19 | 1 | 24 | 12 | 8 |

- 8.24 Fill in the empty table below so it shows the contents of the following array:

```
int table[3][4] = {{2, 3}, {7, 9, 2}, {1}};
```

| | | | |
|---|---|---|---|
| | | | |
| | | | |

- 8.25 Write a function called displayArray7. The function should accept a two-dimensional array as an argument and display its contents on the screen. The function should work with any of the following arrays:

```
int hours[5][7];
int stamps[8][7];
int autos[12][7];
```

- 8.26 A DVD rental store keeps DVDs on 50 racks with 10 shelves each. Each shelf holds 25 DVDs. Define a 3D array to represent this storage system.

## 8.12 Vectors

### CONCEPT: The Standard Template Library includes a data type called a vector. It is similar to a one-dimensional array but has some advantages compared to a standard array.

The Standard Template Library (STL) is a collection of programmer-defined data types and algorithms that are available for you to use in your C++ programs. These data types and algorithms are not part of the C++ language but were created in addition to the built-in data types. If you plan to continue your studies in the field of computer science, you should become familiar with the STL. This section introduces one of the STL data types, the vector.

> NOTE: To use vectors, your program header must indicate that you are using namespace std, since vectors are contained within that namespace. Many older compilers do not allow namespaces or support the STL.

The data types that are defined in the STL are commonly called containers. They are called containers because they store and organize data. There are two types of containers in the STL: sequence containers and associative containers. A sequence container organizes data in a sequential fashion, similar to an array. Associative containers organize data with keys, which allow rapid, random access to elements stored in the container.

The vector data type is a sequence container that is like a one-dimensional array in the following ways:

- A vector holds a sequence of values, or elements.
- A vector stores its elements in contiguous memory locations.
- You can use the array subscript operator [] to access individual elements in the vector.

However, a vector offers several advantages over arrays. Here are just a few:

- You do not have to declare the number of elements that the vector will have.
- If you add a value to a vector that is already full, the vector will automatically increase its size to accommodate the new value.
- Vectors can report the number of elements they contain.

### Defining and Initializing a Vector

To use vectors in your program, you must include the vector header file with the following statement:

```
#include <vector>
```

To create a vector object you use a statement whose syntax is somewhat different from the syntax used in defining a regular variable or array. Here is an example:

```
vector<int> numbers;
```

This statement defines numbers as a vector of ints. Notice that the data type is enclosed in angled brackets, immediately after the word vector. Because a vector expands in size as you add values to it, there is no need to declare a size. However, you can declare a starting size, if you prefer. Here is an example:

```
vector<int> numbers(10);
```

This statement defines numbers as a vector of 10 ints, but this is only a starting size. Its size will expand if you add more than 10 values to it.

> NOTE: Notice that if you specify a starting size for a vector, the size declarator is enclosed in parentheses, not square brackets.

When you specify a starting size for a vector, you may also specify an initialization value. The initialization value is copied to each element. Here is an example:

```
vector<int> numbers(10, 2);
```

In this statement, numbers is defined as a vector of 10 ints. Each element in numbers is initialized to the value 2.
