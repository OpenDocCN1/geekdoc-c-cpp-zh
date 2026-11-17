Besides extracting specific values, entire rows and entire columns, Part can also be used to extract spans or submatrices of data. Spans are specified using the ;; notation. The following command will extract the values at positions 2 through 4 of the dataset.

```
{2, 10, 100, 1000, 2000}[2 ;; 4]
```

```
{10, 100, 1000}
```

Combining spans with the other methods outlined previously provides a powerful and concise way to extract ranges of contiguous rows or columns.

# TableForm[listOfScores]

| Joe | Smith | 94 |
|---|---|---|
| Jane | Smith | 85 |
| Bob | Example | 82 |
| Bill | Student | 83 |
| Michelle | Abacus | 98 |

The following extracts only the first and second columns of the dataset, resulting in just the first and last names with the score excluded.

```
listOfScores[[All, 1 ;; 2]]
```

```
{{Joe, Smith}, {Jane, Smith}, {Bob, Example}, {Bill, Student}, {Michelle, Abacus}}
```

**Part** also allows noncontiguous positions to be specified as a list of values. For example, this command will extract the first and third columns of the dataset.

```
listOfScores[[All, {1, 3}]]
```

```
{{Joe, 94}, {Jane, 85}, {Bob, 82}, {Bill, 83}, {Michelle, 98}}
```

![](bbox=[0.109, 0.75, 0.152, 0.79])

Negative numbers can be used in a Part command as well. Evaluating list[[-1]] will return the last item from list, evaluating list[[-2]] will return the second-to-last item in list and so on.