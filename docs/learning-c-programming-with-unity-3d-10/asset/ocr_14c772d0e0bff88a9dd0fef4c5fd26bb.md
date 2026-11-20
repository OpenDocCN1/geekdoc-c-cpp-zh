Iterate through all of the game objects in a similar way to how we instantiated them. Because this code is sharing a function with x and y, where we converted the float to an int, we need to make new versions of x and y for this function; therefore, we'll use _x and _y to create a new variable for the for loops. With this, we set them all to white. After resetting all of the puzzle pieces to white, we move to the next function that sets them to red. The completed Update () function looks like the following:

```
void Update () {
    Vector3 mPosition =
    Camera.main.ScreenToWorldPoint(Input.mousePosition);
    int x = (int) (mPosition.x + 0.5f);
    int y = (int) (mPosition.y + 0.5f);
    for (int _x = 0; _x < Width; _x++)
    {
        for (int _y = 0; _y < Height; _y++)
        {
            GameObject go = Grid[x, _y];
            go.renderer.material.SetColor("_Color*", Color.white);
        }
    }
    if (x >= 0 && y >= 0 && x < Width && y < Height)
    {
        GameObject go = Grid[x,y];
        go.renderer.material.SetColor("_Color*", Color.red);
    }
}
```

We're not so interested in what our scene looks like in the middle of the Update () function, just how the scene looks like at the end. None of the intermediate steps appears in the scene, until the Update () function has finished. This means we can do all sorts of unintuitive actions during the course of the Update () function, so long as the final result looks like what we need.

![](bbox=[0.21, 0.55, 0.79, 0.87])

Now, we have a very simple way to detect and pick which puzzle piece is selected in a grid of objects using a 2D array and a Vector3. Of course, the strategy used here may not fit all situations. In addition, applying various offsets for changing the spacing between each object might be useful to make