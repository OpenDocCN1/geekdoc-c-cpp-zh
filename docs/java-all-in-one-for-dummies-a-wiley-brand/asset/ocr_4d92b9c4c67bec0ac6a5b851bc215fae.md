# The translate method

The translate method takes two parameters — namely, the x and y coordinates of the point you want to designate as the center of the universe. For many graphics applications, translating to the center of the component is useful, so (0, 0) is in the middle of the component. Accordingly, points with a negative x value appear to the left of center, and points with a negative y value appear above center. Here's a code snippet that does that task, regardless of the size of the component:

```
int cx = getSize().width / 2;    // center X;
int cy = getSize().height / 2;   // center Y;
g2.translate(cx, cy);
```

# The rotate method

Rotation is a little more complicated. The rotate method itself is simple enough; it takes a single parameter that rotates the coordinate system by the angle you specify. Here's an example:

```
g2.rotate(angle);
```

The angle isn't measured in degrees. Instead, it's measured in radians, a unit that (if you remember your high school math) is the length of the arc subtended by the angle (assuming that the radius is 1). Java's Math class has a handy toRadians method that automatically converts degrees to radians. So to rotate the coordinate space by 45 degrees, you use this statement:

```
g2.rotate(Math.toRadians(45));
```

Note that the rotate method rotates the entire coordinate space for the component you're painting on, not just a single shape. As a result, to draw a shape rotated around its center, you translate to the center of the shape you want to rotate, call the rotate method, and then draw the shape. The Graphics2D class provides a convenient version of the rotate method that does that for you automatically. It takes three parameters: the rotation angle and the x and y coordinates of the point around which you want to rotate, as in this example:

```
g2.rotate(Math.toRadians(45), 100, 150);
```

Here the coordinate space is rotated 45 degrees around point 100, 150. (The translation is only temporary: the rotate method restores the preceding translation after it does the rotation.)

![](bbox=[0.11, 0.49, 0.19, 0.56])