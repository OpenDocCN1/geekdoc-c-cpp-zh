# Chapter 11
Global Illumination

> "If it looks like computer graphics,
> it is not good computer graphics.”
> —Jeremy Birn

Radiance is the final quantity computed by the rendering process. So far, we have been using the reflectance equation to compute it:

\( L_o(\mathbf{p}, \mathbf{v}) = \int_{\in \Omega} f(\mathbf{l}, \mathbf{v}) L_i(\mathbf{p}, \mathbf{l}) (\mathbf{n} \cdot \mathbf{l})^+ d\mathbf{l}, \) (11.1)

where \( L_o(\mathbf{p}, \mathbf{v}) \) is the outgoing radiance from the surface location \( \mathbf{p} \) in the view direction \( \mathbf{v} \), \( \Omega \) is the hemisphere of directions above \( \mathbf{p} \), \( f(\mathbf{l}, \mathbf{v}) \) is the BRDF evaluated for \( \mathbf{v} \) and the current incoming direction \( \mathbf{l} \), \( L_i(\mathbf{p}, \mathbf{l}) \) is the incoming radiance into \( \mathbf{p} \) from \( \mathbf{l} \), and \( (\mathbf{n} \cdot \mathbf{l})^+ \) is the dot product between \( \mathbf{l} \) and \( \mathbf{n} \), with negative values clamped to zero.

# 11.1 The Rendering Equation

The reflectance equation is a restricted special case of the full *rendering equation*, presented by Kajiya in 1986 [846]. Different forms have been used for the rendering equation. We will use this version:

\( L_o(\mathbf{p}, \mathbf{v}) = L_e(\mathbf{p}, \mathbf{v}) + \int_{\in \Omega} f(\mathbf{l}, \mathbf{v}) L_o(r(\mathbf{p}, \mathbf{l}), -\mathbf{l}) (\mathbf{n} \cdot \mathbf{l})^+ d\mathbf{l}, \) (11.2)

where the new elements are \( L_e(\mathbf{p}, \mathbf{v}) \), which is the emitted radiance from the surface location \( \mathbf{p} \) in direction \( \mathbf{v} \), and the following replacement:

\( L_i(\mathbf{p}, \mathbf{l}) = L_o(r(\mathbf{p}, \mathbf{l}), -\mathbf{l}). \) (11.3)

This term means that the incoming radiance into location \( \mathbf{p} \) from direction \( \mathbf{l} \) is equal to the outgoing radiance from some other point in the opposite direction \( -\mathbf{l} \). In this case, the “other point” is defined by the *ray casting function* \( r(\mathbf{p}, \mathbf{l}) \). This function returns the location of the first surface point hit by a ray cast from \( \mathbf{p} \) in direction \( \mathbf{l} \). See Figure 11.1.