therefore, they can be taken randomly or uniformly spaced over the reference image domain.

If a registration software finds F′ to be the transformation relating the geometries of the images, registration error at point p_i will be

E_i = ||F(p_i) − F′(p_i)||. (9.1)

Average error

AVGE = (1/n) Σ_{i=1}^{n} E_i, (9.2)

root-mean-squared (RMS) error

RMSE = { (1/n) Σ_{i=1}^{n} E_i^2 }^{1/2}, (9.3)

or maximum error

MAXE = max_{i=1}^{n} {E_i} (9.4)

can be used to measure the accuracy of the software.

If a software is supposed to register same modality images, the creation of a simulated test image from a reference image involves an appropriate warping of the reference image [5]. The more realistic the deformation model is, the more realistic the simulation data will be [6, 7].

The process of creating simulation data in different modalities is more challenging. A deep understanding of the characteristics of the sensors capturing the images is required to convert intensities in one modality to realistic intensities in another modality. Using the characteristics of the sensors capturing the images, Keibel et al. [8] created simulation PET images from magnetic resonance (MR) images, and Gholipour et al. [9] created simulated functional MR images from anatomic MR images for validation of registration accuracy.

# 9.3 Validation Using a Gold Standard

Gold standard validation involves creating registration results that are as close as possible to true results. If a software should find the translation and rotation parameters between two images that are related by a rigid transformation, markers are left in the scene and images of the scene are captured. The images are registered without the markers and the locations of homologous markers in the images is used to determine the registration accuracy. The markers should be large enough to be visible in the images but not so large that they hide critical parts of the scene.