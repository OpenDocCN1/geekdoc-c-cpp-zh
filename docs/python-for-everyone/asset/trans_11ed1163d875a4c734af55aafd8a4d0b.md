

| 方法 | 返回值 |
| :--- | :--- |
| s.split()<br>s.split(sep)<br>s.split(sep, maxsplit) | 从字符串 s 中返回单词列表。如果提供了字符串 sep，则将其用作分隔符；否则，使用任何空白字符。如果提供了 maxsplit，则只进行该数量的拆分，最多得到 maxsplit + 1 个单词。 |
| s.rsplit(sep, maxsplit) | 与 split 相同，只是拆分是从字符串末尾而不是开头开始进行的。 |
| s.splitlines() | 返回一个列表，包含使用换行符 \n 作为分隔符拆分的字符串的各个行。 |

| 语句 | 结果 | 注释 |
| :--- | :--- | :--- |
| string = "a,bc,d"<br>string.split(",") | "a" "bc" "d" | 字符串在每个逗号处拆分。 |
| string = "a b c"<br>string.split() | "a" "b" "c" | 字符串使用空格作为分隔符进行拆分。连续的空格被视为一个空格。 |
| string = "a b c"<br>string.split(" ") | "a" "b" "" "c" | 字符串使用空格作为分隔符进行拆分。使用显式参数时，连续的空格被视为单独的分隔符。 |
| string = "a:bc:d"<br>string.split(":", 2) | "a" "bc:d" | 字符串从前面开始拆分为 2 部分。拆分在第一个冒号处进行。 |
| string = "a:bc:d"<br>string.rsplit(":", 2) | "a:bc" "d" | 字符串从末尾开始拆分为 2 部分。拆分在最后一个冒号处进行。 |

## 7.2.3 读取字符

使用 read 方法读取一个或多个字符。

与读取整行不同，您可以使用 read 方法读取单个字符。read 方法接受一个指定要读取的字符数的参数。该方法返回包含字符的字符串。当提供参数 1 时，

```
char = inputFile.read(1)
```

read 方法返回由文件中下一个字符组成的字符串。或者，如果到达文件末尾，则返回空字符串 ""。以下循环一次处理一个字符地处理文件内容：

```
char = inputFile.read(1)
```

```
while char != "":
    Process character:
        char = inputFile.read(1)
```

请注意，read 方法在遇到时会读取并返回终止各行的换行符。

让我们编写一个简单的程序，统计上一节 lyrics.txt 文件中英文字母表中每个字母出现的次数。因为我们需要维护 26 个字母的计数，所以可以使用一个由整数值表示的 26 个计数器列表。

```
letterCounts = [0] * 26 # Create a list with 26 elements initialized to 0.
```

字母 "A" 的出现次数将保存在 letterCounts[0] 中，字母 "B" 的计数在 letterCounts[1] 中，依此类推，直到字母 "Z" 的 letterCounts[25]。

与使用大型 if/elif/else 语句不同，我们可以使用 ord 函数（参见专题 2.4）来返回每个字母的 Unicode 值。大写字母的代码按顺序排列，从字母 A 的 65 到字母 Z 的 90。通过减去字母 A 的代码，可以得到 0 到 25 之间的值，该值可用作字母计数列表的索引：

```
code = ord(char) - ord("A")
letterCounts[code] = letterCounts[code] + 1
```

请注意，所有小写字母在计数前必须转换为大写。解决此任务的程序如下所示。在自查 11 中，您需要扩展程序以打印结果。

```
letterCounts = [0] * 26
inputFile = open("lyrics.txt", "r")
char = inputFile.read(1)
while char != "":
    char = char.upper() # Convert the character to uppercase.
    if char >= "A" and char <= "Z": # Make sure the character is a letter.
        code = ord(char) - ord("A")
        letterCounts[code] = letterCounts[code] + 1
inputFile.close()
```

## 7.2.4 读取记录

文本文件可以包含 **数据记录** 集合，其中每个记录由多个字段组成。例如，包含学生数据的文件可能由包含身份证号码、全名、地址和班级年份的记录组成。包含银行账户交易的文件可能包含由交易日期、描述和金额组成的记录。

处理包含数据记录的文本文件时，通常必须先读取整个记录才能对其进行处理：

- **文件中的每个记录**
- **读取整个记录。**
- **处理记录。**

但是，记录的组织或格式可能有所不同，有些格式比其他格式更易于读取。考虑来自 [CIA Fact Book 网站](https://www.cia.gov/library/publications/the-world-fact-book/index.html) 的人口数据文件的简单示例。每个记录包含两个字段：国家名称及其人口。此类数据的典型格式是将每个字段存储在文件的单独行上，单个记录的所有字段位于连续行上：

```
China
1310044605
India
1147995898
United States
303824646
...
```

以这种格式读取数据相当容易。因为每个记录包含两个字段，所以我们为每个记录从文件中读取两行。这需要使用 readline 方法和一个检查文件结束（哨兵值）的 while 循环：

```
line = infile.readline() # Read the first field of the first record.
while line != "": # Check for end of file.
    countryName = line.rstrip() # Remove the \n character.
    line = infile.readline() # Read the second field.
    population = int(line) # Convert to an integer. The \n character is ignored.
    Process data record
    line = infile.readline() # Read the first field of the next record.
```

第一个记录的第一个字段必须作为“预读”获取，以防文件不包含任何记录。一旦进入循环，记录的其余字段将从文件中读取。字符串字段末尾的换行符会被删除，包含数值字段的字符串会转换为其适当的类型（这里为 int）。在循环体结束时，下一个记录的第一个字段作为“修改读”获取。

另一种常见格式将每个数据记录存储在单行上。如果记录的字段由特定分隔符分隔，

```
China:1310044605
India:1147995898
United States:303824646
...
```

您可以通过使用 split 方法拆分行来提取字段，如第 7.2.2 节所述。

```
for line in infile :
    fields = line.split(":")
    countryName = fields[0]
    population = int(fields[1])
    Process the record.
```

但是，如果字段不是由分隔符分隔的怎么办？

```
China 1310044605
India 1147995898
United States 303824646
...
```

由于某些国家名称包含多个单词，我们不能简单地使用空格作为分隔符，因为多词名称会被错误拆分。读取此格式记录的一种方法是读取行，然后在 readline 返回的字符串中搜索第一个数字：

```
i = 0
char = line[0]
while not line[i].isdigit():
    i = i + 1
```

然后可以使用切片运算符（参见专题 6.2）将国家名称和人口提取为子字符串：

```
countryName = line[0 : i - 1]
population = int(line[i : ])
```

![](img/750b92790cdabe8df976962ba8bc905d_376_0.png)

或者，您可以使用从字符串右端开始拆分的 rsplit 字符串方法。例如，如果 line 包含字符串

> "美国 303824646"

语句

```
fields = line.rsplit(" ", 1)
```

将字符串在从末尾开始遇到的第一个空格处拆分为两部分。

![](img/750b92790cdabe8df976962ba8bc905d_376_1.png)

请注意，rsplit 方法生成的子字符串按其在字符串中出现的顺序存储在列表中。

| 操作 | 说明 |
|---|---|
| f = open(filename, mode) | 打开由字符串 filename 指定的文件。mode 参数指示文件是以读取 ("r") 还是写入 ("w") 模式打开。返回一个文件对象。 |
| f.close() | 关闭先前打开的文件。关闭后，在重新打开之前无法使用该文件。 |
| string = f.readline() | 从输入文件读取下一行文本并将其作为字符串返回。当到达文件末尾时，返回空字符串 ""。 |
| string = f.read(num)<br>string = f.read() | 从输入文件读取接下来的 num 个字符并将其作为字符串返回。当文件中的所有字符都已读取时，返回空字符串。如果未提供参数，则读取文件的全部内容并将其作为单个字符串返回。 |
| f.write(string) | 将字符串写入以写入模式打开的文件。 |

