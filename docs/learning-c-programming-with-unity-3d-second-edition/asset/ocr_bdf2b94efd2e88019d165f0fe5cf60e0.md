And the unlikely goto:

```
{ // goto
int i = 0;
BEGIN:
if (i < 10)
{
    Debug.Log("goto:" + i);
    i++;
    goto BEGIN;
}
}
```

Each one of these loops will count from 0 to 9, and all of them operate within the `UseLoops()` function. However, if we wanted to create a self-contained function, we might want to consider a recursive function. A recursive function, or method, is any method that calls upon itself.
Recursion is often used to deal with complex sets of data. If we're not sure how many layers of data are buried within a set of parameters, we need to have a flexible system to deal with what we're given.

# 8.5.1 A Basic Example

In the Recursion_Scene the Recursion script attached to the game object of the same name has the following:

```
// begin function /*
recurse(0); /* <- start recurse */
void recurse(int i) /*
{
    if (i < 10) /* <- check i */
    {
        Debug.Log("recurse:" + i);/*
        i++; /* <- iterate i */
        recurse(i);/* -> */
    }
} /*
/*
```

# 8.5.2 Understanding Recursion

Using a recursive function can be a bit mind-bending at first. It's all too easy to set yourself up for a loop that never breaks. It's important that we understand why recursion works in order to use it more effectively. The first rule for a recursive function is to have a clear condition where the