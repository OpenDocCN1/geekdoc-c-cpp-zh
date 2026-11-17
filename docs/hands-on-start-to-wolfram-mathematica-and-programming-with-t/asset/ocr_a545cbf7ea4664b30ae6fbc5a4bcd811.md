Besides extraction, the Part command can be used to overwrite values in a list. The following example overwrites the fourth entry in the original dataset with a new sublist. The output displayed from this operation is only the replacement values, not the entire list.

```
listOfScores[4] = {"New", "Entry", 81}
```

```
{New, Entry, 81}
```

Evaluating the listOfScores variable will show all the values currently stored in the variable, including the values that were just updated.

```
listOfScores
```

```
{{Joe, Smith, 94}, {Jane, Smith, 85},
{Bob, Example, 82}, {New, Entry, 81}, {Michelle, Abacus, 98}}
```

The ordering of a list depends on how the list was first defined. Sorting a list will be covered in detail later in this chapter.

In a nested list, single values can be overwritten through proper specification down to the element in question. Since the listOfScores variable is two dimensional, the following will change the value in the second row and third column. In this specific example, the entry for Jane Smith is being changed from a score of 85 to a score of 88.

```
listOfScores[2, 3] = 88
```

```
88
```

Evaluating the list shows the updated score for Jane Smith.

```
listOfScores
```

```
{{Joe, Smith, 94}, {Jane, Smith, 88},
{Bob, Example, 82}, {New, Entry, 81}, {Michelle, Abacus, 98}}
```