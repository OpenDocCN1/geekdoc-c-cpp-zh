# Table 5.12: PASCAL-VOC G-FSOD (nA50) results for K = 1,2,3,5,10-shot settings for all three splits are reported. Similar to [Fan21, Gui22b], w/E denotes the ensemble-based paradigm. The best and second-best results are color coded.

| Methods / Shots | w/E | Novel Set 1 | Novel Set 2 | Novel Set 3 |
|---|---|---|---|---|
| | | 1 2 3 5 10 | 1 2 3 5 10 | 1 2 3 5 10 |
| FRCN+full(Wu20a) | x | 15.2 20.3 29.0 25.5 28.7 | 13.4 20.6 28.6 32.4 38.8 | 19.6 20.8 28.7 42.2 42.1 |
| TFA w/ fc(Wu20a) | x | 36.8 29.1 43.6 55.7 57.0 | 18.2 29.0 33.4 35.5 39.9 | 27.7 33.6 42.5 48.7 50.2 |
| TFA w/ cos(Wu20a) | x | 39.8 36.1 44.7 55.7 56.0 | 23.5 26.9 34.1 35.1 39.1 | 30.8 34.8 42.8 49.5 49.8 |
| MPSR(Wu20a) | x | 42.8 43.6 48.4 55.3 61.2 | 29.8 28.1 41.6 42.6 47.0 | 35.9 46.0 43.7 48.9 51.3 |
| DeFRCN(Wu20a) | x | 43.1 45.6 49.8 57.3 62.0 | 27.7 29.3 41.4 42.7 47.1 | 35.3 47.4 46.1 49.2 52.5 |
| RetNet-RCNN | x | 16.8 20.1 40.3 38.2 43.7 | 7.7 12.0 41.9 21.9 31.2 | 9.2 13.9 26.2 39.2 36.2 |
| FSRW[Fan21] | x | 14.8 15.5 26.7 33.9 47.2 | 15.7 15.3 27.2 30.1 39.2 | 19.2 21.7 25.7 40.6 41.3 |
| MetaDet[Wan19] | x | 18.9 20.6 30.2 36.8 49.6 | 21.8 23.1 27.8 31.7 43.0 | 20.6 23.9 29.4 43.9 44.1 |
| FadEView*[Zhao20] | x | 25.4 20.4 37.4 36.1 42.3 | 29.9 21.7 22.6 25.6 29.2 | 23.4 19.0 29.8 33.2 39.8 |
| CFA w/ fc [Gui22b] | x | 48.0 35.5 40.9 54.1 56.9 | 22.2 27.1 35.2 38.5 40.9 | 29.7 35.1 39.5 47.2 51.3 |
| CFA w/ cos [Gui22b] | x | 41.4 33.3 42.6 55.7 57.3 | 21.5 27.4 35.3 39.1 42.1 | 31.4 34.8 41.0 49.9 49.8 |
| CFA w/ cos* [Gui22b] | x | 44.2 43.3 53.4 66.5 67.4 | 28.1 30.8 41.1 43.9 47.1 | 34.7 37.8 46.6 49.9 52.3 |
| DeFRCN-UPFR | x | 60.2 64.7 66.4 70.1 68.4 | 38.7 46.4 52.8 56.2 56.4 | 55.5 58.7 57.9 61.2 64.7 |
| Retentive R-CNN[Retentive] | ✓ | 42.4 45.8 45.9 53.7 56.1 | 21.7 27.8 35.2 37.0 40.3 | 30.2 37.6 43.0 49.7 50.1 |
| CFA w/ fc [Gui22b] | ✓ | 39.0 34.9 41.4 54.8 57.0 | 21.8 26.1 35.3 37.1 40.1 | 29.9 34.3 40.1 47.0 52.6 |
| CFA w/ cos [Gui22b] | ✓ | 42.4 43.9 50.3 56.6 57.3 | 21.0 27.5 35.3 38.6 41.4 | 32.3 38.0 44.5 49.8 52.7 |
| CFA-DeFRCN [Gui22b] | ✓ | 59.0 63.3 66.4 68.4 68.3 | 37.0 45.8 54.0 54.2 52.3 | 54.8 56.5 56.5 61.3 63.5 |
| DeFRCN-UPFR | ✓ | 61.0 64.3 67.8 67.7 69.0 | 38.3 46.9 51.4 55.7 56.4 | 55.3 59.4 57.5 62.8 64.1 |

# Table 5.13: An ablation study performed on MS-COCO for the 10-shot setting to highlight the impact of different design choices. BT and NT denote base training and novel training, respectively. UE denotes uncertainty estimation (aleatoric and epistemic). ATT is the stage-wise instance-level attention.

| Model Configuration | Base Training AP | Base Training AR | Base Training bAP | Base Training bAR | Novel Training nAP | Novel Training nAR | Overall AP | Overall AR |
|---|---|---|---|---|---|---|---|---|
| A DeFRCN | 38.5 | 33.2 | 36.5 | 32.4 | 16.8 | 20.2 | 31.6 | 29.4 |
| B DeFRCN (NT, UE) | 38.5 | 33.2 | 34.9 | 31.3 | 17.5 | 20.8 | 30.5 | 28.6 |
| C DeFRCN | 41.4 | 35.7 | 38.2 | 34.1 | 17.5 | 22.2 | 33.0 | 31.0 |
| D DeFRCN (NT, UE) | 41.4 | 35.7 | 36.2 | 34.2 | 16.2 | 22.5 | 31.1 | 31.3 |
| E DeFRCN (BT + NT, UE) | 42.0 | 36.1 | 40.2 | 36.6 | 19.0 | 23.6 | 34.7 | 32.6 |
| F DeFRCN (BT, UE, NT, ATT) | 42.0 | 36.1 | 40.2 | 36.6 | 19.3 | 24.2 | 34.8 | 32.8 |
| G DeFRCN (BT + NT, UE + ATT) | 41.7 | 36.2 | 37.3 | 34.6 | 18.7 | 23.6 | 32.6 | 31.8 |
| H DeFRCN (BT, UE, NT, UE + ATT) (UPFR) | 42.6 | 36.1 | 40.5 | 36.7 | 19.2 | 24.0 | 35.0 | 32.8 |