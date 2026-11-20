```
if (Condition-1)
{
Statement-1;
Statement-2;
.........
Statement-n;       The First Block
}
else
if (Condtion-2)
{
Statement-1;
Statement-2;
.........
Statement-n;      The Second Block
}
else
if (Condition-n)
{
Statement-1;
Statement-2;
.........
Statement-n;      The first n^th Block
}
else
{
Statement-1;
Statement-2;
.........
Statement-n;      The second n^th Block
}
```

In case of nested if-else statement the compiler first checks the condition-1. If condition-1 is true then executes the first block of statements and ignores the remaining conditions. If condition-1 is false then compiler checks the condition-2. If Condition-2 is true then compiler executes the second block of statements and ignores