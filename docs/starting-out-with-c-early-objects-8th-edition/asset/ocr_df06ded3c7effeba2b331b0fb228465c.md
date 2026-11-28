# Program 3-4 (continued)

```
Program Output with Example Input Shown in Bold
Enter an integer, a double, and a character: 4 5.7 b[Enter]
whole: 4
fractional: 5.7
letter: b
```

As you can see in the example output, and in Figure 3-1, the values are stored in the order entered in their respective variables.

# Figure 3-1

![](bbox=[0.17, 0.335, 0.82, 0.44])

But what if the user had entered the values in the wrong order, as shown in the following sample run?

```
Program 3-4 Output with Different Example Input Shown in Bold
Enter an integer, a double, and a character: 5.7 4 b[Enter]
whole: 5
fractional: 0.7
letter: 4
```

Because the data was not entered in the specified order, there is a complete mix-up of what value is stored for each variable. Figure 3-2 illustrates what happens.

# Figure 3-2

![](bbox=[0.17, 0.72, 0.82, 0.835])

The cin statement on line 13 reads 5 for int variable whole, .7 for double variable fractional, and 4 for char variable letter. The character b is left in the input buffer. For a program to function correctly it is important that the user enter data values in the order the program expects to receive them, and not enter a floating-point number when an integer is expected.