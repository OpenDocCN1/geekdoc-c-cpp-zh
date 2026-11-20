# ## 4.12.8 Runaway Loops

Loops can often lead to runaway functions. A while loop without any condition to stop it will make Unity 3D freeze. The following shows some conditions that will immediately make Unity 3D stop on the line and never finish the frame. Adding any of these will halt Unity 3D, and you'll have to kill the Unity 3D app though the Task Manager.

```
while (true)
{
}
```

```
for ( ; ; )
{
}
```

In some cases, these conditions are used by some programmers for specific reasons, but they always have some way to break out of the function. Using either return or break can stop the loop from running on forever. These keywords are referred to as Jump Statements. It's worth mentioning that the keyword return is usually used to send data to another function. If there isn't a function waiting for data, it's better to use break.

```
while (true)
{
    return;
}
```

```
for ( ; ; )
{
    break;
}
```

There is a specific behavioral difference between return and break. With return you're stopping the entire function. With break you're stopping only the block of code the break is in.

```
Debug.Log("Starting");
for ( ; ; )
{
    Debug.Log("before break");
    break;
    Debug.Log("after the break");
}
Debug.Log("Ending");
```