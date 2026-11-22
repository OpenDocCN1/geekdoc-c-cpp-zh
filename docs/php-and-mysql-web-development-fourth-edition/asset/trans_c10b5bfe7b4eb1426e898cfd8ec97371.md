

[FOR UPDATE | LOCK IN SHARE MODE ]

SELECT 通常用于从一个或多个表中检索行。但是，由于语句中除了 SELECT 关键字和至少一个 select_expr 之外的所有内容都是可选的，因此也可以编写仅对表达式求值的语句：

SELECT 1+1;

为了与要求 FROM 子句的数据库系统兼容，MySQL 识别 DUAL 伪表：

SELECT 'one plus one' = '1+1' FROM DUAL;

子查询是嵌套在另一个 SELECT 中的一个 SELECT；示例可参见第 2.9 节“使用子查询执行多表检索”。子查询也可用于 DELETE 和 UPDATE 语句的 WHERE 子句中，无论是否包含 INSERT 和 REPLACE 语句。但是，不能使用子查询从正在修改的表中选择。每个 select_option 值可以是以下列表中的一个选项：

- **ALL, DISTINCT, DISTINCTROW**

这些关键字控制是否返回重复行。ALL 会返回所有行，这是默认行为。DISTINCT 和 DISTINCTROW 指定应从结果集中消除重复行。

- **HIGH_PRIORITY**

指定 HIGH_PRIORITY 会使语句的优先级更高（如果它原本需要等待）。如果其他语句（如 INSERT 或 UPDATE）正在等待写入 SELECT 中指定的表（因为其他客户端正在读取这些表），则 HIGH_PRIORITY 会使 SELECT 语句优先于那些写入语句执行。仅应针对已知执行速度快且必须立即完成的 SELECT 语句使用此选项，因为它会减慢写入语句的执行。该选项仅对使用表级锁的存储引擎有效，例如 MyISAM、MEMORY 和 MERGE。

- **SQL_BUFFER_RESULT**

告诉服务器将查询结果缓冲到单独的临时表中，而不是在等待将完整查询结果发送到客户端期间保持 SELECT 中指定的表或表被锁定。这有助于服务器更早释放锁，从而让其他客户端更快地访问这些表。但是，使用此选项还需要更多的磁盘空间和内存。

- **SQL_CACHE, SQL_NO_CACHE**

如果查询结果可缓存且查询缓存正在按需模式下运行，SQL_CACHE 会导致结果被缓存。SQL_NO_CACHE 会禁止缓存查询结果。

- **SQL_CALC_FOUND_ROWS**

通常，包含 LIMIT 子句的查询返回的行数是实际返回的行数。SQL_CALC_FOUND_ROWS 告诉服务器确定如果没有 LIMIT 查询结果会有多大。可以通过在初始 SELECT 之后执行 SELECT FOUND_ROWS() 语句来获取此行数。

- SQL_BIG_RESULT, SQL_SMALL_RESULT

这些关键字提供提示，指示结果集将很大或很小，从而为优化器提供可用于更有效地处理查询的信息。

- STRAIGHT_JOIN

强制按照 FROM 子句中指定的顺序连接表。如果您认为优化器没有做出最佳选择，此选项可能很有用。

select_expr 表达式列表指定要返回的输出列，列之间用逗号分隔。列可以是对表列或表达式（包括标量子查询）的引用。可以使用 AS alias_name 为任何列指定列别名（AS 关键字可选）。别名随后成为输出中的列名，也可以在 GROUP BY、ORDER BY 和 HAVING 子句中引用。但是，不能在 WHERE 子句中引用列别名。

特殊符号 * 表示“FROM 子句中指定的表的所有列”，而 tbl_name.* 表示“指定表的所有列”。

FROM 子句指定应从中选择行的一个或多个表。MySQL 支持以下连接语法：

```
tbl_refs:
tbl_ref [, tbl_ref] ...
```

```
tbl_ref:
tbl_factor
| join_tbl
```

```
tbl_factor:
tbl_name
| (subquery) [AS] alias_name
| (tbl_references)
| { OJ tbl_ref LEFT OUTER JOIN tbl_ref ON conditional_expr }
```

```
join_tbl:
tbl_ref [INNER | CROSS] JOIN tbl_factor [join_condition]
| tbl_ref STRAIGHT_JOIN tbl_factor [ON conditional_expr]
| tbl_ref LEFT [RIGHT] [OUTER] JOIN tbl_ref join_condition
| tbl_ref NATURAL [LEFT [RIGHT] [OUTER]] JOIN tbl_factor
```

```
join_condition:
ON conditional_expr
| USING (col_list)
```

**注意**

此语法描述的是 MySQL 5.0.12 及更高版本中允许的语法，当时为了更好地符合标准 SQL 进行了多项更改。如果您有兴趣了解早于 5.0.12 版本所允许的语法与该语法之间的差异，请参阅 MySQL 参考手册。

每个 `tbl_name` 可以带有别名或索引提示。也就是说，引用表的完整语法实际上如下所示：

```
tbl_name
[[AS] alias_name]
[USE | IGNORE | FORCE] {INDEX | KEY}
    [FOR {JOIN | ORDER BY | GROUP BY}]
    [index_list]
```

可以在 `FROM` 子句中使用 `tbl_name alias_name` 或 `tbl_name AS alias_name` 语法为表分配别名。别名提供了一个替代名称，用于在查询的其他部分引用表列。

还可以通过在括号中的子查询在 `FROM` 子句中指定表，只要提供一个别名，以便在语句的其他部分引用该表：

```
SELECT * FROM (SELECT 1) AS t;
```

`USE INDEX`、`IGNORE INDEX` 和 `FORCE INDEX` 子句向优化器提供索引提示。在优化器未对连接中使用的索引做出正确选择的情况下，这些子句可能很有帮助。`USE INDEX` 告诉优化器仅从 `index_list` 中指定的索引中选择一个索引。`IGNORE INDEX` 告诉优化器不使用哪些索引。`FORCE INDEX` 类似于 `USE INDEX`，但告诉优化器与使用列出的索引相比，表扫描的开销非常高。

`index_list` 应指定一个或多个用逗号分隔的索引（除稍后将提到的一个例外外）。每个索引应是表中的索引名称，或关键字 `PRIMARY` 以指示表的 `PRIMARY KEY`。

在 MySQL 5.0.40 之前，索引提示仅适用于选择行和连接表，而不适用于处理 `ORDER BY` 或 `GROUP BY` 子句。在 MySQL 5.0（从 5.0.40 开始）中，可以使用 `FOR JOIN` 使该行为明确化。在 MySQL 5.1（从 5.1.17 开始）中，可以以这种方式使用 `FOR JOIN`，并且还有其他几项索引提示更改：

- 没有 `FOR` 子句的提示适用于行选择和表连接（与以前一样），但也适用于处理 `ORDER BY` 或 `GROUP BY` 子句。
- `USE` 的 `index_list` 可以为空，以指示“不使用任何索引”。
- 每个 `tbl_name` 引用允许使用多个索引提示。但是，不能对同一引用同时使用 `USE INDEX` 和 `FORCE INDEX`。

索引提示对 `FULLTEXT` 索引无效。

连接按以下描述从指定的表中选择行。实际返回到客户端的行可能受 WHERE、HAVING 或 LIMIT 子句的限制。

- 如果仅指定一个表，SELECT 会从该表中检索行。

- 如果指定了多个表并用逗号分隔，SELECT 会返回表中所有可能的行组合。如果没有 ON 或 USING 子句，使用 JOIN、CROSS JOIN 或 INNER JOIN 类似于使用逗号。STRAIGHT_JOIN 类似，但强制优化器按照表指定的顺序连接表。如果您认为优化器没有做出最佳选择，可以使用它。

- 与逗号运算符不同，使用 JOIN、CROSS JOIN 或 INNER JOIN 执行的连接可以使用 ON 或 USING () 子句来约束表之间的匹配。匹配行根据 ON conditional_expr 子句或 USING (col_list) 子句中指定的条件确定。conditional_expr 是可用于 WHERE 子句的形式的表达式。col_list 由一个或多个逗号分隔的列名组成，每个列名都必须是两个连接表中都存在的列。

- LEFT JOIN 从连接的表中检索行，但会为左表中的每一行生成一行，即使右表中没有匹配的行也是如此。当没有匹配时，右表中的列将作为 NULL 值返回。ON 或 USING () 子句跟在作为 JOIN、CROSS JOIN 或 INNER JOIN 给出的表名之后。LEFT OUTER JOIN 等效于 LEFT JOIN。以 oj 开头的语法也是如此，该语法包含用于 ODBC 兼容性。oj 语法中显示的花括号不是元字符；它们是语句中必须存在的字面字符。

- NATURAL LEFT JOIN 等效于 LEFT JOIN USING (col_list)，其中 col_list 指定两个表共有的所有列。

- RIGHT JOIN 类型与相应的 LEFT JOIN 类型类似，但表角色互换。

- 逗号连接的优先级低于其他连接类型。将逗号连接与其他类型混合使用可能会导致“Unknown column”错误。在这种情况下，将逗号连接替换为 INNER JOIN 通常有所帮助。

WHERE 子句指定一个表达式，该表达式应用于 FROM 子句中指定的表所选的行。不满足表达式给定条件的行将被拒绝。结果集还可以通过 HAVING 和 LIMIT 子句进一步限制。不能在 WHERE 子句中引用列别名。

GROUP BY 和 ORDER BY 子句具有类似的语法。GROUP BY col_list 用于根据列表中指定的列对结果集的行进行分组。在 select_expr 中指定 COUNT() 或 MAX() 等汇总函数时使用此子句。ORDER BY col_list 指示应根据指定的列对结果集进行排序。在这两个子句中，列可以通过列名或别名，或通过位置

