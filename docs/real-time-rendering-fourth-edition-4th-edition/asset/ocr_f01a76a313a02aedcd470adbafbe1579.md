![](bbox=[0.18, 0.18, 0.78, 0.35])

Figure 23.13. A possible implementation of the depth pipeline, where z-interpolate simply computes the depth value using interpolation. (Illustration after Andersson et al. [46].)

# 23.7 Depth Culling, Testing, and Buffering

In this section, we will cover everything that has to do with depth, including resolution, testing, culling, compression, caching, buffering, and early-z.

Depth resolution is important because it helps avoid rendering errors. For example, say you modeled a sheet of paper and placed it on a desk, ever so slightly above the desk's surface. With precision limits of the z-depths computed for the desk and paper, the desk can poke through the paper at various spots. This problem is sometimes called z-fighting. Note that if the paper were placed exactly at the same height as the desk, i.e., the paper and desk were made coplanar, then there would be no right answer without additional information about their relationship. This problem is due to poor modeling and cannot be resolved by better z precision.

As we saw in Section 2.5.2, the z-buffer (also called the depth buffer) can be used to resolve visibility. This kind of buffer typically has 24 bits or 32 bits per pixel (or sample), and may use floating point or fixed-point representations [1472]. For orthographic viewing, the distance values are proportional to the z-values, and so a uniform distribution is obtained. However, for perspective viewing, the distribution is nonuniform, as we have seen on pages 99-102. After applying the perspective transform (Equations 4.74 or 4.76), a division by the w-component is required (Equation 4.72). The depth component then becomes pz = qz/qw, where q is the point after multiplication by the projection matrix. For fixed-point representations, the value pz = qz/qw is mapped from its valid range (e.g., [0, 1] for DirectX) to the integer range [0, 2^b - 1] and is stored in the z-buffer, where b is the number of bits. See pages 99-102 for more information about depth precision.

The hardware depth pipeline is shown in Figure 23.13. The main goal of this pipeline is to test each incoming depth, generated when rasterizing a primitive, against the depth buffer, and possibly to write the incoming depth to the depth buffer if the