+   3. To incorporate epistemic uncertainties, stochasticity is introduced through dropout layers during the training phase. During inference, a series of R forward passes are executed, and the network predictions are collected and averaged to produce the final predictions.

+   4. The predicted box offsets are then applied to the initial proposals, resulting in refined boxes that serve as input for the subsequent R-CNN stage.

This iterative refinement process generates more reliable bounding boxes by capitalizing on the averaged epistemic predictions, which exhibit greater robustness compared to single-run predictions.

# 5.3.3 Experimental Evaluations

The DeCRCN-UPPR method, as introduced in this study, undergoes evaluation on established benchmarks for G-FSOD, specifically the MS-COCO [Lin14] and PASCAL-VOC [Eve10] datasets. To ensure a equitable comparison with prior research endeavors, the identical data partitions utilized in earlier studies [Wan20a, Qia21, Fan21, Gui22b] are adopted.

# Implementation Details

The DeCRCN employs a ResNet-101 [He16] backbone that has undergone pre-training on the ImageNet dataset. It employs three cascaded R-CNN stages characterized by progressively increasing IoU thresholds: 0.5, 0.6, and 0.7, respectively. The network undergoes end-to-end optimization using the Stochastic Gradient Descent (SGD) algorithm, utilizing a mini-batch size of 16. The SGD algorithm is configured with a momentum value of 0.9 and a weight decay factor of 5e-5.

During base training, the total number of iterations is 110,000, with a learning rate of 0.02. Learning rate decay steps are executed at 85,000 and 100,000 iterations. Gradients stemming from the CenterNet-RPN are attenuated, and