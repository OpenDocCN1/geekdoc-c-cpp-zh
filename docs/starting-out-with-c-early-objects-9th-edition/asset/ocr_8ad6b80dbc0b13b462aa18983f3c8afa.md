Each time we add an item to the array, we must increment numValues. The following code demonstrates.

```
int number;

cout << "Enter a number or -1 to quit: ";
cin >> number;
while (number != -1 && numValues < SIZE)
{
    array[numValues] = number;
    numValues++;
    cout << "Enter a number or -1 to quit: ";
    cin >> number;
}
```

Each iteration of this sentinel-controlled loop allows the user to enter a number to be stored in the array, or –1 to quit. After each value is stored in the array, numValues is incremented to hold the subscript of the next available element in the array. When the user enters –1, or when numValues exceeds 99, the loop stops. The following code displays all of the valid items in the array.

```
for (int index = 0; index < numValues; index++)
{
    cout << array[index] << endl;
}
```

# Why Use an Array?

Program 8-12 stored a set of numbers in an array in order to sum the numbers and find the average, largest, and smallest values. However, this could have been done without using an array at all. The sales figures could have just been placed one at a time into a simple variable, added to a sum, and compared to the largest and smallest values as they were read in. This is illustrated by the following code segment.

```
dataIn >> salesAmt;       // Input the data from the first office
totalSales = highestSales = lowestSales = salesAmt;
for (office = 2; office <= numOffices; office++)
{
    dataIn >> salesAmt;
    totalSales += salesAmt;
    if (salesAmt > highestSales)
        highestSales = salesAmt;
    else if (salesAmt < lowestSales)
        lowestSales = salesAmt;
}
averageSales = totalSales / numOffices;
```

Then why use an array at all? There are many reasons. One of the most important is that once the data is in the array, it can be used more than once without having to be input again. For example, suppose that instead of finding the highest and lowest sales figures we want to create a report that tells which offices have below-average sales figures. Program 8-13 modifies Program 8-12 to do this. Note that it requires looking at each piece of data twice. First, each value is input and summed to find and display the average. Then each data value is examined again, so it can be compared to the average, and any below-average value can be displayed.