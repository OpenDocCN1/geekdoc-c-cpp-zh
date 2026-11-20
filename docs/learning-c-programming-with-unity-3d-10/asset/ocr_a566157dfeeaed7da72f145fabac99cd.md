Notice how the array is assigned. There are two sets of curly braces, a pair of curly braces in a set of curly braces. We group three items into two subgroups, and assign them to the 2D array. The notation {{}, {}} is used to assign a 2 by 3 array with 6 GameObjects.
Next, we'll add a function to sift through the 2D array.

```
void InspectArray(GameObject[] gos)
{
    int columns = gos.GetLength(0);
    Debug.Log("Columns: " + columns);
    int rows = gos.GetLength(1);
    Debug.Log("Rows: " + rows);
    for (int c = 0; c < columns; c++)
    {
        for (int r = 0; r < rows; r++)
        {
            Debug.Log(gos [c, r].name);
        }
    }
}
```

With this code, we'll get an idea of what types of loops will work best with a 2D array. First off, we have a function with one argument. The function InspectArray(GameObject[] gos) takes in a 2D array of any size. Therefore, a GameObject[37,41] would fit just as well as the GameObject[2, 3] that we're using for this tutorial.

We're then using gos.GetLength(0); to assign our columns count. The GetLength() array function takes a look at the dimensions of the array. At index 0 in [2, 3], we have 2, which is assigned to columns. Next, we use GetLength(1); to get the number of rows in the 2D array.

Using two for loops, one inside of the other, we're able to iterate through each one of the objects in the 2D array in a more orderly manner. Without a system like this, we're in a more difficult situation, not knowing where in the array we are.

```
void Start ()
{
    GameObject a = new GameObject ("A");
    GameObject b = new GameObject ("B");
    GameObject c = new GameObject ("C");
    GameObject d = new GameObject ("D");
    GameObject e = new GameObject ("E");
    GameObject f = new GameObject ("F");
    GameObject[,] twoDimension =
    new GameObject[2, 3]{{a, b, c}, {d, e, f}};
    InspectArray(twoDimension);
}
```