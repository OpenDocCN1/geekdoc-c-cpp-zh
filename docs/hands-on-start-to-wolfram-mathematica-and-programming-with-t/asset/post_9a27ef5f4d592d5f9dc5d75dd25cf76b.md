
The semicolon can be used to suppress output even when a single expression is given. For example, a cell might contain a variable assignment, like a = 5. Putting a semicolon at the end of that assignment prevents Mathematica from printing an output cell with the value 5, which might be viewed as redundant.

## Creating Lists of Values for Representing Data

Lists are central constructs in the Wolfram Language. Many commands operate on lists directly or create output in the form of a list. Lists are used for simple operations, like creating tables of values, and complex operations, like reading in multidimensional structured data files so that further operations and analysis can be performed.

Since lists will be used for many examples in this text, a brief description of the Table command is necessary, since it is one of the most useful commands for creating lists. Table defines a pattern to create a list of values and is far more efficient than having to type each value manually. For example, a simple list containing the square of the first 10 integers can be manually entered by enclosing the values in a pair of curly braces.

```
{1^2, 2^2, 3^2, 4^2, 5^2, 6^2, 7^2, 8^2, 9^2, 10^2}
```

```
{1, 4, 9, 16, 25, 36, 49, 64, 81, 100}
```

It is much more efficient, however, to let Mathematica do the work by instructing Table to create a list of values. This is done by giving Table a pattern and an index to iterate over the pattern. Since this example concerns creating a list of squares of the first 10 integers, that is the pattern given to Table, and then some specifications for the index are given. In this case, the index, i, starts at 1 and ends at 10.

```
Table[i^2, {i, 1, 10}]
```

```
{1, 4, 9, 16, 25, 36, 49, 64, 81, 100}
```

Table has several different forms. For example, a step size can be passed as a fourth element in the second argument to further control the iteration. Giving a step size of 1 will produce an output identical to that of the preceding example.

```
Table[i^2, {i, 1, 10, 1}]
```

```
{1, 4, 9, 16, 25, 36, 49, 64, 81, 100}
```

However, using a different step size will produce a different list of values. Here, a step size of 2 is used to generate only squares of odd integers.

```
Table[i^2, {i, 1, 10, 2}]
```

```
{1, 9, 25, 49, 81}
```

Similarly, there is a form for Table where only a single value for the iterator is given. In this form, Mathematica assumes that the value is a maximum and that the iteration runs from 1 to the maximum in steps of 1. The following form of the Table command will print a list of the squares of the first 10 integers.

```
Table[i^2, {i, 10}]
```

```
{1, 4, 9, 16, 25, 36, 49, 64, 81, 100}
```

Table even has a form where it just prints n copies of an expression. You can see this in action if you evaluate something like Table[π, 100], which will create a list of 100 instances of π.

These multiple syntactical forms are mentioned simply to familiarize readers with the Table command should they encounter a use of the command outside of this text. Since this book is intended for beginning users of Mathematica, however, the most specific syntax for Table, where iterators are given a starting value, an ending value and a step size, will generally be used for any examples.

It is important to note that Table can also create multidimensional lists by using a list as the pattern instead of a single element as the pattern. For example, to create a list of pairs of the form (x, x^2), where x goes from 1 to 10 in steps of 1, the following syntax is used.

```
Table[{i, i^2}, {i, 1, 10, 1}]
```

```
{{1, 1}, {2, 4}, {3, 9}, {4, 16}, {5, 25}, {6, 36}, {7, 49}, {8, 64}, {9, 81}, {10, 100}}
```

While the examples of lists so far have concentrated on storing numeric values, a list can hold any combination of elements: expressions, formulas and even graphics. Along the same lines, variables can also hold different types of information: numbers, symbols, graphics and lists, just to name a few.

## Mixing Text with Calculations

Although it is useful to intersperse text cells among input and output cells, sometimes it can be useful to work with text directly by incorporating it into commands. For example, when creating a program that alters the value of a variable, it may be useful to output statements that reference what the current value of the variable is at different points in the calculation. In order to accomplish this task, a basic understanding of strings is required.

Blocks of text used in calculations are called strings, which is a useful term to differentiate between text cells and text-related calculations. Mathematica has a variety of ways to manipulate strings as needed. Strings are denoted by placing their content between sets of quotation marks. An input cell can have strings that act just like any other Mathematica expression, and it is common to see strings used as settings for things like function options.

Strings are used within input cells to delineate between textual elements and expressions that should be evaluated, like mathematical operations. Without quotation marks, Mathematica will treat the textual elements as symbols to be evaluated. The following example shows this behavior.

```
π squared is N[π^2]
```

```
31.0063 is squared
```

Mathematica treats the words "is" and "squared" as symbols with unknown values. Since π is a known symbol, Mathematica can compute with it, and so it computes the result of multiplying π by squared by is by N[π^2], which returns the result of 31.00627668 is squared.

One command that operates on strings is StringJoin, which takes multiple strings and joins them together to create a single string as output.

```
StringJoin["The first part ", "and the second part."]
```

```
The first part and the second part.
```

Mathematica can also take an expression and turn it into a string with the command ToString. This approach is useful when a variable holds a numeric or symbolic value but needs to be converted to a string for the purposes of creating a label. For example, ToString is used to create a string that holds the value of N[π^2].

```
ToString[N[π^2]]
```

```
9.8696
```

The result looks like a number, but the **FullForm** command can be used to verify that it is, in fact, a string.

```
FullForm[%]
```

```
"9.8696"
```

The quotation marks enclosing the number indicate that it is a string.

The results of **ToString** can be combined with **StringJoin** to create an expression that references the value of a variable. This can be especially useful when creating labels that automatically update as the value of the variable changes, and it is discussed in Chapter 7: Creating Interactive Models with a Single Command.

```
StringJoin["π squared is: ", ToString[N[π^2]]]
```

```
π squared is: 9.8696
```

**StringJoin** also has a shorthand form, `<>`, which can be used when joining strings inline.

```
"π squared is: " <> ToString[N[π^2]]
```

```
π squared is: 9.8696
```

## Working with Units

The symbolic structure of the Wolfram Language provides an easy way to work with units, and Mathematica has access to a rich set of data to understand units and work with them seamlessly within both calculations and visualizations.

Some users start out by using symbols to denote units, such as the use of `m` and `s` in the following calculation.

```
10 m   5 s
-------
   s   
50 m
```

Mathematica automatically performs a simplification for the values of `s` and `1/s` and returns a result of `50 m`. This may seem useful at first glance, but the `m` in this case does not mean anything. Luckily, Mathematica provides a units framework for those who want to seriously work with units for computation and conversion.

Units can be discovered by using free-form input. In such cases, it is useful to use the inline version of free-form input, which is invoked through the Ctrl+= key combination when in an input cell. Once invoked, a free-form input pod will appear. Text can be typed into this pod, and then the arrow keys can be pressed or the pointer clicked to move the cursor outside the pod. Once the cursor is moved, the results from the free-form input cell will appear, and in the case of units, this means printing both the quantity and the unit inside the pod. The following screen shots show typing an expression in an inline free-form input cell and the result that is displayed after Mathematica reconciles the free-form expression into an actual quantity and unit.

![](img/60910083cb2403a38f4aea323205abb9_86_0.png)

Once a quantity is unitized, it can be used in calculations. When units of like measure are used for calculations, Mathematica will automatically resolve the results into a common unit.

![](img/60910083cb2403a38f4aea323205abb9_86_1.png)

> If you try to perform a calculation with unlike units, you will get an error message that the units are incompatible.

Units also have a formal specification, which uses the **Quantity** command. For those who would prefer to work with the Wolfram Language directly instead of using free-form input as a starting point, that is easily done. **Quantity** is used to associate a unit with a particular magnitude. For example, to create a quantity of 2 feet, use the following command.

```
Quantity[2, "Feet"]
```

```
2 ft
