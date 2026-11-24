# Integers and Strings

By default, consecutive integer and string values are output with no spaces between them. If the variables `i`, `j`, and `k` contain the values 15, 2, and 6, respectively, the statement `cout << "Results: " << i << " " << j << " " << k;` outputs the following stream of characters:

# Results: 1526

Without spacing between the numbers, this output is difficult to interpret.

To separate the output values, you could print a single blank (as a `char` constant) between the numbers: `cout << "Results: " << i << ' ' << j << ' ' << k;` This statement produces the following output:

# Results: 15 2 6

If you want even more spacing between items, you can use literal strings containing blanks, as we discussed in Chapter 2: `cout << "Results: " << i << " " << j << " " << k;`

The resulting output is shown here:

Results: 15 2 6

Another way to control the horizontal spacing of the output is to use manipulators. For some time now, we have been using the `endl` manipulator to terminate an output line. In C++, a manipulator is a rather curious thing that behaves like a function but travels in the disguise of a data object. Like a function, a manipulator causes some action to occur. But like a data object, a manipulator can appear in the midst of a series of insertion operations:

```
cout << someInt << endl << someFloat;
```

Manipulators are used only in input and output statements.

Here's a revised syntax template for the output statement, showing that not only arithmetic and string expressions but also manipulators are allowed:

# OutputStatement

```
cout << ExpressionOrManipulator << ExpressionOrManipulator ...;
```