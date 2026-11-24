

print ("Records Returned: ", df.shape )
print ()

# find the unique values of State
states = df.provider_state.unique()
states.sort()

total_payment = df.average_total_payments.sum()
medicare_payment = df.average_medicare_payments.sum()

percent_paid = ((medicare_payment/total_payment))*100
print("Overall:")
print ("Medicare pays {:.2f}% of Total for 554 DRG".format(percent_paid))
print ("Patient pays {:.2f}% of Total for 554 DRG".format(100-percent_paid))

print ("Per State:")

# now iterate over states
print(df.head(5))
state_percent = []
for current_state in states:
    state_df = df[df.provider_state == current_state]

    state_total_payment = state_df.average_total_payments.sum()
    state_medicare_payment = state_df.average_medicare_payments.sum()

    state_percent_paid = ((state_medicare_payment/state_total_payment))*100
    state_percent.append(state_percent_paid)

print ('{:s} Medicare pays {:.2f}% of Total for 554 DRG'.format(
    current_state,state_percent_paid))

## 现在来一些可视化

作为我们的最后一个实验，让我们使用 MatPlotLib 在图表上可视化各州的数据。（参见图 3-4。）切换到我们的 VNC 程序以在树莓派上获得 GUI，我们将以下代码添加到前面的 Medicare Query4.py 代码的末尾：

```
# we could graph this using MatPlotLib with the two lists
# but we want to use DataFrames for this example
data_array = {'State': states, 'Percent': state_percent}
df_states = pd.DataFrame.from_dict(data_array)
# Now back in dataframe land
import matplotlib.pyplot as plt
import seaborn as sb
print (df_states)
df_states.plot(kind='bar', x='State', y= 'Percent')
plt.show()
```

![](img/dcee1ad8be3cf272156328b546ca6285_483_0.png)

图 3-4：按州显示 554 项 DRG 的 Medicare 支付百分比柱状图

你的树莓派上已经安装 seaborn 了吗（如果你安装了 MatPlotLib，那么很可能已经安装了）？要了解这一点，请运行 MedicareQuery4.py 示例 Python 程序。如果你没有安装 seaborn，请运行以下命令：

```
sudo apt-get install python3-seaborn
```

## 按小时查找世界上最污染的城市

再举一个快速的例子。BigQuery 上还有一个公共数据库 OpenAQ，其中包含来自世界各地 47 个国家的空气质量测量数据。而且，信不信由你，这个数据库是每小时更新一次的。

以下是一些代码，用于按空气质量选出世界上污染最严重的前三个城市：

```
import pandas as pd
from google.cloud import bigquery

# sample query from:
QUERY = """
    SELECT location, city_country, value, timestamp
    FROM 'bigquery-public-data.openaq.global_air_quality'
    WHERE pollutant = 'pm10' AND timestamp > '2017-04-01'
    ORDER BY value DESC
    LIMIT 1000
    """

client = bigquery.Client.from_service_account_json(
    'MedicareProject3-123238e4f413.json')
query_job = client.query(QUERY)
df = query_job.to_dataframe()

print(df.head(3))
```

将此代码复制到名为 PollutedCity.py 的文件中并运行该程序。

运行该代码的当前结果（在撰写本书时）如下：

| | 位置 | 城市_国家 | 数值 | 时间戳 |
|---|---|---|---|---|
| 0 | Dilovasi | Kocaeli TR | 5243.80 | 2018-01-25 12:00:00+00:00 |
| 1 | Bukhin urguu | Ulaanbaatar MN | 1428.00 | 2019-01-21 17:00:00+00:00 |
| 2 | Chalten Norte | Chalten Norte CL | 990.83 | 2018-04-24 11:00:00+00:00 |

看起来目前在土耳其 Kocaeli 的 Dilovasi 不是一个健康的地方。快速搜索 Google 关于 Dilovasi 的信息发现，该地的癌症发病率是全球平均水平的三倍。这一显著差异显然源于该地区约 40 年来持续存在的环境重金属污染，主要是由于密集的工业化造成的。

我肯定会每天检查这一点。

## 使用 Python 与硬件通信

## 目录速览

### 第 1 章：物理计算简介 . . . 471

- 物理计算很有趣 . . . 472
- 什么是树莓派？ . . . 472
- 让你的计算机执行操作 . . . 474
- 使用小型计算构建能够执行和感知事物的项目 . . . 474
- 树莓派：用于 Python 物理计算的完美平台 . . . 476
- 在树莓派上使用 Python 控制 LED . . . 482
- 等等，还有更多 . . . 485

### 第 2 章：无需焊接！用于构建事物的 Grove 连接器 . . . 487

- 那么什么是 Grove 连接器？ . . . 488
- 选择 Grove 基础单元 . . . 489
- 四种 Grove 连接器类型 . . . 492
- 四种 Grove 信号类型 . . . 493
- 使用 Grove 电缆进行连接 . . . 499

### 第 3 章：使用 Python 感知世界：I2C 的世界 . . . 505

- 理解 I2C . . . 506
- 测量氧气和火焰的有趣实验 . . . 517
- 使用 Blynk 和 Python 在手机上构建仪表板 . . . 525

### 第 4 章：使用 Python 让事物移动 . . . 537

- 探索电动机 . . . 538
- 使用计算机控制电动机 . . . 540

## 第 1 章

### 物理计算简介

在本书的前几百页中，我们一直在讨论如何使用 Python 进行编程。现在是时候运用我们新掌握的 Python 技能，开始在现实世界中做些事情了。我们称之为物理计算——让计算机与周围的世界进行交互！

据我们看来，学习软件（Python）比学习硬件更困难。这就是为什么本书主要集中在学习如何使用 Python 编程计算机上。但现在是时候学习如何使用 Python 让你的计算机做些事情了。

![](img/dcee1ad8be3cf272156328b546ca6285_488_0.png)

在本章中，我们将各种传感器和电机连接到树莓派计算机上。尽管这些计算机使用的电压（3.3V 和 5V）对人体无危险，但接线错误可能会烧毁你的计算机或传感器。出于这个原因，请认真遵守以下两条规则：

- 规则 1：在接线或更换任何电线之前，先关闭所有电源。
- 规则 2：仔细检查你的连接，尤其是电源连接、电源和地线。这些是最需要检查的电线。请参见下一章，了解这些线为何如此重要！

### 物理计算很有趣

我们希望你学习物理计算的一个原因是，执行物理任务的小型计算机（通常称为嵌入式系统）无处不在。我们是说无处不在。去你的厨房。看看周围。你的冰箱里有一台计算机，如果它有显示屏，可能还有两三台。你的搅拌机里有一台计算机。你的烤箱里有一台计算机。你的微波炉里有一台计算机。如果你在家里使用 Phillips Hue 灯，你的灯泡里也有计算机。你的车辆里会有多达 20 台计算机。

再举一个例子。那普通的烤面包机怎么样？如果你的烤面包机上有“贝果按钮”或显示屏，那么里面就有一台计算机。为什么？为什么你家里会有这么多计算机？因为使用计算机来构建所有小工具，比设计专用硬件要便宜得多。你知道吗，你可以批量购买计算机，每台大约 0.15 美元？计算机无处不在。

这些计算机中的大多数都比你的普通个人电脑简单得多、速度慢得多，并且携带的 RAM（一种存储形式）也少得多。一台个人电脑可能有大约 4–16 GB 或更多（即千兆字节，1GB 约等于 10 亿字节），但运行你烤面包机的计算机可能只有大约 100 字节。这相差超过 10,000,000 倍的 RAM 容量。顺便说一句，你可以把一个字节视为等于英文中的一个字符。在大多数亚洲国家，一个字符等于两个字节。

所以计算机无处不在。但有趣的是，所有这些小型计算机都在进行物理计算。它们在感知和与环境交互。冰箱计算机正在检查温度是否合适，如果不合适，它会打开制冷机械，并注意自己在做什么，以尽量减少电力使用。炉灶正在更新前面板上的显示，监控按钮和旋钮并控制温度，这样你就能吃到美味的千层面作为晚餐。

所有这些交互和控制都称为物理计算。

### 什么是树莓派？

在本书中，我们可以使用其中一种非常小的计算机，但与你的个人电脑相比，其功能有限，因此我们将折中方案，使用树莓派，这是一台 35 美元的计算机，拥有大量可用的硬件和软件。

