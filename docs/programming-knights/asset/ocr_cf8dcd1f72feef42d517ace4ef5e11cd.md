the code was doing. Many beginning programmers, due to laziness or other factors, get into the habit of creating short variable names not connected to the function of the variable. For small programs these programmers don't run into much difficulty, but in larger programs, it's very difficult to track down mistakes if the function of a variable isn't immediately apparent.

# Two Program Examples

Using the set of statements above, we can create a stand alone program by typing the following in a separate window and saving it as a python program:

```
```
# Arup Guha
# 6/1/2012
# Python Program to calculate the area of a square.

side = 5
area = side*side
print("The area of a square with side",side,"is",area)
```
```

Executing this program leads to the following output:

The area of a square with side 5 is 25

# Comments

Large pieces of code are difficult for others to read. To aid others, programmers typically put some comments in their code. A comment is piece of a program that is ignored by the interpreter, but can been seen by anyone reading the code. It gives the reader some basic information. A header comment is included at the top of each different program. It identifies the author(s) of the file, the date the file was created/edited as well as the program's purpose. To denote a comment in python, just use the pound symbol (#). All text following the pound symbol on a line is treated as a comment by the interpreter. Although it's not shown above, a comment can start in the middle of a line.

```
```
area = side*side # Setting the area.
```
```

However, it's customary just to comment on a line by itself in most instances as follows:

```
```
# Setting the area.
area = side*side
```
```

Now let's look at a second program that calculates the total cost of an item with tax:

```
```
# Arup Guha
# 6/1/2012
# Python Program to calculate the cost of an item with tax.
```
```