+   9. Replace this statement with code that sets the X and Y properties of the Square object, as shown in bold in the following code:
+   
+   ```csharp
+   if (myShape is IDraw)
+   {
+       IDraw drawSquare = mySquare;
+       drawSquare.X = (int)mouseLocation.X;
+       drawSquare.Y = (int)mouseLocation.Y;
+       drawSquare.Draw(drawingCanvas);
+   }
+   ```

+   10. Locate the drawingCanvas_RightTapped method.
+   
+   This method runs when the user taps and holds a finger on the screen or clicks the right mouse button. It draws a circle at the location where the user taps and holds or right-clicks.

+   11. In this method, replace the statement that calls the SetLocation method of the Circle object and set the X and Y properties instead, as shown in bold in the following example:
+   
+   ```csharp
+   if (myCircle is IDraw)
+   {
+       IDraw drawCircle = myCircle;
+       drawCircle.X = (int)mouseLocation.X;
+       drawCircle.Y = (int)mouseLocation.Y;
+       drawCircle.Draw(drawingCanvas);
+   }
+   ```

+   12. Open the IColor.cs file for the Drawing project in the Code and Text Editor window. This interface specifies the SetColor method, like this:
+   
+   ```csharp
+   interface IColor
+   {
+       void SetColor(Color color);
+   }
+   ```

+   13. Delete this method and replace it with the definition of a property named Color, as presented here:
+   
+   ```csharp
+   interface IColor
+   {
+       Color Color { set; }
+   }
+   ```
+   
+   This is a write-only property, providing a set accessor but no get accessor. You define the property this way because the color isn't stored in the DrawingShape class and is specified only as each shape is drawn. You can't actually query a shape to find out which color it is.

> > **Note** It's common practice for a property to share the same name as a type (Color in this example).