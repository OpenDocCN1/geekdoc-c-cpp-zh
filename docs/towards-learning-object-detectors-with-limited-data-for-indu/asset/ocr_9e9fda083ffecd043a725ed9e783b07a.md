# CenterNet

Most previously reviewed object detection methods are anchor-based, relying on predefined anchor boxes with fixed sizes and aspect ratios. However, this dependency on predefined anchor sizes may impede the detection of objects with a broad range of sizes and shapes, especially for small objects and objects with uncommon aspect ratios. To this end, anchorless object detectors predict the bounding boxes of objects without any predefined assumptions regarding their size or shape. Instead, an anchorless detector directly regresses the bounding boxes from the feature maps of the input image. This enables them to improve the accuracy and efficiency of object detection for objects with different sizes and aspect ratios, especially for smaller objects.

CenterNet [Dua19] was a pioneer anchorless detector representing the object as a point, namely the keypoint, corresponding to the bounding box center. CenterNet comprises three heads: keypoint heatmap, localization offset, and object size. The keypoint heatmap head outputs $C$ channels, one for each class, where a heatmap value evaluates to one at the center of the object and exponentially decreases as it moves further away from that center. The heatmap loss $\mathcal{L}_{hm}$ is defined as the MSE between the predicted heatmap $Y_{xy}^c$ for class $c$ and the ground-truth heatmap $\hat{Y}_{xy}^c$:

```
$$
\mathcal{L}_{hm} = -\frac{1}{N_{kp}} \sum_{xy} \sum_{c=1}^C \begin{cases} (1 - \hat{Y}_{xy}^c)^\alpha \log(\hat{Y}_{xy}^c), & \text{if } Y_{xy}^c = 1. \\ (1 - Y_{xy}^c)^\beta (\hat{Y}_{xy}^c)^\alpha \log(1 - \hat{Y}_{xy}^c), & \text{otherwise.} \end{cases}
$$
```

$N_{kp}$ is the total number of keypoints. $x$ and $y$ denote the keypoints coordinates. $\alpha$ and $\beta$ are hyperparameters that balance the positive and negative samples. For a positive sample $Y_{xy}^c = 1$ or a negative sample, a focal loss is utilized with the only difference of a modulating factor $(1 - Y_{xy}^c)^\beta$ to reduce the contribution of negative examples. The generated heatmaps are in a lower spatial resolution, where the width and height of the input image are divided