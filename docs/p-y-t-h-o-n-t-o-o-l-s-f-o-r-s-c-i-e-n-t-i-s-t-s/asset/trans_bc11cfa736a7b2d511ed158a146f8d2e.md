

## 检查重复项

数据行意外重复的情况并不罕见。这可能发生在数据集的初始创建过程中、后续编辑中，或在数据传输和转换期间。在开始分析之前，您应该删除这些冗余数据，因为它占用内存、降低处理速度，并因重复值的过度加权而扭曲统计结果。

幸运的是，pandas 自带 `duplicated()` 方法用于查找重复行。在新单元格中，输入以下内容，然后按 CTRL-ENTER：

```
# Check for duplicate rows:
duplicate_rows = df[df.duplicated(keep=False)]
print("Number of duplicate rows = {len(duplicate_rows)}'")
```

您应该得到以下输出，因为没有重复行：

```
Number of duplicate rows = 0
```

如果数据集中有任何重复项，我们本可以使用 `drop_duplicates()` 方法将其删除，如下所示：

```
df.drop_duplicates(inplace=True)
```

您还可以跨特定列查找重复值。在当前单元格底部，输入以下内容并按 SHIFT-ENTER 执行：

```
# Check for duplicates across specified columns:
df[df.duplicated(['bill_length_mm', 'bill_depth_mm', 'flipper_length_mm', 'body_mass_g'])]
```

请注意，内部方括号定义了带有列名的 Python 列表，而外部方括号表示用于从 pandas DataFrame 中选择数据的“选择括号”。我们指定了七列中的四列，生成了图 20-6 中的输出。

| | species | Island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 339 | Gentoo | Biscoe | NaN | NaN | NaN | NaN | NaN |

图 20-6：具有浮点数据类型四列中重复值的行

稍后您将看到，行 339 是行 3 的重复项（针对指定的四列）。但是，即使这里有重复值，它们也不是我们需要视为重复的那种。相反，它们代表缺失值，我们将在下一节中介绍。

## 处理缺失值

图 20-6 中的重复值由非数字（NaN）值表示。这是所有使用标准 IEEE 浮点表示的系统都识别的一种特殊浮点值。出于计算速度和便利性的考虑，它既是 NumPy 也是 pandas 的默认缺失值标记。NaN 和 Python 内置的 None 值基本可以互换。默认情况下，这些空值不包含在计算中。

## 查找缺失值

缺失数据值会降低统计效力，并在估计参数和进行预测时导致偏差。要查找企鹅 DataFrame 中的缺失值，请在新单元格中输入以下内容，然后按 SHIFT-RETURN：

```
# Find null values
df.isnull().sum()
df[df.isnull().any(axis=1)]
```

第一个方法对缺失值求和并以表格形式显示结果（图 20-7）。企鹅数据集缺少 11 个性别记录和总共 8 个形态测量值。

```
species    0
island     0
bill_length_mm  2
bill_depth_mm   2
flipper_length_mm 2
body_mass_g     2
gender         11
dtype: int64
```

图 20-7：df.isnull().sum() 的输出

第二个调用会索引任何列中存在缺失值（而非所有列）的 DataFrame。请记住，pandas 是基于 NumPy 构建的，因此 axis 1 指的是列，axis 0 指的是行。您应该得到图 20-8 中所示的结果。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 3 | Adelie | Torgersen | NaN | NaN | NaN | NaN | NaN |
| 8 | Adelie | Torgersen | 34.1 | 18.1 | 193.0 | 3475.0 | NaN |
| 9 | Adelie | Torgersen | 42.0 | 20.2 | 190.0 | 4250.0 | NaN |
| 10 | Adelie | Torgersen | 37.8 | 17.1 | 186.0 | 3300.0 | NaN |
| 11 | Adelie | Torgersen | 37.8 | 17.3 | 180.0 | 3700.0 | NaN |
| 47 | Adelie | Dream | 37.5 | 18.9 | 179.0 | 2975.0 | NaN |
| 246 | Gentoo | Biscoe | 44.5 | 14.3 | 216.0 | 4100.0 | NaN |
| 268 | Gentoo | Biscoe | 46.2 | 14.4 | 214.0 | 4650.0 | NaN |
| 324 | Gentoo | Biscoe | 47.3 | 13.8 | 216.0 | 4725.0 | NaN |
| 336 | Gentoo | Biscoe | 44.5 | 15.7 | 217.0 | 4875.0 | NaN |
| 339 | Gentoo | Biscoe | NaN | NaN | NaN | NaN | NaN |

图 20-8：包含缺失数据的所有 DataFrame 行

## 填充和删除缺失值

在尝试从数据集进行分析或构建模型之前，必须处理缺失值。虽然忽略问题是一种可能性，但填充缺失值或将其完全删除（丢弃）要好得多。执行此操作的方法列于表 20-5 中。

| Method | Description |
| :--- | :--- |
| dropna | 取决于参数，根据是否有任何或所有值为 null，删除包含缺失数据的行或列。 |
| fillna | 用常数或插值方法填充缺失值。参数包括 ffill 和 bfill 方法。 |
| ffill | 通过将最后一个有效观察值向前传播来“前向填充”。 |
| bfill | 通过使用下一行或下一列中的值（按指定）替换缺失值来“后向填充”。 |
| isnull | 返回指示缺失/NA 值的布尔值。 |
| notnull | 否定 isnull。 |

使用 fillna() 填充缺失值的选项包括用数据集中的均值、中位数或最常见值替换它们，以免整体统计结果偏斜。例如，要使用某列的均值，您可以使用此语法（不要将此添加到您的项目代码中）：

```
df['col1'] = df['col1'].fillna(df['col1'].mean())
```

> pandas 库试图模仿 R 编程语言，fillna() 方法中的 na 代表 R 中用于缺失数据的 NA（不可用）标记。

当数据集较小且需要考虑每个观测值时，填充缺失数据很重要。如果许多列中只有一列缺少值，您可能不想“丢弃”该行中所有其他有用数据。

因为我们有一个健壮的数据集，且无法轻易插补和替换缺失的性别数据，所以我们将删除带有缺失数据的行。在新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
# Drop Null Values
df = df.dropna(how='any')
df.isnull().sum()
```

在调用 dropna() 时使用赋值语句会导致当前 DataFrame (df) 被覆盖。这使得 DataFrame 随时间演变，但请注意，要擦除更改并将 DataFrame 恢复到之前的状态，您需要运行当前单元格上方的所有单元格。向 dropna() 传递 how 参数 any 意味着任何至少有一个缺失值的行都将被删除。

要检查结果，请重新运行 `isnull()` 方法。您应该得到图 20-9 中的输出。

```
species    0
island     0
bill_length_mm    0
bill_depth_mm    0
flipper_length_mm    0
body_mass_g    0
gender    0
dtype: int64
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_628_0.png)

DataFrame 不再包含缺失值。

## 重新索引

重新索引是指使数据沿特定轴符合给定标签集的过程。在标签不存在数据的标签位置，将自动插入缺失值标记。

在上一节中，当我们删除带有空值的行时，也删除了它们对应的索引。要查看结果，请在新单元格中运行以下代码并按 SHIFT-ENTER：

```
# Check index values after dropping rows.
df.head()
```

如图 20-10 所示，DataFrame 索引（最左侧列）中存在一个间隙，行 3（包含空值）已被删除。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 18.7 | 181.0 | 3750.0 | Male |
| 1 | Adelie | Torgersen | 39.5 | 17.4 | 186.0 | 3800.0 | Female |
| 2 | Adelie | Torgersen | 40.3 | 18.0 | 195.0 | 3250.0 | Female |
| 4 | Adelie | Torgersen | 36.7 | 19.3 | 193.0 | 3450.0 | Female |
| 5 | Adelie | Torgersen | 39.3 | 20.6 | 190.0 | 3650.0 | Male |

![](img/3b0a354c7b79ca72ad906e36596b24ff_628_1.png)

要恢复索引，请运行以下内容，然后使用 SHIFT-ENTER 执行单元格。

```
# After dropping nulls, reindex:
df.reset_index(drop=True, inplace=True)
df.head()
```

在 `reset_index()` 方法中，drop=True 表示旧索引不会作为新列保留在 DataFrame 中，因为没有必要

