![](bbox=[0.22, 0.08, 0.82, 0.39])

# Fig. 1. Work flow of severity prediction

to get the stable prediction performance. The experimental results show that the performance is stable if there are enough training reports of each severity level. Finally, they show that cross-component prediction cannot achieve good performance as single component prediction.

In 2011, Lamkanfi et al. further discussed other classification algorithms for predicting severity. Naïve Bayes (NB) classifiers, Multinomial NB classifiers, 1-NN classifiers, and Support Vector Machines (SVM)[4]. Their results show that Multinomial NB (MNB) classifiers can have the best performance in Area Under Curve (AUC) measures.

In 2012, Tian, Lo, and Sun used a similarity scheme to predict the fine-grained severity [6]. In their work, a BM25Fext function [8] measures the similarity between two bug reports based on the textual fields. For the categorical fields, they also consider the product and component fields. Then, the top-k nearest neighbors are ranked with a linear REP scoring function. Finally, the severity level is decided as the severity of the nearest neighbor.

Currently, these previous schemes have made progress on severity prediction. However, they have not discussed the employment of the embedded tag information in the textual descriptions.

# 3 Prediction Scheme

Figure 1 shows the work flow of predicting the severity of bug reports. All bug reports are first processed for text preprocessing. Then, the tags of the training bug reports are