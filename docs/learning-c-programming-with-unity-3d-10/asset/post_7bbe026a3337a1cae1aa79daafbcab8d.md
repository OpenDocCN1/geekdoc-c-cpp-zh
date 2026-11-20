
These int values can now be used to pick the PuzzlePiece with Grid[x,y]. This can be done with the following code.

```
GameObject go = Grid[x,y];
go.renderer.material.SetColor("_Color", Color.red);
```

The statement GameObject go = Grid[x,y]; works, but only when the cursor is over a puzzle piece. When the cursor is over a puzzle piece, we turn its material color to red. When the cursor is no longer over a puzzle piece, we get a bunch of warnings informing us we're selecting an index that is out of range.

## 5.11.3 Checking Range

```
IndexOutOfRangeException: Array index is out of range.
Grid2D.Update () (at Assets/Grid2D.cs:27)
```

This is true when the cursor is at -4, 7; there is no assigned object to the Grid[-4,7]; we've only assigned from 0 to 6 on the x and 0 to 6 on the y. These errors should be resolved before we move on. This can be done with an if statement or two.

```
if (x > 0) {
    if (y > 0) {
        if (x < Width) {
            if (y < Height) {
                GameObject go = Grid[x,y];
                go.renderer.material.SetColor("_Color", Color.red);
            }
        }
    }
}
```

This code checks first that x is at least 0, and then does the same for y. After that, we check that x is less than the width we chose initially, and do the same for y. However, this is a messy bit of code. It works just fine but we can clean this up. There's nothing happening if only x <= 0; none of the if statements require any special action to occur. They all contribute to the same assignment and color change statements at the end. That's how we know they can be reduced to one if statement.

```
if (x > 0 && y > 0 && x < Width && y < Height) {
    GameObject go = Grid[x,y];
    go.renderer.material.SetColor("_Color", Color.red);
}
```

Much better. Therefore, this code works to highlight every game object we touch, but the objects remain colored red. The puzzle piece should return to white when the mouse is no longer hovering over them; how would we do that? The logic isn't simple. We could pick every other object and set it to white, but that's impractical. Strangely, the solution is to set all of the objects to white, and then color the current object red.

```
for(int _X = 0; _X < Width; _X++) {
    for(int _Y = 0; _Y < Height; _Y++) {
        GameObject go = Grid[_X, _Y];
        go.renderer.material.SetColor("_Color", Color.white);
    }
}
```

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
            go.renderer.material.SetColor("_Color", Color.white);
        }
    }
    if (x >= 0 && y >= 0 && x < Width && y < Height)
    {
        GameObject go = Grid[x,y];
        go.renderer.material.SetColor("_Color", Color.red);
    }
}
```

We're not so interested in what our scene looks like in the middle of the Update () function, just how the scene looks like at the end. None of the intermediate steps appears in the scene, until the Update () function has finished. This means we can do all sorts of unintuitive actions during the course of the Update () function, so long as the final result looks like what we need.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_264_0.png)

Now, we have a very simple way to detect and pick which puzzle piece is selected in a grid of objects using a 2D array and a Vector3. Of course, the strategy used here may not fit all situations. In addition, applying various offsets for changing the spacing between each object might be useful to make differently proportioned grids. Later on, you will want to add in additional systems to check for color to determine matches, but that will have to wait for Section 5.11.4.

To finish off this exercise, we'll want to move the code we wrote into a function, which would keep the Update () function tidy, keeping a regularly updated function as simple looking as possible. This approach to coding also allows a function to be called from outside of the Update () function.

```
//Update is called once per frame
void Update ()
{
    Vector3 mPosition =
    Camera.main.ScreenToWorldPoint(Input.mousePosition);
    UpdatePickedPiece(mPosition);
}

void UpdatePickedPiece(Vector3 position)
{
    int x = (int)(position.x + 0.5f);
    int y = (int)(position.y + 0.5f);
    for(int __x = 0; __x < Width; __x++)
    {
        for(int __y = 0; __y < Height; __y++)
        {
            GameObject go = Grid[__x, __y];
            go.renderer.material.SetColor("_Color", Color.white);
        }
    }
    if(x > 0 && y > 0 && x < Width && y < Height)
    {
        GameObject go = Grid[x,y];
        go.renderer.material.SetColor("_Color", Color.red);
    }
}
```

With the code moved into its own function, our Update () loop is made a bit more easy to read. We're very specific about what is required to update the picked piece. We just need to remember to rename mPosition to a position inside of the new function. We can also extend the new function to return the piece that has been picked. By breaking apart a long string of code into smaller, more simplified functions, we're able to gain more flexibility and allow for changes more easily later on.

## 5.11.4 What We've Learned

Multi dimensional arrays can be a bit of a pain to work with, but after some practice, the logic becomes more clear. Puzzle games that use a grid of colored objects to match up often use a 2D array to check for patterns.

We could expand the concept to more than two dimensions as well. Using the previously defined GameObjects, we could make a 3D array that looks like the following:

```
GameObject[,] threeDimension = new GameObject[4, 3, 2]
{
    {{a,b}, {c,d}, {e,f}},
    {{a,b}, {c,d}, {e,f}},
    {{a,b}, {c,d}, {e,f}},
    {{a,b}, {c,d}, {e,f}}
};
```

Something like this is easier to produce using code to fill in each value, but it's important to be able to visualize what a [4,3,2] array actually looks like. Though a bit impractical, these sorts of data structures are important to computing, in general. Outside of video game development, multi dimensional arrays become more important to data analysis.

Large database systems often have internal functions that accelerate sorting through arrays of data in more logical ways. Of course, if you're thinking about building a complex RPG, then multi dimensional arrays might play a role in how your character's items and stats are related to one another.

## 5.12 Array List

Fixed-sized arrays are great. When you create an array with 10 indices, adding an 11th score or more will be cause for some rethinking. You'd have to go back and fix your code to include another index. This would be very inefficient, to say the least. This is where an array list comes in handy. An ArrayList is initialized a bit differently from a more common fixed-sized array.

```
ArrayList alist = new ArrayList();
```

An ArrayList is a C# class that has special functions for building lists that allow for changes in the number of values stored. An ArrayList is not set to a specific size. Rather than having to pick an index to put a value into, we merely use the ArrayList function Add(); to increase the number of objects in the ArrayList. In addition, an array has a type associated with it.

An array like int[] numbers can store only a bunch of ints. An ArrayList can store any variety of object types. Another feature which we'll find out later is that an array, not an ArrayList, can have multiple dimensions, for instance, int[,] grid = new int[8,8];, which creates an 8 by 8 array. An ArrayList cannot be used like this.

The drawback with an ArrayList is the fact that we're not able to populate the list ahead of time. With the fixed-sized array, we've been getting to know thus far that we're able to assign each index a value ahead of time; for instance, consider the following:

```
public int[] numbers = new int[]{ 1, 3, 5, 7, 11, 13, 17};
```

We know that this statement will appear in the Inspector panel with seven numbers in a nice UI rollout. An array list doesn't allow for this behavior, as it needs to be created and then populated after its creation. The reason why Unity 3D allows us to assign values to objects in a scene is the scene file. The scene itself has had special data or metadata added to the scene. The scene now has specific bindings created to tie the data you've created to the class attached to an object.

To simulate this in a more common Windows app, you'd have to create a secondary file that stores specific settings. When the app is started, the settings need to be read in and then assigned to the classes as they are instantiated into the scene. Unity 3D has done much of the specific bindings for you, which allows your game to have scenes with arranged objects and unique settings for each object.

```
int i = 3;
alist.Add(i);
```

The identifier inherits the ArrayList member methods. The Add method is used to append a value to the end of the ArrayList object. The alist from the above code fragment is now an ArrayList with one item. With this, we're able to use the alist object.

```
print(alist[0]);
```

This statement will send 3 to the Console panel, as you might expect. In practice, the ArrayList type is often used to collect an unknown number of objects into something more manageable. Once we've gathered the objects we're looking for, it's easier to deal with the multitude of objects. Therefore, if there are between 0 and 100 zombies in a room, we can have different behaviors based on the number of zombies found. If we want to convert the ArrayList into a regular array, we'd need to do some copying from the ArrayList to the array.

In addition to allowing for any number of objects, we can also consume any variety of types in the array.
