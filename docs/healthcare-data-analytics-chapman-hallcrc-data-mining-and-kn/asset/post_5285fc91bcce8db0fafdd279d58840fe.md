
![](img/50a51346ec471db6f667fc996890a01c_187_0.png)

FIGURE 5.24: Typical processing pipeline for rs-fMRI processing.

## 5.6.1 Preprocessing of rs-fMRI

The overall processing pipeline for rs-fMRI analysis is shown in Figure 5.24. Each step in the preprocessing and the analysis stage will be discussed in subsequent subsections.

### 5.6.1.1 Slice Acquisition Time Correction

In rs-fMRI, a series of whole-brain 3D images are obtained over a period of 5 to 15 minutes, with each 3D brain image acquired with an approximate duration of 2 seconds. Each 3D brain image in turn is acquired as a stack of 2D images, i.e., the 3D image is not acquired in one instant but slice by slice over 2 seconds. Depending on the order of slices during acquisition, each slice will have a time shift relative to the other slices. This lag can be compensated by shifting the time courses by the difference in acquisition times with respect to a reference slice as shown in Figure 5.25. A fast implementation of shift in time domain is achieved by multiplication in the Fourier domain. A shift of \(\delta\) in a signal x is achieved by transforming the signal to the Fourier domain, multiplying with a constant \(e^{-j\omega\delta}\) and transforming it back to the time domain.

\(x(n - \delta) = F^{-1}\{X(\omega)e^{-j\omega\delta}\}\) (5.55)

Boundary effects are minimized by making the signal circular by adding a linear trend of length \((2^M - N)\) from the initial to the final sample, where M is the n-point FFT used.

### 5.6.1.2 Motion Correction

Since the acquisition of multiple 3D images occurs over several minutes, the participant in the scanner is likely to move, introducing motion artifacts. Submillimeter motion can have profound effects in estimating brain activation, especially near the edges. Even when the participant is very compliant, small motions can occur while breathing. In addition, since the brain is bathed in CSF within the skull, certain regions in the brain move with every cardiac pulse. Motion effects are worsened in pediatric participants, participants with motor problems (such as Parkinson’s disease, epilepsy), and participants with psychiatric problems. The typical method to compensate for motion is to register every 3D brain image to the first brain image (or any one reference image). Registration is a process that finds the best match between two images by translations, rotations, shear, and warp (detailed discussion of registration is beyond the scope of this text). Since we expect motion to not cause shear or warp, rigid registration (allowing position shifting with only translation and rotations to find the best match) is performed between every image and the reference image to compensate for motion. Motion correction for a typical scan is shown in Figure 5.26. It can be seen from panels (c) and (d), that the residuals after motion correction are reduced. The six parameters of registration (3 rotations and 3 translations) are shown in panels (d) and (e). Registration-based motion correction only compensates for motion that occurs between acquisitions of two 3D brain images and does not correct for motion that occurs within acquisition of a single brain volume, which is not uncommon.

![](img/50a51346ec471db6f667fc996890a01c_188_0.png)

FIGURE 5.25: Slice time correction: (a) Time course acquired from Slice B (black solid line) is resampled at the same time as Slice A (reference slice) to produce the new shifted time course (black dotted line). In (b) BOLD corresponds to blood oxygen level dependent.

### 5.6.1.3 Registration to High Resolution Image

Since fMRI acquisitions are low resolution in space, it is often registered to a high-resolution T1-weighted image of the same subject. This aids to map anatomical landmarks onto the fMRI data and also map functional activation and connectivity onto the higher-resolution image. This registration is again using a rigid constraint (only position shifting with translation and rotation) since the images are from the same subject and hence do not have any shape or size difference. (There may be minor differences in shape due to distortion of fMRI acquisitions but these differences are typically ignored or corrected using methodologies that are irrelevant to the current scope.) An example of registration to a high-resolution image is shown in Figure 5.27.

![](img/50a51346ec471db6f667fc996890a01c_189_0.png)

FIGURE 5.26: Motion correction: Raw images of the first time point (a) and the last time point (b) in an example acquisition. Though the raw images show little difference, the difference in the two images is large as seen in (c) before motion correction and this difference is reduced after motion correction (d). An example of estimated translations and rotations of the images over time is shown in (e) and (f).

![](img/50a51346ec471db6f667fc996890a01c_189_1.png)

FIGURE 5.27: Registration to high resolution structural image. EPI image (a) is not always acquired with the same orientation as the high resolution structural image (b). Rigid registration between the two brings the rs-fMRI images in register with high resolution structural image as shown in (c).

### 5.6.1.4 Registration to Atlas

Labeling a region in the brain for each participant becomes tedious. To aid automated labeling, atlases (labeled average or typical brains) are available. Once the participant's brain is registered to an atlas brain, all the labels available on the atlas can be projected on the participant's brain. The registration in this case will be nonlinear and include shear and warp. A typical registration to an atlas is shown in Figure 5.28. Accurate registration is difficult since morphology and landmarks may not match between the participant and the atlas. Several registration methods have been proposed and it is an area of active research. It is to be noted at this point that anatomical registration does not mean functional registration, i.e., even when there is a perfect anatomical match in the spatial location between two subjects, the functional characteristic may be different for the two subjects at that location.

![](img/50a51346ec471db6f667fc996890a01c_190_0.png)

FIGURE 5.28: Registration of high resolution structural image (a) to atlas image (b) to produce a transformed structural image in atlas space (c). The same transformation can be applied to rs-fMRI images as shown in (d), thus taking the individual functional image to atlas space.

### 5.6.1.5 Physiological Noise Removal

Besides neuronal activity, signal fluctuations in fMRI data is caused by several noise sources. System noise is introduced by the electronics used to measure the magnetic signals. Several non-neuronal physiological activities such as cardiac activity and breathing give rise to altered magnetic tissue property in the brain, which in turns add noise to the fMRI signal. Though physiological noise also plays a role in task-based fMRI, its effects are more pronounced in resting state fMRI. Noise introduced by cardiac activity includes a small motion of the brain induced by the pulsation. These motions are more pronounced in certain regions of the brain including the brain stem. Indirect effects of cardiac activity include modulation of blood flow over time that may appear as activation or connectivity. Respiration also influences fMRI signals measured in the brain. Changes in lung volume during the inhalation and exhalation of air change the magnetic field of the brain. End tidal volume of the lung has been shown to have large effects in fMRI signals [12, 22]. In addition to these, breathing patterns also been shown to have significant effects. Breathing patterns may directly influence the lung air volume or may indirectly affect the amount of carbon dioxide in the blood. Small changes in carbon dioxide have been shown to have profound effects in fMRI signal fluctuations [119]. Indeed, breath holding has been proposed as a method to calibrate fMRI signals [76]. In addition to this, fMRI signals are modulated by other physiological factors including hematocrit content in the blood [29], neurovascular modifications due to certain drugs including caffeine [107], cocaine [79], alcohol [44], and a whole spectrum of prescription drugs. Motion effects that are not accounted for by motion correction using registration also fall under physiological
