

正如 RTRIM() 和 LTRIM() 移除填充字符，RPAD() 和 LPAD() 向字符串添加字符。例如，你可能希望在用于销售的数据库中，为订单号的一部分字符串添加特定的标识字符。使用填充函数时，所需元素为字符串、目标长度和填充字符。例如，使用以下查询将字符串 needle 用 X 字符填充，直到字符串长度为 10 个字符：

```
SELECT RPAD('needle', 10, 'X');
```

你将看到以下结果：

| RPAD('needle', 10, 'X') |
|-------------------------|
| needleXXXX              |

## 位置和定位函数

位置和定位函数组用于在其他字符串中查找字符串的部分内容。LOCATE() 函数返回给定子字符串在目标字符串中首次出现的位置。例如，你可以在干草堆中查找针：

```
SELECT LOCATE('needle', 'haystackneedlehaystack');
```

| LOCATE('needle', 'haystackneedlehaystack') |
|--------------------------------------------|
| 9                                          |

子字符串 needle 在目标字符串中从位置 9 开始。如果在目标字符串中找不到子字符串，MySQL 将返回 0 作为结果。

### 注意

与大多数编程语言中从 0 开始的位置计数不同，使用 MySQL 时位置计数从 1 开始。

LOCATE() 函数的一个扩展是使用第三个参数作为起始位置。如果在位置 9 之前开始在 haystack 中查找 needle，你将得到一个结果。否则，因为 needle 从位置 9 开始，如果你指定更大的起始位置，将得到 0 结果。

## 子字符串函数

如果你的目标是从目标字符串中提取子字符串，几个函数可以胜任。给定字符串、起始位置和长度，你可以使用 SUBSTRING() 函数。此示例从字符串 'MySQL' 中获取三个字符，从位置 2 开始：

```
SELECT SUBSTRING('MySQL', 2, 3);
```

| SUBSTRING('MySQL', 2, 3) |
|--------------------------|
| ySQ                      |

如果你只想从字符串的左端或右端获取几个字符，请使用 LEFT() 和 RIGHT() 函数：

```
SELECT LEFT('MySQL', 2);
```

| LEFT('MySQL', 2) |
|------------------|
| My               |

同样，使用 RIGHT()，如

```
SELECT RIGHT('MySQL', 3);
```

| RIGHT('MySQL', 3) |
|-------------------|
| SQL               |

子字符串函数的一个常见用途是提取订单号的部分内容，以了解是谁下了订单。在某些应用程序中，系统设计为自动生成包含日期、客户标识和其他信息的订单号。如果此订单号始终遵循特定模式，例如 XXX-YYYY-ZZ，你可以使用子字符串函数提取整体的各个部分。例如，如果 ZZ 始终表示订单发货的州，你可以使用 RIGHT() 函数提取这些字符，并报告发往特定州的订单数量。

## 字符串修改函数

PHP 拥有众多用于修改字符串外观的函数，但如果你能将任务作为 SQL 语句的一部分来执行，那就更好——让数据库系统尽可能多地完成工作，以进一步减轻应用层的负担。

MySQL 的 LCASE() 和 UCASE() 函数分别将字符串转换为小写和大写。例如，查询

```
SELECT LCASE('MYSQL');
```

| LCASE('MYSQL') |
|----------------|
| mysql          |

对于大写转换，请使用以下查询：

```
SELECT UCASE('mysql');
```

| UCASE('mysql') |
|----------------|
| MYSQL          |

### 提示

LCASE() 和 UCASE() 函数的一个实际用途是将用户输入与存储在 MySQL 中的数据进行验证——例如用户登录表单的情况。如果你希望登录过程看起来不区分大小写，可以尝试将用户输入的大写（或小写）版本与表中存储数据的大写（或小写）版本进行匹配。

请记住，如果将函数与字段名一起使用，请勿使用引号。例如，你将使用查询

```
SELECT UCASE(lastname) FROM master_name;
```

以生成类似以下结果：

| UCASE(lastname) |
|-----------------|
| BELL            |
| CARR            |
| DOE             |
| JONES           |
| JONES           |
| SMITH           |
| SMITH           |
| SMITH           |
| SMITH           |

另一个有趣的字符串操作函数是 REPEAT()，它正如其名——将字符串重复指定次数：

```
SELECT REPEAT('bowwow', 4);
```

| REPEAT('bowwow', 4)    |
|------------------------|
| bowwowbowwowbowwowbowwow |

REPLACE() 函数将给定字符串的所有出现替换为另一个字符串。例如，查询

```
SELECT REPLACE('bowwowbowwowbowwowbowwow', 'wow', 'WOW');
```

| REPLACE('bowwowbowwowbowwowbowwow', 'wow', 'WOW') |
|---------------------------------------------------|
| bowWOWbowWOWbowWOWbowWOWbowWOW                    |

## 在 MySQL 中使用日期和时间函数

你可以在 SELECT 查询中使用 MySQL 的内置日期相关函数，无论是否指定表，都可以检索函数的结果。或者，你可以将函数与任何类型的日期字段一起使用，例如 DATE、DATETIME、TIMESTAMP 和 YEAR。根据所使用的字段类型，日期相关函数的结果可能更或少有用，以下示例绝非 MySQL 日期和时间相关函数的完整库。有关更多函数，请参阅 MySQL 手册 http://dev.mysql.com/doc/refman/5.7/en/date-and-time-functions.html。

### 使用天数

DAYOFWEEK() 和 WEEKDAY() 函数执行相同的任务，但结果略有不同。两个函数都查找日期的星期索引，但区别在于起始日和位置。

如果使用 DAYOFWEEK()，一周的第一天是星期日，位置为 1，一周的最后一天是星期六，位置为 7。以下是一个示例：

```
SELECT DAYOFWEEK('2016-07-04');
```

| DAYOFWEEK('2016-07-04') |
|-------------------------|
| 2                       |

结果显示，2016 年 7 月 4 日是星期索引 2，即星期一。使用相同的日期与 WEEKDAY() 一起使用会给你一个不同但意义相同的结果：

| WEEKDAY('2016-07-04')   |
|-------------------------|
| 0                       |

结果显示，2016 年 7 月 4 日是星期索引 0。因为 WEEKDAY() 将星期一作为一周的第一天（位置 0），将星期日作为最后一天（位置 6），所以 0 是准确的：星期一。

DAYOFMONTH() 和 DAYOFYEAR() 函数更直接，只有一个结果，范围从 DAYOFMONTH() 的 1 和 DAYOFYEAR() 的 366 开始。一些示例如下：

```
SELECT DAYOFMONTH('2016-07-04');
```

