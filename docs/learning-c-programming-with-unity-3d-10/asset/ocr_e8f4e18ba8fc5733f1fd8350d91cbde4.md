Three changes are required; the first is Projection, which we’ll change from Perspective to Orthographic. This will mean that lines will not converge to a point in space. orthographic projection means that the line where the mouse appears over the game will be parallel with what the camera is looking at. We’ll also want to resize the camera to match the grid. Setting this to 4 and repositioning the camera to 2.5, 2.5, and 10 allows us to see the grid of puzzle pieces.

```
void Update ()
{
    Vector3 mPosition =
    Camera.main.ScreenToWorldPoint(Input.mousePosition);
    Debug.DrawLine(Vector3.zero, mPosition);
}
```

In the Update () function on the Grid2D.cs class, we can use the following statement to convert mousePosition on the screen into a point in space near the puzzle pieces. To help visualize this scenario, we’ll draw a line from the origin of the scene to the mouse point with Debug.DrawLine(). Here, the grid started off with the For loop int x = 0; and the inner loop started with int y = 0; where the x and y values were also used to assign the position of the puzzle pieces.

The first puzzle piece is at position 0, 0, 0, so the Debug.DrawLine starts at the same position. We should have a line being drawn from the origin to the end of the cursor.

![](bbox=[0.23, 0.41, 0.77, 0.7])

Now, we need to do a bit of thinking. To pick one of the puzzle pieces, we have a Vector3 to indicate the position of the mouse cursor; the position correlates roughly to the x and y position of each puzzle piece. The Grid[x,y] index is an integer value, so we should convert the Vector3.x into an int and do the same for the y value as well.

We can add the following two lines to the Update () function after getting the mouse position.

```
int x = (int) (mPosition.x + 0.5f);
int y = (int) (mPosition.y + 0.5f);
```

This will do two things. First, it takes the mPosition and adds 0.5f to the value coming in. When casting from a float to an int, we lose any values past the decimal point. Therefore, float 1.9 becomes int 1. The desired behavior would be to round the value up to the next whole number if we’re close to it. Therefore, adding 0.5f to the float value will ensure that we will get a better approximation to an expected integer value.