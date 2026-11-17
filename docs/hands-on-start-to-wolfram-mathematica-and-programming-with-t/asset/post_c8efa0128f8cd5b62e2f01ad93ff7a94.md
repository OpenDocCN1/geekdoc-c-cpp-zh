
Another version of the **Part** command uses `[[` as a special symbolic notation. This allows the list extraction to be more easily differentiated than `[[ ]]`, which is especially useful in a compound expression where brackets are also being used to surround the arguments of other commands. The `[[ ]]` symbols can be entered with the escape sequence `Esc [[ Esc` for the left bracket and the escape sequence `Esc ]] Esc` for the right bracket. Here is the same command as the preceding example but with the special symbolic form of the **Part** command.

```
{1, 10, 100, 1000}[[3]]
```

```
100
```

> All three of these notations are functionally identical, so use the notation that makes the most sense to you. Most examples in this book use the `[[ ]]` form, since it is more concise than the **Part** function and allows easy distinction between different types of brackets.

The **Part** command also works with nested lists. The following command imports a list of students and test scores and then stores the result in the variable **listOfScores**.

> Remember: We suggest that user-defined variables and functions start with lowercase letters to differentiate them from Wolfram Language commands. Using this naming scheme allows for immediate distinction between a built-in Wolfram Language command and one that was defined by a user.

```
listOfScores = Import["http://www.handsontstart.com/ExampleDataScores.txt", "Data"]
```

```
{{Joe, Smith, 94}, {Jane, Smith, 85},
{Bob, Example, 82}, {Bill, Student, 83}, {Michelle, Abacus, 98}}
```

The **Part** command can now be used to extract elements from this list. When extracting the first element of **listOfScores**, a sublist containing three elements is returned.

```
listOfScores[[1]]
```

```
{Joe, Smith, 94}
```

The **Part** command has a syntactical form that uses multiple arguments to extract values from multiple levels of nesting. The following example grabs the first sublist and then extracts the third element from that sublist, which corresponds to the test score for Joe Smith.

```
listOfScores[[1, 3]]
```

94

Sometimes an entire row or column is needed rather than a specific value. In such cases, **All** can be used. To elucidate the discussion, first examine the **listOfScores** variable in tabular form.

```
TableForm[listOfScores]
```

| Joe | Smith | 94 |
|---|---|---|
| Jane | Smith | 85 |
| Bob | Example | 82 |
| Bill | Student | 83 |
| Michelle | Abacus | 98 |

**TableForm** is a display function used to visualize rows and columns of data. **TraditionalForm** is another option, which will display any list in a matrix format and will line up the rows and columns in a similar style.

While examining the data in that format, think of the two-argument syntax for **Part** as requesting the row and column from the data, but rather than requesting a single value, the **All** descriptor is used to specify all values for the row or column. For example, to extract the third row, the entries from row 3 ([[3, ...]]) and the entries from all the columns of row 3 ([[..., All]]) are needed.

```
listOfScores[[3, All]]
```

{Bob, Example, 82}

Similarly, to extract the second column, the entries from all the rows and the entries from column 2 are needed. The following statement returns only the last names of the students in the dataset.

```
listOfScores[[All, 2]]
```

{Smith, Smith, Example, Student, Abacus}

Besides extracting specific values, entire rows and entire columns, Part can also be used to extract spans or submatrices of data. Spans are specified using the ;; notation. The following command will extract the values at positions 2 through 4 of the dataset.

```
{2, 10, 100, 1000, 2000}[2 ;; 4]
```

```
{10, 100, 1000}
```

Combining spans with the other methods outlined previously provides a powerful and concise way to extract ranges of contiguous rows or columns.

## TableForm[listOfScores]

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

![](img/60910083cb2403a38f4aea323205abb9_321_0.png)

Negative numbers can be used in a Part command as well. Evaluating list[[-1]] will return the last item from list, evaluating list[[-2]] will return the second-to-last item in list and so on.

Besides extraction, the Part command can be used to overwrite values in a list. The following example overwrites the fourth entry in the original dataset with a new sublist. The output displayed from this operation is only the replacement values, not the entire list.

```
listOfScores[[4]] = {"New", "Entry", 81}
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
listOfScores[[2, 3]] = 88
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

If you have been recreating this notebook in order, you will note that listOfScores has been evaluated several times in this chapter, and different outputs are displayed corresponding to the then-current values stored in the variable. When a variable definition is changed, it does not force the previous definitions to change unless some additional commands (e.g. Dynamic) are used. However, the In and Out cell labels that number the order of evaluations for a current session can provide insight about the order in which inputs have been evaluated.

Data extraction is useful when preparing data to be used with other commands, like those used for visualization. For example, the BarChart command might be used to visualize the exam scores that are stored in the listOfScores variable.

```
BarChart[listOfScores[[All, 3]]]
```

![](img/60910083cb2403a38f4aea323205abb9_323_0.png)

What happens if you just pass the listOfScores variable, in entirety, to BarChart? Well, Mathematica is forgiving, and it will actually output a result, although maybe not the one you really want. BarChart will not plot string values, so it will create bars only for the numerical values stored in the third position—but the chart will look rather strange, with the bars spaced far apart due to the empty space where the strings are encountered in positions one (first name) and two (last name) of the list.

The Part command is particularly useful when working with imported data. Files created by another application or another person may have unexpected or inconsistent formatting that makes the data difficult to visualize or display.

For example, when a spreadsheet is imported, Mathematica automatically creates a nested list based on values from different worksheets in the spreadsheet. This means that if there was only one worksheet represented in the file, there will be an extra set of braces when the spreadsheet is imported. Note the extra set of curly braces in the following example.

```
Import["ExampleData/elements.xls"]
```

```
{{{AtomicNumber, Abbreviation, Name, AtomicWeight},
{1., H, Hydrogen, 1.00793}, {2., He, Helium, 4.00259}, {3., Li, Lithium, 6.94141},
{4., Be, Beryllium, 9.01218}, {5., B, Boron, 10.8086}, {6., C, Carbon, 12.0107},
{7., N, Nitrogen, 14.0067}, {8., O, Oxygen, 15.9961}, {9., F, Fluorine, 18.9984}}}}
```

The structure of the dataset can be verified using the **Dimensions** command. In this case, **Dimensions** verifies that the data contains only 1 worksheet with 10 rows and 4 columns of data.

```
Dimensions[Import["ExampleData/elements.xls"]]
```

```
{1, 10, 4}
```

![](img/60910083cb2403a38f4aea323205abb9_324_0.png)

If this particular spreadsheet had data on two worksheets, for example, then the output from Dimensions would be **{2, 10, 4}** to indicate that the data contains 2 worksheets, each of which has 10 rows and 4 columns of values.

The preceding example had an extra (and unnecessary) parent list enclosing the data. The **Part** command can be used to extract the first element of data from the first list, which in this case is the top-level list. Using this approach eliminates the extra braces and returns the rest of the data.

```
Import["ExampleData/elements.xls"][[1]]
```

```
{{{AtomicNumber, Abbreviation, Name, AtomicWeight},
{1., H, Hydrogen, 1.00793}, {2., He, Helium, 4.00259}, {3., Li, Lithium, 6.94141},
{4., Be, Beryllium, 9.01218}, {5., B, Boron, 10.8086}, {6., C, Carbon, 12.0107},
{7., N, Nitrogen, 14.0067}, {8., O, Oxygen, 15.9961}, {9., F, Fluorine, 18.9984}}}
