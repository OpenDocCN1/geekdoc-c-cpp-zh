Table B.2: Results on PASCAL-VOC → ExDark domain gap. MDTS-Aug denotes source data augmented with DR. Note that no PASCAL-VOC background augmentation is used since PASCAL-VOC is the source domain dataset.

| Methods | Meta-Training Data Domain | Meta-Testing Data Domain | AP | AP50 | AP75 | AR | AP | AP50 | AP75 | AR |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| \multirow{3}{*}{Baselines} | (a) Source | \multirow{3}{*}{Source} | 10.1 | 26.4 | 5.4 | 16.9 | 12.1 | 32.4 | 6.0 | 20.0 |
| | (b) Target | | 5.3 | 16.1 | 1.8 | 11.1 | 6.9 | 21.9 | 2.9 | 14.1 |
| | (c) MDTS | | 11.8 | 29.9 | 6.7 | 21.3 | 13.5 | 34.3 | 7.7 | 21.8 |
| \multirow{3}{*}{Ours} | Source | \multirow{3}{*}{Source} | 11.0 | 28.6 | 6.5 | 20.7 | 13.6 | 34.7 | 9.4 | 23.6 |
| | MDTS-Aug | | 13.0 | 32.6 | 7.4 | 21.5 | 13.9 | 35.7 | 9.6 | 25.0 |
| | MDTS | | 13.9 | 34.6 | 8.1 | 21.5 | 14.4 | 35.5 | 9.6 | 25.4 |
| Oracle | Target | Target | 10.0 | 24.7 | 7.2 | 21.2 | 14.2 | 35.4 | 9.4 | 25.5 |

# B.4.3 Comparison Results

Three variants of the proposed model are tested. The first variant is meta-trained solely on source data, the second one is trained on source data augmented with proposed DR techniques, and the final variant uses MDTS with source and few-shot target data. The three variants are meta-tested with the proposed DR techniques, CFCE loss, and feature-level augmentations. As an oracle (upper bound), an Attention-RPN [Fan20] model meta-trained and meta-tested on actual target data is considered.

# Results on T-Less Synthetic → Real

Table B.1 presents the results on the T-Less domain gap for _K_ = 5 and _K_ = 10-shot settings. It is observed that the source-only (baseline (a)) experiences a significant performance drop in AP and AR, declining from 51.7 to 6.1, and 62.7 to 13.3, respectively, when no DR is applied. On the other hand, MDTS (variant (c)) outperforms meta-training on even data alone (baseline (b) and (c)). Contrary to expectations, MDTS even surpasses target-only meta-training. This can be attributed to the fact that the model reaches a better optimum when exposed to two different data distributions of the same classes during meta-training.