of a vector with itself is the square of its length. So, to find the length of any vector, we just dot it with itself and take the square root of the result.

The intermediate value that we need is $r$, the distance between the punctual light source and the currently shaded point. Besides its use in normalizing the light vector, the value of $r$ is also needed to compute the attenuation (darkening) of the light color $c_{\mathrm{light}}$ as a function of distance. This will be discussed further in the following section.

# Point/Omni Lights

Punctual lights that emit light uniformly in all directions are known as *point lights* or *omni lights*. For point lights, $c_{\mathrm{light}}$ varies as a function of the distance $r$, with the only source of variation being the distance attenuation mentioned above. Figure 5.5 shows why this darkening occurs, using similar geometric reasoning as the demonstration of the cosine factor in Figure 5.4. At a given surface, the spacing between rays from a point light is proportional to the distance from the surface to the light. Unlike the cosine factor in Figure 5.4, this spacing increase happens along both dimensions of the surface, so the ray density (and thus the light color $c_{\mathrm{light}}$) is proportional to the inverse square distance $1/r^2$. This enables us to specify the spatial variation in $c_{\mathrm{light}}$ with a single light property, $c_{\mathrm{light}_0}$, which is defined as the value of $c_{\mathrm{light}}$ at a fixed reference distance $r_0$:

$$c_{\mathrm{light}}(r)=c_{\mathrm{light}_0}\left(\frac{r_0}{r}\right)^2 \tag{5.11}$$

Equation 5.11 is often referred to as *inverse-square light attenuation*. Although technically the correct distance attenuation for a point light, there are some issues that make this less than ideal for practical shading use.

The first issue occurs at relatively small distances. As the value of $r$ tends to 0, the value of $c_{\mathrm{light}}$ will increase in an unbounded manner. When $r$ reaches 0, we will have a divide-by-zero singularity. To address this, one common modification is to add a small value $\epsilon$ to the denominator [861]:

$$c_{\mathrm{light}}(r)=c_{\mathrm{light}_0}\frac{r_0^2}{r^2+\epsilon} \tag{5.12}$$

The exact value used for $\epsilon$ depends on the application; for example, the Unreal game engine uses $\epsilon=1\text{ cm}$ [861].

An alternative modification, used in the CryEngine [159] and Frostbite [960] game engines, is to clamp $r$ to a minimum value $r_{\min}$:

$$c_{\mathrm{light}}(r)=c_{\mathrm{light}_0}\left(\frac{r_0}{\max(r,r_{\min})}\right)^2 \tag{5.13}$$

Unlike the somewhat arbitrary $\epsilon$ value used in the previous method, the value of $r_{\min}$ has a physical interpretation: the radius of the physical object emitting the light. Values of $r$ smaller than $r_{\min}$ correspond to the shaded surface penetrating inside the physical light source, which is impossible.