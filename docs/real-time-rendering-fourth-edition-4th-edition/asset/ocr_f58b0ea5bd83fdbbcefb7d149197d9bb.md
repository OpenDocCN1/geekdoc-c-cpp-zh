![](bbox=[0.18, 0.18, 0.8, 0.33])

Figure 9.31. Side view of a microsurface. On the left, we see that integrating D(m)(n · m), the microfacet areas projected onto the macrosurface plane, yields the area (length, in this side view) of the macrosurface, which is 1 by convention. On the right, integrating D(m)(v · m), the microfacet areas projected onto the plane perpendicular to v, yields the projection of the macrosurface onto that plane, which is cos θo or (v · n). When the projections of multiple microfacets overlap, the negative projected areas of the backfacing microfacets cancel out the “extra” frontfacing microfacets. (After a figure by Motty Drame.)

An important property of a microfacet model is the statistical distribution of the microfacet normals m. This distribution is defined by the surface’s normal distribution function, or NDF. Some references use the term distribution of normals to avoid confusion with the Gaussian normal distribution. We will use D(m) to refer to the NDF in equations.

The NDF D(m) is the statistical distribution of microfacet surface normals over the microgeometry surface area [708]. Integrating D(m) over the entire sphere of microfacet normals gives the area of the microsurface. More usefully, integrating D(m)(n · m), the projection of D(m) onto the macrosurface plane, gives the area of the macrosurface patch that is equal to 1 by convention, as shown on the left side of Figure 9.31. In other words, the projection D(m)(n · m) is normalized:

```
\int_{m \in \Theta} D(m)(\mathbf{n} \cdot \mathbf{m}) d\mathbf{m} = 1. (9.21)
```

The integral is over the entire sphere, represented here by Θ, unlike previous spherical integrals in this chapter that integrated over only the hemisphere centered on n, represented by Ω. This notation is used in most graphics publications, though some references [708] use Ω to denote the complete sphere. In practice, most microstructures models used in graphics are heightfields, which means that D(m) = 0 for all directions m outside Ω. However, Equation 9.21 is valid for non-heightfield microstructures as well.

More generally, the projections of the microfacet and macrosurface onto the plane perpendicular to any view direction v are equal:

```
\int_{m \in \Theta} D(m)(\mathbf{v} \cdot \mathbf{m}) d\mathbf{m} = \mathbf{v} \cdot \mathbf{n}. (9.22)
```