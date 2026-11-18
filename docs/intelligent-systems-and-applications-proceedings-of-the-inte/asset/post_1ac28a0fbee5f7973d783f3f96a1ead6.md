
I(A,B) = H(A) + H(B) - H(A,B)
= H(A) - H(A|B)
= H(B) - H(B|A)
(4)

SMI = \frac{I(A,B)}{I(A,A)} \times 100\%
(5)

## 2.3 Lesion Segmentation

To segment the edema regions in DWI and the ischemia regions in PWI, we adopted a modified active contour model, called gradient vector flow (GVF) [10]. We have successfully applied this method to extract the striation from MR brain images in our previous study [11].

The basis of the active contour model, named snake, is to represent an initial contour in the parametric form of v(s) = [x(s), y(s)], s \in [0, 1] that deforms to the optimal shape by minimizing the energy functional.

\mathbf{E}_{snake} = \int_0^1 E_{int}(\mathbf{v}(s)) + E_{ext}(\mathbf{v}(s)) ds
(6)

The external force (E_ext) in the conventional active model are usually derived from the image gradients, which do not change throughout the deformation process, making the snake difficult to move into a concave edge, because the null image gradients within a homogenous region inside the contour fail to attract the contour, and as a result, the contour is only affected by the internal forces. The GVF adds the directional property into the original image gradient map to improve the performance of the static snake in concave edge detection. The GVF field is defined as V(x,y) = [u(x,y), v(x,y)] such that the external energy function becomes

E_{gvf} = \iint [\mu(u_x^2 + |v_y|^2) + |\nabla f|^2 |v - \nabla f|^2] dxdy
(7)

where \mu is a parameter to control the degree of smoothness of the gradient vector flow field and \nabla f is an edge map derived from the original image f(x,y). The implementation of the GVF snake is described in details in [11].

## 2.4 Calculate the Mismatch

Once the registration and segmentation of the lesions in the DWI and PWI images are completed, the mismatch area between the lesion regions in PWI and DWI can be derived as the difference between the union and the intersection of these regions and the mismatch volume percentile can be calculated according to (8)-(9).

Mismatch = \(\left[ \frac{ \cup (Area(DWI \, lesion), Area(PWI \, lesion)) }{ \cap (Area(DWI \, lesion), Area(PWI \, lesion)) } \right] \times 1\) (8)

\% Mismatch = \(\frac{ \sum_k Mismatch }{ \sum_k (Area(DWI \, lesion), Area(PWI \, lesion)) }\) (9)

## 3 Results and Discussion

In this study, the PWI and DWI image data were collected from 6 patients with ischemic stroke. The registration accuracy between the pair of PWI and DWI datasets was first evaluated, followed by verification of segmentation accuracy.

### 3.1 Registration Accuracy

Registration accuracy was evaluated by calculated the Jaccard index between the whole brain areas in the PWI and DWI volumes. The results are listed in Table 1. The average of accuracy almost reaches to 90%.

![](img/207b1156b3e1975e9436d1783250becc_1105_0.png)

Fig. 1. An example of image fusion via registration of PWI and DWI images.

| case no. | 1 | 2 | 3 | 4 | 5 | 6 | mean ± std |
|---|---|---|---|---|---|---|---|
| Jaccard Index% | 92 | 80 | 92 | 93 | 80 | 96 | 88.8 ± 6.9 |

### 3.2 Segmentation Accuracy

The lesion regions segmented by the proposed method were qualitatively and quantitatively compared with those manually delineated by the experienced neurologist. Results show that the correspondence between auto-segmentation and manual delineation was greater in the images containing large lesion with a smooth contour than those containing small lesion with an irregular contour. An example of the large lesions in the DWI images with good correspondence (J ~ 85%) between the two methods, is given in the lower panels of Fig. 2, while the upper panels shows the example of the small ischemia region in the PWI images with low correspondence (J = 21%). The relatively worse correspondence found in the images with small lesion could result from the limitation of the GVF active contour model in the deformation onto an abruptly varied contour. Therefore, future studies should search for other segmentation method to solve the limitation in small and irregular lesion segmentation.

![](img/207b1156b3e1975e9436d1783250becc_1106_0.png)

Fig. 2. Two pairs of automatically segmented (left) and manually delineated (right) lesions.

### 3.3 Verification of Mismatch

The mismatch volume percentile obtained by the proposed method and those determined by the physician are listed in Table 2. Note that the total numbers of the slices covering the lesions are different due to the different lesion size in each case. Case 5 was waived in the comparison, because the lesion was too small to define either by our method or by expert determination. Except that, all of the mismatch data were evaluated the significance level of the difference between the results derived by our method and those determined by the physician using paired-t test. There were no significant differences (p=0.83) under the confidence level of 95%, suggesting the reliability of the proposed method in determination of penumbra mismatch.

| case no. | number of slices | physician's determination | the proposed method |
| :--- | :--- | :--- | :--- |
| 1 | 10 | 62.87 ± 7.63 | 61.81 ± 9.11 |
| 2 | 23 | 78.68 ± 11.17 | 73.59 ± 12.99 |
| 3 | 16 | 73.06 ± 9.83 | 69.14 ± 11.28 |
| 4 | 10 | 62.18 ± 8.48 | 68.83 ± 12.36 |
| 5 | # | # | # |
| 6 | 6 | 70.64 ± 10.21 | 71.30 ± 11.03 |

## 4 Conclusions

Identification of ischemic penumbra area is an essential task during emergency treatment to determine the therapeutic target area of thrombolytic therapy. The conventional way to identify the IPA is usually carried out by manual delineation through visual inspection, suffering from poor inter-rater reliability and time-consuming. Therefore, a reliable automatic method is required. This study developed a method to automatically derive the IPA by using image registration and segmentation techniques. The accuracy of the results achieved at each stage was evaluated. The registration of PWI and DWI by taking advantage of mutual information revealed a correspondence of 88.8%. The ischemic lesions segmented by using gradient vector flow deformable model were compared with those of expert's determination. Results showed that the large lesion with a smooth contour had better correspondence with expert decision than the relative small lesion with an irregular contour. Finally, comparison of the mismatch values derived by the proposed method and physician's determination revealed no significant differences, suggesting the potential of the proposed method to assist the physician in determining a reliable index for the diagnoses and treatment of acute stroke.

## References

- 1. http://www.doh.gov.tw/
- 2. J. R. James, et al., "A supervised method for calculating perfusion/diffusion mismatch volume in acute ischemic stroke," Computers in Biology and Medicine, 36: 1268-1287, 2006.
- 3. M. Kluytsmans, K. Van Everdingen, I. Kappelle, L. Ramos, M. Viergever, and J. Van Der Grond, "Prognostic value of perfusion-and diffusion-weighted MR imaging in first 3 days of stroke," European radiology, 10: 1434-1441, 2000.
- 4. M. G. Dwyer, N. Bergsland, E. Saluste, J. Sharma, Z. Jaisani, J. Durfee, et al., "Application of hidden Markov random field approach for quantification of perfusion/diffusion mismatch in acute ischemic stroke,” Neurological research, 30: 827-834, 2008.
- 5. C.F. Jiang, C.H. Huang, S.T. Yang, “Using Maximal Cross-Section Detection for the Registration of 3D Image Data of the Head,” Journal of Medical and Biological Engineering, 31 (3): 217-226, 2011.
- 6. C.F. Jiang, C.C. Chang, S.H. Huang, “Regions of interest extraction from SPECT images for neural degeneration assessment using multimodality image fusion,” Multidimensional Systems and Signal Processing, 23:434-449, 2012.
- 7. Maes, F., Collignon, A., Vandermeulen, D., Marchal, G., and Suetens, P., “Multi-modality image registration by maximization of mutual information,” IEEE Trans. Medical Imaging, 16(2), 187–198, 1997.
- 8. A. Bardera, “A Framework to Assist Acute Stroke Diagnosis,” Proceedings of Vision, Modeling, and Visualization (VMV) 2005, Erlangen, Germany, November 16–18, 2005.
- 9. Steven C. Chapra and Raymond Canale, Numerical Methods for Engineers: With Software and Programming Applications, 4th edition, McGraw-Hill, 2002.
- 10. C. Xu and J. L. Prince, “Snakes, shapes, and gradient vector flow,” IEEE Trans. Image Processing, 7: 359-369, 1998.
- 11. C.F. Jiang, C.C. Chang, S.H. Huang, and C.H. Wu, “Segmentation of the Striatum from MR Brain Images to Calculate the TRODAT-1 Binding Ratio in SPECT Images,” Computational and mathematical methods in medicine, vol. 2013, AID 593175, 2013.
