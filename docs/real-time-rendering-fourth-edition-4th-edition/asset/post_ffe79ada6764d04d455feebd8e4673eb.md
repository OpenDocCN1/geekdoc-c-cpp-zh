
![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_337_0.png)

Figure 9.19. Reflection at a planar surface. The light vector l is reflected around the normal n in order to generate r. First, l is projected onto n, and we get a scaled version of the normal: (n · l)n. We then negate l, and add two times the projected vector to obtain the reflection vector.

As discussed in Section 9.1.3, reflection and refraction are affected by the refractive index of the two substances on either side of the plane. We will continue to use the notation from that discussion. The value n1 is the refractive index of the substance “above” the interface, where incident and reflected light propagate, and n2 is the refractive index of the substance “below” the interface, where the refracted light propagates.

The Fresnel equations describe the dependence of F on \(\theta_i\), n1, and n2. Rather than present the equations themselves, which are somewhat complex, we will describe their important characteristics.

## 9.5.1 External Reflection

External reflection is the case where n1 < n2. In other words, the light originates on the side of the surface where the refractive index is lower. Most often, this side contains air, with a refractive index of approximately 1.003. We will assume n1 = 1 for simplicity. The opposite transition, from object to air, is called internal reflection and is discussed later in Section 9.5.3.

For a given substance, the Fresnel equations can be interpreted as defining a reflectance function \(F(\theta_i)\), dependent only on incoming light angle. In principle, the value of \(F(\theta_i)\) varies continuously over the visible spectrum. For rendering purposes its value is treated as an RGB vector. The function \(F(\theta_i)\) has the following characteristics:

- When \(\theta_i = 0^\circ\), with the light perpendicular to the surface (l = n), \(F(\theta_i)\) has a value that is a property of the substance. This value, F0, can be thought of as the characteristic specular color of the substance. The case when \(\theta_i = 0^\circ\) is called normal incidence.
- As \(\theta_i\) increases and the light strikes the surface at increasingly glancing angles, the value of \(F(\theta_i)\) will tend to increase, reaching a value of 1 for all frequencies (white) at \(\theta_i = 90^\circ\).

Figure 9.20 shows the \(F(\theta_i)\) function, visualized in several different ways, for several substances. The curves are highly nonlinear—they barely change until \(\theta_i = 75^\circ\) or so, and then quickly go to 1. The increase from \(F_0\) to 1 is mostly monotonic, though some substances (e.g., aluminum in Figure 9.20) have a slight dip just before going to white.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_338_0.png)

Figure 9.20. Fresnel reflectance \(F\) for external reflection from three substances: glass, copper, and aluminum (from left to right). The top row has three-dimensional plots of \(F\) as a function of wavelength and incidence angle. The second row shows the spectral value of \(F\) for each incidence angle converted to RGB and plotted as separate rows for each color channel. The curves for glass are concave, as its Fresnel reflectance is colorless. In the third row, the R, G, and B curves are plotted against the sine of the incidence angle, to account for the foreshortening shown in Figure 9.21. The same x-axis is used for the strips in the bottom row, which show the RGB values as colors.

In the case of mirror reflection, the outgoing or view angle is the same as the incidence angle. This means that surfaces that are at a glancing angle to the incoming light—with values of \(\theta_c\) close to \(90^\circ\)—are also at a glancing angle to the eye. For this reason, the increase in reflectance is primarily seen at the edges of objects. Furthermore, the parts of the surface that have the strongest increase in reflectance are foreshortened from the camera’s perspective, so they occupy a relatively small number of pixels. To show the different parts of the Fresnel curve proportionally to their visual prominence, the Fresnel reflectance graphs and color bars in Figure 9.22 and the lower half of Figure 9.20 are plotted against \(\sin(\theta_i)\) instead of directly against \(\theta_i\). Figure 9.21 illustrates why \(\sin(\theta_i)\) is an appropriate choice of axis for this purpose.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_339_0.png)

Figure 9.21. Surfaces tilted away from the eye are foreshortened. This foreshortening is consistent with projecting surface points according to the sine of the angle between v and n (for mirror reflection this is the same as the incidence angle). For this reason, Fresnel reflectance is plotted against the sine of the incidence angle in Figures 9.20 and 9.22.

From this point, we will typically use the notation \(F(\mathbf{n}, \mathbf{l})\) instead of \(F(\theta_i)\) for the Fresnel function, to emphasize the vectors involved. Recall that \(\theta_i\) is the angle between the vectors \(\mathbf{n}\) and \(\mathbf{l}\). When the Fresnel function is incorporated as part of a BRDF, a different vector is often substituted for the surface normal \(\mathbf{n}\). See Section 9.8 for details.

The increase in reflectance at glancing angles is often called the *Fresnel effect* in rendering publications (in other fields, the term has a different meaning relating to transmission of radio waves). You can see the Fresnel effect for yourself with a short experiment. Take a smartphone and sit in front of a bright area, such as a computer monitor. Without turning it on, first hold the phone close to your chest, look down at it, and angle it slightly so that its screen reflects the monitor. There should be a relatively weak reflection of the monitor on the phone screen. This is because the normal-incidence reflectance of glass is quite low. Now raise the smartphone up so that it is roughly between your eyes and the monitor, and again angle its screen to reflect the monitor. Now the reflection of the monitor on the phone's screen should be almost as bright as the monitor itself.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_340_0.png)

Figure 9.22. Schlick's approximation to Fresnel reflectance compared to the correct values for external reflection from six substances. The top three substances are the same as in Figure 9.20: glass, copper, and aluminum (from left to right). The bottom three substances are chromium, iron, and zinc. Each substance has an RGB curve plot with solid lines showing the full Fresnel equations and dotted lines showing Schlick's approximation. The upper color bar under each curve plot shows the result of the full Fresnel equations, and the lower color bar shows the result of Schlick's approximation.

Besides their complexity, the Fresnel equations have other properties that makes their direct use in rendering difficult. They require refractive index values sampled over the visible spectrum, and these values may be complex numbers. The curves in Figure 9.20 suggest a simpler approach based on the characteristic specular color $F_0$. Schlick [1568] gives an approximation of Fresnel reflectance:

$F(\mathbf{n}, \mathbf{l}) \approx F_0 + (1 - F_0)(1 - (\mathbf{n} \cdot \mathbf{l}))^5.$ (9.16)

This function is an RGB interpolation between white and $F_0$. Despite this simplicity, the approximation is reasonably accurate.

Figure 9.22 contains several substances that diverge from the Schlick curves, exhibiting noticeable "dips" just before going to white. In fact, the substances in the bottom row were chosen because they diverge from the Schlick approximation to an especially large extent. Even for these substances the resulting errors are quite subtle, as shown by the color bars at the bottom of each plot in the figure. In the rare cases where it is important to precisely capture the behavior of such materials, an alternative approximation given by Gulbrandsen [623] can be used. This approximation can achieve a close match to the full Fresnel equations for metals, though it is more
