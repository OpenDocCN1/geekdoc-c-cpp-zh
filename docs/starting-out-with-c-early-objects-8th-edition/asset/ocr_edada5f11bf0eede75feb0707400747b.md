# Program 8-21

```
1 // This program stores and displays theater seat prices.
2 // It demonstrates how to pass a 3-dimensional array to a function.
3 // The data is read in from a file.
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
29 /**********************************************************************
30 * fillArray *
31 * This function receives the address of a 3-D array *
32 * and fills it with data read in from a file. *
33 ***********************************************************************/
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
50
```