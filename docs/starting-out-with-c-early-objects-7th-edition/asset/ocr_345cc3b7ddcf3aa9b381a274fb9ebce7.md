```
count << "the file " << filename << " cannot be "
<< "opened." ;
exit(1);
}
// Read the file and count the number of items in the
// file. Take care not to overrun the ARRAY.
size = 0;
while (inputFile >> array[size])
size++;
if (size == MAX)
{
cout << "Too many items in array.\n";
exit(1);
}
// Who the quicksort array.
cout << "The original array is: " << endl;
outputArray(array, size);
// Perform the sort and output the result.
qsort(array, size);
cout << "The sorted array is: " << endl;
outputArray(array, size);
outputArray(ARRAY, size);
return 0;
}
///////////////////////////////////////////////////////////////
// qsort performs a nonrecursive quicksort //
// on the array a[] of the given size. //
///////////////////////////////////////////////////////////////
void qsort(int a[], int size)
{
// qsort doesn't sort .1% slices
// qsort holds segments of the array that have not
// yet been sorted.
stack<int> qStack;
int pivot, start, end;
```