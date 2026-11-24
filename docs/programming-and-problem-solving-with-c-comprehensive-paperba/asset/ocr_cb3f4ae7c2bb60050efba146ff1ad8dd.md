![](bbox=[0.16, 0.11, 0.73, 0.32])

FIGURE 16.6 Ordering a List Using the Quicksort Algorithm

```
```
Quicksort (in: first, last)

IF there is more than one item in data[first]..data[last]
    Select splitVal
    Split the data so that
        data[first]..data[splitPoint - 1] <= splitVal
        data[splitPoint] = splitVal
        data[splitPoint + 1]..data[last] > splitVal
    Quicksort the left half
    Quicksort the right half
```
```

How do we select splitVal? One simple solution is to use whatever value is in data[first] as the splitting value. Let's look at an example using data[first] as splitVal.

| 9 | 20 | 6 | 10 | 14 | 8 | 60 | 11 |
|---|---|---|---|---|---|---|---|
| [first] | | | | | | | [last] |

After the call to Split, all of the items less than or equal to splitVal are on the left side of the data and all of those items greater than splitVal are on the right side of the data.

| smaller data | | | | larger data | | | |
|---|---|---|---|---|---|---|---|
| 9 | 8 | 6 | 10 | 14 | 20 | 60 | 11 |
| [first] | | | | | | | [last] |