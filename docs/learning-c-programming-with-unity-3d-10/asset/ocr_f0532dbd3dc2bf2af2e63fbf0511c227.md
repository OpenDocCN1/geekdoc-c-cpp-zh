Therefore, we do get the first line of the Start () function as well as the line before the return executed. However, the two lines following return are not reached. This behavior changes if we replace return with break.

```
void Start ()
{
    Debug.Log("at the start");
    for (;;)
    {
        Debug.Log("before the return");
        break; /*not return!*/
        Debug.Log("after the return");
    }
    Debug.Log("at the bottom");
}
```

We get only one warning of unreachable code, but we do get a third line printed to the Console window.

at the start
UnityEngine.Debug.Log(Object)
Loops:Start () (at Assets/Loops.cs:8)
before the return
UnityEngine.Debug.Log(Object)
Loops:Start () (at Assets/Loops.cs:10)
at the bottom
UnityEngine.Debug.Log(Object)
Loops:Start () (at Assets/Loops.cs:14)

Therefore, we do get the line after the for loop, but we don't get the rest of the contents from the for loop after the break statement. We'll go into more detail on the specifics of how these functions are used later on, which provides a very short example for break; For instance, we can use the following code to see how a while(true) can be stopped with a specific instruction.

```
void Update ()
{
    int counter = 0;
    while (true)
    {
        counter++;
        if (counter > 10)
        {
            break;
        }
    }
}
```

The counter builds up while we're trapped in the while loop. Once the counter is above 10, we break out of the while loop with the break keyword.

# 4.12.9 Breakpoints: A First Look

To have a better understanding on what we're seeing here, we're going to use a very important feature of MonoDevelop. With the code we just entered in the previous Update () function, we have a while(true) and a counter++ incrementing away inside of it.