![](bbox=[0.163, 0.102, 0.85, 0.725])

Figure 12.10. Depth of field depends on the camera's focus. (Images rendered in GSD, courtesy of Morgan McGuire [809, 1178].)

An accumulation buffer can be used to simulate depth of field [637]. See Figure 12.11. By varying the view position on the lens and keeping the point of focus fixed, objects will be rendered blurrrier relative to their distance from this focal point. However, as with other accumulation effects, this method comes at a high cost of multiple renderings per image. That said, it does converge to the correct ground-truth