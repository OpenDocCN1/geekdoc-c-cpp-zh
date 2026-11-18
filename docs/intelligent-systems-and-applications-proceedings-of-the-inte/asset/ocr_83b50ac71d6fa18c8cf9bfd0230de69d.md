# # Evaluation of Crack Flaws in Ultrasonic Imaging

Ren-Jean Liou<sup>1</sup>, Kuang-Chian Kiao<sup>1</sup>, Chin-Yung Yeh<sup>2</sup>

<sup>1</sup> Department of Computers and Communications, National Pingtung University
Pingtung, Taiwan 900, ROC
<sup>2</sup> Yeh's Inspection Co.,Ltd., Taipei, Taiwan 111, ROC

**Abstract:** Cracks are hazardous flaws. They may be caused by material fatigue, mechanical stresses, or corrosion. Ultrasound can penetrate many materials, hence it is widely used for detection of flaws. However, the use of ultrasound is interfered by several phenomenon, such as geometric interface, coarse grain, mechanical vibration, ringing and measuring techniques. It is practically difficult to perform validation directly using ultrasonic signals. In order to reduce signal noise as false judgment may directly affect the effectively analyze ultrasonic images, this work first uses the methods of wavelet transform to reject signal noise. The synthetic aperture focusing technique (SAFT) which is similar to sensor fusion, is then applied to reduce the interference and detect the existence of flaws. We emphasis on crack flaws that are located on the edge of materials. The flaws were manually created in our experiments. Extensive analysis are given with respect to various crack length and depth. The results provide special observation of crack flaws.

**Keywords:** Ultrasonic images, SAFT, Wavelet transform, Flaw detection, Crack flaws

# ## 1 Introduction

Digital signal processing techniques have wide applications in the inspection of industrial equipment and products in order to reduce the production cost and promote the quality of products. In many cases, the inspection requires the objects to be still functional without any intrusion to its structure. The testing results will provide assessments to the usability of the objects in order to prevent further damages caused by malfunctioning. As a result, the operation of the objects is more stable and its life can be prolonged.

For the testing of solid materials, ultrasonic measurement is among the most popular techniques. It has the advantages of low-cost, convenience, dependability and accuracy. Ultrasound can penetrate most metal and plastic materials with smallest decay, even if the frequency is in the megahertz range. As ultrasonic signals propagate across different materials, the effects of diffraction, reflection and reflection will occur. A flaw usually has different density from the entity being tested. Hence the changing properties of ultrasound propagation can be utilized to detect the existence of flaws [1]-[3].