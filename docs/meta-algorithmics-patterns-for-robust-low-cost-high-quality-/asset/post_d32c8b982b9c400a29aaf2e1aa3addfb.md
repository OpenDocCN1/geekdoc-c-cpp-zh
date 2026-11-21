
is that she must—for practical, “real-world” applications—build some amount of insensitivity to such wide variation in captured image quality.

One manner in which to use parallelism by component to build in this robustness, of course, is the structural reframing provided by intelligently presegmenting the image. Presegmentation can be performed at low (often very low) resolution, meaning it can be used in common across all imaging devices. For scanned documents, I have historically used fixed or variable resolution input in the range of 30-75 ppi from the preview scan to perform document image analysis. Carrying this forward, a low-resolution “preview” camera image, such as the LCD image viewed by the camera user, is almost always sufficient for this segmentation, allowing subsets of the overall image to be analyzed more quickly as described in Section 5.2.1.

Structural reframing provides the intelligent division of a large, unwieldy, and potentially inefficiently processed component into a plurality of readily processed subcomponents. The benefits of this structural reframing, however, are not a given for every type of image understanding process, nor is it generally recursive. In addition, it can do nothing about the image understanding algorithms themselves. In order to add the parallelism by component approach, we turn our attention to two approaches that provide real-time predictive insight into how well an image-understanding task—is or is capable of—processing. These approaches can, in fact, be used to provide feedback to the algorithm designer.

### 5.2.2.2 Model Down-Sampling

The first of these is model down-sampling, in which an image and the means to understand specific features within the image may be simultaneously and, from the standpoint of recognition accuracy, uniformly down-sampled. This means, at the highest level, that the model for analyzing an image is largely independent of the image characteristics—that is, the model is based on characteristics that can be computed for all input images. For example, suppose images to be analyzed will have compression sizes from 10% to 100% of the original image size, include grayscale and color images, and comprise resolutions ranging from 72 to 1200 ppi. Ideally, then, the model for these images will be based on an image that is (a) compressed to 10% of its original size, (b) grayscale (color information discarded), and (c) 72 ppi resolution. This is because every image used in the set will meet these minimum requirements. However, this “down-sampled” model only makes sense if the accuracy of the overall imaging task using the highest quality, non-down-sampled, images is maintained despite the down-sampling.

The complement of model down-sampling is model up-sampling, which scales every image to the greatest size, number of channels, and resolution. Model up-sampling, however, has several disadvantages. Artifacts are introduced by scaling up lossy-compressed images. The mean size of the images increases, which, as shown in Section 5.2.1, leads to a nonlinear increase in processing time, which works against the intended processing advantages of parallelism by component.

In order to test the effect of model down-sampling and model up-sampling on image understanding tasks, a set of 100 images belonging to one of four classes {nature, city, faces, documents: n = 25 each} was analyzed separately using each of the three approaches to image modeling (unchanged, model down-sampling, model up-sampling) followed by image classification (Simske, Li, and Aronoff, 2005) determination. A separate set of 100 images (also 25 images in each of the four classes) was used for training. Here, accuracy is defined as the percent of images assigned to the correct one of the four classes. Processing time was recorded for each image classification. Model down-sampling was simple image down-sampling, while model up-sampling was simple image up-sampling. Both sampling approaches used cubic interpolation. Of the 25 images in each set, 5 each were captured at 150, 200, 250, 300, and 400 ppi. Down-sampled images were all resampled to 150 ppi; up-sampled images were all resampled to 400 ppi. Unprocessed images were a mean 260 ppi (median 250 ppi).

Table 5.9 Task accuracy with different approaches to image modeling. Unprocessed images were a mean of 260 ppi, and a median of 250 ppi. Down-sampled images were all 150 ppi, and up-sampled images were all 400 ppi

| | Unprocessed Images | Model Down-Sampling | Model Up-Sampling |
|---|---|---|---|
| Image classification | 0.71 | 0.74 | 0.69 |
| Barcode reading | 0.88 | 0.88 | 0.88 |

A second simple experiment was performed to illustrate the effects of model down-sampling on functional image processing tasks. In this case, image readability was assessed by looking at barcode reading success. In this second, separate experiment, a set of 100 Aztec barcode images was created, printed, and then read with an InData Systems LDS-4600 barcode reader. Only 88% of the barcodes were readable after image noise was added (coffee spills, abrasion, folding, etc.), for which the reading times (to the nearest millisecond) were recorded. Readability of the barcodes was not affected by model down-sampling or up-sampling.

The accuracies of the image classification and barcode reading results are shown in Table 5.9. The same 88 barcodes were readable for each approach, yielding an accuracy of 88% for all three image sets (unprocessed, down-sampled, up-sampled). Image classification was improved by model down-sampling (from 71% to 74% accuracy), likely because down-sampling applied to the training set resulted in less variable or less noisy training data. Model up-sampling decreased the accuracy slightly (to 69%), likely a consequence of image scaling adding noise to the training data.

Processing time, of course, was more noticeably affected by the imaging operations. The processing times required for image classification and, separately, barcode reading, for each of the three image sets are shown in Table 5.10. For this simple example, both accuracy and processing are optimized when the training and later classification use model down-sampling as opposed to unprocessed (mixed-resolution) or model up-sampled images.

The findings of Table 5.10 are not surprising. The mean image size of the model down-sampled images is smaller than the mean unprocessed image size, and far smaller than the mean up-sampled image size. The processing time, as shown in the previous section, is proportional to the mean image size. However, the accuracy results in Figure 5.9 may seem counterintuitive. Why do smaller images lead to higher classification accuracy? Perhaps it is due to the down-sampling normalizing—or smoothing out—some of the noise that is present at the higher initial resolution. Perhaps it is due to the significant content of the image being reliably represented at lower resolution (i.e., the significant content has an aliasing frequency far below the higher-resolution sampling frequency). Nevertheless, the results shown in Table 5.9 have their precedence. In previous work, in fact Simske, Sturgill, and Aronoff, (2010), down-sampling by a factor of as much as 3600 yielded improved classification results for a binary classification problem.

Table 5.10 Mean processing time with different approaches to image modeling. Both image classification and barcode reading tasks required the minimum processing time using model down-sampling. The processing time shown includes the time to down-sample or up-sample the image, if needed

| | Unprocessed Images (ms) | Model Down-Sampling (ms) | Model Up-Sampling (ms) |
|---|---|---|---|
| Image classification | 1734 | 567 | 2941 |
| Barcode reading | 226 | 194 | 346 |

In this previous work, we obtained packages for a set of authentic and a set of counterfeit HP inkjet cartridges. The counterfeit cartridges were shipped in counterfeit packaging, from which the images were taken. Four different types of images I will discuss in this section were each scanned at 600 × 600 dots/inch (dpi) horizontal × vertical resolution using a desktop scanner (HP Scanjet 8200). The image types include a set of two barcodes (hereafter “Barcode”), a blue spot color region (hereafter “Blue”), a set of five branding images separated by white space (hereafter “Images”) and a single large image (hereafter “Meadow”). The image areas were approximately 2.7, 2.8, 4.2, and 10.1 in.2, respectively. These images were originally scanned at high resolution (600 ppi) and then down-sampled to as little as 10 ppi (continuous tone ppi). Ten image processing measurements, comprising the feature set, were computed for each of these images. All image sets were 50% from scans of authentic, and 50% scans of counterfeit packaging. Simple binary classification was performed. The individual features were weighted inversely proportional to their error rates and then combined to create a single binary classifier (Simske, Sturgill, and Aronoff, 2010).

Table 5.11 summarizes some of the results presented in Simske, Sturgill, and Aronoff (2010), highlighting the different relative effect of image down-sampling on the classification accuracy.

Table 5.11 Original and model down-sampled (here as “pure” image down-sampling) images and the accuracy of classification. Original classification accuracy (top data row) is in italics. Any down-sampled image sets with higher classification accuracy than the original images are shown in boldface in the other rows

| Down-Sampling Factor | "Barcode" or "Blue" | Blue Spot Color, | Composite Image (Set of Five Images), or "Meadow" | Single Meadow Image, or "Meadow" |
| :--- | :--- | :--- | :--- | :--- |
| Original (600 ppi) | 0.896 | 0.708 | 0.816 | 0.743 |
| 4 (2 x 2) | 0.832 | 0.773 | 0.834 | 0.801 |
| 9 (3 x 3) | 0.828 | 0.674 | 0.819 | 0.880 |
| 16 (4 x 4) | 0.774 | 0.675 | 0.954 | 0.961 |
| 36 (6 x 6) | 0.739 | 0.682 | 0.954 | 0.893 |
| 64 (8 x 8) | 0.734 | 0.669 | 0.944 | 0.836 |
| 100 (10 x 10) | 0.722 | 0.636 | 0.917 | 0.882 |
| 144 (12 x 12) | 0.710 | 0.648 | 0.945 | 0.880 |
| 225 (15 x 15) | 0.732 | 0.642 | 0.960 | 0.865 |
| 400 (20 x 20) | 0.731 | 0.668 | 0.896 | 0.834 |
| 900 (30 x 30) | 0.740 | 0.662 | 0.866 | 0.768 |
| 3600 (60 x 60) | N/A | N/A | 0.718 | 0.806 |
