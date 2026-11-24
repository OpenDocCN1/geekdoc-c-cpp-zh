

ORDER BY provider_city ASC
LIMIT 1000
---
client = bigquery.Client.from_service_account_json(
    'MedicareProject2-122xxxxx413.json')

query_job = client.query(QUERY)
df = query_job.to_dataframe()

print ("Records Returned: ", df.shape)
print ()
print ("First 3 Records")
print (df.head(3))

一旦构建好此文件，请将 `MedicareProject2-122xxxxx413.json` 文件替换为您自己的身份验证文件名（您之前已将其复制到程序目录中）。

如果您未安装 google.cloud 库，请在树莓派的终端窗口中输入以下内容：

```
pip3 install google-cloud-bigquery
```

## 学习 SQL

SQL（结构化查询语言）是一种面向查询的语言，用于与数据库交互并从中提取信息。尽管它最初是为关系型数据库的访问和管理而设计的，但已扩展到许多其他类型的数据库，包括 BigQuery 和 Google Cloud 正在访问的数据。

以下是一些优秀的教程，帮助您了解如何使用 SQL 访问数据：

- https://www.w3schools.com/sql/
- http://www.sql-tutorial.net/
- 《SQL 傻瓜书》，Allen G. Taylor
- 《SQL 傻瓜书全集》第 3 版，Allen G. Taylor
- 《10 分钟学 SQL》，Ben Forta

## 代码拆解

首先，我们导入所需的库。请注意 `google.cloud` 库和 `bigquery` 导入：

```
import pandas as pd
from google.cloud import bigquery
```

接下来，我们设置 SQL 查询，用于将要查找的数据获取到 pandas DataFrame 中以便我们进行分析：

```
# set up the query
QUERY = """
SELECT provider_city, provider_state, drg_definition,
average_total_payments, average_medicare_payments
FROM bigquery-public-data.cms_medicare.inpatient_charges_2015
WHERE provider_city = 'GREAT FALLS' AND provider_state = 'MT'
ORDER BY provider_city ASC
LIMIT 1000
"""
```

您看到了 SQL 查询的结构吗？我们从数据库 bigquery-public-data.cms_medicare.inpatient_charges_2015 中 SELECT 表 3-1 给出的我们想要的列，仅在 provider_city 为 GREAT FALLS 且 provider_state 为 MT 时 WHERE 查询。最后，我们告诉系统按 provider_city 升序字母数字顺序对结果进行排序。由于我们只选择了一个城市，这有些多余。

请记住将下面的 json 文件名替换为您的身份验证文件。这个文件无法使用。

```
client = bigquery.Client.from_service_account_json(
    'MedicareProject2-123xxxxxxef413.json')
```

现在我们将查询发送到 BigQuery 云端：

```
query_job = client.query(QUERY)
```

然后我们将结果转换为我们的好朋友 Pandas DataFrame：

```
df = query_job.to_dataframe()
```

现在只显示几条结果，看看我们得到了什么：

```
print ("Records Returned: ", df.shape )
print ()
print ("First 3 Records")
print (df.head(3))
```

使用 python3 MedicareQuery1.py 运行您的程序，您应该会看到如下结果。注意：如果出现身份验证错误，请返回并确保将正确的身份验证文件放入您的目录中。如有必要，请重新执行整个生成身份验证文件的流程，并特别注意项目名称的选择。

| | 提供商城市 | 提供商州 | DRG 定义 | 平均总付款 | 平均 Medicare 付款 |
|---|---|---|---|---|---|
| 0 | GREAT FALLS | MT | 964 - INTRACRANIAL HEMORRHAGE OR CEREBRAL INFARCTION | 11997.11 | 11008.32 |
| 1 | GREAT FALLS | MT | 989 - EXTRACRANIAL PROCEDURES W/O CC/MCC | 7062.85 | 5954.81 |
| 2 | GREAT FALLS | MT | 865 - INTRACRANIAL HEMORRHAGE OR CEREBRAL INFARCTION | 7140.80 | 6145.38 |

可视化您的数据

我们在 Great Falls 发现了 112 条记录。您可以返回并更改程序中的查询，以选择您自己的城市和州。

## 接下来进行一些分析

好了，现在我们已与一个大型数据库建立连接。现在让我们设置另一个查询。我们想要查找患有“骨病和关节病，无重大并发症或合并症”的患者。这是 MS_DRG 代码 554。这是通过世界上最晦涩复杂的编码系统之一完成的，称为 ICD-10，它将几乎任何诊断状况映射到单个代码。

我们将在整个 inpatient_charges_2015 数据集中搜索 MS_DRG 代码 554，即“骨病和关节病，无重大并发症或合并症”，换句话说，就是骨骼有问题但目前没有严重的外部表现的人。

## ICD 代码

ICD10 是用于医疗专业诊断编码（用于计费和分析目的）的成熟方法。ICD-10 的最新版本终于在 2015 年成为强制性标准，医学界对此感到焦虑不安。它包含超过 155,000 个代码，从 M79.603 - 手臂疼痛，未明确部位 到 S92.4 - 大脚趾骨折。这些代码在某种程度上合并到了我们在此检查的 Medicare 数据库中使用的 MS_DRG 代码，因为它们用于医院入院。John Shover 曾经有一家使用 ICD-10 代码十年的医疗软件初创公司，他与这些代码有着爱恨交织的关系。

他最喜欢的 ICD-10 代码：

- V97.33XD: 被吸入喷气发动机，后续就诊。
- Z63.1: 与岳亲家庭的关系问题。
- V95.43XS: 航天器碰撞导致乘员受伤，后遗症。
- R46.1: 古怪的个人外表。
- Y93.D1: 活动，编织和钩针编织。

此代码如下：

```
import pandas as pd
from google.cloud import bigquery

# set up the query

QUERY = """
SELECT provider_city, provider_state, drg_definition,
average_total_payments, average_medicare_payments
FROM `bigquery-public-data.cms_medicare.inpatient_charges_2015`
WHERE drg_definition LIKE '554 %'
ORDER BY provider_city ASC
LIMIT 1000
"""

client = bigquery.Client.from_service_account_json(
    "MedicareProject2-1223283e4f13.json")

query_job = client.query(QUERY)
df = query_job.to_dataframe()
```

```
print ("Records Returned: ", df.shape )
print ()
print ("First 3 Records")
print (df.head(3))
```

此程序与我们之前的程序唯一的不同之处在于我们添加了 LIKE ' 554 %'，它将匹配任何以“554”开头的 DRG。

运行程序会得到以下结果：

| | 提供商城市 | 提供商州 | DRG 定义 | 平均总付款 | 平均 Medicare 付款 |
|---|---|---|---|---|---|
| 0 | ABINGTON | PA | 554 - BONE DISEASES & ARTHROPATHIES W/O MCC | 5443.67 | 3992.93 |
| 1 | AKRON | OH | 554 - BONE DISEASES & ARTHROPATHIES W/O MCC | 5581.00 | 4292.47 |
| 2 | ALBANY | NY | 554 - BONE DISEASES & ARTHROPATHIES W/O MCC | 7628.94 | 5137.31 |

现在我们有一些有趣的数据。让我们进行一些分析。Medicare 支付了该病症总付款的百分之多少（其余部分由患者支付）？用于此目的的代码如下（我们将其命名为 MedicareQuery3.py）：

```
import pandas as pd
from google.cloud import bigquery

# set up the query

QUERY = """
SELECT provider_city, provider_state, drg_definition,
average_total_payments, average_medicare_payments
FROM `bigquery-public-data.cms_medicare.inpatient_charges_2015`
WHERE drg_definition LIKE ' 554 %'
ORDER BY provider_city ASC
LIMIT 1000
"""

client = bigquery.Client.from_service_account_json(
'MedicareProject2-1232383e4a13.json')

query_job = client.query(QUERY)
df = query_job.to_dataframe()
```

```
print ("Records Returned: ", df.shape )
print ()
total_payment = df.average_total_payments.sum()
medicare_payment = df.average_medicare_payments.sum()
percent_paid = (medicare_payment/total_payment)*100
print ("Medicare pays {:.2f}% of Total for 554 DRG".format(percent_paid))
print ("Patient pays {:.2f}% of Total for 554 DRG".format(100-percent_paid))
```

```
Records Returned: (286, 5)
Medicare pays 77.86% of Total for 554 DRG
Patient pays 22.94% of Total for 554 DRG
```

## 按州计算付款百分比

现在，在此程序中，我们选择数据库中的唯一州（并非所有州都有代表），并遍历各州以计算 554 按州划分的 Medicare 付款百分比。我们将此程序命名为 MedicareQuery4.py：

```
import pandas as pd
from google.cloud import bigquery

# set up the query
QUERY = """
SELECT provider_city, provider_state, drg_definition,
average_total_payments, average_medicare_payments
FROM `bigquery-public-data.cms_medicare.inpatient_charges_2015`
WHERE drg_definition LIKE '554 %'
ORDER BY provider_city ASC
LIMIT 1000
"""
client = bigquery.Client.from_service_account_json(
'MedicareProject2-1232928e4f413.json')
query_job = client.query(QUERY)
df = query_job.to_dataframe()
```

