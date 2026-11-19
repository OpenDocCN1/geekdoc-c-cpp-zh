# while Loop Command

The first of the looping commands in C we will study is the while loop:

# while loop Syntax:

```
while (expression) statement;
```

# while loop Semantics:

statement will continue to execute as long as expression != 0 (true).

statement will execute 0 or more times.

For more than one statement inside the loop, use a block { } to surround the statements.

Simple while loop examples:

```
loopvar = 1;
while (loopvar < 20) loopvar++;
```

```
count = 1;
while (count < 10) {
  cout << count << endl;
  count++;
}
```

```
count = 1;
while (count <= 10)
  cout << count++ << endl;
```

```
cout << "Enter a number from 1 to 10: ";
cin >> num;
while (num < 1 || num > 10) {
  cout << "Out of range. Try again: ";
  cin >> num;
}
```