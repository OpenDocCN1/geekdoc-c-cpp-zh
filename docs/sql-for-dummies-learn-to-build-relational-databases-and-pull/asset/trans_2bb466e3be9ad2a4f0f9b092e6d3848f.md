

其中：

<regex replacement string> 是一个字符串，其值适合用作 [XQuery F&O] 函数 fn:replace 的 $replacement 参数。默认值为零长度字符串。

<regex transliteration occurrence> 要么是关键字 ALL，要么是标度为 0 的精确数值，指示所需的匹配出现次数（默认值为 ALL）。

以下是不带替换字符串的一些示例：

```
TRANSLATE_REGEX ('i' IN 'Bill did sit.' ) = 'Bill did st.'
TRANSLATE_REGEX ('i' IN 'Bill did sit.' OCCURRENCE ALL) = 'Bill did st.'
TRANSLATE_REGEX ('i' IN 'Bill did sit.' FROM 5) = 'Bill dd st.'
TRANSLATE_REGEX ('i' IN 'Bill did sit.' Occurrence 5) = 'Bill dd st.'
```

以下是带替换字符串的一些示例：

```
TRANSLATE_REGEX ('i' IN 'Bill did sit.' WITH 'a') = 'Ball dad sat.'
TRANSLATE_REGEX ('i' IN 'Bill did sit.' WITH 'a' OCCURRENCE ALL) = 'Ball dad sat.'
TRANSLATE_REGEX ('i' IN 'Bill did sit.' WITH 'a' OCCURRENCE 2) = 'Bill dad sit.'
TRANSLATE_REGEX ('i' IN 'Bill did sit.' WITH 'a' FROM 5) = 'Bill dad sat.'
```

## OVERLAY

OVERLAY 用替换字符串替换字符串中的给定子串（子串由给定的数值起始位置和给定长度指定）。当子串的指定长度为零时，原字符串中不会删除任何内容，但替换字符串将从指定的起始位置插入到原字符串中。

## UPPER

UPPER 值函数将字符串转换为全大写字符，如下表所示的示例。

| 此语句 | 返回值 |
|---|---|
| UPPER ('e. e. cummings') | 'E. E. CUMMINGS' |
| UPPER ('Isaac Newton, Ph.D.') | 'ISAAC NEWTON, PH.D.' |

UPPER 函数不影响已经是全大写字符的字符串。

## LOWER

LOWER 值函数将字符串转换为全小写字符，如下表中的示例。

| 此语句 | 返回值 |
|---|---|
| `LOWER ( 'TAXES' )` | `'taxes'` |
| `LOWER ( 'E. E. Cummings' )` | `'e. e. cummings'` |

LOWER 函数不影响已经是全小写字符的字符串。

## TRIM

使用 TRIM 函数可从字符串中删除前导或尾随空格（或其他字符）。以下示例展示了如何使用 TRIM。

| 此语句 | 返回值 |
|---|---|
| `TRIM ( LEADING ' ' FROM ' treat ' )` | `'treat'` |
| `TRIM ( TRAILING ' ' FROM ' treat ' )` | `'treat'` |
| `TRIM ( BOTH ' ' FROM ' treat ' )` | `'treat'` |
| `TRIM ( BOTH 't' from 'treat')` | `'rea'` |

默认修剪字符是空格，因此以下语法也是合法的：

```
TRIM ( BOTH FROM ' treat ' )
```

此语法与表格中第三个示例的结果相同 — 'treat'。

## TRANSLATE and CONVERT

TRANSLATE 和 CONVERT 函数接受一个字符集中的源字符串，并将原始字符串转换为另一个字符集中的字符串。示例可能是英语到汉字或希伯来语到法语。指定这些转换的转换函数是特定于实现的。有关详细信息，请查阅您实现的文档。

> 如果将一种语言翻译成另一种语言像调用 SQL TRANSLATE 函数一样容易，那将很棒。不幸的是，事情并非如此。TRANSLATE 所做的只是将第一个字符集中的字符翻译为第二个字符集中的对应字符。例如，该函数可以将 'Ελλάς' 翻译为 'Ellas'。但它无法将 'Ελλάς' 翻译为 'Greece'。

## Numeric value functions

数值函数可以接受多种数据类型作为输入，但输出始终是数值。SQL 有 15 种数值函数：

- 位置表达式 (POSITION)
- 正则出现函数 (OCCURRENCES_REGEX)
- 正则位置表达式 (POSITION_REGEX)
- 提取表达式 (EXTRACT)
- 长度表达式 (CHAR_LENGTH, CHARACTER_LENGTH, OCTET_LENGTH)
- 基数表达式 (CARDINALITY)
- 绝对值表达式 (ABS)
- 取模表达式 (MOD)
- 自然对数 (LN)
- 指数函数 (EXP)
- 幂函数 (POWER)
- 平方根 (SQRT)
- 向下取整函数 (FLOOR)
- 向上取整函数 (CEIL, CEILING)
- 宽度桶函数 (WIDTH_BUCKET)

## POSITION

POSITION 在指定的源字符串中搜索指定的目标字符串，并返回目标字符串开始的字符位置。对于字符字符串，语法如下：

```
POSITION (target IN source [USING char length units])
```

您可以选择指定除 CHARACTER 以外的字符长度单位，但这种情况很少。如果使用 Unicode 字符，根据类型不同，一个字符可能为 8、16 或 32 位长。在字符长度为 16 或 32 位的情况下，可以使用 USING OCTETS 显式指定 8 位。

对于二进制字符串，语法如下：

```
POSITION (target IN source)
```

如果目标的值等于源字符串中相同长度的连续八位字节子串，则结果为第一个此类子串开始之前的八位字节数加一。

下表显示了几个示例。

| 此语句 | 返回值 |
|---|---|
| POSITION ( 'B' IN 'Bread, whole wheat' ) | 1 |
| POSITION ( 'Bre' IN 'Bread, whole wheat' ) | 1 |
| POSITION ( 'wh' IN 'Bread, whole wheat' ) | 8 |
| POSITION ( 'whi' IN 'Bread, whole wheat' ) | 0 |
| POSITION ( '' IN 'Bread, whole wheat' ) | 1 |
| POSITION ( '01001001' IN '0011000100100100100100110' ) | 2 |

对于字符字符串和二进制字符串，如果函数未找到目标字符串，POSITION 函数返回零值。对于两种字符串类型，如果目标字符串长度为零（如最后一个字符示例所示），POSITION 函数始终返回值 1。如果函数中的任何操作数具有 null 值，则结果为 null 值。

## OCCURRENCES_REGEX

OCCURRENCES_REGEX 是一个数值函数，返回字符串中正则表达式的匹配次数。语法如下：

```
OCCURRENCES_REGEX ( <left paren>
<XQuery pattern> [ FLAG <XQuery option flag> ]
IN <regex subject string>
[ FROM <start position> ]
[ USING <char length units> ] <right paren>
```

以下是一些示例：

```
OCCURRENCES_REGEX ( 'i' IN 'Bill did sit.' ) = 3
OCCURRENCES_REGEX ( 'i' IN 'Bill did sit.' FROM 5 ) = 2
OCCURRENCES_REGEX ( 'I' IN 'Bill did sit.' ) = 0
```

## POSITION_REGEX

POSITION_REGEX 是一个数值函数，返回字符串中正则表达式匹配的起始位置，或匹配结束位置加一。语法如下：

```
POSITION_REGEX ( <left paren> [ <regex position start or after> ]
<XQuery pattern> [ FLAG <XQuery option flag> ]
IN <regex subject string>
[ FROM <start position> ]
[ USING <char length units> ]
[ { OCCURRENCE <regex occurrence> }
| GROUP <regex capture group> ]<right paren>
<regex position start or after> := START | AFTER
```

也许一些示例能让此更清晰：

```
POSITION_REGEX ( 'i' IN 'Bill did sit.' ) = 2
POSITION_REGEX ( START 'i' IN 'Bill did sit.' ) = 2
POSITION_REGEX ( AFTER 'i' IN 'Bill did sit.' ) = 3
POSITION_REGEX ( 'i' IN 'Bill did sit.' FROM 5 ) = 7
POSITION_REGEX ( 'i' IN 'Bill did sit.' OCCURRENCE 2 ) = 7
POSITION_REGEX ( 't' IN 'Bill did sit.' ) = 0
```

## EXTRACT

EXTRACT 函数从日期时间或间隔中提取单个字段。例如，以下语句返回 08：

```
EXTRACT ( MONTH FROM DATE '2013-08-20' )
```

## CHARACTER_LENGTH

CHARACTER_LENGTH 函数返回字符串中的字符数。例如，以下语句返回 16：

```
CHARACTER_LENGTH ( 'Opossum, roasted' )
```

![](img/53aa434bb0522d8a751315156b105fa3_207_0.png)

如前所述（关于 SUBSTRING 函数，见本章前面的“SUBSTRING”部分），如果该函数的参数是 'Opossum, roasted' 这样的字面量，则此函数并不特别有用。我可以像写 CHARACTER_LENGTH ( 'Opossum, roasted' ) 一样轻松地写 16。事实上，写 16 更容易。如果该函数的参数是表达式而非字面量，则此函数更有用。

## OCTET_LENGTH

在音乐中，由八名歌手组成的声乐合奏团称为八重唱。通常，合奏团代表的声部为第一和第二女高音、第一和第二女低音、第一和第二男高音、第一和第二男低音。在计算机术语中，八个数据位的集合称为字节。单词 byte 巧妙之处在于，该术语明显与 bit 相关，但暗示比位更大的东西。这是一个妙趣横生的文字游戏——但（不幸的是）单词 byte 本身并未传达“八”的概念。通过借用音乐术语，对八位集合的更贴切描述成为可能。

