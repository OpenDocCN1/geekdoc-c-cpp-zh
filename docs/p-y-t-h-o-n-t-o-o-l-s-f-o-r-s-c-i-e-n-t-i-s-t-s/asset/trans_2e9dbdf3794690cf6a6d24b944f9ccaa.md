

| 物种 | 岛屿 | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | 性别 | island_Biscoe | island_Dream | island_Torgersen | 雄性 | 雌性 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 阿德利 | 39.1 | 18.7 | 181.0 | 3750.0 | 雄性 | 0 | 0 | 1 | 1 | 0 |
| 30 | 阿德利 | 39.2 | 21.1 | 198.0 | 4100.0 | 雄性 | 0 | 1 | 0 | 1 | 0 |
| 60 | 阿德利 | 35.5 | 16.2 | 186.0 | 3350.0 | 雌性 | 1 | 0 | 0 | 0 | 1 |
| 90 | 阿德利 | 38.1 | 19.8 | 190.0 | 3700.0 | 雌性 | 0 | 1 | 0 | 0 | 1 |
| 129 | 阿德利 | 38.2 | 17.0 | 191.0 | 3275.0 | 雌性 | 0 | 0 | 1 | 0 | 1 |
| 150 | 带纹 | 52.7 | 19.8 | 198.0 | 3850.0 | 雄性 | 0 | 1 | 0 | 1 | 0 |
| 180 | 带纹 | 49.7 | 18.6 | 196.0 | 3200.0 | 雄性 | 0 | 1 | 0 | 0 | 0 |
| 210 | 带纹 | 43.5 | 18.1 | 210.0 | 3600.0 | 雌性 | 0 | 1 | 0 | 0 | 1 |
| 240 | 巴布亚 | 47.8 | 15.0 | 215.0 | 5650.0 | 雄性 | 1 | 0 | 0 | 1 | 0 |
| 276 | 阿德利 | 45.8 | 15.0 | 220.0 | 5000.0 | 雄性 | 1 | 0 | 0 | 1 | 0 |

图 20-25. 新 knn_df DataFrame 的示例，其中包含岛屿和性别的新数值列

通过将性别和岛屿数据转换为数字，我们在形态学数据中增加了两个维度。

如果你的目标是预测在海上采样的企鹅的物种，你会希望删除与岛屿相关的列，因为你无法确定企鹅的产地。

## 设置训练和测试数据

k-NN 分类器是一种监督学习算法。这意味着你通过提供一组称为“训练”数据集的示例，向它展示答案应该是什么样子。然而，你不能将所有可用数据都用于训练集，因为你将没有客观的方法来测试结果。因此，你需要随机划分出一个较小的数据子集，用于测试模型的准确性。

作为一种惰性学习算法，k-NN 没有实际的训练阶段来“学习”可应用于新数据的判别函数。相反，它在预测阶段加载（或记忆）数据并与其进行计算。

为方便起见，scikit-learn 作为 sklearn.model_selection 模块的一部分提供了 train_test_split() 方法。在新单元格中，输入以下内容，然后按 SHIFT+ENTER：

```python
# Break out numerical and target data and split off train and test sets:
from sklearn.model_selection import train_test_split

X = knn_df.select_dtypes(include="number") # Use numerical columns.
y = knn_df['species'] # The prediction target.

# Split out training and testing datasets:
X_train, X_test, y_train, y_test = train_test_split(X, y,
    test_size=0.25,
    random_state=300)
```

导入模块后，在新 knn_df DataFrame 上调用 pandas select_dtypes() 方法。该方法根据数据类型返回包含或排除列的 DataFrame 子集。我们需要用于 k-NN 算法的数值列，因此将 include 设置为 “number” 并将结果赋给名为 X 的变量。

接下来，将 species 列赋给名为 y 的变量。这表示你试图预测的分类类别。请注意，大写 "X"、小写 "y" 的格式遵循 scikit-learn 文档的惯例。

使用 train_test_split() 方法拆分训练和测试数据。你需要为 X 和 y 的训练及测试解包四个变量。因为我们向该方法传递了 DataFrames，所以它将返回 DataFrames。

这里的一个关键参数是 test_size，表示为完整数据集的比例。默认值为 0.25，即 25%。因此，对于我们的企鹅数据集，这代表 83 个样本（332 × 0.25）。

为避免偏差，train_test_split() 方法在拆分前会随机打乱数据。为了在多次函数调用中获得可复现的输出，你可以向 random_state 参数传递一个整数。按原样编写，此代码可让你生成一组可重复的训练和测试数据。要生成新的随机集，你需要更改 random_state 值或根本不使用它。

虽然在这里为了获得良好结果不需要它，但 train_test_split() 方法带有 stratify 参数，可确保拆分保持原始数据集中每个目标类样本比例。因此，如果原始数据集采样了 25% 的 Class A 和 75% 的 Class B，训练集和测试集将反映此比例。这有助于你避免采样偏差，即样本不能代表真实总体。

要了解有关 train_test_split() 方法的更多信息，请访问 https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html。

## 归一化数据

训练集和测试集中的每个数值数据列都应归一化到 0 到 1 之间的值。这可以防止数值较大的列对 k-NN 距离测量产生偏差。

由于归一化等列转换是机器学习中的常见操作，scikit-learn 自带 compose 和 preprocessing 两个模块来简化此任务。在新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```python
# Normalize numerical columns to 0-1:
from sklearn.compose import make_column_transformer
from sklearn.preprocessing import MinMaxScaler

column_transformer = make_column_transformer((MinMaxScaler(),
    ['bill_depth_mm',
    'bill_length_mm',
    'flipper_length_mm',
    'body_mass_g']),
    remainder='passthrough')

X_train = column_transformer.fit_transform(X_train)
```

```python
X_train = pd.DataFrame(data=X_train,
                       columns=column_transformer.get_feature_names_out())
X_train.head()

X_test = column_transformer.fit_transform(X_test)
X_test = pd.DataFrame(data=X_test,
                       columns=column_transformer.get_feature_names_out())
X_test.head()
```

首先导入 `make_column_transformer()` 方法和 `MinMaxScaler()` 方法。第一个方法允许我们转换列数据；第二个方法指定如何执行转换。

要归一化数据，请将其缩放，使最小值和最大值落在 0 到 1 之间。将 `MinMaxScaler()` 方法传递给 `make_column_transformer()` 方法 ①。接下来，将其传递给你想要转换的列；在此例中，即尚未缩放到 0 和 1 的数值列。默认情况下，转换器会丢弃你在前一个参数中未指定的列。为防止这种情况，请将 `remainder` 参数设置为 `passthrough`。

现在你需要通过调用其 `fit_transform()` 方法并传入前一部分创建的 `X_train` 变量来应用转换器。该方法转换数据并连接结果，返回一个数组。要将此数组转换回 DataFrame，请调用 pandas 的 `DataFrame` 类并将其传入 `X_train` 数组 ②。列转换器在转换列的同时也会重命名列，因此对于 columns 参数，请在 `column_transformer` 对象上调用 `get_feature_names_out()` 方法。

调用 `X_train.head()` 查看结果，然后对测试集重复此代码。两个 DataFrame 的头部显示在图 20-26 中。在这两者中，列应具有新名称，所有列都应包含数值数据，且值应介于 0.0 和 1.0 之间。

| numerical_Max_Baths_nm | numerical_Min_Baths_nm | numerical_Paper_rooms_nm | numerical_body_mass_g | numerical_reminder_nM | numerical_Silence |
|---|---|---|---|---|---|
| 0 | 0.321629 | 0.716010 | 0.786619 | 0.777778 | 1.0 |
| 1 | 0.250000 | 0.807547 | 0.350508 | 1.000000 | 1.0 |
| 2 | 0.542538 | 0.175565 | 0.186441 | 0.041667 | 1.0 |
| 3 | 0.157895 | 0.814815 | 0.638298 | 0.714286 | 0.0 |
| 4 | 0.225309 | 0.644191 | 0.644447 | 0.775647 | 1.0 |

| numerical_Max_Baths_nm | numerical_Min_Baths_nm | numerical_Paper_rooms_nm | numerical_body_mass_g | numerical_reminder_nM | numerical_Silence |
|---|---|---|---|---|---|
| 0 | 0.9475 | 0.794203 | 0.228198 | 0.724141 | 0.0 |
| 1 | 0.0000 | 0.000000 | 0.000000 | 1.000000 | 0.0 |
| 2 | 0.6025 | 0.654644 | 0.852706 | 0.686275 | 1.0 |
| 3 | 0.8790 | 0.285714 | 0.975902 | 0.250000 | 0.0 |
| 4 | 0.5025 | 0.422773 | 0.557302 | 0.241379 | 0.0 |

图 20-26：归一化的 X_train 和 X_test DataFrames 的头部 [水平截断显示]。

要了解有关 scikit-learn 列转换器的更多信息，请访问 https://scikit-learn.org/stable/modules/generated/sklearn.compose.make_column_transformer.html。

