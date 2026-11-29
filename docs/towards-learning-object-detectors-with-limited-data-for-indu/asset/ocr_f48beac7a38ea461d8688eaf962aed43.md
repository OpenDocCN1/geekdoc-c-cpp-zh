# Table 5.8: G-FSOD results for K = 5,10,30-shot settings on MS-COCO across 10 different seeds.

| Methods / Shots | 5 shot AP | 5 shot bAP | 5 shot nAP | 10 shot AP | 10 shot bAP | 10 shot nAP | 30 shot AP | 30 shot bAP | 30 shot nAP |
|---|---|---|---|---|---|---|---|---|---|
| TFA w/ ft [Fan20a] | 25.6±0.5 | 31.8±1.5 | 6.9±0.7 | 26.1±0.5 | 32.0±0.5 | 9.1±0.5 | 28.4±0.3 | 33.8±0.3 | 12.0±0.4 |
| TFA w/ cos [Wan20a] | 25.9±0.6 | 32.3±0.6 | 7.0±0.7 | 26.6±0.5 | 32.4±0.6 | 9.1±0.5 | 28.7±0.4 | 34.2±0.4 | 12.1±0.4 |
| CFA w/ ft | 29.1±0.3 | 36.2±0.3 | 7.7±0.6 | 29.9±0.3 | 36.7±0.2 | 9.6±0.6 | 30.8±0.2 | 36.6±0.2 | 13.6±0.3 |
| CFA w/ cos | 29.3±0.2 | 36.0±0.2 | 9.2±0.5 | 30.2±0.2 | 36.6±0.1 | 11.2±0.5 | 31.1±0.1 | 36.6±0.1 | 14.8±0.2 |
| DeFRCN[Qia21] | 27.8±0.3 | 32.6±0.3 | 13.6±0.7 | 29.7±0.2 | 34.0±0.2 | 16.8±0.6 | 31.4±0.1 | 34.8±0.1 | 21.2±0.4 |
| CFA-DeFRCN | 28.4±0.2 | 32.8±0.2 | 15.2±0.5 | 30.2±0.2 | 34.0±0.2 | 18.8±0.4 | 31.7±0.1 | 34.6±0.1 | 23.0±0.3 |

# Table 5.9: G-FSOD results for K = 5,10,30-shot settings on PASCAL-VOC (AP50) across 30 different seeds.

| Set | Methods | 1 | 2 | 3 | 5 | 10 |
|---|---|---|---|---|---|---|
| All Set 1 | CFA w/ fc | 66.3±0.8 | 68.0±0.5 | 70.1±0.4 | 71.7±0.5 | 73.2±0.5 |
| | CFA w/ cos | 66.5±0.9 | 69.2±0.6 | 71.1±0.6 | 72.5±0.4 | 73.4±0.4 |
| | DeFRCN[Qia21] | 67.8±1.4 | 71.3±0.8 | 72.6±0.5 | 73.6±0.5 | 74.1±0.5 |
| | CFA-DeFRCN | 69.0±1.4 | 72.6±0.7 | 73.1±0.4 | 74.0±0.5 | 74.3±0.4 |
| All Set 2 | CFA w/ fc | 64.9±0.9 | 66.4±0.7 | 68.3±0.5 | 69.6±0.3 | 70.8±0.5 |
| | CFA w/ cos | 64.1±0.9 | 66.5±0.5 | 68.1±0.5 | 69.3±0.2 | 70.4±0.4 |
| | DeFRCN[Qia21] | 65.2±1.0 | 68.0±0.8 | 69.2±0.6 | 70.6±0.6 | 71.3±0.5 |
| | CFA-DeFRCN | 66.4±1.0 | 69.0±0.8 | 70.4±0.7 | 71.3±0.7 | 72.1±0.4 |
| All Set 3 | CFA w/ fc | 65.2±0.8 | 66.8±0.8 | 69.1±0.7 | 70.9±0.6 | 72.3±0.4 |
| | CFA w/ cos | 64.9±1.2 | 67.5±1.0 | 69.7±0.8 | 71.6±0.5 | 72.7±0.3 |
| | DeFRCN[Qia21] | 66.9±2.0 | 70.6±0.8 | 71.2±0.6 | 72.9±0.5 | 73.5±0.3 |
| | CFA-DeFRCN | 68.3±1.6 | 71.4±0.8 | 72.3±0.5 | 73.5±0.5 | 74.0±0.3 |

PASCAL-VOC dataset. The same random seeds as TFA [Kan18] and DeFRCN are utilized. CFA consistently improves the overall AP while demonstrating a smaller confidence interval.

# Qualitative Results

Qualitative results of CFA w/cos finetuned with the 30-shot setting are depicted in Figure 5.5. The first three columns showcase different successful scenarios,