![](bbox=[0.106, 0.102, 0.686, 0.458])

# Figure 2.7
Rotating and flipping a bitmap.

+   - RotateNoneFlipX
+   - RotateNoneFlipXY
+   - RotateNoneFlipY

The Bitmap Drawing demo has several buttons on the form to let you explore rotating and flipping a bitmap in various ways, as you can see in Figure 2.7. In addition to calling RotateFlip(), we still need to draw the image again and refresh the PictureBox like usual:

```
image.RotateFlip(RotateFlipType.Rotate180FlipNone);
device.DrawImage(planet, 0, 0);
pictureBox1.Image = surface;
```

# Accessing Bitmap Pixels

We can also examine and modify the pixel buffer of a bitmap directly using functions in the Bitmap class. The Bitmap.GetPixel() function retrieves the pixel of a bitmap at given X,Y coordinates, returning it as a Color variable. Likewise,