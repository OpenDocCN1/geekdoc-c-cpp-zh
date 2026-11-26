![](bbox=[0.102, 0.117, 0.896, 0.283])

Figure 11.8. An object under ambient illumination. Three points (p0, p1, and p2) are shown. On the left, blocked directions are shown as black rays ending in intersection points (black circle). Unblocked directions are shown as arrows, colored according to the cosine factor; so that those closer to the surface normal are lighter. On the right, each blue arrow shows the average unoccluded direction of bent normal.

In addition to $k_A$, Landis [974] also computes an average unoccluded direction, known as a *bent normal*. This direction vector is computed as a cosine-weighted average of unoccluded light directions:

```
\(\mathbf{n}_{bent} \equiv \frac{\int_{\Omega} v(l)(n \cdot l)^+ dl}{\int_{\Omega} v(l)(n \cdot l)^+ dl},\) (11.10)
```

The notation \(\|x\|\) indicates the length of the vector x. The result of the integral is divided by its own length to produce a normalized result. See the right side of Figure 11.8. The resulting vector can be used instead of the geometric normal during shading to provide more accurate results, at no extra performance cost (Section 11.3.7).

# 11.3.2 Visibility and Obscurance

The visibility function $v(l)$ used to compute the ambient occlusion factor $k_A$ (Equation 11.8) needs to be carefully defined. For an object, such as a character or vehicle, it is straightforward to define $v(l)$ based on whether a ray cast from a surface location in direction l intersects any other part of the same object. However, this does not account for occlusion by other nearby objects. Often, the object can be assumed to be placed on a flat plane for lighting purposes. By including this plane in the visibility calculation, more realistic occlusion can be achieved. Another benefit is that the occlusion of the ground plane by the object can be used as a contact shadow [974]. Unfortunately, the visibility function approach fails for enclosed geometry. Imagine a scene consisting of a closed room containing various objects. All surfaces will have a $k_A$ value of zero, since all rays from surfaces will hit something. Empirical approaches, which attempt to reproduce the look of ambient occlusion without necessarily simu-