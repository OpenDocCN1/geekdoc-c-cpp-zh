If we copy the value in the first array element to the variable named highest. Then the loop compares all of the remaining array elements, one by one, to highest. Each time it finds a value in the array that is greater than highest, it copies that value to highest. When the loop has finished, highest will contain the highest value in the array.

The following code finds the lowest value in the array. As you can see, it is nearly identical to the code for finding the highest value.

```
int count;
int lowest;

lowest = numbers[0];
for (count = 1; count < SIZE; count++)
{
    if (numbers[count] < lowest)
        lowest = numbers[count];
}
```

When the loop has finished, lowest will contain the lowest value in the array.

Program 8-10, which creates a monthly sales report, demonstrates the algorithms for finding the sum, average, highest, and lowest values in an array. It combines the algorithms to find the highest and the lowest value into a single loop.

The sales data used to fill the array is read in from the sales.dat file, which contains the following values:

62458 81979 99745 59960 52676 56522
89928 78999 12469 43359 46679 94750