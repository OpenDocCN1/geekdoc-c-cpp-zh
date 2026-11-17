It has been shown that styling options are applied to graphics primitives sequentially, and along the same lines, graphics primitives are rendered in the order that they are given. If there are primitives that overlap, the resulting output is dependent on the ordering of the graphics primitives. The first primitive is rendered as the lowest layer, the second primitive is rendered on top of that and so on. The following example shows two graphics primitives that overlap; the disk precedes the rectangle in the Graphics command, so the disk is rendered first, and then the rectangle—which in this particular example is a square—is rendered on top of the disk.

```
Graphics[{Red, Disk[{0, 0}, 1], Black, Rectangle[{0, 0}, {1, 1}]}]
```

![](bbox=[0.125, 0.313, 0.406, 0.513])

In the following example, the ordering of the primitives is reversed; the rectangle is rendered first, and the disk is rendered on top of the rectangle.

```
Graphics[{Black, Rectangle[{0, 0}, {1, 1}], Red, Disk[{0, 0}, 1]}]
```

![](bbox=[0.125, 0.633, 0.406, 0.833])