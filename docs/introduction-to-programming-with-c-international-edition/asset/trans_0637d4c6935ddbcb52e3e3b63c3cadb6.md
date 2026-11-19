

### 10.2.2 向字符串追加内容

可以使用多个重载函数向字符串添加新内容，如图 10.1 所示。

| 方法 | 描述 |
| --- | --- |
| `+append(s: string): string` | 将字符串 s 追加到此字符串对象。 |
| `+append(s: string, index: int, n: int): string` | 将 s 中从位置 index 开始的 n 个字符追加到此字符串。 |
| `+append(s: string, n: int): string` | 将 s 中的前 n 个字符追加到此字符串。 |
| `+append(n: int, ch: char): string` | 将 n 个字符 ch 的副本追加到此字符串。 |

图 10.1 字符串类提供用于追加字符串的函数。

例如：

```
string s1("Welcome");
s1.append(" to C++"); // Appends " to C++" to s1
cout << s1 << endl; // s1 now becomes Welcome to C++

string s2("Welcome");
s2.append(" to C and C++", 0, 5); // Appends " to C" to s2
cout << s2 << endl; // s2 now becomes Welcome to C

string s3("Welcome");
s3.append(" to C and C++", 5); // Appends " to C" to s3
cout << s3 << endl; // s3 now becomes Welcome to C

string s4("Welcome");
s4.append(4, 'G'); // Appends "GGGG" to s4
cout << s4 << endl; // s4 now becomes WelcomeGGGG
```

### 10.2.3 为字符串赋值

可以使用多个重载函数为字符串赋予新内容，如图 10.2 所示。

| 方法 | 描述 |
| --- | --- |
| `+assign(s[]: char): string` | 将字符数组或字符串 s 赋给此字符串。 |
| `+assign(s: string): string` | 将字符串 s 赋给此字符串。 |
| `+assign(s: string, index: int, n: int): string` | 将 s 中从位置 index 开始的 n 个字符赋给此字符串。 |
| `+assign(s: string, n: int): string` | 将 s 中的前 n 个字符赋给此字符串。 |
| `+assign(n: int, ch: char): string` | 将 n 个字符 ch 的副本赋给此字符串。 |

图 10.2 字符串类提供用于为字符串赋值的函数。

例如：

```
string s1("Welcome");
s1.assign("Dallas"); // Assigns "Dallas" to s1
cout << s1 << endl; // s1 now becomes Dallas

string s2("Welcome");
s2.assign("Dallas, Texas", 0, 5); // Assigns "Dalla" to s2
cout << s2 << endl; // s2 now becomes Dalla

string s3("Welcome");
s3.assign("Dallas, Texas", 5); // Assigns "Dalla" to s3
cout << s3 << endl; // s3 now becomes Dalla

string s4("Welcome");
s4.assign(4, 'G'); // Assigns "GGGG" to s4
cout << s4 << endl; // s4 now becomes GGGG
```

### 10.2.4 at、clear、erase 和 empty 函数

可以使用 at(index) 函数获取指定索引处的字符，clear() 清除字符串，erase(index, n) 删除字符串的一部分，以及 empty() 测试字符串是否为空，如图 10.3 所示。

| 方法 | 描述 |
| --- | --- |
| +at(index: int): char | 返回此字符串中位置 index 处的字符。 |
| +clear(): void | 删除此字符串中的所有字符。 |
| +erase(index: int, n: int): string | 从此字符串中从位置 index 开始删除 n 个字符。 |
| +empty(): bool | 如果此字符串为空，则返回 true。 |

图 10.3 字符串类提供用于获取字符、清除和擦除字符串以及检查字符串是否为空的函数。

```
string s1("Welcome");
cout << s1.at(3) << endl; // s1.at(3) returns c
cout << s1.erase(2, 3) << endl; // s1 is now Weme
s1.clear(); // s1 is now empty
cout << s1.empty() << endl; // s1.empty returns 1 (means true)
```

### 10.2.5 length、size、capacity 和 c_str() 函数

可以使用 length()、size() 和 capacity() 函数获取字符串的长度、大小和容量，并使用 c_str() 返回 C 字符串，如图 10.4 所示。length() 和 size() 函数是别名。在新的 C++11 中，c_str() 和 data() 函数相同。capacity() 函数返回内部缓冲区大小，该大小始终大于或等于实际字符串大小。

| 方法 | 描述 |
| --- | --- |
| +length(): int | 返回此字符串中的字符数。 |
| +size(): int | 与 length() 相同。 |
| +capacity(): int | 返回为此字符串分配的存储大小。 |
| +c_str(): char[] | 返回此字符串的 C 字符串。 |
| +data(): char[] | 与 c_str() 相同。 |

图 10.4 字符串类提供用于获取字符串长度、容量和 C 字符串的函数。

例如，请参见以下代码：

```
string s1("Welcome");
cout << s1.length() << endl; // Length is 7
cout << s1.size() << endl; // Size is 7
cout << s1.capacity() << endl; // Capacity is 15

s1.erase(1, 2);
cout << s1.length() << endl; // Length is now 5
cout << s1.size() << endl; // Size is now 5
cout << s1.capacity() << endl; // Capacity is still 15
```

> 当在第 1 行创建字符串 s1 时，容量设置为 15。在第 6 行擦除两个字符后，容量仍为 15，但长度和大小变为 5。

### 10.2.6 比较字符串

在程序中，您通常需要比较两个字符串的内容。可以使用 **compare** 函数。如果此字符串大于、等于或小于另一个字符串，该函数返回大于 0、等于 0 或小于 0 的 **int** 值，如图 10.5 所示。

![](img/a3e51f581794c1a71fc8822a36605679_399_0.png)

图 10.5 字符串类提供用于比较字符串的函数。

例如：

```
string s1("Welcome");
string s2("Welcome");
cout << s1.compare(s2) << endl; // Returns -1
cout << s2.compare(s1) << endl; // Returns 1
cout << s1.compare("Welcome") << endl; // Returns 0
```

### 10.2.7 获取子字符串

可以使用 **at** 函数从字符串中获取单个字符。也可以使用 **substr** 函数从字符串中获取子字符串，如图 10.6 所示。

![](img/a3e51f581794c1a71fc8822a36605679_399_1.png)

图 10.6 字符串类提供用于获取子字符串的函数。

例如：

```
string s1("Welcome");
cout << s1.substr(0, 1) << endl; // Returns W
cout << s1.substr(3) << endl; // Returns come
cout << s1.substr(3, 3) << endl; // Returns com
```

### 10.2.8 在字符串中搜索

可以使用 find 函数在字符串中搜索子字符串或字符，如图 10.7 所示。如果未找到匹配项，该函数返回 string::npos（不是一个位置）。npos 是在 string 类中定义的常量。

| 方法 | 描述 |
| --- | --- |
| +find(ch: char): unsigned | 返回 ch 的第一个匹配字符的位置。 |
| +find(ch: char, index: int): unsigned | 返回从位置 index 或之后开始的 ch 的第一个匹配字符的位置。 |
| +find(s: string): unsigned | 返回第一个匹配子字符串 s 的位置。 |
| +find(s: string, index: int): unsigned | 返回从位置 index 或之后开始的第一个匹配子字符串 s 的位置。 |

图 10.7 字符串类提供用于查找子字符串的函数。

例如：

```
string s1("Welcome to HTML");
cout << s1.find("co") << endl; // Returns 3
cout << s1.find("co", 6) << endl; // Returns string::npos
cout << s1.find('o', 6) << endl; // Returns 4
cout << s1.find('o', 6) << endl; // Returns 9
```

### 10.2.9 插入和替换字符串

可以使用 insert 和 replace 函数在字符串中插入子字符串和替换子字符串，如图 10.8 所示。

| 方法 | 描述 |
| --- | --- |
| +insert(index: int, s: string): string | 在位置 index 处将字符串 s 插入此字符串。 |
| +insert(index: int, n: int, ch: char): string | 在位置 index 处将字符 ch 插入此字符串 n 次。 |
| +replace(index: int, n: int, s: string): string | 使用字符串 s 替换此字符串中从位置 index 开始的 n 个字符。 |

图 10.8 字符串类提供用于插入和替换子字符串的函数。

以下是使用 insert 和 replace 函数的示例：

```
string s1("Welcome to HTML");
s1.insert(11, "C++ and "); // s1 becomes Welcome to C++ and HTML
cout << s1 << endl; // s1 becomes Welcome to C++ and HTML
string s2("AA");
s2.insert(1, 4, 'B'); // s2 becomes ABBBBA
cout << s2 << endl; // s2 becomes ABBBBA
string s3("Welcome to HTML");
s3.replace(11, 4, "C++"); // s3 becomes Welcome to C++
cout << s3 << endl; // s3 becomes Welcome to C++
```

