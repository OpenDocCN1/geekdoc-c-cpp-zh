```
SecondFunction();
break;
}
}
void FirstFunction()
{
    Debug.Log("first case");
}
void SecondFunction()
{
    Debug.Log("second case");
}
```

Using a function in each case is a simple way to keep things tidy, though it's not always clear what's going on. Anyone reading the code will be forced to jump back and forth between the switch and the different functions. However, this does mean that you might be able to make more switch cases within each function in the switch statement.

```
void Update ()
{
    int a = 0;
    switch (a)
    {
        case 0:
            FirstFunction(a);
            break;
        case 1:
            SecondFunction();
            break;
    }
}
```

```
void FirstFunction(int i)
{
    switch (i)
    {
        case 0:
            Debug.Log("first case");
            break;
    }
}
void SecondFunction()
{
    Debug.Log("second case");
}
```

The parameter in the switch statement is now in the body of the switch statement. This also means that the parameter can be manipulated before it's used in the case.

```
void Update () {
    int a = 0;
    switch (a)
    {
        case 0:
            a = 1;
            FirstFunction(a);
            break;
        case 1:
            SecondFunction();
```