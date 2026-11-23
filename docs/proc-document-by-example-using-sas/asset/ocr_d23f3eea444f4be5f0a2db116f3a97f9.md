# REPLAY Statement Syntax

Here is the syntax of the REPLAY statement:

```
REPLAY pathname1 [(where-expression)],
pathname2(where-expression) ,
pathname3(where-expression) , ...
/ options
```

The REPLAY statement has the following options:

```
DEST=destination | (destination1 destination2 ...destination)
LEVELS=N|ALL
[ACTIVEFOOTN | ACTFOOTN ]
[ACTIVETITLE | ACTITLE];
```

Each option is discussed in turn.