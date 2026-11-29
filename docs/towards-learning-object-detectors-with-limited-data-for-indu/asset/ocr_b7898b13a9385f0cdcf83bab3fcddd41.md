| Model | #Parameters [M] | FLOPS [G] | Inference time [s] |
|---|---|---|---|
| Attention-RPN | 55.2 | 178.8 | 0.92 |
| FSRN | 36.4 | 100.4 | 0.49 |

| Model Configuration | nAP | Rare Performance | | | Novel Performance | | | | Inference | | | Transferability |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | mAP | mAP50 | mAP75 | mAP | mAP50 | mAP75 | nAR | PT | FT50 | FT75 | RT |
| A - Vanilla FSRN | 17.7 | 47.8 | 19.1 | 24.1 | 5.7 | 10.4 | 5.2 | 20.2 | 0.32 | 0.39 | 0.27 | 0.84 |
| B - MWST | 30.6 | 45.4 | 33.4 | 52.6 | 12.4 | 21.2 | 12.5 | 30.7 | 0.40 | 0.46 | 0.37 | 0.58 |
| C - Early MF | 32.5 | 48.6 | 35.9 | 54.0 | 15.4 | 23.1 | 15.2 | 31.1 | 0.46 | 0.52 | 0.45 | 0.59 |
| D - LRF | 32.9 | 48.8 | 36.3 | 54.0 | 15.4 | 23.7 | 15.9 | 32.0 | 0.49 | 0.54 | 0.45 | 0.61 |
| E + Gaussian Prototyping | 32.5 | 48.6 | 35.0 | 54.0 | 15.8 | 26.4 | 15.9 | 36.0 | 0.49 | 0.54 | 0.45 | 0.67 |
| F + Adaptive Pooling | 31.3 | 47.0 | 33.4 | 55.6 | 17.4 | 29.6 | 17.9 | 37.0 | 0.56 | 0.63 | 0.54 | 0.69 |

Table 7.4 demonstrates the efficiency and performance of the proposed model. Compared to Attention-RPN, FSRN achieved notable reductions in the number of parameters, with a decrease of 34%. Additionally, the FLOPS count was reduced by 43.8%, indicating improved computational efficiency. Furthermore, FSRN exhibited faster inference times, a reduction of 430ms per image.

# 7.3.3 Ablation Experiments

# Impact of Individual Modules

We conduct extensive experiments to study the effect of individual modules and their interactions. All experiments are evaluated on the MS-COCO dataset. In Table 7.5, the performance on the base classes is reported *after* the meta-training phase to showcase how the overall discriminability of the model is affected by the different components. We also report the performance of the novel classes and their transferability. In configuration A, we start with a direct extension of the meta-learning paradigm on RetinaNet. This version (vanilla FSRN) utilizes a fusion mechanism directly before the detection head similar to Meta-Yolo [Kan18] and the RPN of Attention-RPN. We find that this configuration has almost the same nAP as Meta-Yolo (5.6 in Table 7.1)