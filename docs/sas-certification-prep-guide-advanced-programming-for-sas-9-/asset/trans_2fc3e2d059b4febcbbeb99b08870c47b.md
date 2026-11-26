

## 要点回顾

- 切勿在 SQL 过程中使用 RUN 语句。
- 除非子句是语句中的最后一个子句，否则不要用分号结束子句。
- 连接多个表时，请务必在 WHERE 子句中指定具有匹配数据值的列。
- 要结束 SQL 过程，可以提交另一个 PROC 步骤、一个 DATA 步骤或 QUIT 语句。

## 测验

为每个问题选择最佳答案。完成测验后，使用附录中的答案键检查您的答案。

1. 下面 PROC SQL 程序中的哪个子句写错了？

```sql
proc sql;
select style sqfeet bedrooms
from choice.houses
where sqfeet ge 800;
```

a. SELECT  
b. FROM  
c. WHERE  
d. a 和 c 都是  

2. 下面的程序包含多少个语句？

```sql
proc sql;
select grapes,oranges,
grapes + oranges as sumsales
from sales.produce
order by sumsales;
```

a. 两个  
b. 三个  
c. 四个  
d. 五个  

3. 完成下面的 PROC SQL 查询，从表 List.Size 中选择列 Address 和 SqFeet，并从表 List.Price 中选择列 Price。（只有 Address 列同时出现在两个表中。）

```sql
proc sql;
________________________________
where size.address = price.address;
from list.size,list.price;
```

a. select address,sqfeet,price  
b. select size.address,sqfeet,price  
c. select price.address,sqfeet,price  
d. b 或 c 皆可  

4. 下面哪个子句可以正确按列 Price 和 SqFeet 的值对行进行排序？
a. order price, sqfeet  
b. order by price,sqfeet  
c. sort by price sqfeet  
d. sort price sqfeet  

5. 下面哪个子句指定查询两个表 Produce 和 Hardware？两个表都位于已分配 libref Sales 的库中。
a. select sales.produce.sales.hardware  
b. from sales.produce sales.hardware  
c. from sales.produce,sales.hardware  
d. where sales.produce, sales.hardware  

6. 完成下面的 SELECT 子句，通过用列 Price 的值减去列 Cost 的值来创建名为 Profit 的新列。
select fruit,cost,price,
a. Profit-price-cost  
b. price-cost as Profit  
c. profit-price-cost  
d. Profit as price-cost  

7. 如果在 PROC SQL 步骤中使用 GROUP BY 子句但没有汇总函数，会发生什么情况？
a. 步骤不执行。  
b. 默认对第一个数值列求和。  
c. GROUP BY 子句更改为 ORDER BY 子句。  
d. 步骤执行但不分组或排序数据。  

8. 如果在 PROC SQL 步骤中指定 CREATE TABLE 语句，
a. 查询结果会显示，并创建一个新表。  
b. 创建一个新表，但不包含 PROC SQL 步骤中指定的任何汇总。  
c. 创建一个新表，但不显示报表。  
d. 结果按汇总列的值分组。  

9. 关于使用 PROC SQL 步骤查询存储在两个或多个表中的数据，以下哪项陈述是正确的？
a. 连接多个表时，表必须包含一个共同列。  
b. 必须指定要从中读取每个列的表。  
c. 正在连接的表必须来自同一类型的数据源。  
d. 如果正在连接的两个表包含同名列，则必须指定要从中读取该列的表。  

10. 下面程序中的哪个子句不正确？

```sql
proc sql;
   select sex,mean(weight) as avgweight
   from company.employees, company.health
   where employees.id=health.id
   group by sex;
```

a. SELECT  
b. FROM  
c. WHERE  
d. GROUP BY  

# 第 2 章 使用 PROC SQL 执行高级查询

| 章节 | 页码 |
|------|------|
| 概述 | 29 |
| 简介 | 29 |
| 目标 | 30 |
| 先决条件 | 30 |
| 查看 SELECT 语句语法 | 30 |
| 显示所有列 | 31 |
| 使用 SELECT * | 31 |
| 使用 FEEDBACK 选项 | 31 |
| 限制显示的行数 | 32 |
| 概述 | 32 |
| 示例 | 32 |
| 从输出中消除重复行 | 33 |
| 示例 | 33 |
| 使用条件运算符对行进行子集化 | 35 |
| 概述 | 35 |
| 在 PROC SQL 中使用运算符 | 35 |
| 使用 BETWEEN-AND 运算符在值范围内进行选择 | 36 |
| 使用 CONTAINS 或问号 (?) 运算符选择字符串 | 37 |
| 示例 | 38 |
| 使用 IN 运算符从列表中选择值 | 38 |
| 使用 IS MISSING 或 IS NULL 运算符选择缺失值 | 39 |
| 示例 | 39 |
| 使用 LIKE 运算符选择模式 | 40 |
| 指定模式 | 40 |
| 示例 | 41 |
| 使用 Sounds-Like (=*) 运算符选择拼写变体 | 42 |
| 使用计算值对行进行子集化 | 42 |
| 了解 PROC SQL 如何处理计算列 | 42 |
| 使用关键字 CALCULATED | 43 |
| 增强查询输出 | 45 |
| 概述 | 45 |
| 指定列格式和标签 | 46 |
| 指定标题和脚注 | 47 |
| 向输出添加字符常量 | 48 |
| 汇总和分组数据 | 51 |
| 概述 | 51 |
| 参数数量和汇总函数处理 | 51 |
| 组和汇总函数处理 | 52 |
| SELECT 子句列和汇总函数处理 | 52 |
| 将汇总函数与单个参数（列）一起使用 | 53 |
| 将汇总函数与多个参数（列）一起使用 | 54 |
| 在没有 GROUP BY 子句的情况下使用汇总函数 | 54 |
| 将汇总函数与函数外的列一起使用 | 55 |
| 将汇总函数与 GROUP BY 子句一起使用 | 57 |
| 使用 COUNT 汇总函数计数值 | 58 |
| 计数所有行 | 58 |
| 计数列中所有非缺失值 | 59 |
| 计数列中所有唯一值 | 60 |
| 使用 HAVING 子句选择组 | 61 |
| 了解数据重新出现 | 63 |
| 示例 | 64 |
| 使用子查询对数据进行子集化 | 64 |
| 介绍子查询 | 64 |
| 子查询类型 | 65 |
| 使用非相关子查询对数据进行子集化 | 66 |
| 使用单值非相关子查询 | 66 |
| 使用多值非相关子查询 | 67 |
| 示例 | 67 |
| 将比较与子查询一起使用 | 68 |
| 使用 ANY 运算符 | 69 |
| 示例 | 70 |
| 使用 ALL 运算符 | 71 |
| 示例 | 72 |
| 使用相关子查询对数据进行子集化 | 73 |
| 概述 | 73 |
| 示例 | 73 |
| 使用 EXISTS 和 NOT EXISTS 条件运算符 | 73 |
| 示例：带有 NOT EXISTS 的相关子查询 | 74 |
| 验证查询语法 | 75 |
| 概述 | 75 |
| 使用 NOEXEC 选项 | 75 |
| 使用 VALIDATE 关键字 | 76 |
| 其他功能 | 76 |
| 摘要 | 77 |
| 内容 | 77 |
| 文本摘要 | 77 |
| 语法 | 79 |
| 示例程序 | 79 |
| 要点回顾 | 80 |
| 测验 | 80 |

