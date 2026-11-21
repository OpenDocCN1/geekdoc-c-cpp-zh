
## Table 10.8 The lemmatized words that occur more than once in the example paragraph, along with the salient occurrences N_ES and N_NES, along with the ratio (N_ES/N_NES)

| Lemma/Word | N_ES = # Occurrences in Extracted Set | N_NES = # Occurrences in Non-Extracted Set | Ratio of N_ES/N_NES |
| :--- | :--- | :--- | :--- |
| Kevin | 3 | 0 | ∞ |
| Anger | 2 | 0 | ∞ |
| Control | 2 | 0 | ∞ |
| In | 1 | 1 | 1.0 |
| Reward | 1 | 1 | 1.0 |
| Idiot | 1 | 2 | 0.333 |
| See | 0 | 2 | 0.000 |
| He | 0 | 3 | 0.000 |

example, for instance, we may substitute the Weighted Voting pattern in Section 10.2.1 with the Weighted Voting or Best Engine pattern.

## 10.3 Cloud Systems

The movement of so many software applications and services to the cloud has created many more opportunities for the use of parallel algorithms, since the intelligent system designer can take advantage of near-infinite computing resources to make the systems more robust. In addition, applications and services are now largely created to be cloud-native. This requires rethinking how parallelism is to be built into these systems from the ground up. This "native-cloud" movement affects all aspects of architecture: hardware, software, networking, security, and information management. In this short section, I mean only to highlight the huge opportunity for meta-algorithmic approaches to aid in the development of cloud-native applications.

Suppose, for purpose of illustration, that we have an application—such as scene analysis—for which processing requirements are highly variable. The processing time is a function of

- 1. image complexity;
- 2. presence or absence of objects of interest;
- 3. meta-data (location, time of day, image size, user device capabilities).

Image complexity measurements should be selected based on their degree of correlation with processing time. This can, if necessary, be a multi-staged decision, as shown in Figure 10.2. Here, the images are collected on a personal system; for example, a smart phone, a laptop, a workstation, even an intranet. The personal system has more limited resources—cache, processing, storage, and so on—than the cloud, such that the cloud is viewed to have effectively unlimited resources. For each image captured, the image entropy is computed as shown in Figure 10.2. Images with sufficiently low entropy are processed locally, while images with high entropy are sent to the cloud system for the next stage.

Not shown in the figure is the training that has been performed on the images beforehand. This training included the assessment of which image complexity measurements could be performed quickly—this included image histogram entropy as shown, image histogram variance, image contrast, and image chroma variance—and the correlation of these with the actual processing time that is required for the scene analysis. The three measurements {image histogram entropy, image histogram variance, image contrast}, each being computed from the image histogram, have very similar performance requirements. Image chroma variance, however, requires significantly more processing, and does not provide better predictive accuracy. Image histogram entropy was selected as it had the best correlation (r^2 > 0.90) with actual processing time.

![](img/d287117231c28448f19c5a04242ad440_364_0.png)

Figure 10.2 System diagram for the cloud system example. Images created local to a personal system are to be processed (scene analysis) locally or packaged for processing on the cloud system, depending the amount of image entropy and, if appropriate, image complexity as defined by a simple image segmentation procedure

If the image is not processed locally, it is compressed and/or encrypted and sent to the cloud-based system. There, a second, also relatively simple (requiring modest processing time and resources) image complexity measurement is computed. This measurement (raw number of connected components formed after binarization is performed) was found to be highly correlated (r^2 > 0.99) with the processing time required for the scene analysis. This binarization step is performed on the cloud system, since (a) it requires a lot more processing than the computation of entropy, (b) it is unlikely to push the processing back to the personal system, and (c) it is useful as a part of the downstream scene analysis.

Once a scene has been analyzed, the output of the analysis can be used to guide the processing decisions for a length of time afterwards. If, for example, no objects of interest are extracted from a scene, then simple monitoring of image histogram entropy (looking for changes in image entropy) can be used to identify when the system settings need to be reviewed.

The third consideration for processing, as listed above, is meta-data. There are a number of conditions under which we may choose not to send the data to the cloud—and in so deciding, we have to perform the processing on the personal system with more limited resources. These conditions include the following:

- 1. Security: The data associated with the images may not be allowed to leave the intranet.
- 2. Image size/resolution: The images may be small enough such that they can be readily sent to the cloud system, and thus be logged, processed, and archived there. Alternatively, they may be too large to be effectively transmitted, and so they must be processed locally. In this case, data associated with the images (objects identified, meta-data, etc.) can be transmitted.
- 3. Time of image capture: If the images are captured during times of peak bandwidth usage, and they can be batch processed at a later time, then their transmission can be delayed.
- 4. Poor compressibility: Image measurements such as entropy, variance, and complexity described above can also be used to predict the compressibility of an image. Images that can be highly compressed are more likely to meet the size constraints for transmission to the cloud system.
- 5. Bandwidth of connection: All other factors being equal, the greater the transmission rate, the larger the size of image that can be processed by the cloud system.
- 6. Personal system capacities: Can the personal system compress the data, encrypt the data, or analyze the data locally most efficiently?

The diagram of Figure 10.2 is relatively straightforward, but it does illustrate that the processing decisions in a cloud environment can be branching, rather than simple binary ones. In this system and other similar cloud connection intelligent systems, a number of the meta-algorithmic approaches can be considered for use in optimizing the overall system performance. Here, let us consider briefly seven of the most salient meta-algorithmic patterns and their potential utility for system architectures related to the one described above.

The Sequential Try pattern (Section 6.2.1) is used to try one algorithm after another until a desired task can be accomplished or specific decision made. The architecture in Figure 10.2 could be replaced with a sequential decision-making approach as follows: instead of making the decision for one image at a time, the decision is made for a sizable set (e.g., a video stream) of images all at once. If the image histogram entropies (try #1) of the images are insufficient to merit sending the image to the cloud, then segmentation may be performed on the image in the set with the median value of entropy. If the segmentation complexity measurement indicates that processing on the cloud is appropriate (try #2), then all of the images are transmitted to the cloud system. If, however, the complexity of the segmentation is low enough, the scene analysis is performed locally. If, at any time, the scene analysis processing time exceeds the limits of the personal system (try #3), then images can be transmitted to the cloud system.

The Constrained Substitute pattern introduced in Section 6.2.2 can be used to find a scene analysis substitute algorithm—a so-called partial generator—that can perform the required elements of the full scene analysis algorithm (the so-called full generator of the pattern) that is present on the cloud system. One example is defining objects of interest by a simple descriptor (color content, object texture, etc.). The constrained substitute performs these simplified
