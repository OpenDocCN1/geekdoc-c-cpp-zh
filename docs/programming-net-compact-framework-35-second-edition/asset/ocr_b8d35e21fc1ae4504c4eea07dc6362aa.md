```
Font, brText, sinX, sinY);
sinY += cyLine;
g.DrawString("Bitmap Width = " + bmpDraw.Width,
    Font, brText, sinX, sinY);
sinY += cyLine;
if (mitenScale100.Checked)
{
    g.DrawImage(bmpDraw, (int)sinX, (int)sinY);
}
else
{
    Rectangle rectSrc = new Rectangle(0, 0,
        bmpDraw.Width, bmpDraw.Height);
    int xScaled = 0;
    int yScaled = 0;
    if (mitenScale50.Checked)
    {
        xScaled = bmpDraw.Width / 2;
        yScaled = bmpDraw.Height / 2;
    }
    else if (mitenScale200.Checked)
    {
        xScaled = bmpDraw.Width * 2;
        yScaled = bmpDraw.Height * 2;
    }
    else if (mitenScale400.Checked)
    {
        xScaled = bmpDraw.Width * 4;
        yScaled = bmpDraw.Height * 4;
    }
    Rectangle rectDest = new Rectangle((int)sinX,
        (int)sinY, xScaled, yScaled);
    g.DrawImage(bmpDraw, rectDest, rectSrc,
        GraphicsUnit.Pixel);
}
}
else
{
    g.DrawString("File: None", Font, brText, sinX, sinY);
}
}
```

```
private void
mitemFileOpen_Click(object sender, EventArgs e)
{
    dlgFileOpen.Filter = "Bitmap (*.bmp)|*.bmp|" +
```