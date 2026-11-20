Vector3 for each position. Once the new Vector3 position has been created and assigned, we can tell the GameObject go where it should be in the world. This is done with the statement that follows: go.transform.position = position;

Once the GameObject has been created and positioned, we can assign it to the GameObject[,] array with Grid[x, y] = go;, where we use x and y to pick which index in the 2D array the GameObject is to be assigned to. Once this is done, we can use the Grid[x, y] to get a reference to the puzzle piece.

# 5.10.3 Camera and Screen Setup

To pick a puzzle piece with the mouse, we're going to need to modify the camera's settings.

![](bbox=[0.29, 0.29, 0.71, 0.75])

Three changes are required; the first is Projection, which we'll change from Perspective to Orthographic. This will mean that lines will not converge to a point in space. Orthographic projection means that the line where the mouse appears over the game will be parallel with what the camera is looking at. We'll also want to resize the camera to match the game.

```
Camera.main.orthographic = true;
Camera.main.orthographicSize = Width/2;
Camera.main.farClipPlane = 20;
```