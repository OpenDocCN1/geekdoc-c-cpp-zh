```
Program 12-12 (continued)

Program Output with Example Input Shown in Bold
Enter a file name: hownow.txt [Enter]
File conversion done.

Contents of hownow.txt
how now brown cow.
How Now?

Resulting Contents of out.txt
HOW NOW BROWN COW.
HOW NOW?
```

# 12.7 Binary Files

CONCEPT: Binary files contain data that is not necessarily stored as ASCII text.

All the files you've been working with so far have been text files. That means the data stored in the files has been formatted as ASCII text. Even a number, when stored in a file with the << operator, is converted to text. For example, consider the following program segment:

```
ofstream file("num.dat");
short x = 1297;
file << x;
```

The last statement writes the contents of x to the file. When the number is written, however, it is stored as the characters '1', '2', '9', and '7'. This is illustrated in Figure 12-6.

# Figure 12-6

![](bbox=[0.39, 0.64, 0.61, 0.725])

The number 1297 isn't stored in memory (in the variable x) in the fashion depicted in the figure above, however. It is formatted as a binary number, occupying two bytes on a typical PC. Figure 12-7 shows how the number is represented in memory, using binary or hexadecimal.

# Figure 12-7

![](bbox=[0.36, 0.85, 0.54, 0.955])