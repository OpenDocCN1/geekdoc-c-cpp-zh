```
// Returns a Color structure representing the color
// of
// the pixel at the current mouse x and y
coordinates.
// </summary>
// <returns>A Color structure</returns>
private Color GetPointColor()
{
    //Retrieve the relative coordinate of the mouse
    position \
    //in relation to the current window.
    Point point = Mouse.GetPosition(this);

    //Grab a bitmap of the current window
    var renderTargetBitmap =
    new RenderTargetBitmap((int)this.ActualWidth,
    (int)this.ActualHeight,
    96, 96,
    PixelFormats.Default);
    renderTargetBitmap.Render(this);

    //Determine if we are in bounds
    if ((point.X <= renderTargetBitmap.PixelWidth) &&
    (point.Y <= renderTargetBitmap.PixelHeight))
    {
        //Crop a pixel out of the larger bitmap.
        var croppedBitmap =
        new CroppedBitmap(renderTargetBitmap,
        new Int32Rect(
        (int)point.X,
        (int)point.Y, 1, 1));

        //Copy the pixel to a byte array.
        var pixels = new byte[4];
        croppedBitmap.CopyPixels(pixels, 4, 0);

        //Convert the RGB byte array to a Color
        structure.
        Color SelectedColor = Color.FromRgb(pixels[2],
        pixels[1],
        pixels[0]);

        //Return the Color struct
        return SelectedColor;
    }
    else
    {
        //Return black if we are out of bounds
        return Colors.Black;
    }
}

// <summary>
// Given a Color struct, update the UI controls
// to show the RGB values, and repeat the selected
```