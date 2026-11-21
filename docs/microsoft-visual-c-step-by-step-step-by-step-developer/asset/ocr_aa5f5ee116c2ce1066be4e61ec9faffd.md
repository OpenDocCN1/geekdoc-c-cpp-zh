9. Replace the exception code generated in the IDraw.Draw method with the statements shown here in bold:

```
```csharp
void IDraw.Draw(Canvas canvas)
{
    this.rect = new Rectangle();
    this.rect.Height = this.sideLength;
    this.rect.Width = this.sideLength;
    Canvas.SetTop(this.rect, this.locY);
    Canvas.SetLeft(this.rect, this.locX);
    canvas.Children.Add(this.rect);
}
```
```

This method renders the Square object by drawing a Rectangle shape on the canvas. (A square is simply a rectangle for which all four sides have the same length.) The height and width of the Rectangle are set by using the value of the sideLength field. The position of the Rectangle shape on the canvas is set by using the static SetTop and SetLeft methods of the Canvas class, and then the Rectangle shape is added to the canvas. (This causes it to be displayed.)

10. Add the SetColor method from the IColor interface to the Square class, as shown here:

```
```csharp
void IColor.SetColor(Color color)
{
    if (this.rect is not null)
    {
        SolidColorBrush brush = new SolidColorBrush(color);
        this.rect.Fill = brush;
    }
}
```
```

This method checks that the Square object has actually been displayed. (The rect field will be null if it has not yet been rendered.) The code sets the Fill property of the rect field with the specified color by using a SolidColorBrush object. (The details of how the SolidColorBrush class works are beyond the scope of this discussion.)

11. On the Project menu, select Add Class.

12. In the Add New Item – Drawing dialog, in the Name box, type Circle.cs, and then select Add. Visual Studio creates the Circle.cs file and displays it in the Code and Text Editor window.

13. At the top of the Circle.cs file, add the following using directives to the list:

```
```csharp
using Windows.UI;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Shapes;
using Windows.UI.Xaml.Controls;
```
```

14. Modify the definition of the Circle class so that it implements the IDraw and IColor interfaces as shown here in bold:

```
```csharp
class Circle : IDraw, IColor
{
}
```
```