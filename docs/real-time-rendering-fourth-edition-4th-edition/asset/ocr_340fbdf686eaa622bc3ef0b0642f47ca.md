![](bbox=[0.196, 0.186, 0.765, 0.426])

Figure 14.2. Rendered wine and milk, respectively, featuring absorption and scattering at different concentrations. [Images courtesy of Narasimhan et al. [1258].)

now describe the computations involved in evaluating scattered light from a punctual light source, i.e., a light source represented by a single infinitesimal point (Section 9.4):

```
L_i(\mathbf{c}, -\mathbf{v}) = T_r(\mathbf{c}, \mathbf{p})L_o(\mathbf{p}, \mathbf{v}) + \int_{t=0}^{\|\mathbf{p}-\mathbf{c}\|} T_r(\mathbf{c}, \mathbf{c} - \mathbf{v}t)L_{scat}(\mathbf{c} - \mathbf{v}t, \mathbf{v})\sigma_s dt, \quad (14.2)
```

where $T_r(\mathbf{c}, \mathbf{x})$ is the transmittance between a given point $\mathbf{x}$ and the camera position $\mathbf{c}$ (Section 14.1.2) and $L_{scat}(\mathbf{x}, \mathbf{v})$ is the light scattered along the view ray (Section 14.1.3) at a given point $\mathbf{x}$ on the ray. The different components of the calculation are shown in Figure 14.3 and explained in the following subsections. More details about how Equation 14.2 is derived from the radiative transfer equation can be found in the course notes by Fong et al. [479].

![](bbox=[0.29, 0.68, 0.66, 0.78])

Figure 14.3. Illustration of single scattering integration from a punctual light source. Sample points along the view ray are shown in green, a phase function for one point is shown in red, and the BRDF for an opaque surface S is shown in orange. Here, l_i is the direction vector to the light center, p_light is the position of the light, p is the phase function, and the function v is the visibility term.