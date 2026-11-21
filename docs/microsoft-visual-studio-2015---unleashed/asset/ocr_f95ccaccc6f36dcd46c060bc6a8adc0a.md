```
[System.Diagnostics.CodeAnalysis.SuppressMessage("Microsoft.Globalization",
"CA1300:SpecifyMessageBoxOptions")]

private Color GetPointColor()
{
    //Retrieve the coordinate of the mouse position in relation to
    //the window.
    Point point = Mouse.GetPosition(this);

    //Use RenderTargetBitmap to get the visual, in case the
    //image has been transformed.
    var renderTargetBitmap =
        new RenderTargetBitmap((int)this.ActualWidth,
            (int)this.ActualHeight,
            96, 96, PixelFormats.Default);
    renderTargetBitmap.Render(this);

    //Make sure that the point is within the dimensions of the
    //image.
    if ((point.X <= renderTargetBitmap.PixelWidth)
        && (point.Y <= renderTargetBitmap.PixelHeight))
    {
        //Creates a cropped image at the supplied point coordinates.
        var croppedBitmap =
```