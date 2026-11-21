

read_and_clean 比 Display 8.2 中的版本更复杂，因为它必须处理小数点。这是一个相当容易的项目。对于更困难的项目，允许用户以正常的日常记数法（如上文所述）或 e-notation 输入数字。你的函数应通过读取输入来判断输入是否为 e-notation，而不是询问用户是否会使用 e-notation。

- 4. 编写一个程序，按以下格式读取一个人的姓名：名，然后是中间名或首字母，然后是姓。程序随后按以下格式输出姓名：Last_Name, First_Name Middle_Initial。

例如，输入

```
Mary Average User
```

应产生输出：

```
User, Mary A.
```

输入

```
Mary A. User
```

也应产生输出：

```
User, Mary A.
```

你的程序应以相同方式工作，并在中间首字母后加上句号，即使输入中不包含句号。你的程序应允许用户不提供中间名或中间首字母。在这种情况下，输出当然不包含中间名或首字母。例如，输入

```
Mary User
```

应产生输出

```
User, Mary,
```

如果你使用 C 字符串，假设每个名称最长 20 个字符。或者，使用 string 类。

> (提示：你可能希望为输入使用三个字符串变量，而不是一个大的字符串变量。你可能会发现不使用 getline 更容易。)

- 5. 编写一个程序，读取一行文本并将所有四个字母的单词替换为单词“love”。例如，输入字符串

```
I hate you, you dodo!
```

应产生输出

I love you, you love!

当然，输出并不总是有意义。例如，输入字符串

```
John will run home.
```

应产生输出

Love love run love.

如果四个字母的单词以大写字母开头，则应替换为“Love”，而不是“love”。你无需检查大小写，除了单词的首字母。单词是由字母组成的任何字符串，并在两端由空格、行尾或任何非字母字符分隔。你的程序应重复此操作，直到用户说退出。

- 6. 编写一个程序，读取一行文本并输出该行，其中所有整数中的所有数字都替换为 ‘x’。例如，

输入：

```
My userID is john17 and my 4 digit pin is 1234 which is secret.
```

输出：

```
My userID is john17 and my x digit pin is xxxx which is secret.
```

注意，如果数字是单词的一部分，则该数字不会更改为 ‘x’。例如，请注意 john17 不会更改为 johnxx。包含一个循环，允许用户重复此计算，直到用户说她或他想结束程序。

- 7. 编写一个程序，可用于训练用户使用较少带有性别歧视的语言，方法是建议用户给出的句子的替代版本。程序将要求输入一个句子，将句子读入字符串变量，并将所有男性代词替换为中性代词。例如，它将把“he”替换为“she or he”。因此，输入句子

```
See an adviser, talk to him, and listen to him.
```

应产生以下建议修改后的句子版本：

See an adviser, talk to her or him, and listen to her or him.

请务必保留句子首单词的大写字母。代词“his”可以替换为“her (s)”，你的程序无需在 "her" 和 "hers" 之间做决定。允许用户对更多句子重复此操作，直到用户说她或他完成为止。

这将是一个需要大量耐心的长程序。你的程序不应在字符串 "he" 出现在另一个单词内部时替换它，例如 "here"。单词是由字母组成的任何字符串，并在两端由空格、行尾或任何非字母字符分隔。允许你的句子最长 100 个字符。

- 8. 编写一个排序函数，类似于第 7 章中 Display 7.12，不同之处在于它有一个针对 int 向量而非数组的参数。此函数不需要像 Display 7.12 那样的参数 number_used，因为向量可以使用成员函数 size() 来确定使用的数量。此排序函数只有这一个参数，其类型为向量类型。使用选择排序算法（即在 Display 7.12 中使用的算法）。

- 9. 重做第 7 章中的编程项目 6，但这次使用向量而不是数组。（先做之前的编程项目可能会有帮助。）

- 10. 重做第 7 章中的编程项目 5，但这次使用向量而不是数组。在做这个之前，你应该先做编程项目 8 或 9 中的一个。但是，对于这个项目，你需要编写自己的（类似的）排序代码，而不是不做任何更改地使用编程项目 7 或 8 中的排序函数。

- 11. 你的国家正处于战争状态，你的敌人正在使用秘密代码相互通信。你已经截获了一条读取如下的消息：

```
:mmZ/dxZmx]Zpgy
```

这条消息显然是使用敌人的秘密代码加密的。你刚刚了解到，他们的加密方法基于 ASCII 代码。附录 3 显示了 ASCII 字符集。字符串中的单个字符使用此系统进行编码。例如，字母 "A" 使用数字 65 编码，"B" 使用数字 66 编码。

你的敌人的秘密代码对消息中的每个字母按以下方式进行加密：

```
If (OriginalChar + Key > 126) then
    EncryptedChar = 32 + ((OriginalChar + Key) - 127)
Else
    EncryptedChar = (OriginalChar + Key)
```

例如，如果敌人使用 Key = 10，则消息 "Hey" 将被加密为：

| 字符 | ASCII 码 |
|---|---|
| H | 72 |
| e | 101 |
| y | 121 |

加密后的 H = (72 + 10) = 82 = ASCII 中的 R
加密后的 e = (101 + 10) = 111 = ASCII 中的 o
加密后的 y = 32 + ((121 + 10) - 127) = 36 = ASCII 中的 $

因此，“Hey”将被传输为“Ro$。”

编写一个程序来解密截获的消息。未加密消息的 ASCII 码仅限于可见 ASCII 字符。你只知道使用的密钥是 1 到 100 之间的一个数字。你的程序应尝试使用 1 到 100 之间的所有可能密钥来解码消息。当你尝试有效密钥时，消息将变得有意义。对于所有其他密钥，消息将显示为乱码。

- 12. 编写一个程序，从控制台输入时间。时间应采用“HH:MM AM”或“HH:MM PM”格式。小时可以是一位或两位数字，例如，“1:10 AM”或“11:30 PM”。你的程序应包含一个函数，该函数接受一个包含时间的字符串参数。此函数应根据 24 小时制将时间转换为四位军用时间。例如，“1:10 AM”将输出“0110 hours”，“11:30 PM”将输出“2330 hours”，“12:15 AM”将输出“0015 hours”。该函数可以将时间写入控制台，或返回一个由主函数写入控制台的字符串。

- 13. XML（可扩展标记语言）是用于在 Web 上结构化和存储数据的常见格式。以下是一个小示例 XML 文件，可用于在通讯录中存储姓名。使用文本编辑器将其输入并保存到名为 address.xml 的文件中（或在伴随网站上找到它）。

```
<?xml version="1.0"?>
<address_book>
<contact>
<name>George Clooney</name>
<street>1042 El Camino Real</street>
<city>Beverly Hills</city>
<state>CA</state>
<zip>90210</zip>
</contact>
<contact>
<name>Cathy Pearl</name>
<street>405 A St.</street>
<city>Palmdale</city>
<state>CA</state>
<zip>93352</zip>
</contact>
<contact>
<name>Paris Hilton</name>
<street>200 S. Elm St.</street>
<city>Beverly Hills</city>
<state>CA</state>
<zip>90212</zip>
</contact>
<contact>
<name>Wendy Jones</name>
<street>982 Boundary Ave.</street>
<city>Palmdale</city>
<state>CA</state>
<zip>93354</zip>
</contact>
</address_book>
```

示例文件包含四个联系人。< 标记表示字段的开始，</ 标记表示字段的结束。

- a. 你正在加利福尼亚州帕尔姆代尔举办一个派对。编写一个程序，读取 address.xml 文件并输出帕尔姆代尔所有人的姓名和地址。你的程序不应输出任何标记信息，只输出地址内容。

- b. 你想向邮政编码在 90210 到 90214 之间的所有人发送广告传单。编写一个程序，读取 address.xml 文件并输出所有邮政编码在指定范围内的人的姓名和地址。

你可以假设地址文件中的每个联系人都具有相同的结构和相同的字段。但是，你的解决方案应能够处理包含任意数量联系人的输入文件，且不应假设每个联系人中的字段顺序相同。

- 14. 给定以下头文件：

```
vector<string> split(string target, string delimiter);
```

实现 split 函数，使其返回 target 中由字符串 delimiter 分隔的字符串向量。例如：

```
split("10,20,30", ",");
```

应返回一个包含字符串 "10"、"20" 和 "30" 的向量。同样，

```
split("do re mi fa so la ti do", " ")
```

