![](bbox=[0.235, 0.185, 0.805, 0.305])

Figure 5.37. The object order becomes more important as opacity increases. (Images after Dunn [99].)

weighted average [118] transparency techniques are order-independent, are single-pass, and run on almost every GPU. The problem is that they do not take into account the ordering of the objects. So, for example, using alpha to represent coverage, a gauzy red scarf atop a gauzy blue scarf gives a violet color, versus properly seeing a red scarf with a little blue showing through. While nearly opaque objects give poor results, this class of algorithms is useful for visualization and works well for highly transparent surfaces and particles. See Figure 5.37.

In weighted sum transparency the formula is

```
c_o = \sum_{i=1}^n (\alpha_i c_i) + c_d (1 - \sum_{i=1}^n \alpha_i), \quad (5.27)
```

where n is the number of transparent surfaces, c_i and \alpha_i represent the set of transparency values, and c_d is the color of the opaque portion of the scene. The two sums are accumulated and stored separately as transparent surfaces are rendered, and at the end of the transparency pass, the equation is evaluated at each pixel. Problems with this method are that the first sum saturates, i.e., generates color values greater than (1.0, 1.0, 1.0), and that the background color can have a negative effect, since the sum of the alphas can surpass 1.0.

The weighted average equation is usually preferred because it avoids these problems:

```
c_{sum} = \sum_{i=1}^n (\alpha_i c_i), \alpha_{sum} = \sum_{i=1}^n \alpha_i,
c_{wavg} = \frac{c_{sum}}{\alpha_{sum}}, \alpha_{avg} = \frac{\alpha_{sum}}{n},\nu = (1 - \alpha_{avg}),\nc_o = (1 - u)c_{wavg} + u c_d. \quad (5.28)
```

The first line represents the results in the two separate buffers generated during transparency rendering. Each surface contributing to c_sum is given an influence weighted by