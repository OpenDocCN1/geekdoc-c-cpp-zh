# Program 8-21 (continued)

```
51 /****************************************************************
52 *
53 * This function displays the contents of the 3-D *
54 * array of doubles whose address is passed to it. *
55 *****************************************************************/
56 void showArray(const double seatTable[])
57 {
58 cout << fixed << showpoint << setprecision(2);
59
60 for (int section = 0; section < NUM_SECTIONS; section++)
61 {
62 cout << "\n\nSection" << (section+1);
63 for (int row = 0; row < ROWS_IN_SECTION; row++)
64 {
65 cout << "\nRow " << (row+1) << ": ";
66 for (int seat = 0; seat < SEATS_IN_ROW; seat++)
67 cout << setw(7) << array[section][row][seat];
68 }
69 }
70 cout << endl;
71 }
```

# Program Output

```
Section1
Row 1: 18.00 18.00 18.00 18.00 18.00 18.00 18.00 18.00
Row 2: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 3: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 4: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 5: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00

Section2
Row 1: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 2: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 3: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 4: 10.00 10.00 10.00 10.00 10.00 10.00 10.00 10.00
Row 5: 10.00 10.00 10.00 10.00 10.00 10.00 10.00 10.00

Section3
Row 1: 8.00 8.00 10.00 10.00 10.00 10.00 8.00 8.00
Row 2: 8.00 8.00 10.00 10.00 10.00 10.00 8.00 8.00
Row 3: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
Row 4: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
Row 5: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
```

# Checkpoint

+   8.19 Define a two-dimensional array of ints named grades. It should have 30 rows and 10 columns.

+   8.20 How many elements are in the following array?
+   
+   double sales[6][4];