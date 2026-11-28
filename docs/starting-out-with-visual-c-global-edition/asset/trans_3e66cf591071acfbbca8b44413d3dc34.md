
### 表 8-4 获取字符或子字符串位置的方法（续）

| 方法 | 说明 |
| :--- | :--- |
| `stringVar.IndexOf(ch, start)` | `stringVar` 是 `string` 变量的名称或是一个字符串表达式。参数 `ch` 是一个字符，参数 `start` 是一个整数。该方法从 `start` 指定的位置开始搜索 `stringVar` 中的 `ch`，一直到 `stringVar` 的末尾。如果在 `stringVar` 的这部分中找到了 `ch`，则该方法返回其首次出现的整数位置。如果未找到 `ch`，则该方法返回 -1。<br><br>**示例：**<br>// The following code displays "4"<br>string str = "chocolate ice cream";<br>int position = str.IndexOf('o', 3);<br>if (position != -1)<br>{<br>    MessageBox.Show(position.ToString());<br>}<br>else<br>    MessageBox.Show("o was not found."); |
| `stringVar.IndexOf(ch, start, count)` | `stringVar` 是 `string` 变量的名称或是一个字符串表达式。参数 `ch` 是一个字符，参数 `start` 是一个整数，参数 `count` 也是一个整数。该方法从 `start` 指定的位置开始搜索 `stringVar` 中的 `ch`，并继续 `count` 个字符。如果在 `stringVar` 的这部分中找到了 `ch`，则该方法返回其首次出现的整数位置。如果未找到 `substring`，则该方法返回 -1。<br><br>**示例：**<br>// The following code displays "12"<br>string str = "chocolate ice cream";<br>int position = str.IndexOf('e', 10, 4);<br>if (position != -1)<br>{<br>    MessageBox.Show(position.ToString());<br>}<br>else<br>    MessageBox.Show("e was not found."); |
| `stringVar.LastIndexOf(substring)` | `stringVar` 是 `string` 变量的名称或是一个字符串表达式。参数 `substring` 也是一个字符串表达式。如果在 `stringVar` 中找到了 `substring`，则该方法返回 `substring` 最后一次出现的整数位置。如果在 `stringVar` 中未找到 `substring`，则该方法返回 -1。 |

### 表 8-4 获取字符或子字符串位置的方法（续）

| 方法 | 说明 |
| :--- | :--- |
| `stringVar.LastIndexOf(substring, start)` | `stringVar` 是 `string` 变量的名称或是一个字符串表达式。参数 `substring` 是一个字符串，参数 `start` 是一个整数。该方法从 `start` 指定的位置开始，向后搜索 `stringVar` 中的 `substring`，直到 `stringVar` 的开头。如果在 `stringVar` 的这部分中找到了 `substring`，则该方法返回其整数位置。如果未找到 `substring`，则该方法返回 -1。<br><br>**示例：**<br>// The following code displays "11".<br>string str = "blue green blue";<br>int position = str.LastIndexOf("blue");<br>if (position != -1)<br>{<br>    MessageBox.Show(position.ToString());<br>}<br>else<br>{<br>    MessageBox.Show("blue was not found.");<br>}<br><br>**示例：**<br>// The following code displays "6".<br>string str = "xx oo cc oo xx";<br>int position = str.LastIndexOf("xx", 10);<br>if (position != -1)<br>{<br>    MessageBox.Show(position.ToString());<br>}<br>else<br>{<br>    MessageBox.Show("xx was not found.");<br>} |
| `stringVar.LastIndexOf(substring, start, count)` | `stringVar` 是 `string` 变量的名称或是一个字符串表达式。参数 `substring` 是一个字符串，参数 `start` 是一个整数，参数 `count` 也是一个整数。该方法从 `start` 指定的位置开始，向后搜索 `stringVar` 中的 `substring`，共搜索 `count` 个字符。如果在 `stringVar` 的这部分中找到了 `substring`，则该方法返回其整数位置。如果未找到 `substring`，则该方法返回 -1。<br><br>**示例：**<br>// The following code displays "6".<br>string str = "oo xx oo xx oo";<br>int position = str.LastIndexOf("oo", 10, 8);<br>if (position != -1)<br>{<br>    MessageBox.Show(position.ToString());<br>}<br>else<br>{<br>    MessageBox.Show("oo was not found.");<br>} |

### 表 8-4 获取字符或子字符串位置的方法（续）

| 方法 | 说明 |
| :--- | :--- |
| `stringVar.LastIndexOf(ch)` | `stringVar` 是 `string` 变量的名称或是一个字符串表达式。参数 `ch` 是一个字符。如果在 `stringVar` 中找到了 `ch`，则该方法返回 `ch` 最后一次出现的整数位置。如果在 `stringVar` 中未找到 `ch`，则该方法返回 -1。<br><br>**示例：**<br>// The following code displays "14".<br>string str = "chocolate ice cream";<br>int position = str.LastIndexOf('c');<br>if (position != -1)<br>{<br>    MessageBox.Show(position.ToString());<br>}<br>else<br>{<br>    MessageBox.Show("c was not found.");<br>} |
| `stringVar.LastIndexOf(ch, start)` | `stringVar` 是 `string` 变量的名称或是一个字符串表达式。参数 `ch` 是一个字符，参数 `start` 是一个整数。该方法从 `start` 指定的位置开始，向后搜索 `stringVar` 中的 `ch`，直到 `stringVar` 的开头。如果在 `stringVar` 的这部分中找到了 `ch`，则该方法返回其整数位置。如果未找到 `ch`，则该方法返回 -1。<br><br>**示例：**<br>// The following code displays "12".<br>string str = "chocolate ice cream";<br>int position = str.LastIndexOf('e', 14);<br>if (position != -1)<br>{<br>    MessageBox.Show(position.ToString());<br>}<br>else<br>{<br>    MessageBox.Show("e was not found.");<br>} |

### 表 8-4 获取字符或子字符串位置的方法（续）

| 方法 | 说明 |
| :--- | :--- |
| `stringVar.LastIndexOf(ch, start, count)` | `stringVar` 是 `string` 变量的名称或是一个字符串表达式。参数 `ch` 是一个字符，参数 `start` 是一个整数，参数 `count` 也是一个整数。该方法从 `start` 指定的位置开始，向后搜索 `stringVar` 中的 `ch`，共搜索 `count` 个字符。如果在 `stringVar` 的这部分中找到了 `ch`，则该方法返回其整数位置。如果未找到 `substring`，则该方法返回 -1。<br><br>**示例：**<br>// The following code displays "12".<br>string str = "chocolate ice cream";<br>int position = str.LastIndexOf("e", 14, 8);<br>if (position != -1)<br>{<br>    MessageBox.Show(position.ToString());<br>}<br>else<br>{<br>    MessageBox.Show("e was not found.");<br>} |

有时你需要从字符串中检索特定的一组字符。例如，假设一个字符串包含美国电话号码，例如 "(919) 555-1212"，你想获取区号。你需要一种方法来检索位置 1 到 3 的字符。你可以使用 **Substring** 方法，如表 8-5 所示。请注意，Substring 方法返回一个字符串。

| 方法 | 说明 |
| :--- | :--- |
| `stringVar.Substring(start)` | `stringVar` 是字符串变量的名称或是一个字符串表达式。参数 `start` 是一个整数，用于指定 `stringVar` 中的位置。该方法返回一个字符串，包含从 `start` 开始并一直到 `stringVar` 末尾的字符。<br><br>示例：<br>// The following code displays "beans".<br>string str = "cocoa beans";<br>MessageBox.Show(str.Substring(6)); |
| `stringVar.Substring(start, count)` | `stringVar` 是字符串变量的名称或是一个字符串表达式。参数 `start` 是一个整数，用于指定 `stringVar` 中的位置，`count` 是一个整数，用于指定字符数。该方法返回一个字符串，包含从 `start` 开始并继续 `count` 个字符的字符。<br><br>示例：<br>// The following code displays "cocoa".<br>string str = "cocoa beans";<br>MessageBox.Show(str.Substring(0, 5)); |

## 修改字符串的方法

表 8-6 描述了 `string` 对象用于以下方式修改字符串内容的几种方法：

- `Insert` 方法将一个字符串插入到另一个字符串中。
- `Remove` 方法从字符串中删除指定的字符。
- `ToLower` 方法将字符串转换为全部小写字符。
- `ToUpper` 方法将字符串转换为全部大写字符。
- `Trim` 方法删除字符串中的所有前导空格和尾随空格。（前导空格是出现在字符串开头的空格，尾随空格是出现在字符串末尾的空格。）
- `TrimStart` 方法删除字符串中的所有前导空格。
- `TrimEnd` 方法删除字符串中的所有尾随空格。

请记住，表 8-6 所示的方法并不会实际修改调用的 `string` 对象。它们返回调用的 `string` 对象的修改副本。例如，请看以下代码，它演示了 `Remove` 方法：

```
1 string str1 = "sunshine";
2 string str2 = str1.Remove(3);
3 MessageBox.Show(str1);
4 MessageBox.Show(str2);
```

### 表 8-6 修改字符串的方法

| 方法 | 说明 |
| :--- | :--- |
| `stringVar.Insert(start, strItem)` | `stringVar` 是字符串变量的名称或是一个字符串表达式。`start` 参数是一个整数，用于指定 `stringVar` 中的位置，`strItem` 参数是要插入的字符串。该方法返回一个字符串，包含 `stringVar` 的副本，其中 `strItem` 从 `start` 指定的位置开始插入。<br><br>**示例：**<br>// The following displays "New York City".<br>string str1 = "New City";<br>string str2 = str1.Insert(4, " York ");<br>MessageBox.Show(str2); |
| `stringVar.Remove(start)` | `stringVar` 是字符串变量的名称或是一个字符串表达式。`start` 参数是一个整数，用于指定 `stringVar` 中的位置。该方法返回一个字符串，包含 `stringVar` 的副本，其中从 `start` 指定的位置到末尾的所有字符都被删除。<br><br>**示例：**<br>// The following displays "blue".<br>string str1 = "blueberry";<br>string str2 = str1.Remove(4);<br>MessageBox.Show(str2); |
| `stringVar.Remove(start, count)` | `stringVar` 是字符串变量的名称或是一个字符串表达式。`start` 参数是一个整数，用于指定 `stringVar` 中的位置，`count` 是一个整数，用于指定字符数。该方法返回一个字符串，包含 `stringVar` 的副本，其中从 `start` 指定的位置开始删除 `count` 个字符。（续） |
