is done during training and inference, ensuring consistency between the two and leading to more accurate localization. Additionally, the regression offsets are normalized using their mean and variance to facilitate multi-task learning.

**Cascade R-CNN Loss.** Each stage $s$, the R-CNN comprises a classifier $h^*_{cls}$ and a bounding box regressor $h^*_{reg}$, which are optimized for an IoU threshold of $t^s$. The loss function for a single stage is given by

```
\(\mathcal{L}^s_{\text{R-CNN}} = \mathcal{L}^{\text{RCNN}}_{\text{cls}}(\hat{\mathbf{p}}^s, c) + \lambda^s_{\text{loc}} \mathbb{1}_{c \ge 1} \mathcal{L}^{\text{RCNN}}_{\text{loc}}(\hat{\mathbf{b}}^c, \mathbf{b}_1), \quad (2.29)\)
```

where \(\hat{p}^s = h^s_{cls}(x^s)\) is the predicted probability for the current stage input \(x^s\). \(\hat{\mathbf{b}}^s = h^s_{reg}(x^{s-1}, \hat{\mathbf{b}}^{s-1})\) is the predicted bounding box based on the preceding bounding box from the previous stage. The classification and regression loss functions are computed as previously defined in 2.20 and 2.21, respectively;

The classification and regression losses are summed together at each stage and weighted by a loss balance parameter \(\lambda^s_{loc}\). In the first R-CNN stage, \(\lambda^{s=1}_{loc}\) is set to a large value to encourage accurate detection at lower IoU thresholds, and it is gradually lowered in succeeding stages to promote the network to focus on increasingly challenging objects. For S R-CNN stages, the overall training loss \(\mathcal{L}_{\text{det}}\) is:

```
\(\mathcal{L}_{\text{det}} = \mathcal{L}_{\text{RPN}} + \sum_{s=1}^{S} \mathcal{L}^s_{\text{R-CNN}}: \quad (2.30)\)
```

# ## 2.2.3 One-Stage Detection Networks

While two-stage frameworks yield high detection accuracy, particularly in cases where the objects are small or heavily occluded, they come at the expense of higher computational complexity and longer inference time. On the other hand, a one-stage framework works in a single-step process. It directly predicts the class labels and bounding boxes for each object without any intermediate region proposal step. Unlike the two-stage framework, it is faster and computationally efficient but may not achieve high detection accuracy, especially when objects are small or densely packed.