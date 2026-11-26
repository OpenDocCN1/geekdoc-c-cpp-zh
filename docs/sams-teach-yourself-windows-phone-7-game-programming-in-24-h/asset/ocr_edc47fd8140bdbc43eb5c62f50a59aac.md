```
rotation = (float)Math.PI * 2;
else if (rotation < 0.0f)
rotation = (float)Math.PI * 2 - rotation;
} }
```

+   7. Next, we must make minor modifications to the Boundary() method to account for the size of a single frame, rather than using the whole image. The old lines have been commented out; note the new calculations for halfW and halfH.

```
public Rectangle Boundary()
{
// int halfW = (int)((float)(image.Width / 2) * scaleV.X);
// int halfH = (int)((float)(image.Height / 2) * scaleV.Y);
int halfW = (int)(((float)size.X / 2) * scaleV.X);
int halfH = (int)(((float)size.Y / 2) * scaleV.Y);
return new Rectangle(
(int)position.X - halfW,
(int)position.Y - halfH,
halfW * 2,
halfH * 2);
}
```

+   8. Next, we'll add two new overloads of Animate() to support frame animation. It might be less confusing to call these FrameAnimate() if you want, because they share the same name as the previous version of Animate() that did color and transform animations. The difference between those and frame animation is that the latter requires parameters, either the elapsed time or the actual frame range, time, and animation speed. First, let's review the existing method (no changes required):

```
public void Animate()
{
if (animations.Count == 0) return;
foreach (Animation anim in animations)
{
if (anim.animating)
{
color = anim.ModifyColor(color);
position = anim.ModifyPosition(position);
rotation = anim.ModifyRotation(rotation);
scaleV = anim.ModifyScale(scaleV);
}
else
{
animations.Remove(anim);
return;
}
}
}
```