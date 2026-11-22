

Oracle Database 11g 和 12c 不支持一些流行的正则表达式元序列。虽然 Oracle 未就其改进正则表达式的计划发表正式声明，但可以肯定的是，它将改进正则表达式。

## 字面量

正则表达式字面量值只是字符串字面量，如第 4 章所述。它们可以由一个或多个字符组成。正则表达式可以显式提供字符串的完整文本，也可以使用模式匹配序列。

## 正则表达式实现

PL/SQL 和 SQL 在 Oracle Database 10g 中开始支持这些文本搜索和比较操作。Oracle Database 12c 支持 IEEE 可移植操作系统接口（POSIX）标准草案 1003.2/D11.2，以及 Unicode 联盟的 Unicode 正则表达式指南。Oracle Database 11g 扩展了超出 POSIX 标准的多语言数据匹配功能。Oracle Database 11g 版本还添加了对常见 PERL 正则表达式扩展的支持，这些扩展未在 POSIX 标准中涵盖，也不与其冲突。

Oracle Database 11g 为在 Oracle Database 10g 中引入的 REGEXP_INSTR（正则表达式内字符串）和 REGEXP_SUBSTR（正则表达式子串）函数引入了限制性子表达式。Oracle Database 11g 还添加了 REGEXP_COUNT（正则表达式计数）函数。

Oracle Database 11g 和 12c 支持针对变长字符串的正则表达式，例如 CHAR、CLOB、NCHAR、NCLOB、NVARCHAR2 和 VARCHAR2 字符数据类型。它们不支持 LONG 数据类型，Oracle 建议您将其迁移到 CLOB 数据类型。毕竟，LONG 数据类型仅作为向后兼容的便利功能提供。

Oracle Database 12c 中有五个正则表达式函数：REGEXP_COUNT、REGEXP_INSTR、REGEXP_LIKE、REGEXP_REPLACE 和 REGEXP_SUBSTR。以下小节对它们进行了定义。与其在出现多次时总结正式参数定义，不如在每个函数描述中重复它们。例外是 match_type_flag 值，它仅在“REGEXP_COUNT 函数”小节中介绍一次。希望这一选择使本附录成为您更易于查阅的参考。

## REGEXP_COUNT 函数

REGEXP_COUNT 函数是 Oracle Database 11g 中的新增功能。它允许您统计特定模式在字符串中出现的次数。其原型为

```
REGEXP_COUNT (source_string, pattern [, start_position [, match_type_flag]])
```

source_string 可以是任何字符表达式，前提是数据类型为 CHAR、CLOB、NCHAR、NCLOB、NVARCHAR2 或 VARCHAR2。您可能还记得，如第 8 章所述，表达式可以是字符串字面量或满足数据类型要求的函数返回值。字符表达式也可以是列值或绑定变量。例如，您可以在数据库触发器中使用 :new.column_name 作为 source_string 值。有关数据库触发器的更多信息，请参见第 12 章。

pattern 值可以是任何有效的正则表达式，但长度必须小于或等于 512 个字符。Oracle Database 11g 和 12c 支持 POSIX 正则表达式。您必须在任何撇号前加上单引号，因为您将 pattern 值作为实际参数传递给函数调用。或者，您可以重置会话中的引号标识符。附录 A 中的“Oracle 中的反引号”侧边栏向您展示了如何将另一个反引号标识符替换为默认撇号。

start_position 值是一个整数表达式。默认值为 1。通过调用 REGEXP_INSTR 函数作为此实际参数的表达式来在字符串内部查找起始点，这并不罕见。

match_type 标志值是一个文本字面量表达式，通常是字符串字面量。该字符串可以包含 i 或 c，以及以下一个或多个字符：n、m 或 x。它们共同覆盖默认匹配行为。默认匹配行为如下：

- 它使用 NLS_SORT 参数，通常是区分大小写的匹配。当 NLS_SORT 参数为西欧字符集时，默认始终区分大小写。
- 它限制 .（点或句号），使其不匹配换行符。
- 它将字符串视为单行，这意味着插入符号（^）和美元符号（$）分别指字符串的开头和结尾。
- 它将空白字符与空白字符匹配。

表 E-4 列出了 match_type_flag 参数的覆盖标志。此表适用于所有五个正则表达式函数。

您可能会想知道，在 Oracle Database 11g 中添加 REGEXP_COUNT 函数为何如此重要。答案非常简单。如果您想单独处理结果出现的情况，而不是集体处理，那么对它们进行计数可以让您创建动态范围 FOR 循环。相反，它消除了您遍历字符串以计算模式匹配出现次数的需要。该函数通常更频繁地解决后者，而非前者。

| 匹配类型标志 | 说明 |
|---|---|
| i | 将搜索设置为不区分大小写的匹配，在必要时覆盖 NLS_SORT 参数。 |
| c | 将搜索设置为区分大小写的匹配，在必要时覆盖 NLS_SORT 参数。 |
| n | 启用 .（点或句号）以真正匹配任何字符，包括换行符。 |
| m | 启用搜索以识别字符串内的多行。这确保插入符号（^）和美元符号（$）像在脚本语言中一样正常工作。 |
| x | 将搜索设置为忽略空白字符。 |

表 E-4. 可能的匹配类型标志值

## 示例搜索字符串

以下是示例程序的示例搜索字符串：

“序言由 Galadriel 朗诵，展示了黑暗魔君 Sauron 锻造至尊魔戒，他可以利用它通过奴役力量之戒持有者来征服中土大陆的土地。力量之戒是强大的魔法戒指，赐予精灵、矮人和人类种族的个人。精灵与人类的最后联盟在末日火山脚下组建，以对抗 Sauron 及其军队，但 Sauron 本人出现并杀死了 Gondor 人类王国的国王 Elendil。就在之后，Isildur 拿起他父亲断裂的剑 Narsil，砍向 Sauron 的手。这一击砍断了 Sauron 的手指，将他与魔戒分离并击溃了他的军队。然而，由于 Sauron 的生命与魔戒相连，除非魔戒本身被销毁，否则他不会被彻底击败。Isildur 拿走了魔戒，却屈服于其诱惑，拒绝销毁它，但他后来被兽人伏击并杀死，魔戒也遗失在 Isildur 坠入的河流中。”

您可以从 McGraw-Hill Professional 网站下载 regexp_in_clob.sql 脚本来构建表并填充此字符串。

REGEXP_COUNT 和其他正则表达式函数的示例较小，其中一些依赖于“示例搜索字符串”侧边栏中的段落。为 REGEXP_COUNT 提供了三个示例，分别统计示例字符串中标题大小写（仅首字母大写）、小写和不区分大小写的“the”单词数量。

### 标题大小写计数

以下查询统计后跟空白字符的标题大小写“The”单词的数量。空白字符避免计算任何其他单词，例如示例故事中出现的 Theory、They 或 There。

```
SQL> SELECT REGEXP_COUNT(story_thread, 'The ') AS "Title Case"
  2  FROM sample_regexp;
```

它返回整数值 3。还存在一种可能性，即使用不同的字符串时，如果有一个词以标题大小写“The”结尾并后跟空格，则可能返回不正确的计数。逻辑告诉您，这种情况不太可能。您将在本节后面的不区分大小写搜索示例中了解如何解决这种可能性。

### 小写计数

下一个查询统计前后均有空白字符的小写“the”单词的数量。如前所述，空白字符避免计算任何以该模式开头的单词，例如 theory、they 或 there。“the”前面的空白字符排除了以该模式结尾的单词，例如 routhe（意为悲伤）。具有讽刺意味的是，当您忽略模式匹配可能性时，悲伤正是您可能在正则表达式中感受到的情绪。

```
SQL> SELECT REGEXP_COUNT(story_thread, 'the ', 1, 'c') AS "Lowercase"
  2  FROM sample_regexp;
```

