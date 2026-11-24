```
[ 2, 2, 2, 6, 13, 30, 46 ],
[ 163, 203, 276, 408, 547, 729, 628 ],
[ 2, 7, 26, 82, 172, 307, 392 ],
[ 18, 24, 38, 74, 167, 311, 809 ]
]
```

# Step 3

To print the row headers, we also need a list of the continent names. Note that it has the same number of rows as our table.

```
continents = [
 "Africa",
 "Asia",
 "Australia",
 "Europe",
 "North America",
 "South America"
 ]
```

To print a row, we first print the continent name, then all columns. This is achieved with two nested loops. The outer loop prints each row:

```
# Print population data.
for i in range(ROWS):
 # Print the ith row:
 print() # Start a new line at the end of the row.
```

To print a row, we first print the row header, then all columns:

```
print("%20s" % continents[i], end="")
for j in range(COLUMNS):
 print("%5d" % populations[i][j], end="")
```

# Step 4

To print the column sums, we use the algorithm that was described in Section 6.7.4. We carry out that computation once for each column.

```
for j in range(COLUMNS) :
 total = 0
 for i in range(ROWS) :
 total = total + populations[i][j]
print("%5d" % total, end="")
```

Here is the complete program:

# ch06/population.py

```
1 ##
2 # This program prints a table showing the world population growth over 300 years.
3 #
4 #
5 ROWS = 6
6 COLUMNS = 7
7 #
8 # Initialize the populations table.
9 populations = [
10 [ 106, 107, 111, 133, 221, 767, 1766 ],
11 [ 507, 635, 809, 947, 1402, 3634, 5268 ],
12 [ 2, 6, 6, 13, 30, 46 ],
13 [ 163, 203, 276, 408, 547, 729, 628 ],
14 [ 2, 7, 26, 82, 172, 307, 392 ],
15 [ 18, 24, 38, 74, 167, 311, 809 ]
16 ]
17
```