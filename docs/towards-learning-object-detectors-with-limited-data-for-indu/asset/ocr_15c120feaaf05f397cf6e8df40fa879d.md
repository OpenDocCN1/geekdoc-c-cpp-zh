# Table 5.2: The G-FSOD results for the $K = 1,2,3,5,10$-shot settings on the three different sets of PASCAL-VOC (AP50) are presented. w/E indicates whether the ensemble-learning based evaluation protocol of Retentive-RCNN [Fan21] was applied. The best and second-best results are highlighted. An asterisk (*) denotes results reported in [Fan21, Qian21].

| Methods / Shots | w/E | All Set 1 | | | | | All Set 2 | | | | | All Set 3 | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 1 | 2 | 3 | 5 | 10 | 1 | 2 | 3 | 5 | 10 | 1 | 2 | 3 | 5 | 10 |
| FRCN-t-full[Wan20a] | x | 55 | 54.7 | 51.6 | 68.1 | 60.9 | 90.1 | 53.7 | 53.6 | 55.9 | 55.5 | 58.5 | 59.1 | 58.7 | 61.8 | 60.8 |
| TFA w/ [w/o]Wan20a] | x | 69.3 | 66.9 | 70.3 | 73.4 | 73.2 | 64.7 | 66.3 | 67.7 | 68.3 | 68.7 | 67.8 | 68.9 | 70.8 | 72.3 | 72.2 |
| TFA w/ cos[Wan20a] | x | 69.7 | 68.2 | 70.5 | 73.4 | 72.8 | 65.5 | 65.0 | 67.7 | 68.0 | 68.6 | 67.9 | 68.6 | 71.0 | 72.5 | 72.4 |
| MPSR[Yan20] | x | 69.8 | 69.2 | 70.5 | 73.2 | 72.8 | 65.5 | 66.8 | 67.8 | 68.6 | 68.6 | 68.1 | 69.0 | 71.2 | 72.3 | 72.7 |
| Meta R-CNN[Han20] | x | 71.3 | 73.2 | 73.7 | 75.1 | 74.6 | 68.6 | 69.8 | 71.6 | 72.5 | 71.5 | 72.5 | 73.5 | 72.7 | 74.1 | 73.9 |
| Meta R-CNN[Yan19] | x | 71.5 | 70.5 | 76.2 | 49.3 | 55.6 | 19.4 | 33.2 | 34.8 | 44.4 | 53.9 | 20.3 | 31.0 | 41.2 | 48.0 | 55.1 |
| FSRW[Kan18] | x | 53.5 | 50.5 | 55.3 | 56.9 | 55.5 | 55.1 | 54.2 | 52.5 | 57.5 | 58.9 | 54.2 | 53.5 | 54.7 | 58.6 | 57.6 |
| FsDetView[Xin20] | x | 36.4 | 40.3 | 40.1 | 50.0 | 55.3 | 36.3 | 43.7 | 41.6 | 45.8 | 54.1 | 37.0 | 39.5 | 40.7 | 50.7 | 54.8 |
| CFA w/ fc | x | 69.5 | 68.2 | 69.8 | 73.5 | 74.3 | 66.0 | 66.9 | 69.2 | 70.1 | 71.7 | 67.9 | 69.0 | 79.2 | 72.6 | 73.5 |
| CFA w/ cos | x | 69.1 | 69.8 | 71.9 | 73.6 | 73.9 | 64.8 | 66.5 | 68.3 | 69.5 | 70.5 | 67.7 | 69.7 | 71.9 | 73.0 | 73.5 |
| CFA-DeFCN | x | 73.8 | 74.6 | 74.5 | 76.0 | 74.4 | 69.5 | 71.4 | 72.0 | 73.3 | 72.9 | 72.9 | 73.9 | 73.0 | 74.1 | 74.4 |
| Retentive R-CNN[Fan21] | ✓ | 70.3 | 69.3 | 72.1 | 74.0 | 74.6 | 67.0 | 68.4 | 70.2 | 70.9 | 71.5 | 69.0 | 70.9 | 72.3 | 73.9 | 73.4 |
| CFA w/ fc | ✓ | 73.5 | 69.8 | 72.1 | 74.4 | 74.6 | 67.9 | 69.8 | 70.9 | 70.8 | 71.8 | 69.4 | 70.7 | 72.4 | 73.9 | 74.5 |
| CFA w/ cos | ✓ | 71.4 | 71.8 | 73.3 | 74.9 | 75.0 | 66.8 | 68.4 | 70.4 | 71.1 | 71.9 | 69.7 | 71.2 | 72.6 | 74.0 | 74.7 |
| CFA-DeFCN | ✓ | 75.0 | 76.0 | 76.8 | 77.3 | 77.3 | 70.4 | 72.7 | 73.7 | 74.7 | 74.2 | 74.7 | 75.5 | 75.0 | 76.2 | 76.4 |

# Ablation Experiments

# Impact of Unfreezing Different Components

The influence of various model components in the G-FSOD setting is examined. The results are presented in Table 5.4. Firstly, it is observed that unfreezing either the RPN or the RoI-head alone yields suboptimal results. Although there is a slight increase in bAP compared to the frozen model, there is a slight decrease in nAP due to overfitting of the unfrozen component to the few novel shots. Secondly, the best results in both TFA [Wan20a] and CFA are obtained when unfreezing both the RPN and RoI-head. However, unfreezing the backbone leads to degraded results. Lastly, CFA demonstrates a superior ability to guide the gradients in the expanded search space when the RPN and RoI-heads are unfrozen.