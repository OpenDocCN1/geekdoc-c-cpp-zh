![](bbox=[0.246, 0.113, 0.796, 0.423])

Note that an Ellipse with major()=minor() looks exactly like a circle.

For an ellipse there are two points on the long axis, so that the sum of distances from any point on the ellipse to those two points, called focus points, is the same. Given an Ellipse, we can compute a focus. For example:

```
Point focus1() const
{
    return{ center().x + round_to<int>(sqrt(w*w-h*h)), center().y };
}
```

```
Point focus2() const
{
    return{ center().x - round_to<int>(sqrt(w*w-h*h)), center().y };
}
```

Why is a Circle not an Ellipse? Geometrically, every circle is an ellipse, but not every ellipse is a circle. In particular, a circle is an ellipse where the two foci are equal. Imagine that we defined our Circle to be an Ellipse. We could do that at the cost of needing an extra value in its representation (a circle is defined by a point and a radius; an ellipse needs a center and a pair of axes). We don't like space overhead where we don't need it, but the primary reason for our Circle not being an Ellipse is that we couldn't define it so without hopelessly disabling set_major() and set_minor(). After all, it would not be a circle (as a mathematician would recognize it) if we could use set_major() to get major()!=minor() – at least it would no longer be a circle after we had done that. We can't have an object that is of one type sometimes (i.e., when major()=minor()) and another type some other time (i.e., when major()!=minor()). What we can have is an object (an Ellipse) that can look like a circle sometimes. A Circle, on the other hand, never morphs into an ellipse with two unequal axes.