This statement does not call on the Recurse() function again, so the recursion stops here. The reason recursion repeats itself is that the function calls on itself at some point. Once the function stops calling itself, the recursion terminates. To make this more clear, we can write a simple recursion function like the following:

```
void CountDownRecursion (int i)
{
    Debug.Log(i);
    If (i > 0)
    {
        i--;
        CountDownRecursion(i);
    }
}
```

Here we can see that int i is decremented just before recurring. Once i is no longer greater than 0, the function doesn't call on itself. Once the function stops calling on itself, the function ends and we've reached the end of the recursive loop.

# 8.6.3 In Practice

When Dealing with a set of data with many child components, we might have to use for loops within for loops to get through all of the data. If there's another tier of data underneath that, then we might pass over it without even knowing. To get started, building a simple blob of game objects will be our first goal. This way we'll have something to sort through.

```
//Use this for initialization
void Start ()
{
    int id = 0;
    GameObject g = new GameObject("A_" + id);
    for (int i = 0; i < 3; i ++)
    {
        id++;
        GameObject b = new GameObject("B_" + id.ToString());
        b.transform.parent = g.transform;
        for (int j = 0; j < 5; j++)
        {
            id++;
            GameObject c = new GameObject("C_" + id.ToString());
            c.transform.parent = b.transform;
            for (int k = 0; k < 2; k++)
            {
                id++;
                GameObject d = new GameObject("D_" + id.ToString());
                d.transform.parent = c.transform;
            }
        }
    }
}
```

The above code will produce a pretty interesting hierarchy of game objects in the scene. Some of the game objects were left collapsed. The above code is just a few different nested for loops creating and naming each game object as it's added to the scene. Once in the scene they're parented in such way that they create the nested game object you see in the following hierarchy: