

## 对日期和时间执行操作的方法

| Method | Description |
| :--- | :--- |
| AddDays(days) | 将指定的天数添加到 DateTime 值并返回另一个 DateTime 值。 |
| AddMonths(months) | 将指定的月数添加到 DateTime 值并返回另一个 DateTime 值。 |
| AddYears(years) | 将指定的年数添加到 DateTime 值并返回另一个 DateTime 值。 |
| AddHours(hours) | 将指定的小时数添加到 DateTime 值并返回另一个 DateTime 值。 |
| AddMinutes(minutes) | 将指定的分钟数添加到 DateTime 值并返回另一个 DateTime 值。 |
| AddSeconds(seconds) | 将指定的秒数添加到 DateTime 值并返回另一个 DateTime 值。 |
| Add(timespan) | 将指定的 TimeSpan 值添加到 DateTime 值并返回另一个 DateTime 值。 |
| Subtract(datetime) | 从 DateTime 值中减去指定的 DateTime 值并返回一个 TimeSpan 值。 |

## 执行日期和时间操作的语句

```
DateTime dateTime =
    DateTime.Parse("3/1/2013 13:28"); // 3/1/2013 1:28:00 PM
DateTime dueDate = dateTime.AddMonths(2); // 5/1/2013 1:28:00 PM
dueDate = dateTime.AddDays(60); // 4/30/2013 1:28:00 PM
DateTime runTime = dateTime.AddMinutes(30); // 3/1/2013 1:58:00 PM
runTime = dateTime.AddHours(12); // 3/2/2013 1:28:00 AM
```

## 结果为 TimeSpan 值的代码

```
DateTime currentDate = DateTime.Today; // 1/30/2013
dueDate = DateTime.Parse("2/15/2013"); // 2/15/2013
TimeSpan timeTillDue = dueDate.Subtract(currentDate); // 16:00:00
int daysTillDue = timeTillDue.Days; // 16
```

## 使用 – 运算符减去两个日期的语句

```
TimeSpan timeTillDue = dueDate - currentDate; // 16:00:00
```

## 对 DateTime 值使用 > 运算符的 if 语句

```
bool pastDue = false;
if (currentDate > dueDate)
    pastDue = true;
```

### 描述

- TimeSpan 值表示以刻度存储的一段时间。可以使用 TimeSpan 值的 Days、Hours、Minutes 和 Seconds 属性来获取该值的各个部分。
- 除了 DateTime 方法外，还可以使用 +、-、==、!=、>、>=、< 和 <= 运算符来处理 DateTime 值。

## 如何处理字符串

许多类型的程序都需要处理字符串中的字符。例如，如果用户将地址的城市、州和邮政编码作为单个条目输入，您的程序可能需要将该单个字符串拆分（或解析）为城市、州和邮政编码变量。或者，如果用户输入的电话号码包含括号和连字符，您可能需要删除这些字符，以便将号码存储为 10 位整数。

创建字符串时，实际上是从 String 类创建 String 对象。然后，可以使用 String 类的属性和方法来处理 String 对象。另一种替代方案是，从 StringBuilder 类创建 StringBuilder 对象，以便使用该类的属性和方法来处理字符串。在后续主题中，您将学习这两种处理字符串的方法。

### String 类的属性和方法

图 9-5 汇总了在处理 String 对象时可以使用的 String 类的一些属性和方法。使用这些属性和方法时，通常需要使用索引来引用字符串中的特定字符。为此，请使用 0 引用第一个字符，使用 1 引用第二个字符，依此类推。引用字符串中的字符时，请在方括号内对字符串字符进行索引编码。这是引用数组元素时使用的相同技术。事实上，有时将字符串视为字符数组很有帮助。

特别适用于解析字符串的一种方法是 Split。该方法返回一个数组，其中每个元素包含原始字符串的一个子字符串。为此方法指定的参数标识用于分隔每个子字符串的字符。您将在图 9-7 中看到此方法的示例。

### String 类的常用属性和方法

| 索引器 | 描述 |
|---|---|
| [index] | 获取指定位置的字符。 |

| 属性 | 描述 |
|---|---|
| Length | 获取字符串中的字符数。 |

| 方法 | 描述 |
|---|---|
| StartsWith(string) | 返回一个布尔值，指示字符串是否以指定的字符串开头。 |
| EndsWith(string) | 返回一个布尔值，指示字符串是否以指定的字符串结尾。 |
| IndexOf(string[, startIndex]) | 返回一个整数，表示从指定位置开始的指定字符串的第一次出现的位置。如果未指定起始位置，搜索将从字符串开头开始。如果未找到字符串，则返回 -1。 |
| LastIndexOf(string[, startIndex]) | 返回一个整数，表示从指定位置开始的指定字符串的最后一次出现的位置。如果未指定起始位置，搜索将从字符串末尾开始。如果未找到字符串，则返回 -1。 |
| Insert(startIndex, string) | 返回一个字符串，其中指定的字符串从指定位置开始插入。 |
| PadLeft(totalWidth) | 返回一个右对齐且左侧用空格填充的字符串，使其达到指定宽度。 |
| PadRight(totalWidth) | 返回一个左对齐且右侧用空格填充的字符串，使其达到指定宽度。 |
| Remove(startIndex, count) | 返回一个字符串，其中从指定位置开始移除了指定数量的字符。 |
| Replace(oldString, newString) | 返回一个字符串，其中所有旧字符串的出现都被新字符串替换。 |
| Substring(startIndex[, length]) | 返回一个字符串，该字符串从指定位置开始并具有指定长度。如果未指定长度，则返回到字符串末尾的所有字符。 |
| ToLower() | 返回小写字符串。 |
| ToUpper() | 返回大写字符串。 |
| Trim() | 返回移除了前导和尾随空格的字符串。 |
| Split(splitCharacters) | 返回一个字符串数组，其中每个元素都是由指定字符或字符分隔的子字符串。 |

### 描述

- 可以使用索引来访问字符串中的每个字符，其中 0 是第一个字符的索引，1 是第二个字符的索引，依此类推。

### 处理字符串的代码示例

图 9-6 展示了如何使用上一图中汇总的大多数属性和方法。第一个示例展示了如何使用索引从字符串返回一个字符。然后，第二个示例展示了如何在 for 循环中使用索引和 Length 属性，在字符串的每个字符之间插入一个空格字符。第三个示例执行与第二个示例相同的操作，但使用 foreach 循环而不是 for 循环。

第四个示例展示了如何使用 StartsWith 和 EndsWith 方法。在此处，第一个语句检查第一个示例中创建的名为 chars 的字符串是否以字符串“abc”开头，第二个语句检查此字符串是否以“abc”结尾。如您所见，第一个语句的结果为 true，第二个语句的结果为 false。

第五个示例展示了如何使用 IndexOf 和 LastIndexOf 方法。在此处，第一个语句设置字符串的值。然后，第二个和第三个语句使用 IndexOf 方法检索字符串中第一个空格的索引。第四个语句使用相同的方法返回字符字符串的索引。由于这些字符不存在于字符串中，因此该方法返回 -1。最后一个语句使用 LastIndexOf 方法返回字符串中最后一个空格的索引。

第六个示例展示了如何使用 Remove、Insert 和 Replace 方法处理第五个示例中的字符串。在此处，第一个语句移除字符串的前五个字符。在此语句中，第一个参数指定起始索引，第二个参数指定要移除的字符数。在此例中，要移除的字符数是通过将 1 加到第一个空格的索引（即 4）来计算的。然后，第二个语句使用 Insert 方法在字符串末尾插入“，Inc.”。在此处，第一个参数使用 Length 方法将起始索引设置为字符串末尾，第二个参数指定要插入的字符串。最后，第三个语句使用 Replace 方法将所有“and”替换为“And”。

第七个示例展示了如何使用 Substring、ToUpper 和 ToLower 方法，确保字符串为小写且首字母大写。在此处，第二个语句返回包含字符串中第一个字符的子字符串。为此，第一个参数指定起始索引为 0，第二个参数指定长度为 1。然后，要将返回的子字符串转换为大写，该语句调用 ToUpper 方法。第三个语句类似，但它使用 ToLower 方法返回字符串中的其余字符并将其转换为小写。最后一个语句将两个字符串合并为一个字符串。

第八个示例展示了如何使用 = 运算符将一个字符串复制到另一个字符串。由于字符串是引用类型，您可能会认为第二个语句会将第一个语句创建的字符串对象的引用复制到第二个字符串变量。然而，在此例中，会创建一个新字符串对象，并将原始字符串中的值复制到该对象。然后，将新对象的引用分配给新字符串变量。

