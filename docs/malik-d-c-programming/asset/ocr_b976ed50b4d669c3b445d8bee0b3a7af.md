The preceding program works as follows. The statements in Lines 1 to 6 declare the variables used in the program. The statement in Line 7 prompts the user to enter the radius of the sphere, and the statement in Line 8 stores the radius in the variable sphereRadius. The statement in Line 10 uses the function pow to compute and store the volume of the sphere in the variable sphereVolume. The statement in Line 11 outputs the volume. The statement in Line 12 prompts the user to enter the coordinates of two points in the X-Y plane, and the statement in Line 13 stores the coordinates in the variables point1X, point1Y, point2X, and point2Y, respectively. The statement in Line 15 uses the functions sqrt and pow to determine the distance between the points. The statement in Line 16 outputs the distance between the points. The statement in Line 17 stores the string "Programming with C++" in str. The statement in Line 18 uses the string function length to determine and output the length of str. Note how the function length is used. Later in this chapter we will explain the meaning of expressions such as str.length(1).

Because I/O is fundamental to any programming language and because writing instructions to perform a specific I/O operation is not a job for everyone, every programming language provides a set of useful functions to perform specific I/O operations. In the remainder of this chapter, you will learn how to use some of these functions in a program. As a programmer, you must pay close attention to how these functions are used so that you can get the most out of them. The first function you will learn about here is the function get.

# cin and the get Function

As you have seen, the extraction operator skips all leading whitespace characters when scanning for the next input value. Consider the variable declarations:

```
char ch1, ch2;
int num;
```

and the input:

A 25

Now consider the following statement:

```
cin >> ch1 >> ch2 >> num;
```

When the computer executes this statement, 'A' is stored in ch1, the blank is skipped by the extraction operator >>, the character '2' is stored in ch2, and 5 is stored in num. However, what if you intended to store 'A' in ch1, the blank in ch2, and 25 in num? It is clear that you cannot use the extraction operator >> to input this data.

As stated earlier, sometimes you need to process the entire input, including whitespace characters, such as blanks and the newline character. For example, suppose you want to