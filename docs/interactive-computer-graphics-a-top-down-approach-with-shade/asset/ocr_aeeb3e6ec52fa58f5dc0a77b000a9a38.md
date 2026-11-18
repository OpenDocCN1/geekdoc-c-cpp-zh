We also want

|r| = 1.

If \(\theta_i = \theta_r\), then

cos \(\theta_i\) = cos \(\theta_r\).

Using the dot product, the angle condition is

cos \(\theta_i\) = l · n = cos \(\theta_r\) = n · r.

The coplanar condition implies that we can write **r** as a linear combination of l and n:

**r** = \(\alpha\)l + \(\beta\)n.

Taking the dot product with n, we find that

n · r = \(\alpha\)l · n + \(\beta\)l · n.

We can get a second condition between \(\alpha\) and \(\beta\) from our requirement that **r** also be of unit length; thus,

1 = r · r = \(\alpha^2\) + 2\(\alpha\beta\)l · n + \(\beta^2\).

Solving these two equations, we find that

**r** = 2(l · n)n - l.

Some of the shaders we develop will use this calculation to compute a reflection vector for use in the application; others that need the reflection vector only in a shader can use the GLSL reflect function to compute it. Methods such as environment maps will use the reflected-view vector (see Exercise 5.26) that is used to determine what a viewer would see if she looked at a reflecting surface such as a highly polished sphere.

# 5.5 POLYGONAL SHADING

Assuming that we can compute normal vectors, given a set of light sources and a viewer, the lighting models that we have developed can be applied at every point on a surface. Unfortunately, even if we have simple equations to determine normal vectors, as we did in our example of a sphere (Section 5.4), the amount of computation required can be large. We have already seen many of the advantages of using polygonal models for our objects. A further advantage is that for flat polygons, we can significantly reduce the work required for shading. Most graphics systems, including