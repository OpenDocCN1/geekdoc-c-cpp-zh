```
if (minPos != next)
{
    swap(a[minPos], a[next]);
}
}
}
/**
Prints all elements in an array.
@param a the array to print
@param size the number of elements in a
*/
void print(int a[], int size)
{
    for (int i = 0; i < size; i++)
    {
        cout << a[i] << " ";
    }
    cout << endl;
}

int main()
{
    srand(time(0));
    const int SIZE = 20;
    int values[SIZE];
    for (int i = 0; i < SIZE; i++)
    {
        values[i] = rand() % 100;
    }
    print(values, SIZE);
    selectionSort(values, SIZE);
    print(values, SIZE);
    return 0;
}
```

# Program Run

| 60 | 47 | 70 | 39 | 6 | 12 | 96 | 93 | 83 | 53 | 36 | 29 | 50 | 97 | 94 | 95 | 38 | 17 | 8 | 26 |
| 6 | 8 | 12 | 17 | 26 | 29 | 36 | 38 | 39 | 47 | 49 | 50 | 53 | 60 | 70 | 83 | 93 | 94 | 95 | 96 | 97 |

![](bbox=[0.08, 0.67, 0.22, 0.76])

+   1. What steps does the selection sort algorithm go through to sort the array 6 5 4 3 2 1?
+   2. How can you change the selection sort algorithm so that it sorts the elements in descending order (that is, with the largest element at the beginning of the array)?
+   3. Suppose we modified the selection sort algorithm to start at the end of the array, working toward the beginning. In each step, the current position is swapped with the minimum. What is the result of this modification?
+   4. Why do we need the temp variable in the swap function? What would happen if you simply assigned a[i] to a[j] and a[j] to a[i]?

**Practice It** Now you can try these exercises at the end of the chapter: R12.1, P12.1, P12.2.