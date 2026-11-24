break statement, that immediately transfers control to the point right after the end of the loop.

Obviously, since we don't ALWAYS want to be broken out of a loop, it's nearly always the case that a break statement appears inside of an if statement inside of a loop.

# Alternate Loop Design Using Break

Some C programmers don't like checking the loop condition in the beginning of the loop. Instead, they set up each of their loops as follows:

```
while (1) {
```

```
}
```

and use the break statement to get out of the loop whenever they want to. Similar to this:

```
while (1) {
    stmt1;
    ...
    if (<exit condition1>)
        break;
    stmt2;
    ...
    if (<exit condition2>)
        break;
    stmt3;
    ...
}
```

# Flow Chart Representation

As an example, consider the following segment of code and its flow chart representation:

```
while (<bool expr1>) {
    stmt1;
    if (<bool expr2>)
        break;
    ,
}
stmt2;
stmt3;
```