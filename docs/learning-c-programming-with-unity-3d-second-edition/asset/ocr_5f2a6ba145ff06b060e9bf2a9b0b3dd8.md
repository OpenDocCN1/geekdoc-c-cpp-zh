# 6.11.5 Foreach versus For

The foreach loop is often our goto loop for iterating through any number of objects.

```
foreach (string s in names)
{
    Debug.Log(s);
}
```

The parameters for the foreach also introduce the keyword in that tells the foreach iterator what array to look into. The first parameter before the in keyword indicates what we're expecting to find inside of the array. Therefore, for this use of the foreach iterator, we get the output in the following page.

![](bbox=[0.223, 0.322, 0.783, 0.572])

As expected, we get a list of the names found in the array we added. As we add in new functions and variables, it's important to test them out one at a time. This helps make sure that you're headed in the right direction one step at a time. Now we can switch out the print function for the clever function we wrote now.

```
foreach (string s in names)
{
    CreateANamedObject(PrimitiveType.Cube, s, new Vector3(0, 1, 0));
}
```

The foreach loop in some respects operates in the same way as a while loop.

```
float y = 1.0f;
foreach (string s in names)
{
    CreateANamedObject(PrimitiveType.Cube, s, new Vector3(0, y, 0));
    y += 1.0f;
}
```

It's simple to add in a variable outside of the loop that can be incremented within the loop.