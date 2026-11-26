| Symbol | Description | Unit |
| :--- | :--- | :--- |
| \(\sigma_a\) | Absorption coefficient | \(m^{-1}\) |
| \(\sigma_s\) | Scattering coefficient | \(m^{-1}\) |
| \(\sigma_t\) | Extinction coefficient | \(m^{-1}\) |
| \(\rho\) | Albedo | unitless |
| \(p\) | Phase function | \(sr^{-1}\) |

Table 14.1. Notation used for scattering and participating media. Each of these parameters can depend on the wavelength (i.e., RGB) to achieve colored light absorption or scattering. The units of the phase function are inverse steradians (Section 8.1.1).

on the particles that constitute the participating media. Multiple scattering tracks many bounces per light path and so is much more complex [243, 479]. Results with and without multiple scattering can be seen in Figure 14.51 on page 646. Symbols and units used to represent the participating media properties in scattering equations are presented in Table 14.1. Note that many of the quantities in this chapter, such as \(\sigma_a\), \(\sigma_s\), \(\sigma_t\), \(\rho\), \(v\), and \(T_r\) are wavelength-dependent, which in practice means that they are RGB quantities.

# 14.1.1 Participating Media Material

There are four types of events that can affect the amount of radiance propagating along a ray through a medium. These are illustrated in Figure 14.1 and summarized as:

+   • **Absorption** (function of \(\sigma_a\))—Photons are absorbed by the medium’s matter and transformed into heat or other forms of energy.

+   • **Out-scattering** (function of \(\sigma_s\))—Photons are scattered away by bouncing off particles in the medium matter. This will happen according to the phase function \(p\) describing the distribution of light bounce directions.

+   • **Emission**—Light can be emitted when media reaches a high heat, e.g., a fire’s black-body radiation. For more details about emission, please refer to the course notes by Fong et al. [479].

+   • **In-scattering** (function of \(\sigma_s\))—Photons from any direction can scatter into the current light path after bouncing off particles and contribute to the final radiance. The amount of light in-scattered from a given direction also depends on the phase function \(p\) for that light direction.

To sum up, adding photons to a path is a function of in-scattering \(\sigma_s\) and emission. Removing photons is a function of extinction \(\sigma_t = \sigma_a + \sigma_s\), representing both absorption and out-scattering. As explained by the radiative transfer equation, the