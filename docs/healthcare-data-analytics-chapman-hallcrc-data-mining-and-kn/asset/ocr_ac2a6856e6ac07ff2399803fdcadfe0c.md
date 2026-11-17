```
Algorithm 2 Region Growing
1: Choose one or many seeds inside of the object or objects to be segmented
2: Set the initial region to be the seeds and the neighbors to be the seed neighbors
3: while There exist neighbors to be processed do
4:     Add neighbor pixels to the region if they fulfill some criteria
5:     Set the new neighbors to be any not yet processed neighbors of the new region
6: end while
```

![](bbox=[0.12, 0.195, 0.88, 0.375])

FIGURE 3.9: MR brain image segmented using confidence connected region growing by placing two seeds: one in the white matter and one in the gray matter. Adapted from Padfield and Ross [52].

user chooses a lower threshold and an upper threshold, and the algorithm starts from the seeds and grows as long as the neighbors of those seeds fall within the bounds of the threshold. This intuitively is similar to thresholding with the exception that only those regions that have a path to a seed are included in the segmentation.

Often, the lower and upper thresholds are not known beforehand, and a significant amount of experimentation is needed to determine them. To assist with this, one popular choice for automating the process is the “confidence connected” algorithm from the Insight Toolkit [15]. This algorithm is more intuitive and enables more robust parameter setting than global threshold based methods because it computes the thresholds from the region as it evolves. It computes the mean and standard deviation of the pixel values currently labeled as foreground and multiplies the standard deviation by a chosen factor in order to define a new interval as outlined in Algorithm 3. An example segmentation result image is shown in Figure 3.9 taken from [52].

```
Algorithm 3 Confidence Connected Region Growing
1: Set a multiplier k and the number of iterations n
2: Set the initial region to be a region around the seeds
3: for i = 0; i < n; i++ do
4:     Measure the mean μ and standard deviation σ of the region
5:     Compute the lower threshold tl = μ − kσ and upper threshold tu = μ + kσ
6:     Add all neighbor pixels of the original seeds that have intensities between tl and tu
7: end for
```

# 3.4.4 Clustering

Another category of segmentation algorithms falls into the broad category of clustering or classification approaches. Clustering techniques are algorithms that separate the data into a set of differ-