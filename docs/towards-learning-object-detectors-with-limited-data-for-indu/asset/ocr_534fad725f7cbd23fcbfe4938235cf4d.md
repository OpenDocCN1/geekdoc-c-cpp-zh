Table B.4: An investigation into cross-domain training settings in both the meta-training and meta-testing phases on the T-Less dataset is conducted. The Attention-RPN [Fan20] serves as the baseline for all experiments. $\sqrt{Few}$ indicates the presence of few-shot samples from the base task in the target domain. The rows highlighted in gray indicate the use of our proposed DR approach.

| Support Source | Support Target | Query Source | Query Target | Meta-Testing | AP | AP50 | AP75 | AR | 5-shots AP | AP50 | AP75 | AR | 10-shots AP | AP50 | AP75 | AR |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $\checkmark$ | | $\checkmark$ | | | 1.7 | 3.0 | 1.8 | 4.1 | 6.1 | 10.1 | 6.5 | 13.3 | | | | |
| $\checkmark$ | $\checkmark$ | $\checkmark$ | $\checkmark$ | Source Only | 6.8 | 12.6 | 6.9 | 19.9 | 10.2 | 16.0 | 11.6 | 21.9 | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | 12.9 | 22.1 | 13.0 | 35.2 | 23.5 | 34.0 | 25.7 | 49.0 | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | **17.4** | **26.5** | **18.9** | **39.9** | **31.2** | **45.8** | **34.0** | **61.0** | | | |
| $\checkmark$ | $\checkmark$ | $\checkmark$ | $\checkmark$ | Target Only | 38.3 | 54.7 | 43.0 | 56.5 | 48.7 | 65.2 | 55.0 | 64.6 | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | 37.5 | 50.8 | 42.5 | 53.9 | 51.7 | 68.4 | 58.7 | 62.7 | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | 39.9 | 54.0 | 44.6 | 58.9 | 48.3 | 62.4 | 53.7 | 66.1 | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | **39.9** | **55.2** | **44.6** | **62.9** | **49.2** | **65.0** | **54.6** | **69.7** | | | |

feature-level augmentation stabilize the meta-testing process while reducing the number of false negatives and positives.

# Cross-Domain Training

Table B.4 explores different cross-domain settings to analyze existing domain gaps in meta-training and meta-testing. The proposed DR approach is selectively applied in the highlighted rows of Table B.4. The following deductions are made.

Firstly, the domain gap can be significantly reduced by the existence of target-domain samples for novel classes, even in cases where no target-domain samples were seen during meta-training. Secondly, the MDTS in meta-training remains beneficial regardless of the samples seen during meta-testing. Rows 3, 4, 7, 8 in Table B.4 demonstrate that the model achieves higher AR than the oracle under the 5-10-shot settings, higher AP under the 5-shot setting, and an AP close to the oracle under the 10-shot setting. Thirdly, applying the DR approach during target-only meta-testing improves performance compared to the oracle in 5-shot settings (AR and AP) and 10-shot settings (AR).