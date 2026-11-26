# ## 11.3 Ambient Occlusion

The general global illumination algorithms covered in the previous section are computationally expensive. They can produce a wide range of complex effects, but it can take hours to generate an image. We will begin our exploration of the real-time alternatives with the simplest, yet still visually convincing, solutions and gradually build up to more complex effects throughout the chapter.

One basic global illumination effect is ambient occlusion (AO). The technique was developed in the early 2000s by Landis [974]; at Industrial Light & Magic, to improve the quality of the environment lighting used on the computer-generated planes in the movie Pearl Harbor. Even though the physical basis for the effect includes a fair number of simplifications, the results look surprisingly plausible. This method inexpensively provides cues about shape when lighting lacks directional variation and cannot bring out object details.

# ## 11.3.1 Ambient Occlusion Theory

The theoretical background for ambient occlusion can be derived directly from the reflectance equation. For simplicity, we will first focus on Lambertian surfaces. The outgoing radiance $L_o$ from such surfaces is proportional to the surface irradiance $E$. Irradiance is the cosine-weighted integral of the incoming radiance. In general, it depends on the surface position $\mathbf{p}$ and surface normal $\mathbf{n}$. Again, for simplicity, we will assume that the incoming radiance is constant, $L_i(\mathbf{l}) = L_A$, for all incoming directions $\mathbf{l}$. This results in the following equation for computing irradiance:

```
$$ E(\mathbf{p}, \mathbf{n}) = \int_{\mathbf{l} \in \Omega} L_A(\mathbf{n} \cdot \mathbf{l}^\perp) dl = \pi L_A, $$
```

where the integration is performed over the hemisphere $\Omega$ of possible incoming directions. With the assumption of constant uniform illumination, the irradiance (and, as a result, the outgoing radiance) does not rely on the surface position or normal, and is constant across the object. This leads to a flat appearance.

Equation 11.6 does not take any visibility into account. Some directions may be blocked by other parts of the object or by other objects in the scene. These directions will have different incoming radiance, not $L_A$. For simplicity, we will assume that the incoming radiance from the blocked directions is zero. This ignores all the light that might bounce off other objects in the scene and eventually reach point $\mathbf{p}$ from such blocked directions, but it greatly simplifies the reasoning. As a result, we get the following equation, first proposed by Cook and Torrance [285, 286]:

```
$$ E(\mathbf{p}, \mathbf{n}) = L_A \int_{\mathbf{l} \in \Omega} v(\mathbf{p}, \mathbf{l})(\mathbf{n} \cdot \mathbf{l}^\perp) dl, $$
```

where $\mathbf{v}(\mathbf{p}, \mathbf{l})$ is a visibility function that equals zero if a ray cast from $\mathbf{p}$ in the direction of $\mathbf{l}$ is blocked, and one if it is not.