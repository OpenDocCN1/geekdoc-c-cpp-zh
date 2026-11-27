```
qstack.push(range(0, size-1));
// as long as the stack is not empty, waiting to be sorted,
// process a range in the stack.
// if the range only has one element, it and then
// put the resulting two smaller ranges onto the stack.
while (!qstack.empty())
{
    // get current range
    qRange curRange = qstack.top();
    qstack.pop();

    // get the endpoints of the current Range
    int start = curRange.start;
    int end = curRange.end;

    // start = currentRange.start;
    // end = currentRange.end;
    if (start < end)
    {
        pivot = partition(arr, start, end);
        // Store the resulting smaller ranges for later
        // processing.
        qstack.push(Range(start, pivot-1));
        qstack.push(Range(pivot + 1, end));
    }
}
```

```
// ************************************************************
// partitions rearrange the entries in the array so that
// the first value in the partition (called the pivot) is
// set to so that all values greater than or equal to the
// pivot are on the right of the pivot and all values less
// than are on the left of the pivot.
// ************************************************************
```

```
int partition(int arr[], int start, int end)
{
```