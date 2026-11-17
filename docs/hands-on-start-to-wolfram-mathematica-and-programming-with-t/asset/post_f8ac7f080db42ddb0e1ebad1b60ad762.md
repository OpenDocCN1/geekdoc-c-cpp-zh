
Since the extra level of nesting was removed from the list, using **Dimensions** shows that the dataset is now two dimensional, with 10 rows and 4 columns.

```
Dimensions[Import["ExampleData/elements.xls"][[1]]]
```

```
{10, 4}
```

An optional argument can be passed to the **Import** command when importing a spreadsheet to specify data from a particular worksheet. Using this argument eliminates the situation with the extra braces and the subsequent need to postprocess the imported data. The following example specifies that only the first element of the file—which in this case is the one and only worksheet in the file—should be imported as raw data.

```
Import["ExampleData/elements.xls", {"Data", 1}]
```

```
{{AtomicNumber, Abbreviation, Name, AtomicWeight},
{1., H, Hydrogen, 1.00793}, {2., He, Helium, 4.00259}, {3., Li, Lithium, 6.94141},
{4., Be, Beryllium, 9.01218}, {5., B, Boron, 10.8086}, {6., C, Carbon, 12.0107},
{7., N, Nitrogen, 14.0067}, {8., O, Oxygen, 15.9994}, {9., F, Fluorine, 18.9984}}
```

There are other options besides "Data" for the second option of **Import**; instead of importing as raw data, files can be imported as images, graphics and plain text.

Using **Dimensions** shows that the dataset that was imported with this new approach is two dimensional, with 10 sublists of 4 elements each. (This is equivalent to picturing the dataset as a spreadsheet with 10 rows and four columns.)

```
Dimensions[Import["ExampleData/elements.xls", {"Data", 1}]]
```

```
{10, 4}
```

Specifying this second argument in the **Import** statement returns the same result as postprocessing imported data by using the **Part** command. An advantage to specifying a subset of the data—like the first and only worksheet of a spreadsheet—when using the **Import** command is that there is no need to manipulate the data afterward, so you can start using the results immediately. Both methods will work, so it is left for you to choose the one you like.

## Changing the Structure of Lists

Lists can be constructed manually through typing or copying and pasting. The following example takes the dataset of student test scores that was stored as listOfScores and adds a new sublist to create a larger list. The result is stored as newScores.

```
newScores =
{{listOfScores, {{"Michael", "Morrison", 95}, {"Kelvin", "Mischo", 96},
{"Cliff", "Hastings", 99}}},
{{Joe, Smith, 94}, {Jane, Smith, 88},
{Bob, Example, 82}, {New, Entry, 81}, {Michelle, Abacus, 98}},
{{"Michael", "Morrison", 95}, {"Kelvin", "Mischo", 96}, {"Cliff", "Hastings", 99}}}
```

Now consider the problem of extracting the last names from newScores. Since this list is separated into two different sublists, the previous method of using Part to extract all the second elements of the list does not work.

```
newScores[[All, 2]]
{{Jane, Smith, 88}, {Kelvin, Mischo, 96}}
```

You may be wondering why this does not work. When this approach was done previously using listOfScores, the list was two-dimensional; there was a single parent list, comprised of sublists, and each sublist was of the form {firstName, lastName, examScore}. Evaluating listOfScores[[All, 2]] extracted all the second elements from the list, which grabbed all the last names. Since newScores has three dimensions, though, evaluating newScores[[All, 2]] extracts the second element of each of the sublists; the second element of each sublist is, in turn, another sublist, namely {{Jane, Smith, 88}} for the first sublist and {{Kelvin, Mischo, 96}} for the second sublist.

The **Part** command can be used on lists of any dimension, so it could help in this situation. For example, **Part** could be used to extract the value at position {1,1,2} of **newScores**; this will extract the first sublist, then the first element of that sublist (which is also a sublist: {Joe, Smith, 94}) and then the second element of that sublist (**Smith**).

```
newScores[[1, 1, 2]]
```

Smith

Similarly, **Part** could be used to extract the value at position {2,1,2} of **newScores**.

```
newScores[[2, 1, 2]]
```

Morrison

With that in mind, the following example is a manual and verbose way to extract all the last names from **newScores**.

```
{newScores[[1, 1, 2]], newScores[[1, 2, 2]], newScores[[1, 3, 2]], newScores[[1, 4, 2]], newScores[[1, 5, 2]], newScores[[2, 1, 2]], newScores[[2, 2, 2]], newScores[[2, 3, 2]]}
```

{Smith, Smith, Example, Entry, Abacus, Morrison, Mischo, Hastings}

Now, imagine the list of data were hundreds or thousands of elements long. It would be much more appealing to let Mathematica do the work instead. Luckily, there are many Wolfram Language commands to manipulate the structure of lists.

The **Flatten** command eliminates nested lists to create a single, one-dimensional list with the elements in the same order as they were in the original list. The following examples show the current value of **newScores** along with the result of using **Flatten** on this variable.

newScores

```
{{{Joe, Smith, 94}, {Jane, Smith, 88},
{Bob, Example, 82}, {New, Entry, 81}, {Michelle, Abacus, 98},
{{Michael, Morrison, 95}, {Kelvin, Mischo, 96}, {Cliff, Hastings, 99}}}}
```

### Flatten[newScores]

```
{Joe, Smith, 94, Jane, Smith, 88, Bob, Example, 82, New, Entry, 81, Michelle, Abacus, 98, Michael, Morrison, 95, Kelvin, Mischo, 96, Cliff, Hastings, 99}
```

To go the opposite direction and create a two-dimensional list from a one-dimensional list, **Partition** is used to create sublists of a specified length. The following example takes a list of 10 elements and puts them in sublists of length 2.

```
Partition[{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}, 2]
{{1, 2}, {3, 4}, {5, 6}, {7, 8}, {9, 10}}
```

> The length specification given to **Partition** does not necessarily need to be exactly divisible by the length of the list being partitioned. If a length is used that results in a remainder, then the last few values of the data will be orphaned. For example, when specifying a length of 3 in the preceding example, the value 10 is discarded and the sublists {{1, 2, 3},{4, 5, 6},{7, 8, 9}} are returned as output.

Using **Partition** with **Flatten** is one approach to clean up two similarly structured datasets that have been messily combined. First, **Flatten** is used to create a single list, and then **Partition** is used to create sublists of the appropriate length. Since each of the sublists has three elements—first name, last name and exam score—then 3 becomes the second argument for **Partition**. The result is stored in a new variable, **cleanedNewScores**.

```
cleanedNewScores = Partition[Flatten[newScores], 3]
{{Joe, Smith, 94}, {Jane, Smith, 88},
{Bob, Example, 82}, {New, Entry, 81}, {Michelle, Abacus, 98},
{Michael, Morrison, 95}, {Kelvin, Mischo, 96}, {Cliff, Hastings, 99}}
```

```
Partition[Flatten[listOfScores[[All, 1 ;; 2]]], 5]
{{Joe, Smith, Jane, Smith, Bob}, {Example, New, Entry, Michelle, Abacus}}
```

Now that there is a single list, it is easy to extract all the last names (which are in position 2) by using Part.

```
cleanedNewScores[[All, 2]]
```

```
{Smith, Smith, Example, Entry, Abacus, Morrison, Mischo, Hastings}
```

In addition to commands related to extraction and restructuring, a variety of commands are available to delete parts of lists. In this particular case, the Drop function can be used to delete the first two elements from the list.

```
Drop[cleanedNewScores, 2]
```

```
{{Bob, Example, 82}, {New, Entry, 81}, {Michelle, Abacus, 98},
{Michael, Morrison, 95}, {Kelvin, Mischo, 96}, {Cliff, Hastings, 99}}
```

Drop can accept a second argument to drop columns. In this form, the row argument must also be specified, but None can be used to specify that only columns are to be dropped. The following drops none of the rows but does drop the first column. The result is a list of last names and exam scores.

```
Drop[cleanedNewScores, None, 1]
```

```
{{Smith, 94}, {Smith, 88}, {Example, 82}, {Entry, 81},
{Abacus, 98}, {Morrison, 95}, {Mischo, 96}, {Hastings, 99}}
```

Depending on the dataset, it is sometimes easier to specify what should be extracted instead of specifying what should be dropped from a list. The following takes the list of student grades and returns only the second and third columns, which correspond to the last names and grades.

```
cleanedNewScores[[All, {2, 3}]]
```

```
{{Smith, 94}, {Smith, 88}, {Example, 82}, {Entry, 81},
{Abacus, 98}, {Morrison, 95}, {Mischo, 96}, {Hastings, 99}}
```

New elements can be added to lists with commands like Append and Prepend. These commands create new lists with the data appended or prepended, respectively, but do not overwrite existing symbols.
