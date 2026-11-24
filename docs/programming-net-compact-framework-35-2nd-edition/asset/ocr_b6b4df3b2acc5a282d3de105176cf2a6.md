```
strResName = strRes;
bResource = true;
}
catch ( )
{
stream.Close();
}
return bmp;
}
```

```
private void DisposeBitmap(ref Bitmap bmp)
{
if (bmp != null)
{
bmp.Dispose();
}
bmp = null;
}
```

```
// Simplest possible bitmap: Create a bitmap, clear the
// bitmap background, draw the bitmap to the display screen.
private void
CreateAndDraw(int x, int y)
{
// Create a bitmap and a Graphics object for the bitmap.
Bitmap bmpNew = new Bitmap(100,100);
Graphics gbmp = Graphics.FromImage(bmpNew);

// Clear the bitmap background.
gBmp.Clear(Color.LightGray);

// Get a Graphics object for the form.
Graphics g = CreateGraphics();

// Copy the bitmap to the window at (x,y) location.
g.DrawImage(bmpNew, x, y);

// Clean up when we are done.
g.Dispose();
gbmp.Dispose();
bmpNew.Dispose();
}
```

# 11.4 Vector Graphics

The available vector drawing methods in the .NET Compact Framework are summarized in Table 11.11 (which appeared earlier in this chapter as Table 11.4 and is repeated here for convenience). As indicated in the table, some shapes are drawn with a pen, a drawing object used for lines. The