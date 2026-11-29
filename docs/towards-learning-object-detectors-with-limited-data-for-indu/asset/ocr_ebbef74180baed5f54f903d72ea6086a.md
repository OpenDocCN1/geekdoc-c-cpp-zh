![](bbox=[0.156, 0.106, 0.903, 0.226])

Figure 2.7: A detailed overview of the Faster R-CNN architecture. The image is sampled from the MS-COCO dataset [Lin14]. The image initially goes through the backbone, resulting in feature maps. These feature maps are then input into the RPN, which generates anchors and subsequently identifies object proposals (red boxes). The object proposals are then fed to the RoI pooling layer along with the input feature maps to produce RoI pooled features. Lastly, the R-CNN module performs further feature extraction at the instance level, yielding classification scores s and bounding boxes b.

offset \(\delta_t = (\delta_t^x, \delta_t^y, \delta_t^w, \delta_t^h)\) is parametrized as follows:

```
\(\delta_t^x = (b_t^x - b_t^w)/b_t^w, \quad (2.23)\)
\(\delta_t^y = (b_t^y - b_t^y)/b_t^h, \quad (2.24)\)
\(\delta_t^w = \log(b_t^w/b^w), \quad (2.25)\)
\(\delta_t^h = \log(b_t^h/b^h). \quad (2.26)\)
```

During training, Fast R-CNN samples 64 proposals for each input image, out of which 25% are foreground instances. Instances are considered to be foreground if their IoU \(\ge 0.5\) and background if \(0.1 \le \text{IoU} < 0.5\).

# Faster R-CNN

Despite the improvements made by Fast R-CNN, the SS algorithm remains a bottleneck. It is important to note that the SS algorithm runs on a Central Processing Unit (CPU) and not a GPU, increasing both the training and testing time.

# Region Proposal Network (RPN).

Faster R-CNN [Ren15] replaces the SS algorithm with a 3-layer CNN, namely the RPN. The RPN comprises a shared \(3 \times 3\) convolutional layer followed by two \(1 \times 1\) convolutions for the objectness