The TappedRoutedEventArgs parameter in this method provides useful information about the position of the mouse. In particular, the GetPosition method returns a Point structure that contains x- and y-coordinates of the mouse. The code that you’ve added creates a new Square object. It then checks to verify that this object implements the IDraw interface. (This is good practice and helps to ensure that your code will not fail at runtime if you attempt to reference an object through an interface that it does not implement.) Next, it creates a reference to the object by using this interface. Remember that when you explicitly implement an interface, the methods defined by the interface are available only by creating a reference to that interface. (The SetLocation and Draw methods are private to the Square class and are available only through the IDraw interface.) The code then sets the location of the Square shape to the position of the user’s finger or mouse. Note that the x- and y-coordinates in the Point structure are actually double values, so this code casts them to ints. Finally, the code calls the Draw method to display the Square object.

+   7. At the end of the drawingCanvas_Tapped method, add the following code shown in bold:

```
private void drawingCanvas_Tapped(object sender, TappedRoutedEventArgs e)
{
    ...
    if (mySquare is IColor)
    {
        IColor colorSquare = mySquare;
        colorSquare.SetColor(Colors.BlueViolet);
    }
}
```

This code tests the Square class to verify that it implements the IColor interface. If it does, the code creates a reference to the Square class through this interface and calls the SetColor method to set the color of the Square object to Colors.BlueViolet.

> Important You must call Draw before you call SetColor because the SetColor method sets the color of the Square only if it has already been rendered. If you invoke SetColor before Draw, the color will not be set, and the Square object will not appear.

+   8. Return to the DrawingPad.xaml file in the Design View window, and then select the Canvas object.

+   9. In the list of events, locate the RightTapped event, and then double-click the RightTapped box. This event occurs when the user taps, holds, and then releases from the canvas by using a finger or right-clicks on the canvas.