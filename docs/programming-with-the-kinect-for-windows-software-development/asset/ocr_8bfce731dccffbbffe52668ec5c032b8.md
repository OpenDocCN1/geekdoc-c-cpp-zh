```
float minY = points.Min(p => p.Y);
float maxY = points.Max(p => p.Y);
return new Rectangle(minX, minY, maxX - minX, maxY - minY);
}
```

```
// Check bounding rectangle size
public static bool IsLargeEnough (this List<Vector2> positions, float minSize)
{
    Rectangle boundingRectangle = positions.BoundingRectangle();
    return boundingRectangle.Width > minSize && boundingRectangle.Height > minSize;
}
```

```
// Scale path to 1x1
public static void ScaleToReferenceWorld(this List<Vector2> positions)
{
    Rectangle boundingRectangle = positions.BoundingRectangle();
    for (int i = 0; i < positions.Count; i++)
    {
        Vector2 position = positions[i];
        position.X *= (1.0f / boundingRectangle.Width);
        position.Y *= (1.0f / boundingRectangle.Height);
        positions[i] = position;
    }
}
```

```
// Translate path to origin (0, 0)
public static void CenterToOrigin(this List<Vector2> positions)
{
    Vector2 center = positions.Center();
    for (int i = 0; i < positions.Count; i++)
    {
        positions[i] -= center;
    }
}
```

```
}
using System;
using System.Collections.Generic;
namespace Kinect.Toolbox.Gestures.Learning_Machine
{
    public static class GoldenSection
    {
        static readonly float ReductionFactor = 0.5f * (-1 + (float)Math.Sqrt(5));
        static readonly float Diagonal = (float)Math.Sqrt(2);
```

```
public static float Search(List<Vector2> current, List<Vector2> target,
float a, float b, float epsilon)
{
    float x1 = ReductionFactor * a + (1 - ReductionFactor) * b;
    List<Vector2> rotatedList = current.Rotate(x1);
    float fx1 = rotatedList.DistanceTo(target);
```