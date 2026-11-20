```
<< Area(Yard);

cout << endl
     << "The area of the pool is "
     << Area(Pool)
     << endl;

return 0;
}
```

```
// Function to calculate the area of a rectangle
long Area(const RECTANGLE& aRect)
{
    return (aRect.Right - aRect.Left)*(aRect.Bottom - aRect.Top);
}
```

```
// Function to Move a Rectangle
void MoveRect(RECTANGLE& aRect, int x, int y)
{
    int length(aRect.Right - aRect.Left);   // Get length of rectangle
    int width(aRect.Bottom - aRect.Top);    // Get width of rectangle

    aRect.Left = x;                         // Set top-left point
    aRect.Top = y;                          // to new position
    aRect.Right = x + length;               // Get bottom-right point as
    aRect.Bottom = y + width;               // increment from new position

    return;
}
```

The output from this example is:

Coordinates of Hut2 are 10,90 and 35,110
The area of the yard is 12000
The area of the pool is 1600

# How It Works

Note that the struct definition appears at global scope in this example. You'll be able to see it in the Class View tab for the project. Putting the definition of the struct at global scope allows you to declare a variable of type RECTANGLE anywhere in the .cpp file. In a program with a more significant amount of code, such definitions would normally be stored in a .h file and then added to each .cpp file where necessary by using a #include directive.

You have defined two functions to process RECTANGLE objects. The function Area() calculates the area of the RECTANGLE object that you pass as a reference argument as the product of the length and the width, where the length is the difference between the horizontal positions of the defining points, and the width is the difference between the vertical positions of the defining points. The parameter is const because the function does not change the argument that is passed to it. By passing a reference, the code runs a little faster because the argument is not copied. The MoveRect() function modifies the defining points of a RECTANGLE object to position it at the coordinates x, y, which are passed as arguments.