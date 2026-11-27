The elements in row 1 are

+   scores[1][0]
+   scores[1][1]
+   scores[1][2]
+   scores[1][3]

And the elements in row 2 are

+   scores[2][0]
+   scores[2][1]
+   scores[2][2]
+   scores[2][3]

The subscripted references are used in a program just like the references to elements in a single-dimensional array, except now you use two subscripts. The first subscript represents the row position, and the second subscript represents the column position. For example, the following statement assigns the value 92.25 to the element at row 2, column 1 of the scores array:

```
scores[2][1] = 92.25;
```

And the following statement displays the element at row 0, column 2:

```
cout << scores[0][2];
```

Programs that cycle through each element of a two-dimensional array usually do so with nested loops. Program 7-18 is an example.

# Program 7-18

```
1 // This program demonstrates a two-dimensional array.
2 #include <iostream>
3 #include <iomanip>
4 using namespace std;
5
6 int main()
7 {
8    const int NUM_DIVS = 3;       // Number of divisions
9    const int NUM_QTRS = 4;       // Number of quarters
10   double sales[NUM_DIVS][NUM_QTRS]; // Array with 3 rows and 4 columns.
11   double totalSales = 0;        // To hold the total sales.
12   int div, qtr;                 // Loop counters.
13
14   cout << "This program will calculate the total sales of \n";
15   cout << "all the company's divisions.\n";
16   cout << "Enter the following sales information: \n\n";
17
18   // Nested loops to fill the array with quarterly
19   // sales figures for each division.
20   for (div = 0; div < NUM_DIVS; div++)
21   {
22      for (qtr = 0; qtr < NUM_QTRS; qtr++)
23      {
24         cout << "Division " << (div + 1);
25         cout << ", Quarter " << (qtr + 1) << ": $ ";
26         cin >> sales[div][qtr];
```