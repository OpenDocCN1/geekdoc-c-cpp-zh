# 2 Proposed Vision-Based Detection Framework for Steel Billet Surface Defects

# 2.1 Preprocessing

In our current image acquisition system, there are about 50% pixels in an originally acquired steel billet image are ineffective. These pixels may not be with defects or may be with insufficient lightness, which will degrade the performance of defect detection. Therefore, the first preprocessing step we proposed is to automatically extract the ROI (region of interest) of an input billet image to be inspected, as illustrated in Fig. 1.

![](bbox=[0.105, 0.282, 0.785, 0.512])

On the other hand, due to the lighting condition supported by the image acquisition equipment may be insufficient; several image defects may not be detected. Therefore, in the second preprocessing step, we develop the HDR (high dynamic range)-based technique to enhance the image quality of the original billet image. In our HDR technique, we first analyze the range of luminance values in the central region with sufficient lighting condition of the image. Then, we adjust the luminance values of the pixels in the two-side (right and left-side) regions (without sufficient lighting condition) of the image by mapping their original luminance range (narrower) into the range (wider) of the central region, as illustrated in Fig. 2.

![](bbox=[0.105, 0.722, 0.885, 0.902])