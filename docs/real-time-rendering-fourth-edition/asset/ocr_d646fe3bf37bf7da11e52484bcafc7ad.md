| Radiometric Quantity: Units | Photometric Quantity: Units |
|---|---|
| radiant flux: watt (W) | luminous flux: lumen (lm) |
| irradiance: W/m² | illuminance: lux (lx) |
| radiant intensity: W/sr | luminous intensity: candela (cd) |
| radiance: W/(m²sr) | luminance: cd/m² = nit |

Table 8.2. Radiometric and photometric quantities and units.

# 8.1.3 Colorimetry

In Section 8.1. we have seen that our perception of the color of light is strongly connected to the light’s SPD (spectral power distribution). We also saw that this is not a simple one-to-one correspondence. The bottom and middle SPDs in Figure 8.3 are completely different yet are perceived as the exact same color. *Colorimetry* deals with the relationship between spectral power distributions and the perception of color.

Humans can distinguish about 10 million different colors. For color perception, the eye works by having three different types of cone receptors in the retina, with each type of receptor responding differently to various wavelengths. Other animals have varying numbers of color receptors, in some cases as many as fifteen [260]. So, for a given SPD, our brain receives only three different signals from these receptors. This is why just three numbers can be used to precisely represent any color stimulus [1707].

But just three numbers? A set of standard conditions for measuring color was proposed by the CIE (_Commission Internationale d’Eclairage_), and color-matching experiments were performed using them. In color matching, three colored lights are projected onto a white screen so that they overlap and appear as one color patch. A test color to match is projected to this patch. The test color patch is of a single wavelength. The observer can change the three colored lights using knobs calibrated to a range weighed [-1, 1] until the test color is matched. A negative weight is needed to match some test colors, and such a weight means that the corresponding light is added instead to the wavelength’s test color patch. One set of test results for three lights, called r, g, and b, is shown in Figure 8.5. The lights were almost monochromatic, with the energy distribution of each narrowly clustered around one of the following wavelengths: 645 nm for r, 526 nm for g, and 444 nm for b. The functions relating each set of matching weights to the test patch wavelengths are called _color-matching functions_.

What these functions give is a way to convert a spectral power distribution to three values. Given a single wavelength of light, the three colored light settings can be read off the graph, the knobs set, and lighting conditions created that will give an identical sensation from both patches of light on the screen. For an arbitrary spectral distribution, the color-matching functions can be multiplied by the distribution and the area under each resulting curve (i.e., the integral) gives the relative amounts