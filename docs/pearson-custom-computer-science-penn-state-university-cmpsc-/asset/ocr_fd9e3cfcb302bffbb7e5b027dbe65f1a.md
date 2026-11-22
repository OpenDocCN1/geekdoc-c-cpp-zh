element in the id array. This is to ensure that the product numbers in the id array still have subscripts that match their sales figures in the sales array.

The dualSort function is also different in another way: It sorts the array in descending order.

Here is the pseudocode for the dualSort function:

```
For startScan variable is set to each subscript in array from 0 through
the next-to-last subscript
    Set index variable to startScan.
    Set maxIndex variable to startScan.
    Set tempId variable to id[startScan].
    Set maxValue variable to sales[startScan].
    For index variable is set to each subscript in array from
        (startScan + 1) through the last subscript
        If sales[index] is greater than maxValue
            Set maxValue to sales[index].
            Set tempId to id[index].
            Set maxIndex to index.
        End If.
    End For.
    Set sales[maxIndex] to sales[startScan].
    Set id[maxIndex] = id[startScan].
    Set sales[startScan] to maxValue.
    Set id[startScan] = tempId.
End For.
```

Here is the actual C++ code for the dualSort function:

```
void dualSort(int id[], double sales[], int size)
{
    int startScan, maxIndex, tempId;
    double maxValue;

    for (startScan = 0; startScan < (size - 1); startScan++)
    {
        maxIndex = startScan;
        maxValue = sales[startScan];
        tempId = id[startScan];
        for(int index = startScan + 1; index < size; index++)
        {
            if (sales[index] > maxValue)
            {
                maxValue = sales[index];
                tempId = id[index];
                maxIndex = index;
            }
        }
        sales[maxIndex] = sales[startScan];
        id[maxIndex] = id[startScan];
        sales[startScan] = maxValue;
        id[startScan] = tempId;
    }
}
```