spaces, on the screen to print the value in. In our example, the number 23 will be displayed in a field of five spaces.

To further clarify how this works, look at the following statements:

```
value = 23
print("%5d" % value) or print("%5d" % (value))
```

This will produce the following output:

```
( 23)
```

Because the number did not use the entire field we filled the entire three positions with blank spaces. Because the number appears on the right side of the field with blank spaces "padding" it in front, it is said to be right-justified.

Program 3-15 shows how the numbers in Program 3-14 can be printed in columns that line up perfectly by using setw. In addition, because we used a setw(6), and the largest number has four digits, the numbers will be separated without having to print a string constant containing blanks between the numbers.

Program 3-15