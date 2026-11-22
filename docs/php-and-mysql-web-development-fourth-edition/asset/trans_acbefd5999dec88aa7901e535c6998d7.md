

## CONCAT(str1, str2, ...)

返回一个由所有参数连接而成的字符串，如果任何参数为 NULL，则返回 NULL。如果任何参数是二进制字符串，则结果为二进制字符串；如果每个参数都是非二进制字符串，则结果为非二进制字符串。任何数值参数都会被转换为二进制字符串，除非将其转换为非二进制字符串。CONCAT() 可以只带一个参数调用。

```
CONCAT('abc', 'def') -> 'abcdef'
CONCAT('abc') -> 'abc'
CONCAT('abc',NULL) -> NULL
CONCAT('Hello',', ','goodbye') -> 'Hello, goodbye'
```

连接字符串的另一种方式是通过代理；将它们相邻指定。

```
'three' 'blind' 'mice' -> 'threeblindmice'
'abc' 'def' = 'abcdef' -> 1
```

## CONCAT_WS(delim, str1, str2, ...)

与 CONCAT() 类似，但返回由其第二个及后续参数连接而成的字符串，并使用 delim 字符串作为字符串之间的分隔符。如果 delim 为 NULL，则返回 NULL，但会忽略要连接的字符串列表中的任何 NULL 值。

```
CONCAT_WS(',', '1','a','b','','c','d') -> '1,a,b,,c,d'
CONCAT_WS('**','*','lemon','*','lime','*','grape','') -> 'lemon**lime**grape'
```

## CONV(n, from_base, to_base)

给定一个以 from_base 为基数表示的数字 n，返回 n 在 to_base 基数下的字符串表示。如果任何参数为 NULL，则结果为 NULL。from_base 和 to_base 应为 2 到 36 之间的整数。n 被视为 BIGINT 值（64 位整数），但可以指定为字符串，因为高于 10 的基数中的数字可能包含非数字字符。（这也是 CONV() 返回字符串的原因；对于 11 到 36 的基数，结果可能包含 'a' 到 'z' 的字符。）如果 n 不是 from_base 基数下的合法数字，则结果为 0。（例如，如果 from_base 是 16 且 n 是 'abcdefg'，则结果为 0，因为 'g' 不是合法的十六进制数字。）

n 中的非十进制字符可以使用大写或小写指定。结果中的非十进制字符将为大写。

将指定为十六进制数的 14 转换为二进制：

```
CONV('e',16,2) -> '1110'
```

将指定为二进制的 255 转换为八进制：

```
CONV('11111111',2,8) -> '377'
CONV('11111111',2,8) -> '377'
```

默认情况下，n 被视为无符号数。如果将 to_base 指定为负数，则 n 被视为有符号数。

```
CONV(-10,10,16) → 'FFFFFFF...'
CONV(-10,10,-16) → '-A'
```

## EXPORT_SET(bits, on, off[, delim[, bit_count]])

返回一个由字符串 on 和 off 组成、并由分隔符字符串 delim 分隔的字符串。默认分隔符为逗号。on 用于表示值 n 中设置的每个位，off 用于表示未设置的每个位。结果中最左边的位对应 n 中的低位位。bit_count 指示要检查的 n 中的最大位数。默认 bit_count 值为 64，这也是其最大值。如果任何参数为 NULL，则返回 NULL。

```
EXPORT_SET(7,'Y','N',',',4) → 'Y,N,N,N'
EXPORT_SET('10','1','0',',',5) → '01010'
EXPORT_SET(97,'Y','N','',8) → 'Y,N,N,N,N,Y,Y,N'
```

## FIND_IN_SET(str, str_list)

str_list 是一个由逗号分隔的子字符串组成的字符串（即类似于 SET 值）。FIND_IN_SET() 返回 str 在 str_list 中的索引。如果 str 不在 str_list 中，则返回 0；如果任何参数为 NULL，则返回 NULL。第一个子字符串的索引为 1。

```
FIND_IN_SET('b','a,b,c,d') → 2
FIND_IN_SET('dog','moose,cow,pig') → 0
```

## FORMAT(x, d)

使用类似 ',nn,nnn.nn' 的格式将数字 x 格式化为 d 位小数，并将结果作为字符串返回。如果 d 为 0，则结果没有小数点或小数部分。

```
FORMAT(12334.5678,3) → '12,334.568'
FORMAT(19999999.99,2) → '19,999,999.99'
FORMAT(9999999.99,0) → '1,000,000'
```

请注意最后一个示例中展示的舍入行为。

## HEX(n)
## HEX(str)

带有数值参数 n 时，HEX() 以字符串形式返回参数的十六进制数字表示。以下两个表达式等价：

```
HEX(65) → '41'
CONV(65,10,16) → '41'
```

有关更多信息，请参阅 CONV() 的说明。

HEX() 也可以接受字符串参数；在这种情况下，它返回一个字符串，由参数中的每个字符表示为两个十六进制数字组成。这种形式的 HEX() 是 UNHEX() 的逆运算。

```
HEX('255') -> '323535'
HEX('abc') -> '616263'
UNHEX(HEX('abc')) -> 'abc'
```

## INSERT(str, pos, len, ins_str)

返回字符串 str，其中从位置 pos 开始且长度为 len 个字符的子字符串被字符串 ins_str 替换。如果 pos 超出范围，则返回原始字符串；如果任何参数为 NULL，则返回 NULL。

```
INSERT('Nighttime', 6, 4, 'Fall!') -> 'nightfall'
INSERT('sunshine', 1, 3, 'rain or ') -> 'rain or sunshine'
INSERT('sunshine', 0, 3, 'rain or ') -> 'sunshine'
```

## INSTR(str, substr)

INSTR() 类似于 LOCATE() 的两参数形式，但参数顺序相反。以下两个表达式等价：

```
INSTR(str, substr)
LOCATE(substr, str)
```

## LCASE(str)

此函数是 LOWER() 的同义词。

## LEFT(str, len)

返回字符串 str 中最左侧的 len 个字符，如果字符不够多，则返回整个字符串。如果任何参数为 NULL，则返回 NULL。如果 len 为 NULL 或小于 1，则返回空字符串。

```
LEFT('my left foot', 2) -> 'my'
LEFT(NULL, 10) -> NULL
LEFT('abc', NULL) -> NULL
LEFT('abc', 0) -> ''
```

## LENGTH(str)

以字节为单位返回字符串 str 的长度。（多字节字符每个计为长度大于 1。）要按字符数测量长度，请使用 CHAR_LENGTH()。

```
LENGTH('abc') -> 3
LENGTH(CONVERT('abc' USING ucs2)) -> 6
LENGTH('') -> 0
LENGTH(NULL) -> NULL
```

## LOCATE(substr, str)
LOCATE(substr, str, pos)

LOCATE() 的两参数形式返回字符串 substr 在字符串 str 中首次出现的位置，如果 substr 未在 str 中出现，则返回 0。如果任何参数为 NULL，则返回 NULL。如果给出了位置 pos，LOCATE() 将从该位置开始查找 substr。如果任何操作数是二进制字符串，LOCATE() 将字符串作为二进制字符串进行比较；如果操作数是非二进制字符串，则使用操作数的排序规则进行比较。

```
LOCATE('b', 'abc') -> 2
LOCATE('b', 'abc') -> 2
LOCATE(BINARY 'b', 'abc') -> 0
LOCATE('b' COLLATE latin1_general_ci, 'ABC') -> 2
LOCATE('b' COLLATE latin1_general_cs, 'ABC') -> 0
```

## LOWER(str)

返回将所有字符转换为小写后的字符串 str，如果 str 为 NULL，则返回 NULL。

```
LOWER('New York, NY') -> 'new york, ny'
LOWER(NULL) -> NULL
```

大小写转换基于参数字符集的排序规则。如果参数是二进制字符串，则没有字符集或排序规则，且 LOWER() 将原样返回参数。

```
LOWER(BINARY 'New York, NY') -> 'New York, NY'
LOWER(0x414243) -> 'ABC'
```

为处理此问题，请将参数转换或强制转换为具有适当排序规则的非二进制字符串。

```
LOWER(CONVERT(BINARY 'New York, NY' USING latin1)) -> 'new york, ny'
LOWER(_latin1 0x414243) -> 'abc'
```

## LPAD(str, len, pad_str)

返回一个字符串，由字符串 str 的值组成，并用字符串 pad_str 在左侧填充到长度为 len 个字符。如果任何参数为 NULL，则返回 NULL。

```
LPAD('abc', 10, 'def') -> 'defdefdefabc'
LPAD('abc', 10, '.') -> '.........abc'
```

如果 str 的长度大于 len，LPAD() 会将结果缩短为 len 个字符。

```
LPAD('abc', 2, '.') -> 'ab'
```

## LTRIM(str)

返回删除最左侧（前导）空格后的字符串 str，如果 str 为 NULL，则返回 NULL。

```
LTRIM(' abc ') -> 'abc '
```

## MAKE_SET(n, bit0_str, bit1_str, ...)

根据整数 n 的值和字符串 bit0_str、bit1_str 等构造一个 SET 值（由逗号分隔的子字符串组成的字符串）。对于 n 值中设置的每个位，相应的字符串将包含在结果中。（如果位 0 被设置，则结果包括 bit0_str；以此类推。）如果 n 为 0，则结果为空字符串。如果 n 为 NULL，则结果为 NULL。如果列表中的任何字符串为 NULL，则将其忽略。

```
MAKE_SET(1,'a','b','c','d','e') -> 'a'
MAKE_SET(2 | 4,'a','b','c','d','e') -> 'a,b,c'
MAKE_SET(2 | 16,'a','b','c','d','e') -> 'b,e'
MAKE_SET(-1,'a','b','c','d','e') -> 'a,b,c,d,e'
```

## MATCH(col_list) AGAINST(str [search_modifier])
MATCH(col_list) AGAINST(str IN BOOLEAN MODE)
MATCH(col_list) AGAINST(str WITH QUERY EXPANSION)

MATCH 使用 FULLTEXT 索引执行搜索操作。MATCH 列由一个或多个用逗号分隔的列名组成。这些必须是你要搜索的表上 FULLTEXT 索引所包含的列。AGAINST() 的 str 参数指示要在给定列中搜索的单词或单词。单词是由字母、数字、撇号和下划线组成的字符序列。MATCH 的括号是可选的，但 AGAINST 的括号不是。

默认情况下，搜索以自然语言模式执行。显式 search_modifier 参数可以具有以下值之一：

- IN NATURAL LANGUAGE MODE
- IN BOOLEAN MODE
- WITH QUERY EXPANSION
- IN NATURAL LANGUAGE MODE WITH QUERY EXPANSION

包含自然语言模式的模式是在 MySQL 5.1.7 中引入的。

对于自然语言搜索，MATCH() 为每一行生成相关性排名。排名是非负浮点数，排名为零表示未找到搜索词。正值表示至少找到了一个搜索词。出现在表中一半以上行中的单词被认为相关性为零，因为它们太常见了。此外，MySQL 有一个内部停用词列表，这些词永远不被视为相关（例如，“the”和“but”）。

