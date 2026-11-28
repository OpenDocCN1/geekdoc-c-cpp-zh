# Program 10-12 (continued)

```
double totalSales(double *array, int size)
{
    double sum = 0.0;
    for (int count = 0; count < size; count++)
    {
        sum += *array;
        array++;
    }
    return sum;
}
```

# Program Output with Example Input Shown in Bold

```
Enter the sales figure for quarter 1: 10263.98[Enter]
Enter the sales figure for quarter 2: 12369.69[Enter]
Enter the sales figure for quarter 3: 11542.13[Enter]
Enter the sales figure for quarter 4: 14792.06[Enter]
The total sales for the year are $48967.86
```

Notice that in the getSales function in Program 10-12, even though the parameter array is defined as a pointer, subscript notation is used in the cin statement:

```
cin >> array[count];
```

In the totalSales function, array is used with the indirection operator in the following statement:

```
sum += *array;
```

And in the next statement, the address in array is incremented to point to the next element:

```
array++;
```

> NOTE: The two previous statements could be combined into the following statement:
> sum += *array++;
> The * operator will first dereference array, then the ++ operator will increment the address in array.

# 10.8 Pointers to Constants and Constant Pointers

> CONCEPT: A pointer to a constant may not be used to change the value it points to; a constant pointer may not be changed after it has been initialized.

# Pointers to Constants

You have seen how an item's address can be passed into a pointer parameter, and the pointer can be used to modify the item that was passed as an argument. Sometimes it is necessary to pass the address of a const item into a pointer. When this is the case, the