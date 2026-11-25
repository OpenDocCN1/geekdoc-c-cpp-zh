
## Getting the User to Device Space Transform

Typically when you draw with Quartz 2D, you work only in user space. Quartz takes care of transforming between user and device space for you. If your application needs to obtain the affine transform that Quartz uses to convert between user and device space, you can call the function CGContextGetUserSpaceToDeviceSpaceTransform.

Quartz provides a number of convenience functions to transform the following geometries between user space and device space. You might find these functions easier to use than applying the affine transform returned from the function CGContextGetUserSpaceToDeviceSpaceTransform.

- Points. The functions CGContextConvertPointToDeviceSpace and CGContextConvertPointToUserSpace transform a CGPoint data type from one space to the other.
- Sizes. The functions CGContextConvertSizeToDeviceSpace and CGContextConvertSizeToUserSpace transform a CGSize data type from one space to the other.
- Rectangles. The functions CGContextConvertRectToDeviceSpace and CGContextConvertRectToUserSpace transform a CGRect data type from one space to the other.

## The Math Behind the Matrices

The only Quartz 2D function for which you need an understanding of matrix math is the function CGAffineTransformMake, which makes an affine transform from the six critical entries in a 3 x 3 matrix. Even if you never plan to construct an affine transformation matrix from scratch, you might find the math behind the transform functions interesting. If not, you can skip the rest of this chapter.

The six critical values of a 3 x 3 transformation matrix — a, b, c, d, tx and ty — are shown in the following matrix:

```
[ a b 0 ]
[ c d 0 ]
[ tx ty 1 ]
```

> Note: The rightmost column of the matrix always contains the constant values 0, 0, 1. Mathematically, this third column is required to allow concatenation, which is explained later in this section. It appears in this section for the sake of mathematical correctness only.

Given the 3 x 3 transformation matrix described above, Quartz uses this equation to transform a point (x, y) into a resultant point (x’, y’):

```
[ x' y' 1 ] = [ x y 1 ] x [ a b 0 ]
                                    [ c d 0 ]
                                    [ tx ty 1 ]
```

The result is in a different coordinate system, the one transformed by the variable values in the transformation matrix. The following equations are the definition of the previous matrix transform:

```
x' = ax + cy + t_x
y' = bx + dy + t_y
```

The following matrix is the identity matrix. It performs no translation, scaling, or rotation. Multiplying this matrix by the input coordinates always returns the input coordinates.

```
[ 1 0 0 ]
[ 0 1 0 ]
[ 0 0 1 ]
```

Using the formulas discussed earlier, you can see that this matrix would generate a new point (x', y') that is the same as the old point (x, y):

```
x' = x · 1 + y · 0 + 0 = x
y' = x · 0 + y · 1 + 0 = y
```

This matrix describes a translation operation:

```
[ 1 0 0 ]
[ 0 1 0 ]
[ t_x t_y 1 ]
```

These are the resulting equations that Quartz uses to apply the translation:

```
x' = x + t_x
y' = y + t_y
```

This matrix describes a scaling operation on a point (x, y):

```
[ s_x 0 0 ]
[ 0 s_y 0 ]
[ 0 0 1 ]
```

These are the resulting equations that Quartz uses to scale the coordinates:

```
x' = x · s_x
y' = y · s_y
```

This matrix describes a rotation operation, rotating the point (x, y) counterclockwise by an angle a:

```
[ cos a  sin a  0 ]
[ -sin a cos a  0 ]
[ 0      0      1 ]
```

These are the resulting equations that Quartz uses to apply the rotation:

```
x' = x cos a - y sin a
y' = x sin a + y cos a
```

This equation concatenates a rotation operation with a translation operation:

```
[ cos a  sin a  0 ]   [ cos a  sin a  0 ]   [ 1 0 0 ]
[ -sin a cos a  0 ] = [ -sin a cos a  0 ] x [ 0 1 0 ]
[ tx     ty     1 ]   [ 0      0      1 ]   [ tx ty 1 ]
```

These are the resulting equations that Quartz uses to apply the transform:

```
x' = x cos a - y sin a + tx
y' = x sin a + y cos a + ty
```

Note that the order in which you concatenate matrices is important—matrix multiplication is not commutative. That is, the result of multiplying matrix A by matrix B does not necessarily equal the result of multiplying matrix B by matrix A.

As previously mentioned, concatenation is the reason the affine transformation matrix contains a third column with the constant values 0, 0, 1. To multiply one matrix against another matrix, the number of columns of one matrix must match the number of rows of the other. This means that a 2 x 3 matrix cannot be multiplied against a 2 x 3 matrix. Thus we need the extra column containing the constant values.

An inversion operation produces original coordinates from transformed ones. Given the coordinates (x, y), which have been transformed by a given matrix A to new coordinates (x', y'), transforming the coordinates (x', y') by the inverse of matrix A produces the original coordinates (x, y). When a matrix is multiplied by its inverse, the result is the identity matrix.

## Patterns

A **pattern** is a sequence of drawing operations that is repeatedly painted to a graphics context. You can use patterns in the same way as you use colors. When you paint using a pattern, Quartz divides the page into a set of pattern cells, with each cell the size of the pattern image, and draws each cell using a callback you provide. Figure 6-1 shows a pattern drawn to a window graphics context.

Figure 6-1 A pattern drawn to a window

![](img/27813df55b86de1947bd9777af9951a0_84_0.png)

### The Anatomy of a Pattern

The pattern cell is the basic component of a pattern. The pattern cell for the pattern shown in Figure 6-1 (page 85) is shown in Figure 6-2. The black rectangle is not part of the pattern; it’s drawn to show where the pattern cell ends.

Figure 6-2 A pattern cell

![](img/27813df55b86de1947bd9777af9951a0_84_1.png)

The size of this particular pattern cell includes the area of the four colored rectangles and space above and to the right of the rectangles, as shown in Figure 6-3. The black rectangle surrounding each pattern cell in the figure is not part of the cell; it’s drawn to indicate the bounds of the cell. When you create a pattern cell, you define the bounds of the cell and draw within the bounds.

Figure 6-3 Pattern cells with black rectangles drawn to show the bounds of each cell

![](img/27813df55b86de1947bd9777af9951a0_85_0.png)

You can specify how far apart Quartz draws the start of each pattern cell from the next in the horizontal and vertical directions. The pattern cells in Figure 6-3 are drawn so that the start of one pattern cell is exactly a pattern width apart from the next pattern cell, resulting in each pattern cell abutting on the next. The pattern cells in Figure 6-4 have space added in both directions, horizontal and vertical. You can specify different spacing values for each direction. If you make the spacing less than the width or height of a pattern cell, the pattern cells overlap.

Figure 6-4 Spacing between pattern cells

![](img/27813df55b86de1947bd9777af9951a0_85_1.png)

When you draw a pattern cell, Quartz uses pattern space as the coordinate system. Pattern space is an abstract space that maps to the default user space by the transformation matrix you specify when you create the pattern—the pattern matrix.

Note: Pattern space is separate from user space. The untransformed pattern space maps to the base (untransformed) user space, regardless of the state of the current transformation matrix. When you apply a transformation to pattern space, Quartz applies the transform only to pattern space.

The default conventions for a pattern's coordinate systems are those of the underlying graphics context. By default, Quartz uses a coordinate system where a positive x value represents a displacement to the right and a positive y value represents an upward displacement. However, a graphics context created by UIKit uses a different convention, where positive y values indicate a downward displacement. While this convention is normally applied to the graphics context by concatenating a transformation onto the coordinate system, in this case, Quartz also modifies the default conventions of pattern space to match.

If you don't want Quartz to transform the pattern cell, you can specify the identity matrix. However, you can achieve interesting effects by supplying a transformation matrix. Figure 6-5 shows the effect of scaling the pattern cell shown in Figure 6-2. Figure 6-6 demonstrates rotating the pattern cell. Translating the pattern cell is a bit more subtle. Figure 6-7 shows the origin of the pattern, with the pattern cell translated in both directions, horizontal and vertical, so that the pattern no longer abuts the window as it does in Figure 6-1 (page 85).

Figure 6-5 A scaled pattern cell

![](img/27813df55b86de1947bd9777af9951a0_86_0.png)

Figure 6-6 A rotated pattern cell

![](img/27813df55b86de1947bd9777af9951a0_86_1.png)
