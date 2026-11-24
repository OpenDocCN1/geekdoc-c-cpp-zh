

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_137_0.png)

图 8.4 (a) 均值漂移聚类算法的六个聚类集。 (b) 用于检测罕见事件的经验协方差、稳健协方差和 OCSVM 的包络曲线。

```python
# The following bandwidth can be automatically detected using
X = np.vstack((x_train[0][:, datacol][1:num_houses]) , \
    y_train[1][1:num_houses])).T
bandwidth = estimate_bandwidth(X, quantile=0.2, n_samples=100)
ms = MeanShift(bandwidth=bandwidth, bin_seeding=True)
ms.fit(X)
labels = ms.labels_
cluster_centers = ms.cluster_centers_
labels_unique = np.unique(labels)
n_clusters_ = len(labels_unique)
print("number of estimated clusters : %d" % n_clusters_)
import matplotlib.pyplot as plt
from itertools import cycle
plt.figure(1)
plt.clf()
colors = cycle("bgrcmykbgrcmykbgrcmykbgrcmyk")
for k, col in zip(range(n_clusters_), colors):
    my_members = labels == k
    cluster_center = cluster_centers[k]
    plt.plot(X[my_members, 0], X[my_members, 1], col + ".")
    plt.plot(
    cluster_center[0],
    cluster_center[1],
    "o",
    markerfacecolor=col,
    markeredgecolor="k",
    markersize=14)
fs = 20
plt.title("Estimated number of clusters: %d" % n_clusters_,fontsize=fs)
plt.xlabel("Numbers of Clusters",fontsize = fs)
plt.ylabel("Sum of Squared Errors",fontsize = fs)
plt.show()
```

```python
# Program_8g.ipynb: Elliptic envelopes and OCSVM.
# Run Program_8f.ipynb in same notebook first.
import numpy as np
from sklearn.covariance import EllipticEnvelope
from sklearn.svm import OneClassSVM
import matplotlib.pyplot as plt
import matplotlib.font_manager
# Define "classifiers" to be used
classifiers = {
    "Empirical Covariance": EllipticEnvelope(support_fraction=1.0, \\
    contamination=0.25),
    "Robust Covariance (Minimum Covariance Determinant)": \\
    EllipticEnvelope(contamination=0.25),
    "OCSVM": OneClassSVM(nu=0.25, gamma=0.35),
}
colors = ["r", "g", "b"]
legend1 = {}
legend2 = {}
# Get data
X1 = np.vstack((x_train[0][:, datacol[1:num_houses] , \\
    y_train[1][1:num_houses]]).T
# Learn a frontier for outlier detection with several classifiers
xx1, yy1 = np.meshgrid(np.linspace(4,10,500), np.linspace(0,50,500))
for i, (clf_name, clf) in enumerate(classifiers.items()):
    plt.figure(i)
    clf.fit(X1)
    Z1 = clf.decision_function(np.c_[xx1.ravel(), yy1.ravel()])
    Z1 = Z1.reshape(xx1.shape)
    legend1[clf_name] = plt.contour(
    xx1, yy1, Z1, levels=[0], linewidths=2, colors=colors[i]
    )
legend1_values_list = list(legend1.values())
legend1_keys_list = list(legend1.keys())
# Plot the results (= shape of the data points cloud)
plt.figure() # two clusters
plt.title("Outlier detection on a real data set (Boston Housing)")
plt.scatter(X1[:, 0], X1[:, 1], color="black")
bbox_args = dict(boxstyle="round", fc="0.8")
arrow_args = dict(arrowstyle="->")
plt.annotate(
    "outlying points",
    xy=(5, 2),
    xycoords="data",
    textcoords="data",
    xytext=(5, 2),
    bbox=bbox_args,
    arrowprops=arrow_args,
)
plt.xlim((xx1.min(), xx1.max())))
plt.ylim((yy1.min(), yy1.max())))
plt.legend(
    legend1_values_list[0].collections[0],
    legend1_values_list[1].collections[0],
    legend1_values_list[2].collections[0],
    ),
(legend1_keys_list[0],legend1_keys_list[1],legend1_keys_list[2]),
loc="upper left",
prop=matplotlib.font_manager.FontProperties(size=11),
)
fs = 20
plt.title("Outlier detection on a real data set", fontsize=fs)
plt.xlabel("Attribute 5. Nitrous Oxide",fontsize = fs)
plt.ylabel("Mean Value",fontsize = fs)
plt.show()
```

## 8.4 决策树

决策树具有树状结构（倒置），可用于进行预测。在下面的简单示例中，分类决策树用于根据花瓣长度和花瓣宽度预测鸢尾花的物种。鸢尾花数据集中有三个物种，包括山鸢尾（setosa）、变色鸢尾（versicolor）和维吉尼亚鸢尾（virginica）。请注意，数据集还包括萼片长度和萼片宽度的数据，但包含这些数据将会产生一个大得多的决策树。

示例 8.4.1. 为 scikit-learn 鸢尾花数据集构建一个简单的决策树，并展示如何根据某些长度特征预测鸢尾花的物种。通过绘制混淆矩阵来说明决策树的效果。

解答。Program_8h.ipynb 用于绘制图 8.5 中的决策树。请注意，真值始终向左，假值始终向右。不等式中的数字是使用优化算法计算的。使用决策树，根据某些数据预测鸢尾花的物种非常容易。例如，给定 [萼片长度, 萼片宽度, 花瓣长度, 花瓣宽度] = [6.4, 4, 0.4]。从第一层（根节点）开始，因为花瓣长度大于 2.45 厘米，所以向右走。接下来，因为花瓣长度小于 4.75 厘米，所以走真值路径（向左）。花瓣宽度小于 1.65 厘米，因此我们再次向左，最终到达类别为 versicolor 的树叶。基尼指数范围从零到一。零值表示分类的纯度。从数学上讲，基尼指数（记为 gi）定义为 gi = 1 - \(\sum_{i=1}^k (p_i)^2\)，其中 p_i 是元素被分类为某个不同类别的概率。有关决策树的初学者指南，请参见 [10]，有关随机森林和决策树机器学习的可视化指南，请参见 [6]。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_140_0.png)

图 8.5 sklearn 鸢尾花数据集的决策树。可以仅使用花瓣长度和花瓣宽度对鸢尾花进行分类。

```python
# Program_8h.ipynb: Creating decision trees from a data frame and
# predicting output. Plotting a confusion matrix.
# Run the program in Google Colab.
import pandas as pd
import numpy as np
from sklearn import tree
from sklearn.datasets import load_iris
import graphviz
from sklearn import metrics
import seaborn as sns
import matplotlib.pyplot as plt

data = load_iris()
df = pd.DataFrame(data.data, columns = data.feature_names)
df["Species"] = data.target
target = np.unique(data.target)
target_names = np.unique(data.target_names)
targets = dict(zip(target, target_names))
df["Species"] = df["Species"].replace(targets)
x = df.drop(columns=["Species"])
y = df["Species"]
feature_names = x.columns
labels = y.unique()
# Create training and testing data.
from sklearn.model_selection import train_test_split
X_train, test_x, y_train, test_lab = \
train_test_split(x,y,test_size = 0.2,random_state = 42)
clf = tree.DecisionTreeClassifier(max_depth = 3, random_state = 42)
clf.fit(X_train, y_train)
dot_data = tree.export_graphviz(clf, out_file=None, \
    feature_names=data.feature_names, \
    class_names=data.target_names, \
    filled=True, rounded=True, \
    special_characters=True)
DTclf=clf.fit(X_train, y_train)
prediction = DTclf.predict([[6,4,4,0.4]])
print("Prediction for input [6,4,4,0.4] : ", prediction)
graph = graphviz.Source(dot_data)
# Plot a Confusion Matrix.
plt.figure(figsize=(10,6))
test_pred_DT = clf.predict(test_x)
confusion_matrix = metrics.confusion_matrix(test_lab, test_pred_DT)
matrix_df = pd.DataFrame(confusion_matrix)
ax = plt.axes()
sns.set(font_scale=2)
sns.heatmap(matrix_df, annot=True, fmt="g", ax=ax, cmap="viridis")
ax.set_title("Confusion Matrix - Decision Tree")
ax.set_xlabel("Predicted label", fontsize =20)
ax.set_xticklabels([""]+labels)
ax.set_ylabel("True label", fontsize=20)
ax.set_yticklabels(list(labels), rotation = 0)
plt.show()
# Plot the decision tree.
graph
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_142_0.png)

图 8.6 (a) 我女儿 Thalia Lynch 手绘的三种鸢尾花图片。 (b) 图 8.5 中绘制的决策树的混淆矩阵。混淆矩阵是一个用于定义分类算法性能的表格。在此示例中，性能看起来完美。

## 练习

8.1 使用 Python 为图 8.7 中体育馆的出勤人数和满意度评分创建一个数据框。将“日期”列设为索引。

8.2 (a) 使用示例 8.2.2 中的相同参数，绘制此优化问题的可行域。

(b) 使用 Python 和 linprog 函数来最大化函数：

```python
z = 20x_1 + 10x_2 + 15x_3,
```

受以下约束条件限制：

- $-3x_1 + 2x_2 + 5x_3 \le 55,$
- $-2x_1 + x_2 + x_3 \le 26,$
- $-x_1 + x_2 + 3x_3 \le 30,$
- $-5x_1 + 2x_2 + 4x_3 \le 57,$

其中

```python
x_1, x_2, x_3 \ge 0.
```

