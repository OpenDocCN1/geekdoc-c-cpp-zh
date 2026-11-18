# 2.4 Classifier Selection- Linear Discriminate Analysis (LDA)

LDA [6] is a well-known classification method which projects data in a new space using a projection : y = w^T x, which minimizes the within class scatter and maximizes the scatter between classes as shown in Figure.2. We can see that there are two classes. In this black line, when the data points gets higher score over threshold defined by user, then we can express that point is belonging to class 1. On the other hand, if the score of data points is less than our defined threshold, then it will be belonging to class 2.

![](bbox=[0.25, 0.245, 0.75, 0.48])

Fig. 2. LDA projection

Table 1 shows the scatter map of Experiment Data Recorded in Our Laboratory before and after CSP projection. Obviously, the two class data also become more discriminative after CSP projection. The green line in each picture is the decision boundary of linear discriminant analysis.

# Table 1. Scatter map before and after CSP projection from our experiment data

| Experiment Data Recorded in Our Laboratory form Portable Devices : Mindo-4S |
|---|
| Before CSP | After CSP |
| [Scatter plot with red triangles and blue circles] | [Scatter plot with red and blue ellipses] |