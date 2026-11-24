7.1.5 In converting an If-Then-Else-If multiway branching structure to a Switch statement, which part of the Switch corresponds to the final Else branch? (pp. 304–307)

# # 7.2 The Do-While Statement

The Do-While statement is a looping control structure in which the loop condition is tested at the end (bottom) of the loop. This format guarantees that the loop body executes at least once. Here is the syntax template for the Do- While: DoWhileStatement

```
```
do
Statement
while ( Expression );
```
```

As usual in C++, Statement is either a single statement or a block. Also, note that the Do-While ends with a semicolon.

The statement

```
```
do
{
Statement1;
Statement2;
:
StatementN;
} while ( Expression );
```
```

means “Execute the statements between **do** and **while** as long as Expression still has the value **true** at the end of the loop.”

Let’s compare a While loop and a Do-While loop that do the same task: They find the first period in a file of data. Assume that there is at least one period in the file.

```
```
While Solution
dataFile >> inputChar;
while (inputChar != '.')
dataFile >> inputChar;

Do-While Solution
do
dataFile >> inputChar;
while (inputChar != '.');
```
```