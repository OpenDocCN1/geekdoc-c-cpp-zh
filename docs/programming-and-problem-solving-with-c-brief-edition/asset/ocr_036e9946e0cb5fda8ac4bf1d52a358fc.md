you may occasionally choose to include other information. It is generally a good idea to surround in-line comments with blank lines to make them stand out. For example:

```
// Prepare file for reading
scorefile.open("scores.dat");
// Get data
scorefile >> test1 >> weight1;
scorefile >> test2 >> weight2;
scorefile >> test3 >> weight3;
// Print heading
cout << "Test Score Weight" << endl;
```

Even if comments are not used, blank lines can be inserted wherever there is a logical break in the code that you would like to emphasize.

Sidebar comments appear to the right of executable statements and are used to shed light on the purpose of the statement. Sidebar comments are often just pseudocode statements from the lowest levels of your design. If a complicated C++ statement requires some explanation, the pseudocode statement should be written to the right of the C++ statement. For example:

```
while (file1 && file2) // While neither file is empty...
{
:
}
```

In addition to the four main types of comments that we have discussed, there are some miscellaneous comments that we should mention. After the main function, we recommend using a row of asterisks (or dashes or equal signs or ...) in a comment before and after each function to help it to stand out. For example:

```
//**********************************************************************
void PrintSecondHeading()
{
:
}
//**********************************************************************
```

In this text, we use C++'s alternative comment form

```
/* Some comment */
```

to document the flow of information for each parameter of a function:

```
void GetData( /* out */ int age, // Patient's age
/* out */ int weight ) // Patient's weight
{
:
}
```