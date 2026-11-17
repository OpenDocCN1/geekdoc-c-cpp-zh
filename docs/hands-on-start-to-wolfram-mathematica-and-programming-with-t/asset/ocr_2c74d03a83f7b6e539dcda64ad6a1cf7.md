```
sortFun[x_] := StringLength[x[[1]]]
cleanedNewScores
sortFun[cleanedNewScores[[1]]]
```

```
{{Joe, Smith, 94}, {Jane, Smith, 88}, {Bob, Example, 82},
{New, Entry, 81}, {Michelle, Abacus, 98}, {Michael, Morrison, 95},
{Kelvin, Mischo, 96}, {Cliff, Hastings, 99}, {Jill, New, 90}}
```

Remember, multiple statements can be placed in a single input cell, either separated by semicolons or each on its own line. When such an input cell is evaluated, an output cell will be created for each command unless the semicolon is used to suppress the output.

When using sortFun with SortBy, each of the elements is evaluated with this function, and the numeric results—which correspond to the quantity of characters in the first element of each sublist—are used to sort the list. The following example shows how using this function with SortBy sorts the list in order from the shortest first name to the longest first name.

```
sortFun[x_] := StringLength[x[[1]]]
cleanedNewScores;
SortBy[cleanedNewScores, sortFun]
```

```
{{Bob, Example, 82}, {Joe, Smith, 94}, {New, Entry, 81},
{Jane, Smith, 88}, {Jill, New, 90}, {Cliff, Hastings, 99},
{Kelvin, Mischo, 96}, {Michael, Morrison, 95}, {Michelle, Abacus, 98}}
```

Since there are multiple first names with the same length—like Bob and Joe— SortBy does an additional task of sorting based on the first letter of each string and returns the result in alphabetical order.