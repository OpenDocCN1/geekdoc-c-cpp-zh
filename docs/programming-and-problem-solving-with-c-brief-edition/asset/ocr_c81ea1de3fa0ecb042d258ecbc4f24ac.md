# ## 7.2 The Do-While Statement

The Do-While Statement is a looping control structure in which the loop condition is tested at the end (bottom) of the loop. This format guarantees that the loop body executes at least once. Here is the syntax template for the Do-While:

```
DoWhileStatement

do
Statement
while ( Expression );
```

As usual in C++, Statement is either a single statement or a block. Also, note that the Do-While ends with a semicolon.

The statement

```
do
{
Statement1;
Statement2;
:
StatementN;
} while (Expression);
```

means “Execute the statements between do and while as long as Expression still has the value true at the end of the loop.”

Let’s compare a While loop and a Do-While loop that do the same task: They find the first period in a file of data. Assume that there is at least one period in the file.

# ### While Solution

```
datafile >> inputChar;
while (inputChar != '.')
datafile >> inputChar;
```

# ### Do-While Solution

```
do
dataFile >> inputChar;
while (inputChar != '.');
```

The While solution requires a priming read so that inputChar has a value before the loop is entered. This isn’t required for the Do-While solution because the input statement within the loop executes before the loop condition is evaluated.

Let’s look at another example. Suppose a program needs to read a person’s age interactively. The program requires that the age be positive. The following loops ensure that the input value is positive before the program proceeds any further.

# ### While Solution

```
cout << "Enter your age: ";
cin >> age;
while (age <= 0)
```