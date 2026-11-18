# 2.1 Pre-processing

In order to obtain better segmentation result, pre-processing is an essential step. First, the MR images are enhanced by contrast adjustment[1]. Then, a median filter is used to remove noise. It replaces each pixel with the median of its neighboring pixels (located in a square neighborhood around the evaluated pixel)defined as:

$F(x,y) = median \{g(i,j)\}$ (1)

where $g(i,j)$ is grayscale value in $m \times n$ mask.

# 2.2 Prostate segmentation

In clinical practice, the prostate is located at the center of MR images.A prostate template trained by active appearance model (AAM), is adopted as initial contour for active contour model (ACM).The ACM uses the initial contour to segment region of prostate.

# 2.2.1 Region of interest (ROIs)

According to human anatomy [2], the prostate position is always located above rectum in MRI as shown in Fig.2. Based on center of MR images, a ROI with size of 110 x110 is extracted. The center of MR image is defined as:

$Center(x, y) = (m_1 / 2, m_2 / 2)$ (2)

where $m_1 \times m_2$ is size of MR image.

![](bbox=[0.18, 0.54, 0.82, 0.72])

Fig. 2. MR Image of prostate, (a) the prostate is outlined by green. (b) the extracted ROI

# 2.2.2 Appearance model

In general, the initial contour is manually outlined for active contour model (ACM). However, it is time-consuming to manually outline the initial contour from a MRI series. In this paper, the active appearance model (AAM) [7] is used to train the prostate template, 20 prostates manually outlined by an experienced urologist was used. Figure 3 shows a case of outlined prostate and the obtained prostate contour.