the ambient occlusion factor \( k_A \) with a new factor \( k'_A \):

\( k'_A = \frac{k_A}{1 - \rho_{as}(1 - k_A)} \).
(11.13)

This equation will tend to brighten the ambient occlusion factor, making it visually closer to the result of a full global illumination solution, including interreflections. The effect is highly dependent on the value of \( \rho_{as} \). The underlying approximation assumes that the surface color is the same in the proximity of the shaded point, to produce an effect somewhat like color bleeding. Hoffman and Mitchell [755] use this method to illuminate terrain with sky light.

A different solution is presented by Jimenez et al. [835]. They perform full, offline path tracing for a number of scenes, each lit by a uniformly white, infinitely distant environment map to obtain occlusion values that properly take interreflections into account. Based on these examples, they fit cubic polynomials to approximate the function \( f \) that maps from the ambient occlusion value \( k_A \) and subsurface albedo \( \rho_{as} \) to the occlusion value \( k'_A \), which is brightened by the interreflected light. Their method also assumes that the albedo is locally constant, and the color of the incident bounced light can be derived based on the albedo at a given point.

# 11.3.4 Precomputed Ambient Occlusion

Calculation of the ambient occlusion factors can be time consuming and is often performed offline, prior to rendering. The process of precomputing any lighting-related information, including ambient occlusion, is often called *baking*.

The most common way of precomputing ambient occlusion is via Monte Carlo methods. Rays are cast and checked for intersections with the scene and Equation 11.8 is evaluated numerically. For example, say we pick \( N \) random directions \( \mathbf{l} \) uniformly distributed over the hemisphere around the normal \( \mathbf{n} \), and trace rays in these directions. Based on the intersection results, we evaluate the visibility function \( v \). The ambient occlusion can then be computed as

\( k_A = \frac{1}{N} \sum_i^N v(\mathbf{l}_i)(\mathbf{n} \cdot \mathbf{l}_i)^+ \).
(11.14)

When calculating ambient obscurity, the cast rays can be restricted to a maximum distance, and the value of \( v \) is based on the intersection distance found.

The computation of ambient occlusion or obscrance factors includes a cosine weighting factor. While it can be included directly, as in Equation 11.14, the more efficient way to incorporate this weighting factor is by means of importance sampling. Instead of casting rays uniformly over the hemisphere and cosine-weighting the results, the distribution of ray directions is cosine weighted. In other words, rays are more likely to cast closer to the direction of the surface normal, since the results from such directions are likely to matter more. This sampling scheme is called *Malley's method*.