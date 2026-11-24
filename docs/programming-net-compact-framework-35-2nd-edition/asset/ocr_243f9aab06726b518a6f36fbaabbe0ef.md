The second parameter, font, is the font used for drawing the characters. This could be the default font of a control (the Font property) or a font that you create.

The third parameter, brText, identifies the brush for drawing text foreground pixels; in .NET programming, background pixels are always untouched in text drawing.

The fourth and fifth parameters, x and y, indicate the text-drawing location. This location is the upper-left corner of the rectangle that bounds the text. These coordinates are single-precision floating-point values, which is different from the integer coordinates used to draw raster and vector graphics.

# 12.1.3 A Sample Program: SimpleDrawString

Our first sample program shows the simplest way to draw in a form. Figure 12.1 shows the program’s output. This program uses the form’s default font to draw a character string using the system’s default window text color.

![](bbox=[0.395, 0.415, 0.595, 0.585])

FIGURE 12.1: Output of the SimpleDrawString Program

As we discussed in Chapter 11, the Paint event plays a key role in any control with graphical output. Listing 12.1 shows the Paint event handler method for our simple text-drawing sample. This method is called whenever the window’s client area needs drawing.

# LISTING 12.1: Fragment from SimpleDrawString.cs Showing the Paint Event Handler

```
private void
formMain_Paint(object sender, PaintEventArgs e)
{
    Single xDraw = 10;
    Single yDraw = 10;
```

+   3. Win32 programmers may recall that the BackgroundColor attribute in a device context allows a text-drawing operation to also affect the background pixels.