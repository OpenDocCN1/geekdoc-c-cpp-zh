![](bbox=[0.106, 0.102, 0.786, 0.488])

Figure 15.2
Line of sight (LOS) ray casting is used to hide objects that should not be visible to the player.

```
tmpPoint = p1;
p1 = new Point(tmpPoint.Y, tmpPoint.X);
}

int deltaX = (int)Math.Abs(p1.X - p0.X);
int deltaY = (int)Math.Abs(p1.Y - p0.Y);
int error = 0;
int deltaError = deltaY;
int yStep = 0, xStep = 0;
int x = p0.X, y = p0.Y;

if (p0.Y < p1.Y) yStep = 4;
else yStep = -4;

if (p0.X < p1.X) xStep = 4;
else xStep = -4;
```