
## 表 3-1 inpatient_charges_2015 数据集的列、数据类型和描述

| 列 | 数据类型 | 描述 |
|---|---|---|
| provider_id | STRING | 为门诊医院服务开账单的提供者的 CMS 认证编号 (CCN)。 |
| provider_name | STRING | 提供者的名称。 |
| provider_street_address | STRING | 提供者实际所在的街道地址。 |
| provider_city | STRING | 提供者实际所在的城市。 |
| provider_state | STRING | 提供者实际所在的州。 |
| provider_zipcode | INTEGER | 提供者实际所在的邮政编码。 |
| drg_definition | STRING | 用于标识 MS-DRG 的代码和描述。MS-DRG 是一种分类系统，用于将住院期间医院提供的类似临床状况（诊断）和医疗程序分组。 |
| hospital_referral_region_description | STRING | 提供者实际所在的医院转诊区域 (HRR)。 |
| total_discharges | INTEGER | 提供者为住院医院服务开账单的出院人数。 |
| average_covered_charges | FLOAT | 提供者针对 MS-DRG 中所有出院情况的 Medicare 覆盖服务的平均收费。由于医院收费结构的差异，这些费用因医院而异。 |
| average_total_payments | FLOAT | 针对 MS-DRG 支付给所有提供者的平均总付款，包括所有病例的 MS-DRG 金额、教学、不成比例份额、资本和离群值付款。平均总付款还包括患者需承担的共付额和免赔额以及任何用于协调福利的额外第三方付款。 |
| average_medicare_payments | FLOAT | Medicare 为其在 MS-DRG 中的份额支付给提供者的平均金额。平均 Medicare 付款金额包括所有病例的 MS-DRG 金额、教学、不成比例份额、资本和离群值付款。Medicare 付款不包括受益人共付额和免赔额，也不包括任何用于协调福利的第三方额外付款。 |

## 学习 SQL

SQL（结构化查询语言）是一种面向查询的语言，用于与数据库交互并从中提取信息。虽然它最初是为关系型数据库访问和管理而设计的，但已扩展到许多其他类型的数据库，包括 BigQuery 和 Google Cloud 中访问的数据。

以下是一些优秀的教程，帮助你了解如何使用 SQL 访问数据：

- www.w3schools.com/sql
- www.sql-tutorial.net
- SQL 傻瓜书，第 9 版，Allen G. Taylor
- SQL 全集傻瓜书，第 3 版，Allen G. Taylor
- SQL 10 分钟入门，第 4 版（Sams Publishing），Ben Forta

使用 nano（或其他文本编辑器）输入以下代码，然后将其另存为 MedicareQuery1.py：

```
import pandas as pd
from google.cloud import bigquery

# set up the query
QUERY = """
SELECT provider_city, provider_state, drg_definition,
average_total_payments, average_medicare_payments
FROM `bigquery-public-data.cms_medicare.inpatient_charges_2015`
WHERE provider_city = "GREAT FALLS" AND provider_state = "MT"
ORDER BY provider_city ASC
LIMIT 1000
"""

client = bigquery.Client.from_service_account_json(
'MedicareProject2-122xxxxxx413.json')

query_job = client.query(QUERY)

df = query_job.to_dataframe()

print ("Records Returned: ", df.shape )
print ()
print ("First 3 Records")
print (df.head(3))
```

创建此文件后，将代码中的 MedicareProject2-122xxxxx4413.json 替换为您自己的身份验证文件（您之前已将其复制到项目目录中）。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_481_0.png)

运行 MedicareQuery1.py 程序时，如果未安装 google.cloud 库，您会收到导入错误。如果发生这种情况，请在计算机的 Terminal 窗格中键入以下内容：

```
sudo pip3 install google-cloud-bigquery
```

在 Raspberry Pi 上运行这些程序时，如果看到“db-types 库未安装”的错误，请尝试以下操作：

```
sudo pip install db-dtypes
```

### 代码拆解

首先，我们导入库。请注意 google.cloud 库和 bigquery 导入：

```
import pandas as pd
from google.cloud import bigquery
```

接下来，我们设置一个 SQL 查询，将数据获取到 pandas DataFrame 中以进行分析：

```
# set up the query
QUERY = """
SELECT provider_city, provider_state, drg_definition,
average_total_payments, average_medicare_payments
FROM `bigquery-public-data.cms_medicare.inpatient_charges_2015`
WHERE provider_city = "GREAT FALLS" AND provider_state = "MT"
ORDER BY provider_city ASC
LIMIT 1000
"""
```

看到了 SQL 查询的结构吗？我们从 bigquery-public-data.cms_medicare.inpatient_charges_2015 数据库中 SELECT 我们想要的列（如表 3-1 所示），仅当 provider_city 为 GREAT FALLS 且 provider_state 为 MT 时才查询。最后，我们指示系统按 provider_city 以升序字母数字顺序对结果进行排序。

请记住，将以下 .json 文件名替换为您的身份验证文件：

```
client = bigquery.Client.from_service_account_json(
    'MedicareProject2-123xxxxxfe413.json')
```

现在，我们向 BigQuery 发送查询：

```
query_job = client.query(QUERY)
```

然后将结果转换为我们的老朋友 pandas DataFrame：

```
df = query_job.to_dataframe()
```

现在只需几条代码语句来显示从 BigQuery 获取的内容：

```
print ("Records Returned: ", df.shape)
print ()
print ("First 3 Records")
print (df.head(3))
```

运行您的程序 MedicareQuery1.py，您应该会看到如下所示的查询结果。如果出现身份验证错误，请确保将正确的身份验证文件放入您的目录中。如有必要，请生成另一个身份验证文件，并特别注意项目名称的选择。

```
Records Returned: (112, 5)
First 3 Records
provider_city provider_state ... average_total_payments
average_medicare_payments
0 GREAT FALLS MT ... 6829.0
1 GREAT FALLS MT ... 7141.0
2 GREAT FALLS MT ... 5059.0
```

我们在 Great Falls 找到了 112 条记录。您可以返回并更改程序中的查询，以选择您自己的城市和州。

### ICD 代码

ICD10 是用于计费和分析对医疗专业诊断进行编码的既定方法。ICD-10 的最新版本于 2015 年成为强制标准，在医学界引起了巨大的焦虑。它包含超过 155,000 个代码，从 M79.603 — 手臂疼痛，未明确部位 到 592.4 — 大脚趾骨折。这些代码已合并到我们在此处检查的 Medicare 数据库中使用的 MS_DRG 代码中。当合著者 John Shovic 拥有一家医疗软件初创公司时，他与 ICD 10 代码建立了爱恨交织的关系。他最喜欢的代码如下：

- V97.33XD：被吸入喷气发动机，后续就诊。
- Z63.1：与姻亲的关系问题。
- V95.43X：航天器碰撞导致乘员受伤，后遗症。
- R46.1：个人外表古怪。
- Y93.D1 活动，编织和钩针编织。

### 进行一些分析

至此，我们（以及如果您一直跟随的您）已建立与大数据数据库的连接。现在我们将设置另一个查询。我们将搜索整个 `inpatient_charges_2015` 数据集，以查找 MS_DRG 代码为 554 的患者，该代码与没有主要并发症或合并症的骨病和关节病相关（换句话说，适用于骨骼有问题但目前没有严重外部表现的人）。我们通过世界上最晦涩复杂的编码系统之一 ICD-10 找到此类诊断，该系统几乎将任何诊断状况映射到单个代码。

使用 nano 或您喜欢的文本编辑器创建一个名为 `MedicareQuery2.py` 的文件，然后将以下代码复制到该文件中：

```
import pandas as pd
from google.cloud import bigquery

# set up the query
QUERY = """
    SELECT provider_city, provider_state, drg_definition,
    average_total_payments, average_medicare_payments
    FROM 'bigquery-public-data.cms_medicare.inpatient_charges_2015'
    WHERE drg_definition LIKE '554 %'
"""
```
