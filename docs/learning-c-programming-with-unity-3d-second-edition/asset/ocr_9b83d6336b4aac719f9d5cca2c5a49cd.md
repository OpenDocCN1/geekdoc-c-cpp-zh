Now, we have an object and a populated array list. This allows us to search the array list for the object.

```
if (arraylist.Contains(specificObject))
{
    Debug.Log("SpecificObject:");
    Debug.Log(specificObject);
    Debug.Log("is in arraylist at index ");
    Debug.Log(arraylist.IndexOf(specificObject));
}
```

We can use two different array list functions. The first is Contains() and the second is IndexOf(). The Contains() function searches through the array list and returns true if it finds the object and false if the object isn't in the list. The IndexOf() function returns the index where the SpecificObject is found. Therefore, if the array list has the specificObject at index 5, the Debug.Log above returns 5.

# 5.11.3 Remove

The object that the script is a component of is found by this.gameObject, or simply, gameObject. Therefore, we may remove the object doing the searching from the list with the Remove() function. The statement that effects this behavior would look like the following:

```
if (arraylist.Contains(specificObject))
{
    arraylist.Remove(specificObject);
    //now update the list in the inspector panel
    gameObjects = new GameObject[arraylist.Count];
    arrayList.CopyTo(gameObjects);
}
```

This statement reduces the size of the array list and takes out the Main Camera, which has the array list's component attached. With the camera removed, the copied array now has only cubes in it.

![](bbox=[0.26, 0.61, 0.73, 0.88])

If the goal is to filter the scene for specific objects, then the array list serves as a great net to fill with the types of data you need. If you don't know ahead of time how many objects you are going to find,