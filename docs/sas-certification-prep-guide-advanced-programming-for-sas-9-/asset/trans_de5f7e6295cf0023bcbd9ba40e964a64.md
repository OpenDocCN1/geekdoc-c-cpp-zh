

| Obs | FlightID | RouteID | Origin | Dest | Cap1st | CapBusiness | CapEcon |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | IA00100 | 0000101 | RDU | LHR | 14 | 30 | 163 |
| 2 | IA00201 | 0000002 | LHR | RDU | 14 | 30 | 163 |
| 3 | IA00300 | 0000003 | RDU | FRA | 14 | 30 | 163 |
| 4 | IA00400 | 0000400 | FRA | RDU | 14 | 30 | 163 |
| 5 | IA00500 | 0000035 | RDU | JFK | 16 | | 251 |

## 处理重复值

当您使用 MODIFY 和 BY 语句更新数据集时，WHERE 处理从主数据集的顶部开始，查找第一个匹配项并将其更新。我们将考虑如果主数据集或事务数据集中存在重复值时会发生什么。

假设您有以下代码，使用事务数据集 T 对主数据集 M 进行更新：

```
data m;
modify m t;
by a;
run;
```

如果主数据集中存在 BY 变量的重复值，则仅更新重复值组中的第一个观测值，因为 WHERE 处理从数据集顶部开始并更新第一个匹配项。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_677_0.png)

如果事务数据集中存在 BY 变量的重复值，则重复值会相互覆盖，因此重复事务值组中的最后一个值是主数据集中的结果。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_677_1.png)

您可以通过编写累加语句来避免覆盖重复值，以便将事务数据集中的所有观测值添加到主观测值中。

如果主数据集和事务数据集中都存在重复值，您可以使用 PROC SQL 以一对一的对应关系将事务数据集中的重复值应用到主数据集中的重复值。

## 处理缺失值

如果事务数据集中存在缺失值，SAS 不会用缺失值替换主数据集中的数据，除非它们是特殊缺失值。

注意：特殊缺失值是一种数值缺失值，它允许您使用字母 A-Z 或下划线来表示不同类别的缺失数据。您在 DATA 步骤中使用 MISSING 语句指定特殊缺失值。有关更多信息，请参阅 SAS 文档。

您可以通过在 MODIFY 语句中使用 UPDATEMODE= 选项来指定如何处理事务数据集中的缺失值。

MODIFY 语句的一般形式，带有 UPDATEMODE= 选项：

```
MODIFY master-data-set transaction-data-set
UPDATEMODE=MISSINGCHECK | NOMISSINGCHECK;
```

其中

master-data-set
是您要修改的 SAS 数据集的名称。

transaction-data-set
是存储更新值的 SAS 数据集的名称。

MISSINGCHECK
防止事务数据集中的缺失值替换主数据集中的值，除非它们是特殊缺失值。MISSINGCHECK 是默认值。

NOMISSINGCHECK
允许事务数据集中的缺失值替换主数据集中的值。事务数据集中的特殊缺失值仍会替换主数据集中的值。

## 通过索引修改定位的观测值

### 概述

您已了解可以使用 BY 语句通过匹配来访问主数据集中要更新的值。当您拥有索引数据集时，可以使用索引直接访问要更新的值。为此，您使用

- 带有 KEY= 选项的 MODIFY 语句，用于命名索引变量以定位要更新的观测值
- 另一个数据源（通常是 SET 语句中指定的 SAS 数据集或由 INPUT 语句读取的外部文件），用于提供同名变量，其值提供给索引。

MODIFY 语句的一般形式，带有 KEY= 选项：

```
MODIFY SAS-data-set KEY=index-name;
```

其中

SAS-data-set
是主数据集，或您要更新的数据集。

index-name
是您用于定位观测值的简单索引或复合索引的名称。

使用索引进行更新与使用 BY 语句进行更新不同。当您使用带有 KEY= 选项的 MODIFY 语句来命名索引时，

- 您必须显式指定要发生的更新。事务数据集中非缺失值的自动覆盖不会像 MODIFY/BY 方法那样发生。
- 事务数据集中的每个观测值在主数据集中都必须有匹配的观测值。如果您为一个主观测值在事务数据集中有多个观测值，则仅应用事务数据集中的第一个观测值。其他观测值会生成运行时错误并终止 DATA 步骤（除非您使用 UNIQUE 选项，该选项将在本章后面讨论）。

### 示例

假设 1999 年的航空货运重量存储在主数据集 Cargo99 中，该数据集在变量 FlightID 和 Date 上有一个名为 FlightDte 的复合索引。部分数据不正确，数据集需要更新。正确的货运数据存储在事务数据集 Newcgnum 中。

在以下程序中，KEY= 选项指定 FlightDte 索引。当在 Cargo99 中找到匹配的观测值时，将更新三个变量（CapCargo、CargoWgt 和 CargoRev）。

> 注意：如果您选择运行此示例，必须将数据集 Cargo99 从 Sasuser 库复制到 Work 库。

```
proc print data=cargo99(obs=5);
run;
```

```
data cargo99;
   set sasuser.newcgnum (rename =
      (carcargo = newCapCargo
      cargowgt = newCargoWgt
      cargorev = newCargoRev));
   modify cargo99 key=flightdte;
   capcargo = newcapcargo;
   cargowgt = newcargowgt;
   cargorev = newcargorev;
run;
```

```
proc print data=cargo99(obs=5);
run;
```

以下输出显示了在被 Newcgnum 修改之前 SAS 数据集 Cargo99 的前五个观测值。

| Obs | FlightID | RouteID | Origin | Dest | CapCargo | Date | CargoWgt | CargoRev |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | IA00100 | 0000001 | RDU | LHR | 82400 | 01JAN1999 | 45600 | $111,720.00 |
| 2 | IA00100 | 0000001 | RDU | LHR | 82400 | 01AUG1999 | 46600 | $109,270.00 |
| 3 | IA00100 | 0000001 | RDU | LHR | 82400 | 20AUG1999 | 44600 | $109,270.00 |
| 4 | IA00100 | 0000001 | RDU | LHR | 82400 | 02SEP1999 | 47400 | $116,130.00 |
| 5 | IA00100 | 0000001 | RDU | LHR | 82400 | 29DEC1999 | 44200 | $108,290.00 |

以下输出显示了在被 Newcgnum 修改后 SAS 数据集 Cargo99 的前五个观测值。请注意，第一个观测值中的三个变量已由 Newcgnum 中的值更新。

| Obs | FlightID | RouteID | Origin | Dest | CapCargo | Date | CargoWgt | CargoRev |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | IA00100 | 0000001 | RDU | LHR | 35055 | 01JAN1999 | . | $121,879.98 |
| 2 | IA00100 | 0000001 | RDU | LHR | 82400 | 01AUG1999 | 46600 | $109,270.00 |
| 3 | IA00100 | 0000001 | RDU | LHR | 82400 | 20AUG1999 | 44600 | $109,270.00 |
| 4 | IA00100 | 0000001 | RDU | LHR | 82400 | 02SEP1999 | 47400 | $116,130.00 |
| 5 | IA00100 | 0000001 | RDU | LHR | 82400 | 29DEC1999 | 44200 | $108,290.00 |

### 处理重复值

当您使用索引定位要更新的值时，事务数据集中索引变量的重复值可能会引起问题。当您使用以下代码使用事务数据集 T 中的值更新主数据集 M 时，我们将考虑各种场景下会发生什么。M 数据集上的索引是基于变量 A 构建的：

```
data m;
   set t (rename=(b=newb));
   modify m key=a;
   b=newb;
run;
```

如果主数据集中存在重复项，则仅更新第一个出现项。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_680_0.png)

如果您希望主数据集中的所有重复项都用事务值更新，请使用 DO 循环多次执行带有 KEY= 选项的 SET 语句。

如果事务数据集中存在非连续重复项，SAS 会更新主数据集中的第一个观测值。更新后，最后一个重复事务值是主数据集中的结果。

