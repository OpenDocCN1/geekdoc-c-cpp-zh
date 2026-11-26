when performing transparency. That is, the z-buffer is still tested normally, but surviving surfaces do not change the z-depth stored: the closest opaque surface’s depth is left intact. In this way, all transparent objects will at least appear in some form, versus suddenly appearing or disappearing when a camera rotation changes the sort order. Other techniques can also help improve the appearance, such as drawing each transparent mesh twice as you go, first rendering backfaces and then frontfaces [1192, 1255].

The over equation can also be modified so that blending front to back gives the same result. This blending mode is called the under operator:

```
c_o = \alpha_s c_s + (1 - \alpha_d) \alpha_s c_s \quad [\text{under operator}],
\alpha_o = \alpha_s (1 - \alpha_d) + \alpha_d = \alpha_s - \alpha_s \alpha_d + \alpha_d. (5.26)
```

Note that under requires the destination to maintain an alpha value, which over does not. In other words, the destination—the closer transparent surface being blended under—is not opaque and so needs to have an alpha value. The under formulation is like over, but with source and destination swapped. Also, notice that the formula for computing alpha is order-independent, in that the source and destination alphas can be swapped, with the same final alpha being the result.

The equation for alpha comes from considering the fragment’s alphas as coverages. Porter and Duff [1429] note that since we do not know the shape of the coverage area for either fragment, we assume that each fragment covers the other in proportion to its alpha. For example, if \alpha_s = 0.7, the pixel is somehow divided into two areas, with 0.7 covered by the source fragment and 0.3 not. Barring any other knowledge, the destination fragment covering, say, \alpha_d = 0.6 will be proportionally overlapped by the source fragment. This formula has a geometric interpretation, shown in Figure 5.34.

![](bbox=[0.25, 0.61, 0.85, 0.84])

Figure 5.34. A pixel and two fragments, s and d. By aligning the two fragments along different axes, each fragment covers a proportional amount of the other, i.e., they are uncorrelated. The area covered by the two fragments is equal to the under output alpha value \alpha_o = \alpha_s \alpha_d + \alpha_d. This translates to adding the two areas, then subtracting the area where they overlap.