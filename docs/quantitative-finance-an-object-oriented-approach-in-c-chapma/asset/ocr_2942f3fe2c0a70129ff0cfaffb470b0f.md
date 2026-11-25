+   Thursday
+   Friday
+   Saturday
+   Invalid input

Loops may be implemented using either for, while or do/while. The syntax of a for loop is

```
for (initialisation; continuation condition; step expression)
{
    program statement;
    ...
}
```

The initialisation expression is executed prior to entry into the loop. The program statements in the body of the loop (delimited by the brackets { }) are repeatedly executed as long as the continuation condition evaluates to true. The step expression is evaluated at the end of each iteration of the loop. Thus

```
for (i=1; i<=10; i++) cout << i << endl;   (1.3)
```

prints all integers from 1 to 10. Note that if the body of the loop consists of only one statement, the brackets { } are not required. Initialisation, continuation condition and/or step expression may be omitted and a break statement is an alternative way of terminating the loop. Thus

```
i = 1; // replaces initialisation
for (;;) {
    cout << i << endl;
    i = i + 1; // replaces step expression
    if (i>10) break; // replaces continuation condition
}
```

achieves the same outcome as (1.3), though in a somewhat less elegant manner.

The syntax for a while loop is

```
while (continuation condition) {
    program statement;
    ...
}
```

where the program statements in the body of the loop are repeatedly executed as long as the continuation condition evaluates to true. The equivalent statements to (1.3) using a while loop are

```
i = 1;
while (i<=10) cout << i++ << endl;
```

Alternatively, one can have the continuation condition evaluated at the end of the loop using do/while, i.e.

```
do {
    program statement;
    ...
} while (continuation condition)
```