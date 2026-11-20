First of all, we'd get a couple of warnings informing us of some unreachable code. However, that doesn't keep us from testing out the results printed on the Console panel.

![](bbox=[0.25, 0.14, 0.75, 0.24])

We do get the first line of the just before the `for()` loop function as well as the line before the `break` command. However, the line following `break` is not reached. This behavior changes if we replace `break` with `return`.

```
Debug.Log("Starting");
for ( ; ; )
{
    Debug.Log("before break");
    //break;
    return;
    Debug.Log("after the break");
}
Debug.Log("Ending");
```

We get only one warning of unreachable code, but we do get a third line printed to the Console window.

![](bbox=[0.29, 0.55, 0.71, 0.63])

We do not to see "Ending" printed to the Console. We'll go into more detail on the specifics of how these functions are used later, which provides a very short example for break: For instance, we can use the following code to see how a `while (true)` can be stopped with a specific instruction.

```
int counter = 0;
while (true)
{
    counter++;
    if (counter > 10)
    {
        Debug.Log("Break!");
        break;
    }
}
```