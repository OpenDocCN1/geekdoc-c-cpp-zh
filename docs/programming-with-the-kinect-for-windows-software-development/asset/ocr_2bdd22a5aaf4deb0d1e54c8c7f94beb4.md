```
{
    for (int y = scaleY - 2; y <= scaleY + 2; y++)
    {
        int clipX =
        Math.Max(0, Math.Min(displayBitmap.PixelWidth - 1, x));
        int clipY =
        Math.Max(0, Math.Min(displayBitmap.PixelHeight - 1, y));
        (clipX + clipY * displayBitmap.PixelWidth) * 4;
        buffer[index] = 255;
        buffer[index + 1] = 0;
        buffer[index + 2] = 0;
        buffer[index + 3] = 255;
    }
}
displayBitmap.Lock();
int stride = displayBitmap.PixelWidth * displayBitmap.Format.BitsPerPixel /
8;
Int32Rect dirtyRect = new Int32Rect(0, 0, displayBitmap.PixelWidth,
displayBitmap.PixelHeight);
displayBitmap.WritePixels(dirtyRect, buffer, stride, 0);
displayBitmap.AddDirtyRect(dirtyRect);
displayBitmap.Unlock();
return displayBitmap;
}
}
```

```
public RecordedPath(int samplesCount)
{
this.samplesCount = samplesCount;
points = new List<Vector2>();
}
```

```
public void CloseAndPrepare()
{
points = GoldenSection.Pack(points, samplesCount);
}
```

```
public bool Match(List<Vector2> positions,
float threshold, float minimalScore, float minSize)
{
if (positions.Count < samplesCount)
return false;
if (!positions.IsLargeEnough(minSize))
return false;
List<Vector2> locals = GoldenSection.Pack(positions, samplesCount);
float score =
```