
该查询选择已故总统，按出生州分组，确定其去世时的近似年龄，计算平均年龄（按州），然后按平均年龄对结果进行排序。换句话说，该查询确定，对于已故总统，按出生州划分的平均去世年龄。

这又能证明什么呢？它只表明你能写出这个查询。这当然不能说明这个查询值得编写。数据库能做的并非所有事情都同样有意义。尽管如此，当人们发现自己能用数据库做什么时，有时会过度沉迷于编写查询。这或许可以解释为，为什么近年来电视转播的体育赛事中出现了越来越晦涩和离奇的统计数据。体育统计人员可以利用他们的数据库，算出你想了解关于一支球队的一切，也算出你永远不想了解的一切。你真的在乎哪个第三档四分卫保持着第三档进攻中最多拦截的纪录吗——前提是他的队伍领先超过 14 分，球在第 15 码线内，且比赛处于第二节最后两分钟？

## 1.4.9.10. 从多个表中检索信息

迄今为止我们编写的语句都从单个表中提取了数据。但 MySQL 能为你做更多工作。我之前提到过，关系型 DBMS 的强大之处在于其能够合并多个表中的信息，以回答单个表无法单独回答的问题。本节将介绍如何编写此类语句。

从多个表中选择信息的一种操作称为“连接”，因为你是通过将一个表中的信息与另一个表中的信息连接起来来生成结果。这是通过匹配表中的共同值来完成的。另一种多表操作是在一个 SELECT 中嵌套另一个 SELECT。嵌套的 SELECT 称为“子查询”。本节将介绍这两种操作。

让我们通过一个连接示例来学习。之前，在第 1.4.6.2 节“成绩保存项目的表格”中，介绍了一个用于检索特定日期的测验或考试分数的查询，但未作解释。现在是解释的时候了。该查询实际上涉及三向连接，因此我们将分两步逐步构建。在第一步中，我们构建一个查询来选择特定日期的分数，如下所示：

```
mysql> SELECT student_id, date, score, category
-> FROM grade_event INNER JOIN score
-> ON grade_event.event_id = score.event_id
-> WHERE date = '2008-09-23';
```

| student_id | date | score | category |
|---|---|---|---|
| 1 | 2008-09-23 | 15 | Q |
| 2 | 2008-09-23 | 12 | Q |
| 3 | 2008-09-23 | 11 | Q |
| 5 | 2008-09-23 | 13 | Q |
| 6 | 2008-09-23 | 18 | Q |
| ... | ... | ... | ... |

该查询的工作原理是查找具有给定日期（'2008-09-23'）的 grade_event 行，并使用该行中的事件 ID 来定位具有相同事件 ID 的分数。对于每个匹配的 grade_event 行和 score 行组合，它会显示学生 ID、分数、日期和事件类别。

该查询与我们之前编写的其他查询在两个重要方面有所不同：

- FROM 子句命名了多个表，因为我们正在从多个表中检索数据：

```
FROM grade_event INNER JOIN score
```

- ON 子句指定 grade_event 和 score 表基于匹配每个表中的 event_id 值进行连接：

```
ON grade_event.event_id = score.event_id
```

请注意，我们如何使用 tbl_name.col_name 语法将 event_id 列称为 grade_event.event_id 和 score.event_id，以便 MySQL 知道我们指的是哪个表。这是因为 event_id 在两个表中都出现，因此如果不使用表名进行限定，则使用它是不明确的。查询中的其他列（date、score 和 category）可以不带表限定符使用，因为它们只出现在其中一个表中，因此是明确的。

我通常更喜欢在连接中限定每个列，以更清楚（更显式）地说明每个列属于哪个表，今后我编写连接时也将这样做。完全限定形式的查询如下：

```
SELECT score.student_id, grade_event.date, score.score, grade_event.category
FROM grade_event INNER JOIN score
ON grade_event.event_id = score.event_id
WHERE grade_event.date = '2008-09-23';
```

第一阶段查询使用 grade_event 表将日期映射到事件 ID，并使用该 ID 在 score 表中查找匹配的分数。查询输出包含 student_id 值，但姓名会更有意义。通过使用 student 表，我们可以将学生 ID 映射到姓名，这是第二步。为了实现姓名显示，我们利用 score 和 student 表都有 student_id 列这一事实，从而使它们中的行可以关联。生成的查询如下：

```
mysql> SELECT
-> student.name, grade_event.date, score.score, grade_event.category
-> FROM grade_event INNER JOIN score INNER JOIN student
-> ON grade_event.event_id = score.event_id
-> AND score.student_id = student.student_id
-> WHERE grade_event.date = '2008-09-23';
+-------+------------+-------+----------+
| name  | date       | score | category |
+-------+------------+-------+----------+
| Meghan | 2008-09-23 | 15 | Q |
| Joseph | 2008-09-23 | 12 | Q |
| Kyle | 2008-09-23 | 11 | Q |
| Abby | 2008-09-23 | 13 | Q |
| Nathan | 2008-09-23 | 18 | Q |
| ... | | | |
```

此查询与前一个查询有几处不同：

- FROM 子句现在包含 student 表，因为该语句除了使用 grade_event 和 score 表外还使用了它。
- 之前 student_id 列是明确的，因此可以使用非限定形式（student_id）或限定形式（score.student_id）来引用它。现在它是不明确的，因为它同时存在于 score 和 student 表中。因此，必须将其限定为 score.student_id 或 student.student_id，以明确要使用哪个表。
- ON 子句有一个额外的术语，指定 score 表的行基于学生 ID 与 student 表的行匹配：ON ... score.student_id = student.student_id
- 该查询显示学生姓名而不是学生 ID。（如果需要，也可以同时显示两者。只需将 student.student_id 添加到输出列列表中即可。）

使用此查询，您可以输入任何日期，并获取该日期的分数，其中包含学生姓名和分数类别。您不需要知道任何关于学生 ID 或事件 ID 的信息。MySQL 会负责找出相关的 ID 值，并使用它们来匹配表行。

成绩保存项目涉及的另一项任务是汇总学生缺勤情况。缺勤记录在 absence 表中，按学生 ID 和日期记录。为了获取学生姓名（而不仅仅是 ID），我们需要根据 student_id 值将 absence 表与 student 表连接。以下查询列出学生 ID 号和姓名，以及缺勤次数：

```
mysql> SELECT student.student_id, student.name,
    -> COUNT(absence.date) AS absences
    -> FROM student INNER JOIN absence
    -> ON student.student_id = absence.student_id
    -> GROUP BY student.student_id;
```

| student_id | name | absences |
|---|---|---|
| 3 | Kyle | 1 |
| 5 | Abby | 1 |
| 10 | Peter | 2 |
| 17 | Will | 1 |
| 20 | Avery | 1 |

虽然 GROUP BY 列有限定符，但对于此查询来说，这并非严格必要。GROUP BY 指的是输出列，且只有一个名为 student_id 的列，因此 MySQL 知道你指的是哪一个。

如果我们只想知道哪些学生有缺勤，查询产生的输出就足够了。但如果我们想列出学校办公室，他们可能会说，“其他学生呢？我们希望每个办公室都有一个值。”这是一个略有不同的问题。这意味着我们想知道缺勤次数，即使对于没有缺勤的学生也是如此。由于问题不同，回答它的查询也不同。

为了回答这个问题，我们将使用 LEFT JOIN 而不是内连接。LEFT JOIN 告诉 MySQL，为连接中首先命名的表（即 LEFT JOIN 关键字左侧的表）中的每个选定行生成一行输出。通过首先命名 student 表，我们将获得每个学生的输出，即使那些在 absence 表中没有表示的学生也是如此。要编写此查询，请在 FROM 子句中命名的表之间使用 LEFT JOIN（而不是用逗号分隔它们），并使用一个 ON 子句来说明如何匹配两个表中的行。查询如下：

```
mysql> SELECT student.student_id, student.name,
-> COUNT(absence.date) AS absences
-> FROM student LEFT JOIN absence
-> ON student.student_id = absence.student_id
-> GROUP BY student.student_id;
```

| student_id | name | absences |
|---|---|---|
| 1 | Megan | 0 |
| 2 | Joseph | 0 |
| 3 | Kyle | 1 |
| 4 | Katie | 0 |
| 5 | Abby | 1 |
| 6 | Nathan | 0 |
| 7 | Liesl | 0 |
| ... | | |

之前，在第 1.4.9.9 节“生成汇总”中，我们运行了一个查询，该查询对 score 表中的数据生成了数值特征描述。该查询的输出列出了事件 ID，但未包含事件日期或类别，因为我们当时还不知道如何将 score 表与 grade_event 表连接起来，以将 ID 映射到日期和类别。现在我们知道了。以下查询与之前运行的查询类似，但显示日期和类别，而不仅仅是数字事件 ID：

```
mysql> SELECT
-> grade_event.date,grade_event.category,
-> MIN(score.score) AS minimum,
```
