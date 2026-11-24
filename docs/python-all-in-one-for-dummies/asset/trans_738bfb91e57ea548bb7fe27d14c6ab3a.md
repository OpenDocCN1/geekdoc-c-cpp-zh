

元数据（描述数据的数据）由十个变量组成，你也可以将其视为列标题。参见表 2-1。

## 表 2-1 钻石数据库中的列

| 列标题 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| Index counter | 数值 | 记录的特定索引 |
| carat | 数值 | 钻石的克拉重量 |
| cut | 文本 | 钻石的切工质量，按从优到好的顺序排列：fair、good、very good、premium、ideal |
| color | 文本 | 钻石的颜色，D 为最好，J 为最差 |
| clarity | 文本 | 钻石中内含物明显程度，从最好到最差，FL 等于无瑕疵，I3 等于 3 级内含物。FL, IF, VVS1, VVS2, VS1, VS2, SI1, SI2, I1, I3 |
| depth | 数值 | 深度百分比：钻石高度，从尖底（切割钻石的底部尖端）到台面（切割钻石顶部的平面刻面），除以其平均腰围直径 |
| table | 数值 | 台面百分比：钻石台面宽度占其平均直径的百分比 |
| price | 数值 | 钻石价格 |
| x | 数值 | 长度（mm） |
| y | 数值 | 宽度（mm） |
| z | 数值 | 深度（mm） |

如果你打算将数据用作机器学习程序的训练集，你会创建一个使用 NumPy 和 TensorFlow 的程序，类似于第 4 册第 2 章中的程序。在本章中，我们将创建一组基于 pandas 的简单数据分析程序来读取数据并提出一些问题。

我们使用 DataFrame（带有可为不同类型的列的二维标记数据结构），因为它使可视化二维数据更加容易。

如果在 Raspberry Pi 上安装 NumPy 和 pandas，请键入以下命令（其他计算机的命令类似）：

```
sudo apt-get install python3-numpy
sudo apt-get install python3-pandas
```

现在，使用 nano（Raspberry Pi 上的标准文本编辑器，但你也可以使用许多其他编辑器；合著者 John 个人更喜欢 vi！），打开名为 FirstDiamonds.py 的文件并输入以下代码：

```
# Diamonds are a Data Scientist's Best Friend

# import the pandas and numpy libraries
import numpy as np
import pandas as pd

# read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')

print (df.head(10))
print()

# calculate the total value of the diamonds
sum = df.price.sum()
print ("Total $ Value of Diamonds: ${:,.2f}".format( sum))

# calculate the mean price of the diamonds
mean = df.price.mean()
print ("Mean $ Value of Diamonds: ${:,.2f}".format(mean))

# summarize the data
describe = df.carat.describe()
print()
print (describe)

describe = df.describe(include='object')
print()
print (describe)
```

确保你的目录中有 diamonds.csv 文件，然后运行以下命令：

```
python3 FirstDiamonds.py
```

你应该会看到以下结果：

| 未命名: 0 | carat | cut | color | clarity | depth | table | price | x |
|---|---|---|---|---|---|---|---|---|
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 |

```
3.84 2.31
2 4.07 2.31 0.23 Good E VS1 56.9 65.0 327 4.05
3 4.23 2.63 0.29 Premium I VS2 62.4 58.0 334 4.20
4 4.35 2.75 0.31 Good J SI2 63.3 58.0 335 4.34
5 3.96 2.48 0.24 Very Good J VS2 62.8 57.0 336 3.94
6 3.98 2.47 0.24 Very Good I VS1 62.3 57.0 336 3.95
7 4.11 2.53 0.26 Very Good H SI1 61.9 55.0 337 4.07
8 3.78 2.49 0.22 Fair E VS2 65.1 61.0 337 3.87
9 4.05 2.39 0.23 Very Good H VS1 59.4 61.0 338 4.00
4.05 2.39
Total $ Value of Diamonds: $212,135,217.00
Mean $ Value of Diamonds: $3,932.80
count 53940.000000
mean 0.797940
std 0.474011
min 0.200000
25% 0.400000
50% 0.700000
75% 1.040000
max 5.010000
Name: carat, dtype: float64
cut color clarity
count 53940 53940 53940
unique 5 7 8
top Ideal G SI1
freq 21551 11292 13065
```

对于一段简短的代码来说，这可是很多数据！

## 代码拆解

现在我们逐步讲解数据科学代码，以了解所有代码元素如何协同工作：

```
# Diamonds are a Data Scientist's Best Friend
```

首先，我们导入所有需要的库：

```
# import the pandas and numpy libraries
import numpy as np
import pandas as pd
```

接下来，我们将钻石文件读入 pandas DataFrame。请注意，我们不需要对该文件中的数据进行格式化和处理。在实际数据科学中，直接在原始文件中处理数据并不常见。将数据放到你想要的位置通常需要花费大量时间——有时甚至和项目的其余部分一样多：

```
# read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')
```

作为合理性检查，我们打印 DataFrame 中的前十行：

```
print (df.head(10))
print()
```

然后我们从名为 price 的列中计算几个值。请注意，我们可以将实际列名用作 DataFrame 对象的一部分。用 Python 可以这样做真是太好了！

```
# calculate the total value of the diamonds
sum = df.price.sum()
print ("Total $ Value of Diamonds: ${:,.2f}".format( sum))

# calculate the mean price of the diamonds
mean = df.price.mean()
print ("Mean $ Value of Diamonds: ${:,.2f}".format(mean))
```

接下来，我们运行内置的 describe 函数来描述和汇总有关 carat DataFrame 元素的数据：

```
# summarize the data
descrip = df.carat.describe()
print()
print (descrip)
```

下一条语句会打印 DataFrame 中所有非数值列的描述，具体是 cut、color 和 clarity 列：

```
describe = df.describe(include='object')
print()
print (describe)
```

## 使用 Matplotlib 可视化数据

现在你可以使用 Matplotlib 进行数据可视化了。在第 4 册中，我们使用 Matplotlib 绘制一些与机器学习程序在训练过程中如何提高准确性相关的图表。在这里，我们使用 Matplotlib 来展示数据集的一些有趣之处。

要在 Raspberry Pi 上安装 Matplotlib，请键入 sudo pip3 install matplotlib。

当你的程序使用 Matplotlib 时，需要在 Raspberry Pi GUI 内的 Terminal 窗格中运行程序。如果你以 headless 模式运行 Raspberry Pi（即没有显示器、GUI 或外围设备），可以使用 VNC 来获得 GUI。

pandas 和 Matplotlib 的一个有用特性是，NumPy 和 DataFrame 类型与常见的图形格式（如 .jpg 和 .gif 图像）兼容，因此你可以处理图像数据。

## 钻石净度与克拉大小

我们的第一个图是一个散点图，展示钻石净度与钻石克拉大小。使用 nano（或你喜欢的文本编辑器），打开名为 Plot_ClarityVSCarat.py 的文件并输入以下代码：

```
# Looking at the Shiny Diamonds

# import the pandas and numpy libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')

import matplotlib.pyplot as plt

carat = df.carat
clarity = df.clarity
plt.scatter(clarity, carat)
plt.show() # or plt.savefig("name.png")
```

运行你的程序。结果如图 2-1 所示。绘图是不是很简单？pandas 和 Matplotlib 配合使用非常方便。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_465_0.png)

请记住，钻石净度是根据钻石中内含物明显程度来衡量的，从最好（FL，无瑕疵）到最差（I3，3 级内含物）：FL, IF, VVS1, VVS2, VS1, VS2, SI1, SI2, I1, I2, I3。请注意，我们的钻石数据库中没有无瑕疵钻石。

关于值的顺序和列顺序有一点说明。该图按数据集中出现的顺序呈现值。第一条记录的净度为 SI2，下一条为 SI1，然后是 VS1，依此类推。如果你执行以下代码，可以看到这一点：

```
for i in range(20):
    print(df.iloc[i].clarity)
```

你可以按 clarity 列对数据进行排序，但那样会得到名称的字母顺序，因为该列不是数值型，且净度名称在值上并非字母顺序。可能的真正解决方案是处理数据，将净度值转换为数值。这是数据预处理可能比分析更困难的一个例子。

你可能会想得出一个结论，即最大的钻石被评为 I1。但是，请记住，你不知道这些数据是如何收集的，因此无法得出这样的一般性结论。你只能说：“在这个数据集中，净度 I1 的钻石最大。”

