![](bbox=[0.196, 0.192, 0.775, 0.342])

Figure 14.33. Translucency with different absorption factors through multiple layers of a mesh [115]. (Images courtesy of Louis Bavoil [115].)

presents the different blending operations that can be used depending on whether, for a given surface, reflection and transmittance are colored or not.

In the general case, it is possible to use a common blending operation for coverage and translucency specified together [1185]. The blend function to use in this case is

$$c_o = \alpha(c_s + \mathbf{T}_c c_b) + (1 - \alpha)c_b.$$ (14.21)

When the thickness varies, the amount of light transmitted can be computed using Equation 14.3, which can be simplified to

$$\mathbf{T}_r = e^{-\boldsymbol{\sigma}_t d},$$ (14.22)

where d is the distance traveled through the material volume. The physical extinction parameter $\sigma_t$ represents the rate at which light drops off as it travels through the medium. For intuitive authoring by artists, Bavoil [115] sets the target color $\mathbf{t}_c$ to be the amount of transmittance at some given distance d. Then extinction $\sigma_t$ can be recovered as

$$\sigma_t = \frac{-\log(\mathbf{t}_c)}{d}.$$ (14.23)

For example, with target transmittance color $\mathbf{t}_c = (0.3, 0.7, 0.1)$ and distance d = 4.0 meters, we recover

$$\sigma_t = \frac{1}{4}(-\log 0.3, -\log 0.7, -\log 0.1) = (0.3010, 0.0892, 0.5756).$$ (14.24)

Note that a transmittance of 0 needs to be handled as a special case. A solution is to subtract a small epsilon, e.g., 0.000001, from each component of $\mathbf{T}_r$. The effect of color filtering is shown in Figure 14.33.

In the case of an empty shell mesh whose surface consists of a single thin layer of translucent material, the background color should be occluded as a function of