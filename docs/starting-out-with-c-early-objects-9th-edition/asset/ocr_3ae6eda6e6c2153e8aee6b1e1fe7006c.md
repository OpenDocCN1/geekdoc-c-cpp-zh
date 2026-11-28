# Program 8-13 (continued)

```
for (int office = 0; office < numOffices; office++)
{   if (sales[office] < averageSales)
    cout << "Office " << setw(2) << (office + 1)
         << " $" << sales[office] << endl;
}
}
return 0;
}
```

# Program Output

```
The total sales are   $899689.00
The average sales are $ 74974.08

The following offices have below-average sales figures.
Office 1 $62458.00
Office 4 $53460.00
Office 5 $35678.00
Office 10 $43550.00
Office 11 $45679.00
```

Let's look at a couple of key points in Program 8-13. First, look at line 29. This line controls the while loop and reads in the data.

```
while (count < SIZE && dataIn >> sales[count])
```

The loop repeats as long as count is less than the size of the array *and* a data value is successfully read in from the file (i.e., the end of the file has not been encountered). The first part of the while loop's test expression, count < SIZE, prevents the loop from writing outside the array boundaries. The second part of the test expression stops the loop if there is no more data in the file to read. Recall from Chapter 4 that the && operator performs short-circuit evaluation, so the second part of the while loop's test expression, dataIn >> sales[count], will be executed only if count is less than SIZE. The sales array defined in line 17 has room to store up to 20 values, but because the data file contains only 12 values, the while loop terminates after reading in these 12 items.

Notice how count, the loop control variable, serves two purposes in addition to controlling execution of the loop. Because it is initialized to zero and is incremented on line 31 once each time the loop iterates, it keeps count of which array position the next item read should be stored in, correctly allowing the 12 values from the sales.dat file to be stored in array positions 0 through 11. It also keeps count of how many values are read in. When the loop terminated in our sample run, count was 12, which equaled the number of items read in.

We said that using an array is particularly helpful when data values need to be looked at more than once. That is exactly what happens in Program 8-13. The statement in line 30 adds each piece of stored data to a total it is accumulating of all the values. This total is later used in line 37 to compute an average. Then, inside the for loop on lines 49 through 53, each stored data item is again examined to compare it to the average and to display it if it is below the average

As you continue to program you will encounter many additional algorithms that require examining data values more than once and you will discover many cases where arrays are a particularly useful way to organize and store data.