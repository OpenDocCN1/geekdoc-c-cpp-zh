```
if (test4 < average)
    cout << test4 << " is less than the average test score." << endl;
return 0;
}
```

Sample Run: In this sample run, the user input is shaded.

```
Enter five test scores: 85 62 94 56 71
The average test score = 73.60
62 is less than the average test score.
56 is less than the average test score.
71 is less than the average test score.
```

This program works fine. However, if you need to read and process 100 test scores, you would have to declare 100 variables and write many cin, cout, and if statements. Thus, for large amounts of data, this type of program is not efficient.

Note the following in the previous program:

+   1. Five values must be declared because test scores less than the average test scores need to be printed.
+   2. All test scores are of the same data type, int.
+   3. The way in which these variables are declared indicates that the variables to store these numbers all have the same name—except the last character, which is a number.
+   4. All the if statements are similar, except the name of the variables to store the test scores.

Now, (1) tells you that you have to declare five variables. Next, (3) and (4) tell you that it would be convenient if you could somehow put the last character, which is a number, into a counter variable and use one for loop to count from 0 to 4 for reading and another for loop to process the if statements. Finally, because all variables are of the same type, you should be able to specify how many variables must be declared—and their data type—with a simpler statement than a brute force set of variable declarations.

The data structure that lets you do all of these things in C++ is called an array.

# Arrays

An array is a collection of a fixed number of components (also called elements) all of the same data type and in contiguous (that is, adjacent) memory space. A one-dimensional array is an array in which the components are arranged in a list form. This section discusses only one-dimensional arrays. Arrays of two dimensions or more are discussed later in this chapter.

The general form for declaring a one-dimensional array is:

```
dataType arrayName[intExp];
```