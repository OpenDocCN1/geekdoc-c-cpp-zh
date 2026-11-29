
- 5.13 An ablation study performed on MS-COCO for the 10-shot setting to highlight the impact of different design choices. BT and NT denote base training and novel training, respectively. UE denotes uncertainty estimation (aleatoric and epistemic). ATT is the stage-wise instance-level attention. . . . . . . . . . . . . . . . . . . . . 100

- 5.14 Multiple runs G-FSOD results for K = 5,10,30-shot settings on MS-COCO for multiple runs using 10 different seeds. . . . . . . . . . . . . . . . . . . . . 101

- 5.15 The G-FSOD multiple runs results for K = 1,2,3,5,10-shot settings on the three all sets of PASCAL-VOC (AP50). . . . . . . . . . . . . . . . . . . . . 101

- 5.16 G-FSOD results for K = 1,2,3,5,10-shot settings on the three novel sets of PASCAL VOC (nAP50). . . . . . . . . . . . . . . . . . . . . 102

- 6.1 The G-FSOD results on MS-COCO for K = 5,10,30-shot settings. w/E indicates the ensemble-based evaluation protocol [Fan21]. w/B denotes whether the base data is available during novel finetuning. The best and second-best results are reported. . . . . . . . . . . . . . . . . . . . . 119

- 6.2 The G-FSOD results for various baselines, with DeFRCN [Qia21] being the base model, on MS-COCO for K = 5,10,30-shot settings. w/E indicates the ensemble-based evaluation protocol [Fan21]. w/B denotes whether the base data is available during novel finetuning. ✓_F indicates finetuning with offline stored base RoI features. KD is the proposed knowledge distillation approach. The best and second-best results are reported. . . . . . . . . . . . . . . . . . . . . 120

- 6.3 The G-FSOD results (AP50) on PASCAL-VOC for K = 1,2,3,5,10-shot settings for the three different splits. w/E indicates the ensemble-based evaluation protocol [Fan21]. w/B denotes whether the base data is available during novel finetuning. The best and second-best results are reported. . . . . . . . . . . . . . . . . . . . . 121

- 6.4 The G-FSOD novel results (nAP50) on PASCAL-VOC for K = 1,2,3,5,10-shot settings for the three different splits. w/E indicates the ensemble-based evaluation protocol [Fan21]. w/B denotes whether the base data is available during novel fine-tuning. The best and second-best results are reported. “-” represents missing results in previous works. “**” denotes results reported in [Gui2b]. 122

- 6.5 Investigation of various design choices in the generator on the MS-COCO dataset in the 10-shot setting, without the inclusion of any additional regularization techniques. Memory here refers to the additional storage needed beyond the detection model. 123

- 6.6 The impact of the number of generated features per class and using fixed samples on forgetting and detection performance is examined in the absence of any additional regularization techniques. 124

- 6.7 The placement of data watchers to capture useful statistics for improved feature generation is investigated in relation to the frozen BN layers and the subsequent activations. The results are reported for the 10-shot setting on MS-COCO. 125

- 6.8 Analysis of the incremental contribution of different components on MS-COCO using the 10-shot setting. 126

- 6.9 The influence of different architectural design choices on the generator performance is examined on MS-COCO with a 10-shot setting. The DeFRCN [Qia21] model is finetuned without base data using the generator without any regularization techniques. 127

- 6.10 A comparison is made between the full FIM variant of EWC and the utilized mean FIM variant (mEWC) in the context of NIIF-DeFRCN on MS-COCO (10-shot). Additionally, an investigation is conducted to examine the effect of scaling the EWC/mEWC regularization term. 129

- 6.11 The impact of different finetuning loss components on MS-COCO (10-shot) is examined when finetuning DeFRCN [Qia21] without base data using the generator without any regularization techniques. . . . 130

- 6.12 The G-FSOD results for K = 5,10,30-shot settings on MS-COCO are reported for multiple runs using 10 different seeds. . . . 131

- 6.13 The G-FSOD results (AP50) for K = 1,2,3,5,10-shot settings on PASCAL-VOC are reported for multiple runs using 30 different seeds. . . . 131

- 6.14 The G-FSOD novel results (nAP50) for K = 1,2,3,5,10-shot settings on PASCAL-VOC are reported for multiple runs using 30 different seeds. . . . 132

- 7.1 Proposed transferability metrics of some works . . . . 138

- 7.2 The few-shot detection results on the MS-COCO dataset are reported for the 20 novel PASCAL-VOC classes with K = 5, 10, 30 shots. The original paper did not provide results for the cases denoted by '-' in the report. The upper section of the table represents the dense meta-detectors only. . . . 152

- 7.3 The novel detection performance (nAP50) for the five novel categories is reported in the evaluation of few-shot object detection on PASCAL-VOC. The results are presented for all three splits, considering K = 1,2,3,5,10 shots. . . . 152

- 7.4 A complexity analysis of the proposed FSRN and Attention-RPN [Fan20] on the 10-shot MS-COCO setting using a Nvidia GeForce 1080 GPU. . . . 154

- 7.5 Ablation study conducted on a 10-shot MS-COCO dataset explores the incremental contributions of each proposed module. . . . 154

- 7.6 Ablation study on the various class prototyping approaches using 10-shot MS-COCO setting. . . . 155

- 7.7 Ablation study on data augmentations. We report the mean Averaged Precision and mean Averaged Recall on the 20 novel classes of MS-COCO in 10-shot setting. . . . 156

- 7.8 Receptive field effect. We report the mean Averaged Precision and mean Averaged Recall on the 20 novel classes of MS-COCO in 10-shot setting. . . . . . . . . . . . . . . . . . . . . 157

- 7.9 Effect of FL hyperparameters . . . . . . . . . . . . . . . . . . . . . . . . . . 158

- 7.10 Effect of the number of anchors . . . . . . . . . . . . . . . . . . . . . . . . 159

- 7.11 Ablation study on the various backbones for FSRN using 10-shot MS-COCO setting. . . . . . . . . . . . . . . . . . . . . . . . . . 159

- 7.12 The complexity analysis of different backbones on the various backbones on a 224 x 224 x 3 image on a Nvidia Tesla V100 GPU. . . . . . . . . . . . . . . . . . . . . . . . . . 159

- B.1 Results on T-Less Synthetic → Real domain gap. Mixed Domain Training Strategy (MDTS) denotes the mixed domain training strategy (source + few-shot target data) introduced in Section B.3.4. MDTS-Aug denotes source data augmented with DR. . . . . . . . . . . . . . . . . . . . . . . . . . 225

- B.2 Results on PASCAL-VOC → ExDark domain gap. MDTS-Aug denotes source data augmented with DR. Note that no PASCAL-VOC background augmentation is used since PASCAL-VOC is the source domain dataset. . . . . . . . . . . . . . . . . . . . . . . . . . 226

- B.3 The impact of meta-testing on T-Less data with meta-trained weights on mixed domain samples in the base task with the MDTS. . . . . . . . . . . . . . . . . . . . . . . . . . 228

- B.4 An investigation into cross-domain training settings in both the meta-training and meta-testing phases on the T-Less dataset is conducted. The Attention-RPN (Fan20) serves as the baseline for all experiments. ✓few indicates the presence of few-shot samples from the base task in the target domain. The rows highlighted in gray indicate the use of our proposed DR approach. . . . . . . . . . . . . . . . . . . . . . . . . . 229

## Acronyms

- **ABD** Always Be Dreaming
- **AdaPool** Adaptive Pooling
- **AI** Artificial Intelligence
- **ANN** Artificial Neural Network
- **AP** Average Precision
- **AR** Average Recall
- **bAP** base Average Precision
- **bAR** base Average Recall
- **BN** Batch Normalization
- **CBAM** Convolutional Block Attention Module
- **CFA** Constraint-based Finetuning Approach
- **CFCE** Contrastive Foreground-Class Embedding
- **CL** Continual Learning
- **CNN** Convolutional Neural Network
