Then the position of the camera is set to match the center of the puzzle grid. We use half the width for x and half the height for y. Then a half a unit is taken off of each to position the camera to look at the middle of a puzzle piece rather than the top right corner of a grid square.

```
```csharp
float xPos = (Width * 0.5f) - 0.5f;
float yPos = (Height * 0.5f) - 0.5f;
Camera.main.transform.position = new Vector3(xPos, yPos, -5);
```
```

To catch the mouse pointer position in the world a collider of some kind needs to be added to the grid as well. This will allow us to find where the mouse is hovering over when the game is playing.

```
```csharp
GameObject collider = GameObject.CreatePrimitive(PrimitiveType.Plane);
collider.transform.localScale = new Vector3(Width * 0.1f, 1, Height * 0.1f);
collider.transform.eulerAngles = new Vector3(-90, 0, 0);
collider.transform.position = new Vector3(xPos, yPos, 0);
```
```

The Plane primitive is 10 units wide and 10 units deep. To modify it to match our grid size we use Width and Height multiplied by 0.1f to change its size. Then it's rotated up to match the grid orientation and then we move its center to match the center of the grid resuing xPos and yPos.

In the Update() function on the Grid2Dcs class, we can use the same ray cast to the mouse position we did in the Sample Game.

```
```csharp
Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
RaycastHit hit;
if (Physics.Raycast(ray, out hit))
{
    mousePosition = hit.point;
}
```
```

This gives us an x and y coordinate that will roughly match up to a puzzle piece. To get a better match, we'll need to convert the position from a float value into an int value, but we'll need to remember that values are rounded to 0 even if the value is above 0.5.

```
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
```