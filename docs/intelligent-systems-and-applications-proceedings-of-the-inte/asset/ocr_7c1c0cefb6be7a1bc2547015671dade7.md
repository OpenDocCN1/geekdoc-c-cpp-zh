# 5) Classification

The MC obtained from step 4 actually is the Web spam detection rules and is used for classification. A new Web host (antigen) is recognized as spam or normal by the major class labels of the k cell memories which best match this antigen. K is experimentally determined as 1.0 in this paper.

# 4 Experiments

# 4.1 Data set preparation

WEB SPAM-UK-2006 data set is a public Web Spam data set annotated at the level of hosts and consists of spam and non-spam pages crawled randomly from the internet of .uk web domain. The number of spam and Normal Web pages is 1978 and 6511, separately. The data set is imbalance. We will check the performance of our approach in terms of imbalance and balanced data set. The features of data are selected based on χ2 method. Three evaluation criteria, Precision, Recall, and F-Measure, are used in the experiments.

# Table 1. Confusion matrix and Precision/Recall

| | Classified as Spam | Classified as Normal | Recall |
| :--- | :--- | :--- | :--- |
| Spam | TP | FN | TP/(TP+FN) |
| Normal | FP | TN | |
| Precision | TP/(TP+FP) | | |

In Table 1, spam instances are recognized as positive data, while normal instances as negative data. If a spam is detected as spam, it denotes True Positive (TP). Following the similar definition, FN means False Negative. FP and TN mean False Positive and True Positive and True Negative, separately. Precision is the percentage of TP instances in all instances labeled as spam by the classifier. Recall is the percentage of correctly labeled spam data out of all spam instances. F-Measure balances Precision and Recall, which is defined as Eq. 10.

\( F - Measure = \frac{2 \times Precision \times Recall}{Precision + Recall} \) (10)

The experiments are carried out with different numbers of features and to compare the detection performance of WSD-AIS with Naïve Bayes (NB) algorithm.

Many factors may impact the experiment results, such as mutation function or the number of memory cells. The 10-fold cross validation is used to improve accuracy. The dataset is partitioned randomly into ten parts. Each experiment is repeated ten times by randomly selecting one part for testing and using the remaining nine parts for training with WSD-AIS and Naïve Bayes.