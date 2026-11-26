```
{
    R = rmax;
    red *= -1;
}
if (G < gmin)
{
    G = gmin;
    green *= -1;
}
else if (G > gmax)
{
    G = gmax;
    green *= -1;
}
if (B < bmin)
{
    B = bmin;
    blue *= -1;
}
else if (B > bmax)
{
    B = bmax;
    blue *= -1;
}
if (A < amin)
{
    A = amin;
    alpha *= -1;
}
else if (A > amax)
{
    A = amax;
    alpha *= -1;
}

    modified = new Color(R, G, B, A);
}
    return modified;
}
```

The example for color bouncing is very similar to the previous example, with only minor changes to the variable declarations and initialization of the objects. I opted to turn off rotation of the sprites just to make this example stand apart from the previous one a bit. The source code to the Color Bouncing program that demonstrates this class is found in Listing 12.7.