Table 5.12 Image features and the accuracy of the classification provided by each for the original 600 ppi scanned images (A), the images when scanned at 300 ppi (B), and the images when scanned at 150 ppi (C)

| Image Metric | A (600 ppi) | B (300 ppi) | C (150 ppi) |
| :--- | :--- | :--- | :--- |
| 1. Entropy | 0.998 | 0.936 | 0.708 |
| 2. Mean intensity | 0.993 | 0.930 | 0.823 |
| 3. Image % edges | 0.977 | 1.000 | 0.927 |
| 4. Mean edge magnitude | 0.789 | 0.988 | 0.999 |
| 5. Pixel variance | 0.761 | 0.992 | 0.694 |
| 6. Mean region size, intensity-based segmentation | 1.000 | 0.941 | 0.877 |
| 7. Region size variance, intensity-based segmentation | 0.999 | 1.000 | 0.790 |
| 8. Mean image saturation | 0.999 | 1.000 | 1.000 |
| 9. Mean region size, saturation-based segmentation | 1.000 | 1.000 | 0.831 |
| 10. Region size variance, saturation-based segmentation | 1.000 | 1.000 | 0.879 |

Taken together, these 10 metrics comprise a rather eclectic combination of image features, which are in general useful for comparing printing and/or scanning differences among image sets. Entropy, pixel variance, mean intensity, and intensity-based region metrics, for example, are sensitive to changes in image luminosity, both globally and locally. Image % edge and MEM are highly sensitive to image sharpness and contrast. Mean image saturation and saturation-based region metrics are sensitive to changes in image contrast and color balance. Table 5.12 provides the classification accuracy using the Simske, Li, and Aronoff (2005) classifier. The features providing the highest accuracy vary with the scanning resolution. For set A, the highest accuracy features are {1, 6, 7, 8, 9, 10}; for set B, the highest accuracy features are {3, 7, 8, 9, 10}; and for set C, the highest accuracy features are {4, 8}. Only one feature, mean image saturation, provides the highest accuracy for each resolution investigated. On the other hand, entropy is far less useful for image sets B and C than for set A; image % edge is most useful for set B; and MEM is most useful for set C. This means that the set of features optimal for classification varies with image size.

Thus, the experiment shows a second, more complex form of model down-sampling. In this form, the set of features is changed, and thus the model for classification changes with change in the image size. In effect, the model’s components are varied with resolution. Note that the example shown here involves selecting an optimal set of global image features to provide image classification—by analogy, regional imaging features, such as different approaches for segmentation, could also be optimized. The application to parallel processing by componentization architectures such as shown in Figure 5.7 is strong: model down-sampling can potentially be used to ensure that structural reframing does not result in decreased accuracy. The data in this section indicates that this approach will work for some image types—for example, contone images in this example—but not for others—for example, barcodes and spot colors in this example.

# 5.2.2.3 Componentization Through Decomposition

We have seen that reducing the size of an image greatly improves image processing throughput even before parallel processing is deployed, generally possible through structural reframing. We also saw that model down-sampling provides the means to maintain image understanding