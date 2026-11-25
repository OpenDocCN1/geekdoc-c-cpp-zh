# Figure 6-10 A stencil pattern cell

![](bbox=[0.17, 0.135, 0.26, 0.185])

Take a look at the code in Listing 6-5, which draws the pattern cell shown in Figure 6-10. Notice that the code simply creates a path and fills the path. The code does not set color.

# Listing 6-5 A drawing callback that draws a stencil pattern cell

```
#define PSIZE 16 // size of the pattern cell
static void MyDrawStencilStar (void *info, CGContextRef myContext)
{
    int k;
    double r, theta;
    r = 0.8 * PSIZE / 2;
    theta = 2 * M_PI * (2.0 / 5.0); // 144 degrees
    CGContextTranslateCTM (myContext, PSIZE/2, PSIZE/2);
    CGContextMoveToPoint(myContext, 0, r);
    for (k = 1; k <= 5; k++) {
        CGContextAddLineToPoint (myContext,
            r * sin(k * theta),
            r * cos(k * theta));
    }
    CGContextClosePath(myContext);
    CGContextFillPath(myContext);
}
```

# Set Up the Stencil Pattern Color Space

Stencil patterns require that you set up a pattern color space for Quartz to paint with, as shown in Listing 6-6. A detailed explanation for each numbered line of code follows the listing.

# Listing 6-6 Code that creates a pattern color space for a stencil pattern

```
CGPatternRef pattern;
CGColorSpaceRef baseSpace;
CGColorSpaceRef patternSpace;
baseSpace = CGColorSpaceCreateWithName (kCGColorSpaceGenericRGB); // 1
patternSpace = CGColorSpaceCreatePattern (baseSpace); // 2
CGContextSetFillColorSpace (myContext, patternSpace); // 3
CGColorSpaceRelease(patternSpace); // 4
CGColorSpaceRelease(baseSpace); // 5
```

Here's what the code does: