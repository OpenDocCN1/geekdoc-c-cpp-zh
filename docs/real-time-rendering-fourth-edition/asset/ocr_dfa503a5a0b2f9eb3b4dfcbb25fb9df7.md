# Chapter 9

# Physically Based Shading

> > Let the form of an object be what it may,—light, shade, and perspective will always make it beautiful.
> > —John Constable

In this chapter we cover the various aspects of physically based shading. We start with a description of the physics of light-matter interaction in Section 9.1, and in Sections 9.2 and 9.4 we show how these physics connect to the shading process. Sections 9.5 to 9.7 are dedicated to the building blocks used to construct physically based shading models, and the models themselves—covering a broad variety of material types—are discussed in Sections 9.8 to 9.12. Finally, in Section 9.13 we describe how materials are blended together, and we cover filtering methods for avoiding aliasing and preserving surface appearance.

# 9.1 Physics of Light

The interactions of light and matter form the foundation of physically based shading. To understand these interactions, it helps to have a basic understanding of the nature of light.

In physical optics, light is modeled as an electromagnetic transverse wave, a wave that oscillates the electric and magnetic fields perpendicularly to the direction of its propagation. The oscillations of the two fields are coupled. The magnetic and electric field vectors are perpendicular to each other and the ratio of their lengths is fixed. This ratio is equal to the phase velocity, which we will discuss later.

In Figure 9.1 we see a simple light wave. It is, in fact, the simplest possible—a perfect sine function. This wave has a single wavelength, denoted with the Greek letter \(\lambda\) (lambda). As we have seen in Section 8.1, the perceived color of light is strongly related to its wavelength. For this reason, a single wavelength is called _monochromatic light_, which is sometimes called “light of a single most light waves encountered in practice are polychromatic, containing many different wavelengths.

The light wave in Figure 9.1 is unusually simple in another respect. It is _linearly polarized_. This means that for a fixed point in space, the electric and magnetic fields