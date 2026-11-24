

```
ORDER BY provider_city ASC
LIMIT 1000
...
client = bigquery.Client.from_service_account_json(
    'MedicareProject2-123xxxxx413.json')
query_job = client.query(QUERY)
df = query_job.to_dataframe()
print ("Records Returned: ", df.shape )
print ()
print ("First 3 Records")
pd.set_option('display.max_columns', None)
print (df.head(3))
```

这个程序与我们之前的程序唯一的区别是，我们添加了 LIKE '554 %'，它匹配任何以 554 开头的 DRG。

当我们运行该程序时，得到了以下结果：

```
Records Returned:  (286, 5)
First 3 Records
provider_city provider_state drg_definition \
0 ABINGTON PA 554 - BONE DISEASES & ARTHROPATHIES W/O MCC
1 AKRON OH 554 - BONE DISEASES & ARTHROPATHIES W/O MCC
2 ALBANY NY 554 - BONE DISEASES & ARTHROPATHIES W/O MCC

average_total_payments average_medicare_payments
0 5444.0 3993.0
1 5581.0 4292.0
2 4965.0 3834.0
```

现在我们有了一些有趣的数据可以进行简单分析。这种病症的总付款中，有多少百分比是由 Medicare 支付的？剩余部分通常由患者支付。我们没有考虑第三方账单。

使用 nano 或你喜欢的文本编辑器创建一个名为 MedicareQuery3.py 的文件，并将以下代码复制到文件中：

```
import pandas as pd
from google.cloud import bigquery
# set up the query
QUERY = """
SELECT provider_city, provider_state, drg_definition,
average_total_payments, average_medicare_payments
FROM 'bigquery-public-data.cms_medicare.inpatient_charges_2015'
WHERE drg_definition LIKE '554 %'
ORDER BY provider_city ASC
LIMIT 1000
"""
client = bigquery.Client.from_service_account_json(
'MedicareProject-122xxxxxx419.json')
query_job = client.query(QUERY)
df = query_job.to_dataframe()
print ( "Records Returned: ", df.shape )
print ()
total_payment = df.average_total_payments.sum()
medicare_payment = df.average_medicare_payments.sum()
percent_paid = ((medicare_payment/total_payment)) * 100
print ("Medicare pays {:4.2f}% of Total for 554 DRG".format(percent_paid))
print ("Patient pays {:4.2f}% of Total for 554 DRG".format(100-percent_paid))
```

结果如下：

```
Records Returned: (286, 5)
Medicare pays 78.06% of Total for 554 DRG
Patient pays 22.94% of Total for 554 DRG
```

## 按州计算付款百分比

承接上一节开始的分析，我们接下来从数据库中选择每个单独的州（并非所有州都有代表），并计算以 554 开头的 DRG 按州划分的 Medicare 付款百分比。将此文件命名为 MedicareQuery4.py：

```
import pandas as pd
from google.cloud import bigquery
# set up the query
QUERY = """
SELECT provider_city, provider_state, drg_definition,
average_total_payments, average_medicare_payments
FROM 'bigquery-public-data.cms_medicare.inpatient_charges_2015'
WHERE drg_definition LIKE '554 %'
ORDER BY provider_city ASC
LIMIT 1000
...
client = bigquery.Client.from_service_account_json(
    'MedicareProject2-122xxxxx413.json')
query_job = client.query(QUERY)
df = query_job.to_dataframe()
print ("Records Returned: ", df.shape )
print ()
# find the unique state values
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
print ("%s Medicare pays {:.2f}% of Total for 554 DRG".format
    (current_state,state_percent_paid))
```

## 现在进行一些可视化

作为本章的最后一个实验，我们使用 Matplotlib 可视化由 MedicareQuery4.py 程序生成的按州划分的数据图表。

你的 Raspberry Pi 上已经安装了 seaborn 吗？（如果你安装了 Matplotlib，很可能已经安装了。）要查明，请运行 MedicareQuery4.py 示例 Python 程序。如果未安装 seaborn，你会看到导入错误，然后应运行以下命令：

```
sudo apt-get install python3-seaborn
```

切换到我们的 VNC 程序，以便在 Raspberry Pi 上拥有 GUI，我们将以下代码添加到前面的 MedicareQuery4.py 代码末尾：

```
# We could graph this using Matplotlib with the two lists,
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

图 3-3 显示了运行 MedicareQuery4.py 程序生成的图表。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_487_0.png)

图 3-3：按州划分的 554 代码 Medicare 付款百分比柱状图。

## 按小时查找世界上最污染的城市

在本节中，我们提供另一个处理大数据的快速示例。BigQuery 上的另一个名为 OpenAQ 的公共数据库包含来自世界各地 47 个国家的空气质量测量数据。该数据库的更新似乎已在 2022 年底停止。

以下是一些代码，用于根据空气质量选出世界上前三名最污染的城市：

```
import pandas as pd
from google.cloud import bigquery

"""
# sample query from:
QUERY = """
    SELECT location, city, country, value, timestamp
    FROM 'bigquery-public-data.openaq.global_air_quality'
    WHERE pollutant = "pm10" AND timestamp > "2017-04-01"
    ORDER BY value DESC
    LIMIT 1000
"""

client = bigquery.Client.from_service_account_json(
    'MedicareProject-2122xxxxx413.json')
query_job = client.query(QUERY)
df = query_job.to_dataframe()

print(df.head(3))
```

将此代码复制到名为 PollutedCity.py 的文件中并运行程序。以下是运行该代码的当前结果（截至撰写本文时）：

| | 位置 | 城市_国家 | 数值 | 时间戳 |
|---|---|---|---|---|
| 0 | Albury Southwest Slopes | AU | 26647612.40 | 2022-04-17 23:00:00+00:00 |
| 1 | Gölcük-MTHM | Kocaeli TR | 65984.84 | 2022-04-13 05:00:00+00:00 |
| 2 | Mono Shoro | MONO US | 25301.00 | 2022-05-07 02:00:00+00:00 |

澳大利亚西南斜坡地区的 Albury 目前似乎不是一个健康的地方。不过，快速搜索 Google 发现 Albury 的空气质量良好。听起来该数据库存在一些问题！第二名，土耳其的 Gölcük 似乎更准确。它位于土耳其被称为“毒谷”的地区。

## 与硬件通信

## 章节概览

- 第 1 章：物理计算简介 ............ 473
- 第 2 章：无需焊接！使用 Grove 连接器进行构建 ............ 489
- 第 3 章：感知世界 ............ 503
- 第 4 章：让事物移动 ............ 525

- 了解如何使用小型计算机
- 使用 Raspberry Pi 感知你周围的环境
- 让你的计算机执行物理操作

## 第 1 章 物理计算简介

我们认为学习软件（Python）比学习硬件更困难，这就是为什么本书的前几百页专注于向你展示如何用 Python 编程。但现在是时候了解如何用 Python 让你的计算机做些事情了。让你的计算机执行机械操作——并与周围世界交互——这被称为物理计算！

要下载本章的代码，请访问 www.dummies.com/go/pythonaiofd3e。

在本章中，我们将各种传感器和电机连接到 Raspberry Pi 计算机，以便计算机可以控制和读取有关环境的信息，例如打开 LED 或读取温度，所有这些都使用 Python。虽然我们使用的电压——3.3V 和 5V——对人来说并不特别危险，但接线错误可能会烧毁计算机或传感器。出于这个原因，请认真遵循以下两条规则：

- 规则 1：在接线或更换任何电线之前，关闭所有电源。
- 规则 2：仔细检查你的连接，尤其是电源连接，即电源和地线。要了解为什么这些是最重要的需要检查的电线，请参见下一章！

