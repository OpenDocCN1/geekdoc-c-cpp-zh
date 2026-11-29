equal to neither, then the code following `default:` will be executed. The cases are separated by the `break` statement, which forces the code to leave the switch statement's block of code. This code:

```
```cpp
switch(variable)
{
    case 1:
        cout << "You picked case 1. Lame.";
        break;

    case 2:
        cout << "Case two is way better.";
        break;

    default:
        cout << "WRONG!";
        break;
}
```
```

is equivalent to this code:

```
```cpp
if (variable == 1)
{
    cout << "You picked case 1. Lame.";
}
else if (variable == 2)
{
    cout << "Case two is way better.";
}
else
{
    cout << "WRONG!";
}
```
```

When there are only a few cases, `if`, `else if`, and `else` statements are often easier. However, when you get to a greater number of cases, switch statements become easier.

In switch statements, only one case's code executes, provided that each case is followed by break. Otherwise, the program continues execution until it reaches a break statement or the end of the switch block. With an `if` and `else if`, only one branch may be executed, and the condition in the `else if` is only evaluated if the condition in the `if` is false.

Here is some code that uses both switch and if statements. Compiling and running the following code results in the output in Table 10.2.