Following Microsoft Common Objects in Context (MS-COCO) [Lin14], the AP is computed using 101-point interpolation across a range of IoU thresholds for each class, commonly [0.5, 0.95] with a step of 0.05. For the cth class, the AP is defined as:

```
AP_{c^{th}} = \int_{0}^{1} Precision(r) \, dr, \quad (2.41)
```

where Precision(r) represents the precision at a given recall level r. Then, the mean Average Precision (mAP) is computed by averaging across all C classes as follows:

```
mAP = \frac{1}{C} \sum_{c=1}^{C} AP_{c^{th}}. \quad (2.42)
```

The Average Recall (AR) is defined as the area under the recall-IoU graph. Specifically, for each class, the AR is computed by doubling the area under the graph with IoU threshold range of [0.5, 1.0]. For the cth class, the AR is denoted by:

```
AR_{c^{th}} = 2 \int_{0.5}^{1} Recall(iou) \, diou, \quad (2.43)
```

where Recall(iou) is the recall value for the IoU threshold iou. Analogous to mAP, the mean Average Recall (mAR) finally averages the AR for all classes.

The AP metric captures the trade-off between precision and recall as the IoU threshold varies. A high AP indicates that the model is accurate while being able to find most of the objects. On the other hand, a high AR suggests that the model can consistently detect a high proportion of objects, even with higher precision. This reflects the robustness of the model in detecting objects with different difficulty levels.