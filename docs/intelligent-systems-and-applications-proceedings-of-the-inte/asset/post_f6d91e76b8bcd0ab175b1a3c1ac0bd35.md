
## 3.1 Conceptions

The principle of fuzzy set method based contrast enhancement is to increase the dynamic range of the pixel values that the lighter pixels may be still lighter, while the darker pixels may be still darkened [11].

The conventional set theory is based on a binary valued membership that implies that an element belongs to the set or not. The membership values of its elements are either 0 or 1. A conventional set is defined as one whose elements completely belong to the set and they possess specific attributes that can be measured quantitatively. In a conventional set the specific attributes are equally contained by all the elements of the set.

In fuzzy sets, the degree of membership of an element to the set is indicated by a membership value. The membership value signifies the degree that the element belongs to the set. The membership value lies between 0 and 1, with membership 0 indicating no membership and 1 indicating full membership of the element to the set. In a fuzzy set, the membership of an element x is obtained by a membership function μ(x) that maps every element belonging to the fuzzy set X to the interval [0, 1]. Formally this mapping is written as:

μ(x) : X → [0,1] (1)

There are two commonly used ways to express a fuzzy set. If μ is the membership function of a particular element x, then the fuzzy set X may be written as a set of fuzzy singletons:

X = {(x, μ(x))} (2)

Alternatively the fuzzy set may be explicitly indicated as the union of all x|μ(x) singletons and thus can be written as:

X = ⋃ x|μ(x) (3)

An image X of size M×N is expressed as a two-dimensional matrix. The pixel at location (i, j), i = 1, 2, ... M, j = 1, 2, ... N, is represented as xij. Definition of a fuzzy image includes the gray value xij with a membership value μ(xij). This membership value μ(xij) represents the degree that the pixel at location (i, j) with a specific attribute belongs to a class. Thus in fuzzy set theory, an image X of size M×N with L scales of gray can be considered as an array of fuzzy singletons that associated with a membership value or function. This fuzzy image is known as image equivalent fuzzy sets or image fuzzy characteristics plane. It can be expressed as:

X = ⋃_{i=1}^M ⋃_{j=1}^N xij|μ(xij) (4)

The membership function of the gray value essentially reflects the membership or belongingness of the pixel to a certain class.

## 3.2 Contrast enhancement using fuzzy

The gray scale at the location (i, j) of an image is given by x_ij. The membership function is defined as:

```
\mu(x_{ij}) = F(x_{ij}) = [1 + (\frac{x_{max} - x_{ij}}{R})^2]^{-1} (5)
```

Where F(•) is fuzzy processing function. x_max is the maximum gray scale in the original image and R is reciprocal fuzzy factor. R=0, i=1,2, ...M, j=1,2, ..., N. The value of R is related to the cut-off point R_c in image space domain. When x_ij > x_c, μ(x_ij)>0.5, and when x_ij < x_c, μ(x_ij)<0.5. Its value will directly affect the degree of the ambiguity and determine the curve shape of membership value μ(x_ij). The fuzzy matrix can be gotten by taking the original image in space domain into membership function.

Eq. 5 shows that as μ(x_ij)->1 when x_ij->1, i.e., the highest gray scale represents maximum brightness. The membership function, as in Eq. 5, represents the degree of brightness of a particular pixel. Where x_max=1, Rc=0.8, R=0.2. An appropriately chosen intensifier operator increases the contrast in an image. It transforms membership values above 0.5 to higher values and below 0.5 to lower values. The intensifier operator may be chosen as:

```
\mu(x_{ij})' = I(\mu(x_{ij})) = \begin{cases} 2(\mu(x_{ij}))^2 & 0 \le \mu_{ij} \le 0.5 \\ 1 - [2(1 - \mu(x_{ij}))^2] & 0.5 \le \mu_{ij} \le 1 \end{cases} (6)
```

where I(•) is the intensification function on the membership values. The modified gray values are obtained by using the I(•) operator to operate on the original membership values. The enhancement image in the fuzzy domain transformed to space domain by inverse transformation F^{-1}(•). It is represented as:

```
x_{ij} = F^{-1}(\mu(x_{ij})') = x_{max} - R \sqrt{1 / \mu(x_{ij})' - 1} (7)
```

This algorithm based on fuzzy set theory can be summarized into the following three parts: Firstly, the fuzzy image is gotten by fuzzy processing function F(•) to extract fuzzy character from the original image. Secondly, the contrast of fuzzy image is enhanced by putting the membership value μ(x_{ij}) in intensification function I(•) to get the intensifier operator μ(x_{ij})'. Finally, the enhancement image in space domain is obtained by taking the intensifier operator μ(x_{ij})' into inverse transformation F^{-1}(•).

The flow chart of fuzzy set based image enhancement is shown in Fig. 2.

![](img/207b1156b3e1975e9436d1783250becc_2030_0.png)

Fig. 2. Fuzzy set based image enhancement flow chart

## 4 Experimental research

Experiments were conducted on Al plate to verify the phased array theory. The experimental setup is included KH7602 power amplifier, YES850 charge amplifier, PXI data acquisition system, Al plate and PZTs. Fig. 2 gives the photo and the size of the Al plate. The dimension of Al plate is 2000mm×1200mm×1.5mm. Fig. 2 gives the photo and the size of the structure. PZT arrays are stuck in the middle of the structure. The PZT array consists of 8 PZT wafers arranged in linear array with spacing at 2mm. The diameter of the PZT wafer is 8mm and the thickness is 0.2mm. The mark symbols of eight PZTs from top to bottom are 0~7. The coordinate system origin is set to be the middle point of the array and the 0° direction coincides with the alignment of the array. The marker of φ8mm around in the Fig. 3 is the hole position in the Al plate. The polar coordinates of the damage is (105°, 210mm).

![](img/207b1156b3e1975e9436d1783250becc_2030_1.png)

Fig. 3. Experiment specimen

The waveform of the excitation signal is shown in Fig. 4. The amplitude of the signal is 10V. The central frequency is 40KHz. The number of wave peak is 5. The time of arrival of the excitation signal is 0.237ms.

![](img/207b1156b3e1975e9436d1783250becc_2031_0.png)

Fig. 4. Excitation signal

According to the process of phased array theory and image enhancement methods based structural health monitoring, the identification results is shown in Fig. 5. Fig. 5(a) is the original image. Fig. 5(b) is the contrast enhancement image. The image is processed by the fuzzy set based image enhancement method. In the Eq. 5, xmax=1, Rc=0.8, R=0.2. The recognized location is (107°, 217mm). The location of real damage is (105°, 210mm). Comparing the recognized location with the real damage location, the angle error is 2° and their distance error is 10mm. From the Fig. 5, we can see that the image enhancement method is effective in improving the image quality.

![](img/207b1156b3e1975e9436d1783250becc_2031_1.png)

Fig. 5. Recognition image

## 5. Conclusions

The phased array theory is utilized to identify the damage in the Al plate. The process of phased array theory and image enhancement methods based structural health monitoring is introduced. The phased array based identification results show on mapped image. The image enhancement method is adopted to make the image quality better and to improve the identifiable degree of the image.

## Acknowledgment

This work was a project supported by the Open Foundation of Education Ministry Demonstration Base of Internet Application Innovation Open Platform, and the Natural Science Foundation of China (Grant No. 51305211) and the PAPD.

## References

- 1. Lonkar, K. P., Janapati, V., Roy, S., Chang, F.K.: A Model-assisted Integrated Diagnostics for Structural Health Monitoring. 53rd AIAA/ASME/ASCE/AHS/ASC Structures, Structural Dynamics and Materials Conference. Honolulu, Hawaii. (2012) 1-14.
- 2. Liu, Y.T., Fard, M. Y., Kim, S. B., Chattopadhyay, A.: Structural Health Monitoring and Damage Detection in Composite Panels with Multiple Stiffeners. 52nd AIAA/ASME/ASCE/AHS/ASC Structures, Structural Dynamics and Materials Conference. Denver, Colorado. (2011) 1-13.
- 3. Oliveira, d., Filho, M.A.: Structural Health Monitoring Based on AR Models and PZT Sensors. Sensors. (2012) 1-4.
- 4. Baptista, F. G., Filho, J. V., Inman, D. J.: Sizing PZT Transducers in Impedance-Based Structural Health Monitoring. Sensors Journal, IEEE. (2011) 1405-1414.
- 5. Wang, S. F., Wang, L., Peng, G.: Neural network method based on a new damage signature for structural health monitoring. Thin-Walled Structures. (2005) 553-563.
- 6. Sun, J.Y., Yuan, S. F., Wang B. F.: Research on Using Extreme Value Theory to Recognize Damage in Structural Health Monitoring for Composite Materials. Chinese Journal of Aeronautics. (2007) 1366-1370. (In chinese)
- 7. Yu, L.Y., Bottal, S. G., Giurgiutiu, V., et al.: Shear Lag Solution for Tuning Ultrasonic Piezoelectric Wafer Active Sensors with Applications to Lamb Wave Array Imaging. International Journal of Engineering Science. (2010) 848-861.
- 8. Giurgiutiu, V.: Development and Testing of High-temperature Piezoelectric Wafer Active Sensors for Extreme Environments. Structural Health Monitoring. (2010) 513-525.
- 9. Purekar, A.S., Pines, D. J.: Damage Detection in Thin Composite Laminates Using Piezoelectric Phased Sensor Arrays and Guided Lamb Wave Interrogation. Journal of Intelligent Material Systems and Structures. (2010) 995-1010.
- 10. Liu, Z.F., Wang, Y.Q., Zhu, M.: Signal Image Processing and Analysis. Beijing Tsinghua University Press. (2006) 60-63.
- 11. Acharya, Y., Ray, A.K.: Image Processing: Principles and Application. A John Wiley & Sons, INC., Publication. Hoboken, New Jersey. 105-217.
