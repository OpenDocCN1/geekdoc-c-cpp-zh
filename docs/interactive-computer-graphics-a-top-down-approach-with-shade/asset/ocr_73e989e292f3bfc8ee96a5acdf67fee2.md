![](bbox=[0.31, 0.12, 0.76, 0.31])

has yet been covered with fragments from polygons. The first polygon is rendered. The color of the destination pixel is set to

```
$C_d = (1 - \alpha_1)C_0 + \alpha_1 C_1,$
```

and its \(\alpha\) value is set to

```
\(\alpha_d = \alpha_1.\)
```

Thus, a fragment that covers the entire pixel (\(\alpha_1 = 1\)) will have its color assigned to the destination pixel, and the destination pixel will be opaque. If the background is black, the destination color will be \(\alpha C_1\). Now consider the fragment from the second polygon that subtends the same pixel. How we add in its color and \(\alpha\) value depends on how we wish to interpret the overlap. If there is no overlap, we can assign the new color by blending the color of the destination with the color of the fragment, resulting in the color and \(\alpha\):

```
$C_d = (1 - \alpha_2)((1 - \alpha_1)C_0 + \alpha_1 C_1) + \alpha_2 C_2,$
```

```
\(\alpha_d = \alpha_1 + \alpha_2.\)
```

This color is a blending of the two colors and does not need to be clamped. The resulting value of \(\alpha\) represents the new fraction of the pixel that is covered. However, the resulting color is affected by the order in which the polygons are rendered. The more difficult questions are what to do if the fragments overlap and how to tell whether there is an overlap. One tactic is to take a probabilistic view. If fragment 1 occupies a fraction \(\alpha_1\) of the pixel, fragment 2 occupies a fraction \(\alpha_2\) of the same pixel, and we have no other information about the location of the fragments within the pixel, then the average area of overlap is \(\alpha \alpha_2\). We can represent the average case as shown in Figure 7.37. Hence, the new destination \(\alpha\) should be

```
\(\alpha_d = \alpha_1 + \alpha_2 - \alpha_1 \alpha_2.\)
```