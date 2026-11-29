# ## 9
Validation Methods

# ### 9.1 Introduction

Validation is the process of evaluating a claim. The designer of an image registration software builds the software from components aiming to deliver required performance measures. To validate the performance measures of each component of the system as well as the performance measures of the entire system, the designer carries out experiments using representative images the software is designed for and updates the theoretic performance measures with the actual ones. The user of the software may decide to validate the performance measures claimed by the designer using images available to the user.

The performance measures of a registration software are *accuracy, reliability,* and *speed*. Determination of accuracy requires comparison of results obtained by the software with true results. Reliability measures the ability of the software to register images under varying degrees of noise and geometric and intensity degradations. Speed is related to the computational complexities of the components of the software and the interaction between the components.

Accuracy, reliability, and speed are interdependent. If images used for registration contain very little noise and intensity and geometric differences, and if the images represent two instances of a rigid body in motion, registration will be highly accurate, highly reliable, and fast. However, if the images to be registered are noisy and contain intensity and geometric differences, registration will not be as accurate, reliable, or fast. If a software can register images even under noise and various intensity and geometric degradations, the software will be very reliable.

Evaluation of the performance measures of the components of a registration software were discussed in the preceding chapters. In this chapter, various methods for validating the accuracy of the entire registration software are discussed. This validation is mostly for the user of a registration software.