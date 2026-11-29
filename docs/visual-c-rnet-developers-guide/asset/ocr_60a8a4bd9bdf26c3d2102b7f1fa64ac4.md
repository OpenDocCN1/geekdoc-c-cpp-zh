```
// Create a drawing using graphics primitives.
g->DrawLine(oPen, 10, 10, 100, 100);
g->FillRectangle(oForeBrush, 40, 120, 50, 80);
g->DrawRectangle(oPen, 40, 120, 50, 80);
g->DrawRectangle(oBrushPen, 200, 25, 120, 225);
g->DrawArc(oPen, 0, 0, 150, 200, 225, 180);
g->FillPie(oForeBrush, 120, 120, 120, 120, 165, 90);
g->DrawPie(oPen, 120, 120, 120, 120, 165, 90);
g->FillEllipse(oForeBrush, 0, 240, 150, 150);
g->DrawEllipse(oPen, 0, 240, 150, 150);
break;
}
}
```

The OnPaint() method begins by creating the fonts, pens, and brushes used for the rest of the method. Notice that creating a new drawing tool is easier than using the Win32 API. Instead of having to remember weird constants or filling out extensive data structures, you create the drawing elements using simple, human-readable terms. This first section also creates the drawing primitives used to present information on screen and a pointer to the graphics routines.

It's faster to draw the standard icons using managed code than using the Win32 API. For one thing, you use less code. It takes only three lines of code to draw a single entry. Positioning the icons is easier. Notice that we don't discuss a DC in any of the calls. The DrawString() method also provides better control over the output text. You have a choice of font and brush (color used to draw the text). Positioning is also easier because you don't have to define a drawing rectangle.

Drawing a bitmap on screen is similarly easy. The example code includes two methods for drawing the bitmap. The first technique draws the bitmap fully sized. The second technique stretches the bitmap to fit within the client rectangle.

The final drawing task is to use drawing primitives. It's the one area you'll find that the .NET Framework fails to produce the desired functionality. For example, you won't find any equivalents for the FrameRect() and RoundRect() API calls. The Chord() API call is also missing. You can simulate these features using other namespace features, but you'll require a lot more code to do so because you'll have to define a path for the application to follow. Also, notice that the drawing primitives don't automatically fill the area inside the graphic. You must use a FillXXX() call to perform this task. This means that creating a filled ellipse requires two calls in place of one.

# Animation Techniques Using GIF Files

Many applications today use simple animation to get a point across to the user. For example, Windows Explorer uses animations to show a file moving from one location to another. One of many ways to create animations to use a GIF file. GIF files have been around for quite some time. You see them all the time on the Internet. All of those little