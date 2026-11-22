Allow n to vary from 3 to 10.

# Sample Data File

| 5 | -4 | 3 | 2 |
|---|---|---|---|
| 4 | 3 | -2 | 5 |
| -4 | -3 | -1 | 2 |
| -9 | 8 | 6 | 1 |

This sample should be stored as:

```
location 5 -4 3
         4 3 -2
         -4 -3 -1
         -9 8 6
mass 2
     5
     2
     1
n 4
```

Your main function should repeatedly input and process data sets from an input file until end of file is encountered. For each point-mass system data set, display the location matrix, the mass vector, n, and the center of gravity. Implement at least the following functions:

+   - **fget_point_mass**: Takes an open input file and a maximum value for n as parameters and fills a two-dimensional array output parameter with a location matrix and a one-dimensional array output parameter with a mass vector from the data file. Returns as function value the actual value of n.
+   - **center_grav**: Takes a location matrix, mass vector, and n value as parameters, and calculates and returns as the function value the center of gravity of the system.
+   - **fwrite_point_mass**: Takes an open output file and the location matrix, mass vector, and n value of a point-mass system as parameters and writes the system to the file with meaningful labels.

+   4. There are several different types of searching algorithms, but each one has its own specific application and may not be equally suitable for other applications. The size of the array on which the search is to be performed also matters when choosing an appropriate searching algorithm. Which is the most efficient method of searching for an element when the array size is very small? Write a C program for using the same method to search for an element from a very small array of integers. Make up your own data, and be sure to test your program on at least one data set. If the element being searched for is not found in the array, display an appropriate message to the user.