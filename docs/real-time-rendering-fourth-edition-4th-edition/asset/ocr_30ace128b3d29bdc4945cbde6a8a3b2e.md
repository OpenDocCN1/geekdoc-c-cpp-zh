![](bbox=[0.246, 0.186, 0.796, 0.436])

![](bbox=[0.246, 0.446, 0.796, 0.686])

Figure 12.10. Depth of field depends on the camera's focus. (Images rendered in G3D, courtesy of Morgan McGuire [209, 1178].)

An accumulation buffer can be used to simulate depth of field [637]. See Figure 12.11. By varying the view position on the lens and keeping the point of focus fixed, objects will be rendered blurrier relative to their distance from this focal point. However, as with other accumulation effects, this method comes at a high cost of multiple renderings per image. That said, it does converge to the correct ground-truth