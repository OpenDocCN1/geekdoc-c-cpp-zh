![](bbox=[0.26, 0.09, 0.74, 0.59])

The final result is an ArrayList of each game object in the scene. If we skip the cast checking of whether Object o is a GameObject, then we get an invalid cast error. This happens only when we try to copy the alList to the GameObject array. We can do the following in the iteration to populate the alist without any problems.

```
//iterate through all objects
foreach(Object o in AllObjects)
{
    alist.Add(o);
}
```