
![](img/207b1156b3e1975e9436d1783250becc_1203_0.png)

Fig. 3. The proposed facial features extraction framework

## 3 The Proposed Approach

A gender recognition system consists of two components: facial feature extraction and classifier design. The feature extraction phase represents a key component of any pattern recognition system. In this study, combining CS-LTP and LSDP descriptors as facial feature was proposed. Figure 3 illustrates the proposed feature extraction framework.

We divide a facial image into $M$ non-overlapping regions $\{R_1, R_2, ..., R_M\}$ and then apply the CS-LTP operator on every pixel in every region. The histogram of $j$th region is defined as:

$$H_j = \{h_{0,j}, h_{1,j}, ..., h_{80,j}\}.$$ (8)

The histogram for every region is calculated, and then all $H_j$ together are concatenated to obtain the final CS-LTP feature:

$$V = \{H_1, H_2, ..., H_M\}.$$ (9)

In order to capture another feature of a facial image, we apply the LSDP operator to the whole image. After obtaining the block-based CS-LTP histogram and LSDP histogram, we concatenate both histograms into a single, spatially enhanced feature histogram which forms the facial feature vector that represents the input image.

After feature extraction, the next task is to classify the different input patterns into distinct defined classes with a proper classifier. A SVM is a very popular technique for data classification in the machine learning community. The concepts behind it are Statistical Learning Theory and Structural Minimization Principle [14]. SVM has been shown to be very effective because it has the ability to find the optimal separating hyperplane that gives the maximum margin between the positive and negative samples.

Given a training set of labeled samples \(\{(x_i, y_i), i = 1, \dots, h\}\), where \(x_i \in \mathcal{R}^n\) and \(y_i \in \{+1, -1\}\), a new test data \(x\) is classified by:

$$f(x) = \text{sign} \left( \sum_{i=1}^h \varphi_i y_i K(x_i, x) + c \right), \quad (10)$$

where \(\varphi_i\) are Lagrange multipliers of the dual optimization problem, \(c\) is a bias or threshold parameter, and \(K(\cdot, \cdot)\) is a kernel function. In our work, we used the SVM implementation in the public available library LIBSVM [15] in all experiments.

## 4 Experimental Results

The proposed method is evaluated on the FERET (Face Recognition Technology) database [16]. The FERET face database is a widely used open dataset for evaluation of face recognition algorithms, and has also been used by many researchers for face gender recognition. There are 994 face images, from which 589 belong to male and 405 belong to female subjects from FERET database, selected to evaluate the effectiveness of the proposed approach in the experiments. In our experiments, classification results are estimated by a 10-fold cross validation scheme.

### 4.1 Influence of Threshold Value and Block Number

In our approach, the threshold value of \(T_2\) and the block number are two important factors that influence the recognition quality. In this experiment, we want to show that the appropriate experiment setups are necessary to obtain better recognition rate. The results are presented in Figure 4. It can be seen that if the threshold value is fixed, the recognition rate is improved as the block number are increased. A basic principle states that the number of block should be large enough so that the texture features can represented reliably. On the other hand, it should be small enough to accurately describe the local textures of a facial image. From our observation, in order to satisfy both recognition accuracy and computation effort requirements, \(T_2 = 10\) and \(6 \times 6\) blocks are the appropriate parameter values to provide better recognition performance.

### 4.2 Comparison with Other Methods

In order to show the effectiveness of the proposed approach, we compare our approach with those in [1], [2], [3], [17], and [18]. Note that the results of different methods may not be directly comparable because of differences in the number of selected images, experimental setups and pre-processing procedures, but they can still indicate the discriminative performance of every approach. The experimental results are shown in Table 1. It can be observed that our approach can obtain satisfactory performance in comparison with other existing gender classification methods.

![](img/207b1156b3e1975e9436d1783250becc_1205_0.png)

Fig. 4. Recognition rates (%) with different threshold value and block number

Table 1. Recognition rates (%) comparisons with other methods

| Method | Male | Female | Overall Accuracy |
|---|---|---|---|
| PPPTF [1] | 96.14 | 79.84 | 91.76 |
| LDP [2] | 94.81 | 95.33 | 95.05 |
| LBP + VAR [3] | 95.38 | 87.69 | 91.54 |
| EH [17] | 97.61 | 91.61 | 95.67 |
| AAM [18] | 94.70 | 92.50 | 93.60 |
| Ours | 96.43 | 94.07 | 95.47 |

## 5 Conclusions

Gender classification using facial images is widely used in real-world applications. Similar to other face analysis tasks, deriving an effective facial representation from original face images plays an important role for successful gender classification. In this paper we present a combinational method which uses center-symmetric local ternary pattern and local sign directional pattern to extract facial features for gender classification. Experimental results of the proposed approach have shown that the improvement in the recognition performance. Further work considering head pose variations and occlusions into our approach is in progress.

Acknowledgments. This research is supported by Ministry of Science and Technology, Taiwan, under grant MOST 103-2221-E-390-020.

## References

- 1. Lu, H., Huang, Y., Chen, Y., Yang, D.: Automatic Gender Recognition Based on Pixel-Pattern-Based Texture Feature. J. Real-Time Image Proc. 3, 109–116 (2008)
- 2. Jabid, T., Kabir, M.H., Chae, O.: Gender Recognition Using Local Directional Pattern (LDP). In: 2010 International Conference on Pattern Recognition, pp. 2162–2165. IEEE Press, Istanbul, Turkey (2010)
- 3. Yiouias, J., Hadi, A., Pietikäinen, M.: Combining Contrast Information and Local Binary Patterns for Gender Classification. In: A. Heydon and F. Kahn (Eds.) SICA 2011. LNCS, vol. 6688, pp. 676–686, Springer-Verlag, Berlin Heidelberg (2011)
- 4. Vaddi, R.S., Bobbagarapu, L.N.P., Vankayalapati, H.D., Anne, K.R.: Real Time Human Gender Detection Based on Facial Features and Connected Component Analysis. In: K.R. Venugopal and L.M. Patnaik (Eds.) ICIP 2012, CCIS 292, pp. 360–370, Springer-Verlag, Berlin Heidelberg (2012)
- 5. Li, B., Lian, X.-C., Lu, B.-L.: Gender Classification by Combining Clothing, Hair and Facial Component Classifiers. Neurocomputing 76, pp. 18–27 (2012)
- 6. Mäkinen, E., Raismo, R.: Evaluation of Gender Classification Methods with Automatically Detected and Aligned Faces. IEEE Trans. Pattern Anal. Mach. Intell. 30, 541–547 (2008)
- 7. Gupta, R., Patil, H., Mittal, A.: Robust Order-based Methods for Feature Description. In: 23rd IEEE Conference on Computer Vision and Pattern Recognition, pp. 334–341. IEEE Press, San Francisco (2010)
- 8. Castillo, J.A.R., Rivera, A.R., Chae, O.: Facial Expression Recognition Based on Local Sign Directional Pattern. In: 19th IEEE International Conference on Image Processing, pp. 2613–2616. IEEE Press, Orlando (2012)
- 9. Phillips, P.J., Moon, H., Rizvi, S.A., Rauss, P.J.: The FERET Evaluation Methodology for Face-Recognition Algorithms. IEEE Trans. Pattern Anal. Mach. Intell. 22, 1090–1104 (2000)
- 10. Pietikäinen, M., Hadid, A., Zhao, G., Ahonen, T.: Computer Vision Using Local Binary Patterns. Springer-Verlag, London Limited (2011)
- 11. Heikkilä, M., Pietikäinen, M., Schmid, C.: Description of Interest Regions with Local Binary Patterns. Pattern Recognition 42, 425–436 (2009)
- 12. Tan, X., Triggs, B.: Enhanced Local Texture Feature Sets for Face Recognition under Difficult Lighting Conditions. IEEE Trans. Image Process. 19, 1635–1650 (2010)
- 13. Kirsch, R.A.: Computer Determination of The Constituent Structure of Biological Images. Computers and Biomedical Research 4, 315–328 (1971)
- 14. Vapnik, V.: The Nature of Statistical Learning Theory. Springer (1995)
- 15. Chang, C.-C., Lin, C.-J.: LIBSVM: A Library for Support Vector Machines. Software available at http://www.csie.ntu.edu/~cjlin/libsvm
- 16. The facial Recognition Technology (FERET) Database. http://www.itl.nist.gov/iad/humanid/feret/feret_master.html
- 17. Ardakany, A.C., Joula, A.M.: Gender Recognition Based on Edge Histogram. International Journal of Computer Theory and Engineering 4, 127–130 (2012)
- 18. Bui, L., Tran, D., Huang, X., Chatty, G.: Face Gender Classification Based on Active Appearance Model and Fuzzy k-Nearest Neighbors. In: The 2012 International Conference on Image Processing, Computer Vision, and Pattern Recognition, pp. 617–621, CSREA Press, Las Vegas, USA (2012)
