![](bbox=[0.15, 0.06, 0.85, 0.36])

**FIGURE 20.3:** A typical example of a neural network, where the perceptrons in the hidden layer are learned to weight the features from the input layer in order to predict the correct class label in the output layer.

The basic ISA network can be mathematically formulated as follows: Given \(N\) input patches \(\vec{x}_i\), it aims to estimate the parameter matrix \(W \in R^{k \times d}\) associated with the first layer and the parameter matrix \(V \in R^{m \times k}\) associated with the second layer by minimizing the following energy function:

```
\(\arg \min_{W,V} \sum_{i=1}^N \sum_{j=1}^m R_j(\vec{x}_i, W, V), \text{where } WW^T = I, \quad (20.1)\)
```

where \(R_j(\vec{x}_i, W, V) = \sqrt{\sum_{l=1}^k V_{jl} (\sum_{p=1}^d W_{lp} x_i^p)^2}\), and \(I\) is the identity matrix. \(d, k,\) and \(m\) denotes the dimension of \(\vec{x}_i\), number of simple units, and the number of pooling units, respectively in the ISA network. Figure 20.6 shows typical simple unit structures learned by the basic ISA network from the prostate T2 MR images with \(16 \times 16 \times 2\) dimensional patches.

In order to obtain higher level abstraction information, more layers are needed so that the deep ISA network is constructed. First, the low level ISA network is built as illustrated in Figure 20.5 for image patches with smaller sizes. Then, the trained low level ISA network is used as the basic building block to extract higher-level features from larger-image patches in a convolutional manner. The stacked ISA network architecture is illustrated in Figure 20.7.

As shown in Figure 20.2, features learned by the stacked ISA demonstrate superior discriminant and representation power for the prostate T2 MR images, where the reference voxel is only similar to its neighboring voxels with similar anatomical properties.

The learned features from the stacked ISA network can be integrated with any classifier or multitaskes-based segmentation methods to perform the segmentation task. For instance, it can be integrated with SVM [13], Adaboost [21], random forest [8], or sparse representation-based label propagation [37]. Figure 20.8 shows some typical segmentation results on prostate T2 MR images from three different patients by integrating the stacked ISA features with sparse representation-based label propagation [37].