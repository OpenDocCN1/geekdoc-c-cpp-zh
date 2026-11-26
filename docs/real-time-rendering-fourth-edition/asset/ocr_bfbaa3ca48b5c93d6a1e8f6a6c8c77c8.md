for each sample taken through the cloud layer, but doing so quickly becomes expensive. Instead it is possible to apply the atmospheric scattering on the cloud according to a single depth representing the mean cloud depth and transmittance [743].

If cloud coverage is increased to simulate rainy weather, sunlight scattering in the atmosphere should be reduced under the cloud layer. Only light scattered through the clouds should scatter in the atmosphere under them. The illumination can be modified by reducing the sky's lighting contribution to the aerial perspective and adding scattered light back into the atmosphere [743]. The visual improvement is shown in Figure 14.32.

To conclude, cloud rendering can be achieved physically based material representation and lighting. Realistic cloud shapes and details can be achieved by using procedural noise. Finally, as presented in this section, it is also important to keep in mind the big picture, such as interactions of clouds with the sky, in order to achieve coherent visual results.

# 14.5 Translucent Surfaces

Translucent surfaces typically refer to materials having a high absorption together with low scattering coefficients. Such materials include glass, water, or the wine shown in Figure 14.2 on page 592. In addition, this section will also discuss translucent glass with a rough surface. These topics are also covered in detail in many publications [1182, 1185, 1413].

# 14.5.1 Coverage and Transmittance

As discussed in Section 5.5, a transparent surface can be treated as having a coverage represented by \(\alpha\), e.g., opaque fabric or tissue fibers hiding a percentage of what lies behind. For glass and other materials, we want to compute the transmittance, where a solid volume lets a percentage of each light wavelength pass through, acting as a filter over the background as a function of transmittance \(T_s\) (Section 14.12.1). With the output color \(c_o\), the surface radiance \(c_s\), and the background color \(c_b\), the blending operation for a transparency-as-coverage surface is

```
\(c_o = \alpha c_s + (1 - \alpha)c_b\).
(14.19)
```

In the case of a translucent surface, the blending operation will be

```
\(c_o = c_s + T_s c_b\).
(14.20)
```

where \(c_s\) contains the specular reflection of the solid surface, i.e., glass or a gel. Note that \(T_s\) is a three-valued transmittance color vector. To achieve colored translucency, one can use the dual-source color blending feature of any modern graphics API in order to specify these two output colors to blend with the target buffer color \(c_b\). Drobot [386]