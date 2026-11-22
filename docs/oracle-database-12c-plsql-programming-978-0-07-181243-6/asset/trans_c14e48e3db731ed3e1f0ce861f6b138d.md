

以下示例查找示例故事中专有名词 Sauron 第一次出现的起始和结束位置：

```sql
SQL> SELECT REGEXP_INSTR(story_thread,'sauron',1,1,0,'i') AS "Begin"
2   , REGEXP_INSTR(story_thread,'sauron',1,1,0,'i') - 1 AS "End"
3   FROM sample_regexp;
```

这将返回以下起始和结束值：

| 开始 | 结束 |
| --- | --- |
| 56 | 61 |

这已演示了如何在字符串中查找起始和结束点。这两个值共同使你能够从字符串中解析子字符串。随着模式搜索复杂度的增加，该函数变得更加有用。

## REGEXP_LIKE 函数

REGEXP_LIKE 函数允许你在字符串中查找正则表达式匹配项。你可以使用它来替代旧的 LIKE 比较运算符。

该函数的原型为

```
REGEXP_LIKE(source_string, pattern [, match_type_flag])
```

source_string 可以是任何字符表达式，前提是数据类型为 CHAR、CLOB、NCHAR、NCLOB、NVARCHAR2 或 VARCHAR2。你可能还记得第 8 章中提到，表达式可以是字符串字面量或满足数据类型要求的函数返回值。字符表达式也可以是列值或绑定变量。例如，你可以在数据库触发器中使用 :new.column_name 作为 source_string 值。有关数据库触发器的更多信息，请参见第 12 章。

pattern 值可以是任何有效的正则表达式，但长度必须小于或等于 512 个字符。Oracle Database 11g 及更高版本支持 POSIX 正则表达式。你必须在任何撇号前加上单引号，因为你将 pattern 值作为实际参数传递给函数调用。或者，你可以重置会话中的引用标识符。附录 A 中的“Oracle 中的反引号”侧边栏向你展示了如何用另一个反引用标识符替换默认撇号。

match_type_flag 值是文本字面量表达式，通常是字符串字面量。字符串可以包含 i 或 c，以及以下一个或多个：n、m 或 x。它们共同覆盖默认匹配行为。前一节“REGEXP_COUNT 函数”中的表 E-4 包含默认和覆盖的匹配行为。

除了本附录前一节“字符类”中说明范围和可移植字符类处理的默认示例外，以下示例在示例字符串中搜索以“a last alliance of elves and men”开头的行：

```sql
SQL> SELECT sample_regexp_id
2   FROM sample_regexp
3   WHERE REGEXP_LIKE(
4           story_thread
5           ,'?a last alliance of elves and men?','i');
```

此搜索的有效性在于，你可以将其应用于 CHAR、CLOB、NCHAR、NCLOB、NVARCHAR2 或 VARCHAR2 数据类型。搜索不区分大小写，并且实际返回行的主键值。你应该注意，它使用 ?（问号）字符使字符串前后的空白字符可选。

## REGEXP_REPLACE 函数

REGEXP_REPLACE 函数允许你查找并替换字符串内的子字符串。该函数的原型为

```
REGEXP_REPLACE ( source_string, pattern , replace_string [, start_position [, occurrence [, match_type_flag]]])
```

source_string 可以是任何字符表达式，前提是数据类型为 CHAR、CLOB、NCHAR、NCLOB、NVARCHAR2 或 VARCHAR2。你可能还记得第 8 章中提到，表达式可以是字符串字面量或满足数据类型要求的函数返回值。字符表达式也可以是列值或绑定变量。例如，你可以在数据库触发器中使用 :new.column_name 作为 source_string 值。有关数据库触发器的更多信息，请参见第 12 章。

pattern 值可以是任何有效的正则表达式，但长度必须小于或等于 512 个字符。Oracle Database 11g 和 12c 支持 POSIX 正则表达式。你必须在任何撇号前加上单引号，因为你将 pattern 值作为实际参数传递给函数调用。或者，你可以重置会话中的引用标识符。附录 A 中的“Oracle 中的反引号”侧边栏向你展示了如何用另一个反引用标识符替换默认撇号。

replace_string 可以是任何字符表达式，前提是数据类型为 CHAR、CLOB、NCHAR、NCLOB、NVARCHAR2 或 VARCHAR2。如果 replace_string 是 CLOB 或 NCLOB 数据类型，则 Oracle Database 12c 将字符串截断为 32KB。

start_position 值是整数表达式。默认值为 1。通过调用 REGEXP_INSTR 函数作为该实际参数的表达式来在字符串内查找起始点，这并不罕见。

occurrence 值是整数表达式。默认值为 1。如果你想要另一个出现项，则必须提供一个值。覆盖值通常具有过于复杂、无法在此预测的业务规则。

match_type_flag 值是文本字面量表达式，通常是字符串字面量。字符串可以包含 i 或 c，以及以下一个或多个：n、m 或 x。它们共同覆盖默认匹配行为。前一节“REGEXP_COUNT 函数”中的表 E-4 包含默认和覆盖的匹配行为。

以下示例将所有 Sauron 出现项替换为 Saruman，这可能会让一些忠实的托尔金粉丝感到不安。这并非对伟大虚构作品的亵渎。

```sql
SQL> DECLARE
2   lv_container  VARCHAR2(4000) ;
3   lv_begin      NUMBER := 1;
4   lv_end        NUMBER;
5   -- Define a cursor to recover correct story thread.
6   CURSOR c IS
7   SELECT story_thread
8   FROM   sample_regexp
9      WHERE REGEXP_LIKE(
10     story_thread,'a last alliance of elves and men','i');
11     BEGIN
12     OPEN c;
13     LOOP
14     FETCH c INTO lv_container;
15     EXIT WHEN c%NOTFOUND;
16     -- Count the number of instances of Sauron in the string.
17     lv_end := REGEXP_COUNT(lv_container,'Sauron',lv_begin,'i');
18
19     -- Replace all instances one at a time.
20     FOR i IN 1..lv_end LOOP
21     lv_container := REGEXP_REPLACE(
22     lv_container,'Sauron','Sauron',lv_begin,1,'i');
23     END LOOP;
24     dbms_output.put_line(lv_container);
25     END LOOP;
26     END;
27     /
```

它打印修改后的字符串：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1049_0.png)

"序言由加拉德瑞尔讲述，展示了黑暗魔君索伦锻造至尊魔戒，他可以利用它通过奴役力量之戒持有者来征服中土大陆的土地。力量之戒是赋予精灵、矮人和人类种族个体的强大魔法戒指。精灵与人类最后联盟在末日火山脚下组建起来，以对抗索伦及其军队，但索伦本人出现并杀死了刚铎人类王国国王艾兰迪尔。随后，伊西尔杜抓起他父亲的断剑纳西尔，砍向索伦的手。这一击砍断了索伦的手指，使他与魔戒分离并击溃了他的军队。然而，由于索伦的生命与魔戒相连，直到魔戒本身被销毁，他才未被彻底击败。伊西尔杜拿起魔戒并屈服于其诱惑，拒绝销毁它，但他后来被兽人伏击并杀死，魔戒在伊西尔杜坠入的河流中丢失。"

游标中对 REGEXP_LIKE 函数的调用在表中查找正确的行。第 17 行中对 REGEXP_COUNT 函数的调用计算 Sauron 在字符串中出现的次数。它通过从 lv_container 字符串的开头开始，查找其中所有字面量单词—Sauron 的实例来实现这一点。虽然在此示例中未执行，但子表达式和嵌套子表达式的组合将允许你检查替代项。

第 21 行和第 22 行中对 REGEXP_REPLACE 的调用通过每次循环读取整个字符串并替换第一个 Sauron 实例，来替换所有 Sauron 出现项。替换第一个出现项后，它将修改后的字符串返回到变量的新副本。然后循环执行相同操作，直到替换所有实例。

## REGEXP_SUBSTR 函数

REGEXP_SUBSTR 函数在 Oracle Database 11g 中得到增强，以启用使用限制性子表达式，并在 Oracle Database 12c 中保留相同的功能。REGEXP_SUBSTR 函数允许你在字符串中查找子字符串。

