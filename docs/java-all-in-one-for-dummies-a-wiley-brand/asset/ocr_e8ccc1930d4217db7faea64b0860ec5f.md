Notice that the length of each subarray is determined with the expression teams[1].length. This for loop prints one name on each line, with a blank line between teams, like this:

+   - Margaret Houlihan
+   - Frank Burns
+   - Max Klinger
+   - Radar O'Reilly
+   - Igor Straminsky
+   - Henry Blake
+   - Johnny Mulcahy
+   - Benjamin Pierce
+   - John McIntyre
+   - Jonathan Tuttle

If you don't want to fuss with keeping track of the indexes yourself, you can use an enhanced for loop and let Java take care of the indexes. For example:

```
for (String[] team : teams)
{
    for (String player : team)
        System.out.printIn(player);
    System.out.printIn();
}
```

Here the first enhanced for statement specifies that the type for the team variable is String[]. As a result, each cycle of this loop sets team to one of the subarrays in the main teams array. Then the second enhanced for loop accesses the individual strings in each subarray.

# Going beyond two dimensions

Java doesn't limit you to two-dimensional arrays. Arrays can be nested within arrays, to as many levels as your program needs. To declare an array with more than two dimensions, you just specify as many sets of empty brackets as you need. For example:

![](bbox=[0.11, 0.67, 0.19, 0.75])

```
int[][][] threeD = new int[3][3][3];
```

Here a three-dimensional array is created, with each dimension having three elements. You can think of this array as a cube. Each element requires three indexes to access.

You can access an element in a multidimensional array by specifying as many indexes as the array needs. For example:

```
threeD[0][1][2] = 100;
```

This statement sets element 2 in column 1 of row 0 to 100.