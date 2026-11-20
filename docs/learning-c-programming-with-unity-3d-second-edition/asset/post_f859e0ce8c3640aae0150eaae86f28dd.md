
Vector3 for each position. Once the new Vector3 position has been created and assigned, we can tell the GameObject go where it should be in the world. This is done with the statement that follows: go.transform.position = position;

Once the GameObject has been created and positioned, we can assign it to the GameObject[,] array with Grid[x, y] = go;, where we use x and y to pick which index in the 2D array the GameObject is to be assigned to. Once this is done, we can use the Grid[x, y] to get a reference to the puzzle piece.

## 5.10.3 Camera and Screen Setup

To pick a puzzle piece with the mouse, we're going to need to modify the camera's settings.

![](img/c2d973d966e3bd0374c67db0671bafd0_275_0.png)

Three changes are required; the first is Projection, which we'll change from Perspective to Orthographic. This will mean that lines will not converge to a point in space. Orthographic projection means that the line where the mouse appears over the game will be parallel with what the camera is looking at. We'll also want to resize the camera to match the game.

```
Camera.main.orthographic = true;
Camera.main.orthographicSize = Width/2;
Camera.main.farClipPlane = 20;
```

Then the position of the camera is set to match the center of the puzzle grid. We use half the width for x and half the height for y. Then a half a unit is taken off of each to position the camera to look at the middle of a puzzle piece rather than the top right corner of a grid square.

```csharp
float xPos = (Width * 0.5f) - 0.5f;
float yPos = (Height * 0.5f) - 0.5f;
Camera.main.transform.position = new Vector3(xPos, yPos, -5);
```

To catch the mouse pointer position in the world a collider of some kind needs to be added to the grid as well. This will allow us to find where the mouse is hovering over when the game is playing.

```csharp
GameObject collider = GameObject.CreatePrimitive(PrimitiveType.Plane);
collider.transform.localScale = new Vector3(Width * 0.1f, 1, Height * 0.1f);
collider.transform.eulerAngles = new Vector3(-90, 0, 0);
collider.transform.position = new Vector3(xPos, yPos, 0);
```

The Plane primitive is 10 units wide and 10 units deep. To modify it to match our grid size we use Width and Height multiplied by 0.1f to change its size. Then it's rotated up to match the grid orientation and then we move its center to match the center of the grid reusing xPos and yPos.

In the Update() function on the Grid2D.cs class, we can use the same ray cast to the mouse position we did in the Sample Game.

```csharp
Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
RaycastHit hit;
if (Physics.Raycast(ray, out hit))
{
    mousePosition = hit.point;
}
```

This gives us an x and y coordinate that will roughly match up to a puzzle piece. To get a better match, we'll need to convert the position from a float value into an int value, but we'll need to remember that values are rounded to 0 even if the value is above 0.5.

```csharp
public int xGrid;
public int yGrid;
void PickPuzzlePiece(Vector3 position)
{
    int x = (int)(position.x + 0.5f);
    int y = (int)(position.y + 0.5f);
    if (x >= 0 && x < Width)
    {
        xGrid = x;
    }
    if (y >= 0 && y < Height)
    {
        yGrid = y;
    }
}
```

With a rough evaluation we can check that the x and y are within the bounds of the width and height values used to build the grid. To store the values an xGrid and yGrid are created to help us visualize what the values are being set to.

![](img/c2d973d966e3bd0374c67db0671bafd0_277_0.png)

With the float value of x and y converted to an int that corresponds to a grid value, we can change the color of the puzzle piece in the grid based on where the mouse is positioned.

```
GameObject go = Grid[xGrid, yGrid];
Renderer renderer = go.GetComponent(typeof(Renderer)) as Renderer;
renderer.material.color = Color.red;
```

GameObject go = Grid[x, y]; works, but only when the cursor is over a puzzle piece. When the cursor is over a puzzle piece, we turn its material color to red. When the cursor is no longer over a puzzle piece, we get a bunch of warnings informing us we're selecting an index that is out of range.

## 5.10.4 Checking Range

```
IndexOutOfRangeException: Array index is out of range.
Grid2D.Update () (at Assets/Grid2D.cs:27)
```

This is true when the cursor is at -4,7; there is no assigned object to the Grid[-4,7]; we've only assigned from 0 to 6 on the x and 0 to 6 on the y. These errors should be resolved before we move on. This can be done with an if statement or two.

```
if (x >= 0)
{
    if (x < Width)
    {
        if (y >= 0)
        {
            if (y < Height)
            {
                GameObject gameobject = Grid[x, y];
            }
        }
    }
}
```

This code checks first that x is at least 0, and then does the same for y. After that, we check that x is less than the width we chose initially, and do the same for y. However, this is a messy bit of code. It works but we can clean this up. There's nothing happening if only x <= 0; none of the if statements require any special actions to occur. They all contribute to the same assignment and color change statements at the end. That's how we know they can be reduced to one if statement.

The reduced statement looks like the following:

```csharp
if (x >= 0 && x < Width && y >= 0 && y < Height)
{
    xGrid = x;
    yGrid = y;
}
```

However, with so many && in a single statement, the clarity of the values being checked and assigned should be separated.

```csharp
if (x >= 0 && x < Width)
{
    xGrid = x;
}

if (y >= 0 && y < Height)
{
    yGrid = y;
}
```

Much better. Therefore, this code works to highlight every game object we touch, but the objects remain colored red. The puzzle piece should return to white when the mouse is no longer hovering over them; How would we do that? The logic isn't so simple. We could pick every other object and set it to white, but that's impractical. Strangely, the solution is to set all of the objects to white, and then color the current object red.

```csharp
// set all of the game objects to white
for (int w = 0; w < Width; w++)
{
    for (int h = 0; h < Height; h++)
    {
        GameObject go = Grid[w, h];
        Renderer renderer = go.GetComponent(typeof(Renderer)) as Renderer;
        renderer.material.color = Color.white;
    }
}
```

Iterate through all of the game objects in a similar way to how we instantiated them. Because this code is sharing a function with x and y, where we converted the float to an int, we need to make new versions of x and y for this function; therefore, we'll use _x and _y to create a new variable for the for loops. With this, we set them all to white. After resetting all of the puzzle pieces to white, we move to the next function that sets them to red.

We're not so interested in what our scene looks like in the middle of the Update() function, just how the scene looks like at the end. None of the intermediate steps appears in the scene, until the Update() function has finished. This means we can do all sorts of unintuitive actions during the course of the Update() function, so long as the final result looks like what we need.

```
//set the one that the mouse is near to red
GameObject go = Grid[xGrid, yGrid];
Renderer renderer = go.GetComponent(typeof(Renderer)) as Renderer;
renderer.material.color = Color.red;
```

Now, we have a very simple way to detect and pick which puzzle piece is selected in a grid of objects using a 2D array and a Vector3. Of course, the strategy used here may not fit all situations. In addition, applying various offsets for changing the spacing between each object might be useful to make differently proportioned grids. Later on, you will want to add in additional systems to check for color to determine matches, but that will have to wait for Section 5.11.4.

![](img/c2d973d966e3bd0374c67db0671bafd0_279_0.png)

With the code moved into its own function, our Update() loop is easier to read. We're very specific about what is required to update the picked piece. We just need to remember to rename mousePosition to a position inside of the new function. We can also extend the new function to return the piece that has been picked. By breaking apart a long string of code into smaller, more simplified functions, we're able to gain more flexibility and allow for changes more easily.

## 5.10.5 What We've Learned

Back in the MultidimensionalArrays script arrays can be a bit of a pain to work with, but after some practice, the logic becomes more intuitive. Puzzle games that use a grid of colored objects to match up often use a 2D array to check for patterns.
