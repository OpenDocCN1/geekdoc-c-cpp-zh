
![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_313_0.png)

Figure 8.16. A scene from the game *Uncharted 4*. The screenshot on top has no color grading. The other two screenshots above have a color grading operator applied. An extreme color grading operation was applied by a colorist to create the look applied for the final image. In the bottom left screenshot, the color grading was applied to the display-referred (post-tone-mapping) image, and in the bottom right screenshot, it was applied to the scene-referred (pre-tone-mapping) image. (UNCHARTED 4 A Thief’s End ©/™ 2016 SIE. Created and developed by Naughty Dog LLC.)

In a later publication, Selan [1602] distinguishes between two ways to perform color grading. In one approach, color grading is performed on display-referred image data. In the other, the color grading operations are performed on scene-referred data that is previewed through a display transform. Although the display-referred color grading approach is easier to set up, grading scene-referred data can produce higher-fidelity results.

When real-time applications first adopted color grading, the display-referred approach was predominant [756, 856]. However, the scene-referred approach has since been gaining traction [198, 497, 672] due to its higher visual quality. See Figure 8.16. Applying color grading to scene-referred data also provides the opportunity to save some computation by baking the tone-mapping curve into the grading LUT [1972], as done in the game *Uncharted 4* [1098].

Before LUT lookup, scene-referred data must be remapped to the range [0,1] [1601]. In the Frostbite engine [497] the perceptual quantizer OETF is used for this purpose, though simpler curves could be used. Duiker [392] uses a log curve, and Hable [635] recommends using a square root operator applied once or twice. Hable [635] presents a good overview of common color grading operations and implementation considerations.

## Further Reading and Resources

For colorimetry and color science, the “bible” is Color Science by Wyszecki and Stiles [1934]. Other good colorimetry references include Measuring Colour by Hunt [789] and Color Appearance Models by Fairchild [456].

Selan’s white paper [1602] gives a good overview of image reproduction and the “scene to screen” problem. Readers who want to learn still more about this topic will find The Reproduction of Colour by Hunt [788] and Digital Color Management by Giorgianni and Madden [557] to be excellent references. The three books in the Ansel Adams Photography Series [9, 10, 11], especially The Negative, provide an understanding of both the art and science of traditional photography and contain the theory and practice of image reproduction to this day. Finally, the book Color Imaging: Fundamentals and Applications by Reinhard and others [1489] gives a thorough overview of the whole area of study.

## Chapter 9

## Physically Based Shading

> > Let the form of an object be what it may,—light, shade, and perspective will always make it beautiful.
> > —John Constable

In this chapter we cover the various aspects of physically based shading. We start with a description of the physics of light-matter interaction in Section 9.1, and in Sections 9.2 and 9.4 we show how these physics connect to the shading process. Sections 9.5 to 9.7 are dedicated to the building blocks used to construct physically based shading models, and the models themselves—covering a broad variety of material types—are discussed in Sections 9.8 to 9.12. Finally, in Section 9.13 we describe how materials are blended together, and we cover filtering methods for avoiding aliasing and preserving surface appearance.

### 9.1 Physics of Light

The interactions of light and matter form the foundation of physically based shading. To understand these interactions, it helps to have a basic understanding of the nature of light.

In physical optics, light is modeled as an electromagnetic transverse wave, a wave that oscillates the electric and magnetic fields perpendicularly to the direction of its propagation. The oscillations of the two fields are coupled. The magnetic and electric field vectors are perpendicular to each other and the ratio of their lengths is fixed. This ratio is equal to the phase velocity, which we will discuss later.

In Figure 9.1 we see a simple light wave. It is, in fact, the simplest possible—a perfect sine function. This wave has a single wavelength, denoted with the Greek letter \(\lambda\) (lambda). As we have seen in Section 8.1, the perceived color of light is strongly related to its wavelength. For this reason, a single wavelength is called _monochromatic light_, which is sometimes called “light of a single wavelength.” Most light waves encountered in practice are polychromatic, containing many different wavelengths.

The light wave in Figure 9.1 is unusually simple in another respect. It is _linearly polarized_. This means that for a fixed point in space, the electric and magnetic fields

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_317_0.png)

Figure 9.1. Light, an electromagnetic transverse wave. The electric and magnetic field vectors oscillate at 90° to each other and to the direction of propagation. The wave shown in the figure is the simplest possible light wave. It is both monochromatic (has a single wavelength λ) and linearly polarized (the electric and magnetic fields each oscillate along a single line).

each move back and forth along a line. In contrast, in this book we focus on unpolarized light, which is much more prevalent. In unpolarized light the field oscillations are spread equally over all directions perpendicular to the propagation axis. Despite their simplicity, it is useful to understand the behavior of monochromatic, linearly polarized waves, since any light wave can be factored into a combination of such waves.

If we track a point on the wave with a given phase (for example, an amplitude peak) over time, we will see it move through space at a constant speed, which is the wave’s *phase velocity*. For a light wave traveling through a vacuum, the phase velocity is c, commonly referred to as the speed of light, about 300,000 kilometers per second.

In Section 8.1.1 we discussed the fact that for visible light, the size of a single wavelength is in the range of approximately 400–700 nanometers. To give some intuition for this length, it is about a third to a fifth of the width of a single thread of spider silk, which is itself quite thin. A different way to think about light is as a ray. In Section 9.2, in optics it is often useful to talk about the size of features relative to light wavelength. In this case we would say that the width of a spider silk thread is about 2X–3X (2–3 light wavelengths), and the width of a hair is about 100X–200X.

Light waves carry energy. The density of energy flow is equal to the product of the magnitudes of the electric and magnetic fields, which is—since the magnitudes are proportional to each other—proportional to the squared magnitude of the electric field. We focus on the electric field since it affects matter much more strongly than the magnetic field. In rendering, we are concerned with the *average energy flow over time*, which is proportional to the squared wave amplitude. This average energy flow density is the *irradiance*, denoted with the letter E. Irradiance and its relation to other light quantities were discussed in Section 8.1.1.

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_318_0.png)

Figure 9.2. On the left visible light wavelengths are shown relative to a single thread of spider silk, which is a bit over 1 micron in width. On the right a similar thread of spider silk is shown next to a human hair, to give some additional context. (Image courtesy of University of Rochester.)

Light waves combine linearly. The total wave is the sum of the component waves. However, since irradiance is proportional to the square of the amplitudes, this would seem to lead to a paradox. For example, would summing two equal waves not lead to a “1 + 1 = 4” situation for irradiance? And since irradiance measures energy flow, would this not violate conservation of energy? The answers to these two questions are “sometimes” and “no,” respectively.

To illustrate, we will look at a simple case: The addition of n monochromatic waves, identical except for phase \( E_j \). The amplitude of each of the n waves is \( a \). As mentioned earlier, the irradiance \( E_1 \) of each wave is proportional to \( a^2 \), or in other words \( E_1 = k a^2 \) for some constant \( k \). Figure 9.3 shows three example scenarios for this case. On the left, the waves all line up with the same phase and reinforce each other. The combined wave irradiance is

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_318_1.png)

Figure 9.3. Three scenarios where n monochromatic waves with the same frequency, polarization, and amplitude are added together. From left to right: constructive interference, destructive interference, and incoherent addition. In each case, the amplitude and irradiance of the combined wave (bottom) is shown relative to the n original waves (top).
