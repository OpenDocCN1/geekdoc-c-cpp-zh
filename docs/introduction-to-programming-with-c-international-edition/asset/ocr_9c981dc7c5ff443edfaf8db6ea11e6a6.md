```
double max = myList[0];
for (int i = 1; i < ARRAY_SIZE; i++)
{
    if (myList[i] > max) max = myList[i];
}
```

7. Finding the smallest index of the largest element: Often you need to locate the largest element in an array. If an array has multiple elements with the same largest value, find the smallest index of such an element. Suppose the array myList is {1, 5, 3, 4, 5}. So, the largest element is 5 and the smallest index for 5 is 1. Use a variable named max to store the largest element and a variable named indexOfMax to denote the index of the largest element. Initially max is myList[0] and indexOfMax is 0. Compare each element in myList with max. If the element is greater than max, update max and indexOfMax.

```
double max = myList[0];
int indexOfMax = 0;
for (int i = 1; i < ARRAY_SIZE; i++)
{
    if (myList[i] > max)
    {
        max = myList[i];
        indexOfMax = i;
    }
}
```

What is the consequence if (myList[j] > max) is replaced by (myList[j] >= max)?

8. Random shuffling: In many applications, you need to reorder the elements in an array randomly. This is called shuffling. To accomplish this, for each element myList[i], randomly generate an index j and swap myList[i] with myList[j], as follows:

```
srand(time(0));
for (int i = ARRAY_SIZE - 1; i > 0; i--)
{
    // Generate an index j randomly with 0 <= j <= i
    int j = rand() % (i + 1);
    // Swap myList[i] with myList[j]
    double temp = myList[i];
    myList[i] = myList[j];
    myList[j] = temp;
}
```

![](bbox=[0.5, 0.56, 0.72, 0.7])

9. Shifting elements: Sometimes you need to shift the elements left or right. For example, you may shift the elements one position to the left and fill the last element with the first element:

```
double temp = myList[0]; // Retain the first element
// Shift elements left
for (int i = 1; i < ARRAY_SIZE; i++)
{
    myList[i - 1] = myList[i];
}
// Move the first element to fill in the last position
myList[ARRAY_SIZE - 1] = temp;
```

![](bbox=[0.47, 0.84, 0.73, 0.9])