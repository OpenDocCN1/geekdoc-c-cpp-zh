Luca Bogoni
Siemens Medical Solutions
Malvern, PA
luca.bogoni@siemens.com

Marcos Salganicoff
Siemens Medical Solutions
Malvern, PA
marcos.salganicoff@siemens.com

+   - 20.1 Introduction .................................................... 658
+   - 20.2 Computer-Aided Diagnosis/Detection of Diseases .................... 660
+     - 20.2.1 Lung Cancer .................................................... 661
+     - 20.2.2 Breast Cancer .................................................. 661
+     - 20.2.3 Colon Cancer ................................................... 661
+     - 20.2.4 Pulmonary Embolism ............................................. 662
+   - 20.3 Medical Imaging Case Studies ...................................... 662
+     - 20.3.1 Automatic Prostate T2 MRI Segmentation ....................... 662
+     - 20.3.2 Robust Spine Labeling for Spine Imaging Planning ............. 666
+     - 20.3.3 Joint Space Measurement in the Knee .......................... 671
+     - 20.3.4 Brain PET Attenuation Correction without CT .................. 673
+     - 20.3.5 Saliency-Based Rotation Invariant Descriptor for Wrist Detection in Whole-Body CT images .................................... 674
+     - 20.3.6 PET MR ........................................................... 675
+   - 20.4 Conclusions ....................................................... 678
+   - Bibliography ........................................................... 680

# 20.1 Introduction

Medical imaging is the process to create images of human anatomies and structures for clinical studies. It plays an important role in modern healthcare as it provides high quality human anatomy images to aid disease monitoring, treatment planning, and prognosis. Its applications include, but are not limited to, early detection of cancer, image guided radiation therapy, and prediction of treatment outcome. One of the key challenges in the area of medical imaging is how to effectively extract useful features and information from the image so that insightful understanding of the human structures and organs imaged can be achieved. Nowadays, computer-aided diagnosis/detection (CAD) processes as a powerful analytic tools for medical image analysis. Specifically, advanced image processing techniques such as image enhancement, image segmentation, and image registration offer an efficient and effective way to interpret the human anatomy of interest.

The history of medical imaging can be dated back to 1895, when Wilhelm Conrad Roentgen discovered the X-ray, which can be used to measure the physical absorption ability of short wave electromagnetic waves of different human structures and project them on a 2D image. X-ray served as the basis bone imaging and angiography for screening of vascular malformation in early years. In 1950s, nuclear medicine began to play an important role in diagnostic imaging. One of the most famous imaging techniques in nuclear medicine today is the positron emission tomography (PET). The physical principle of PET is to emit positrons. When decaying, positrons combine with a local electron in the human body and generates two photons in opposite directions. By recording the