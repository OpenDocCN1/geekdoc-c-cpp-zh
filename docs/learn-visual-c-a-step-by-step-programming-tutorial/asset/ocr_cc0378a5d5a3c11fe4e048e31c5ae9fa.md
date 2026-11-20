# LinearGradientBrush Object

Another brush in the Drawing2D namespace is the LinearGradientBrush. This brush fills a graphics object with a blending of two colors. It starts with one color and gradually ‘becomes’ the other color in a specified direction. You specify the colors and direction of the ‘gradient.’ Recall you will need this using statement.

```
using System.Drawing.Drawing2D;
```

To create your own LinearGradientBrush object, you first declare the brush using: LinearGradientBrush myBrush;

The brush is then created using the LinearGradientBrush constructor: myBrush = new LinearGradientBrush(rectangle, startColor, endColor, LinearGradientMode); where rectangle defines the rectangular region where the gradient starts and ends, startColor is the gradient start color, endColor the gradient end color, and LinearGradientMode, the gradient direction. The color arguments can be one of the built-in colors or one generated with the FromArgb function.

You can achieve interesting effects by changing the size of the rectangular region (rectangle argument) assigned to the brush. Small regions give ‘tight’ gradients, while large rectangles yield gradients spread over long distances.

There are four LinearGradientMode values (Drawing2D namespace) to choose from:

+   - BackwardDiagonal
+   - Horizontal
+   - ForwardDiagonal
+   - Vertical

Hence, to create a linear gradient brush with a Rectangle structure myRectangle, a green starting color, a yellow ending color and a Horizontal direction, use this constructor: myBrush = new LinearGradientBrush(myRectangle, Color.Green, Color.Yellow, LinearGradientMode.Horizontal); Once created, you can the brush in code using the respective properties. The syntax is:

```
myBrush.LinearColors(0) = newStartColor;
myBrush.LinearColors(1) = newEndColor;
myBrush.LinearGradientMode = newLinearGradientMode;
```

where newStartColor, newEndColor and newLinearGradientMode are newly specified values.

When done painting with a linear gradient brush object, it should be disposed using the Dispose method: myBrush.Dispose()