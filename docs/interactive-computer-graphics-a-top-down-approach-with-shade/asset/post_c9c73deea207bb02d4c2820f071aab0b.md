
![](img/35e619ad054ed9864569136343c33f02_601_0.png)

FIGURE 11.12 Closed environment with four objects and a light source.

energy, an energy-based approach can provide an alternative to ray tracing. Consider the closed environment shown in Figure 11.12. We see some surfaces that define the closed environment, some objects, and a light source inside. Physically, all these surfaces, including the surface of the light source, can be modeled in the same way. Although each one may have different parameters, each obeys the same physical laws. Any surface can absorb some light and reflect some light. Any surface can be an emitter of light. From the ray-tracing perspective, we can say that the shades that we see are the result of an infinite number of rays bouncing around the environment, starting with sources and not ending until all the energy has been absorbed. However, when we look at the scene, we see the steady state; that is, we see each surface having its own shades. We do not see how the rays have bounced around; we see only the end result. The energy approach allows us to solve for this steady state directly, thus avoiding tracing many rays through many reflections.

![](img/35e619ad054ed9864569136343c33f02_601_1.png)

FIGURE 11.13 A simple surface.

Let's consider just one surface, as shown in Figure 11.13. We see rays of light entering from many directions and other rays emerging, also possibly in all directions. The light leaving the surface can have two components. If the surface is a light source, then some fraction of the light leaving the surface is from emission. The rest of the light is the reflection of incoming light from other surfaces. Hence, the incoming light also consists of emissions and reflections from other surfaces.

We can simplify the analysis by considering two arbitrary points p and p', as shown in Figure 11.14. If we look at the light arriving at and leaving the point p, the energy must balance. Thus, the emission of energy, if there is a source at p, and the reflected light energy must equal the incoming light energy from all possible points p'. Let i(p, p') be the intensity of light leaving the point p' and arriving at the point p. The rendering equation

```
\hat{i}(\mathbf{p}, \mathbf{p}') = v(\mathbf{p}, \mathbf{p}') (\epsilon(\mathbf{p}, \mathbf{p}') + \int \rho(\mathbf{p}, \mathbf{p}', \mathbf{p}'') i(\mathbf{p}'', \mathbf{p}') d\mathbf{p}'')
```

![](img/35e619ad054ed9864569136343c33f02_601_2.png)

FIGURE 11.14 Light from p' arriving at p.

expresses this balance. The intensity leaving p' consists of two parts. If p' is an emitter of light (a source), there is a term \epsilon(\mathbf{p}, \mathbf{p}') in the direction of p. The second term is the contribution from reflections from every possible point (p'') that are reflected at p' in the direction of p. The reflection function \rho(\mathbf{p}, \mathbf{p}', \mathbf{p}'') characterizes the material properties at p'. The term v(\mathbf{p}, \mathbf{p}') has two possible values. If there is an opaque surface between p and p', then the surface occludes p' from p and no light from p' reaches p. In this case, v(\mathbf{p}, \mathbf{p}') = 0. Otherwise, we must account for the effect of the distance between p and p' and

```
v(\mathbf{p}, \mathbf{p}') = \frac{1}{r^2}
```

where r is the distance between the two points.

Although the form of the rendering equation is wonderfully simple, solving it is not an easy task. The main difficulty is the dimensionality. Because p and p' are points in three-dimensional space, (p, p') has six variables and ρ has nine. In addition, we have not included an additional variable for the wavelength of light, which would be necessary to work with color.

There have been some efforts to solve a general form of the rendering equation by numerical methods. Most of these have been Monte Carlo methods that are somewhat akin to stochastic sampling. Recently, photon mapping has become a viable approach. Photon mapping follows individual photons, the carriers of light energy, from when they are produced at the light sources to when they are finally absorbed by surfaces in the scene. Photons typically go through multiple reflections and transmissions from creation to final absorption. The potential advantage of this approach is that it can handle complex lighting of the sort that characterizes real-world scenes.

Although we argued when we discussed ray tracing that, because such a small percentage of light emitted from sources reaches the viewer, tracing rays from a source is inefficient, photon mapping uses many clever strategies to make the process computationally feasible. In particular, photon mapping uses a conservation of energy approach combined with Monte Carlo methods. For example, consider what happens when light strikes a diffuse surface. As we have seen, the reflected light is diffused in all directions. In photon mapping, when a photon strikes a diffuse surface, a photon can be reflected or absorbed. Whether the photon is absorbed or not—and the specified angle of reflection, if it is reflected—is determined stochastically in a manner that yields the correct results on the average. Thus, what happens to two photons that strike a surface at the same place and with the same angle of incidence can be very different. The more photons that are generated from sources, the greater the accuracy—but at the cost of tracing more photons.

There are special circumstances that simplify the rendering equation. For example, for perfectly specular surfaces, the reflection function is nonzero only when the angle of incidence equals the angle of reflection and the vectors lie in the same plane. Under these circumstances, ray tracing can be looked at as a method for solving the rendering equation.

The other special case that leads to a viable rendering method occurs when all surfaces are perfectly diffuse. In this case, the amount of light reflected is the same in all directions. Thus, the intensity function depends only on p. We examine this case in the next section.

## 11.5 RADIOSITY

One way to simplify the rendering equation is to consider an environment in which all the surfaces are perfectly diffuse reflectors. Because a perfectly diffuse surface looks the same to all viewers, the corresponding BRDF is far simpler than the general cases considered by the rendering equation.

Note, however, that although a perfectly diffuse surface reflects light equally in all directions, even if the surface is flat, it can show variations in shading that are not shown when we render using the modified Phong lighting model. Suppose that

![](img/35e619ad054ed9864569136343c33f02_603_0.png)

FIGURE 11.15 Simple scene with diffuse surfaces.

we have a simple scene, such as that shown in Figure 11.15, in which all the surfaces are perfectly diffuse. If we render this scene with a distant light source, each polygon surface is rendered as a single color. If this were a real scene, however, some of the diffuse reflections from the red wall would fall on the white wall, causing red light to be added to the white light reflected from those parts of the white wall that are near the red wall. Diffuse light reflected from the white wall would have a similar effect on the red wall. Our simple shading model has not considered these diffuse-diffuse interactions.

An ideal global renderer would capture these interactions. The radiosity method can approximate them very well using an energy approach that was originally used for solving problems in heat transfer.

The basic radiosity method breaks up the scene into small flat polygons, or patches, each of which can be assumed to be perfectly diffuse and renders in constant shade. First we must find these shades. Once we have found them, we have effectively assigned a color to each patch that is independent of the viewer. Effectively, we have assigned colors to a set of polygon patches in a three-dimensional environment. We can now place the viewer wherever we wish and render the scene in a conventional manner, using a pipeline renderer.

### 11.5.1 The Radiosity Equation

Let's assume our scene consists of n patches numbered from 1 to n. The radiosity of patch i, bi, is the light intensity (energy/unit time) per unit area leaving the patch. Typically, the radiosity would be measured in units such as watts/meter^2. As we are measuring intensity at a fixed wavelength, we can think of a radiosity function bi(λ) that determines the color of patch i. Suppose that patch i has area ai. Because we have assumed that each patch is a perfectly diffuse surface, the total intensity leaving patch i is bi ai. Following reasoning similar to that which we used to derive the rendering equation, the emitted intensity consists of an emissive component, also assumed to be constant across the patch, and a reflective component due to the intensities of all other patches whose light strikes patch i, and we obtain the equation

b_i a_i = e_i a_i + \rho_i \sum_{j=1}^n f_{ij} b_j a_j,
