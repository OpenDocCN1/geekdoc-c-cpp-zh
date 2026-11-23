

## DISPLAY 8.1 <cstring> 中的一些预定义 C 字符串函数

| 函数 | 描述 | 注意事项 |
|---|---|---|
| `strcpy(Target_String_Var, Src_String)` | 将 C 字符串值 `Src_String` 复制到 C 字符串变量 `Target_String_Var` 中。 | 不会检查 `Target_String_Var` 是否足够大以容纳值 `Src_String`。 |
| `strncpy(Target_String_Var, Src_String, Limit)` | 与两参数版本的 `strcpy` 相同，但最多复制 `Limit` 个字符。 | 如果仔细选择 `Limit`，这比 `strcpy` 的两参数版本更安全。并非所有 C++ 版本都实现了此功能。 |
| `strcat(Target_String_Var, Src_String)` | 将 C 字符串值 `Src_String` 连接到 C 字符串变量 `Target_String_Var` 中 C 字符串的末尾。 | 不会检查 `Target_String_Var` 是否足够大以容纳连接的结果。 |
| `strncat(Target_String_Var, Src_String, Limit)` | 与两参数版本的 `strcat` 相同，但最多追加 `Limit` 个字符。 | 如果仔细选择 `Limit`，这比 `strcat` 的两参数版本更安全。并非所有 C++ 版本都实现了此功能。 |
| `strlen(Src_String)` | 返回等于 `Src_String` 长度的整数。（空字符 `\0` 不计入长度。） | |
| `strcmp(String_1, String_2)` | 如果 `String_1` 和 `String_2` 相同，则返回 0。如果 `String_1` 小于 `String_2`，则返回小于 0 的值。如果 `String_1` 大于 `String_2`，则返回大于 0 的值（即，如果 `String_1` 和 `String_2` 不同，则返回非零值。）顺序为字典序。 | 如果 `String_1` 等于 `String_2`，此函数返回 0，该值转换为 `false`。请注意，这与您在字符串相等时可能期望它返回的值相反。 |
| `strncmp(String_1, String_2, Limit)` | 与两参数版本的 `strcmp` 相同，但最多比较 `Limit` 个字符。 | 如果仔细选择 `Limit`，这比 `strcmp` 的两参数版本更安全。并非所有 C++ 版本都实现了此功能。 |

与函数 strcpy 和 strcmp 类似，<cstring> 中的所有其他函数也不需要以下内容或任何类似内容（尽管您的程序的其他部分可能需要它）：

```
using namespace std;
```

我们已经讨论过 strcpy 和 strcmp。函数 strlen 易于理解和使用。例如，strlen("dobeo") 返回 6，因为 "dobeo" 中有六个字符。

函数 strcat 用于连接两个 C 字符串，即将两个较短的 C 字符串首尾相接形成一个更长的字符串。第一个参数必须是 C 字符串变量。第二个参数可以是任何求值为 C 字符串值的内容，例如带引号的字符串。结果放在作为第一个参数的 C 字符串变量中。例如，请考虑以下内容：

```
char string_var[20] = "The rain";
strcat(string_var, " in Spain");
```

此代码将把 string_var 的值更改为 "The rainin Spain"。正如此示例所示，连接 C 字符串时需要注意空格。

如果查看显示 8.1 中的表格，您会发现函数 strcpy、strcat 和 strcmp 的更安全的三参数版本在许多（但不是所有）C++ 版本中可用。还要注意，这些三参数版本的拼写中多了一个字母 n：strncpy、strncat 和 strncmp。

## C 字符串参数和形参

C 字符串变量是一个数组，因此传递给函数的 C 字符串参数只是一个数组参数。

与任何数组参数一样，每当函数更改 C 字符串参数的值时，最好包含一个额外的 int 参数，以给出 C 字符串变量的声明大小。

另一方面，如果函数仅使用 C 字符串参数中的值而不更改该值，则无需包含另一个参数来给出 C 字符串变量的声明大小或 C 字符串变量数组中已填充的部分。空字符 '\0' 可用于检测存储在 C 字符串变量中的 C 字符串值的结束。

## 自测练习

- 1. 以下哪些声明是等价的？

  ```cpp
  char string_var[10] = "Hello";
  char string_var[10] = {'H', 'e', 'l', 'l', 'o', '\0'};
  char string_var[10] = {'H', 'e', 'l', 'l', 'o', '\0'};
  char string_var[6] = "Hello";
  char string_var[] = "Hello";
  ```

- 2. 运行以下代码后，singing_string 中将存储什么 C 字符串？

  ```cpp
  char singing_string[20] = "DoBeDo";
  strcat(singing_string, " to you");
  ```

  假设代码嵌入在完整且正确的程序中，并且程序文件中包含 <cstring> 的 #include 指令。

- 3. 以下代码有什么问题（如果有的话）？

  ```cpp
  char string_var[] = "Hello";
  strcat(string_var, " and Good-bye.");
  cout << string_var;
  ```

  假设代码嵌入在完整文件中，并且程序文件中包含 <cstring> 的 #include 指令。

- 4. 假设函数 strlen（返回其字符串参数的长度）尚未为您定义。为 strlen 提供一个函数定义。请注意，strlen 只有一个参数，即一个 C 字符串。不要添加其他参数；不需要它们。

- 5. 以下声明声明的字符串变量中可以放置的字符串的最大长度是多少？请解释。

  ```cpp
  char s[6];
  ```

- 6. 以下每个字符和字符串常量中有多少个字符？

  - a. '\n'
  - b. '\n'
  - c. "Mary"
  - d. "M"
  - e. "Mary\n"

- 7. 由于字符字符串只是 char 数组，为什么文本提醒您不要混淆以下声明和初始化？

  ```
  char short_string[] = "abc";
  char short_string[] = { 'a', 'b', 'c' };
  ```

- 8. 鉴于字符串变量的以下声明和初始化，编写一个循环，将 'X' 赋给该字符串变量的所有位置，同时保持长度不变。

  ```
  char our_string[15] = "Hi there!";
  ```

- 9. 鉴于一个 C 字符串变量的声明，其中 SIZE 是一个定义的常量：

  char our_string[SIZE];

  C 字符串变量 our_string 已在此处未显示的代码中赋值。对于正确的 C 字符串变量，以下循环将 our_string 的所有位置重新赋值为 'X'，并保持长度与之前相同。假设此代码片段嵌入在其他完整且正确的程序中。回答此代码片段后的问题：

  ```
  int index = 0;
  while (our_string[index] != '\0')
  {
      our_string[index] = 'X';
      index++;
  }
  ```

  - a. 解释此代码如何可能破坏数组末尾之外的内存内容。
  - b. 修改此循环以防止意外更改数组末尾之外的内存。

- 10. 编写代码，使用库函数将字符串常量 "Hello" 复制到下面声明的字符串变量中。请务必包含必要的头文件，以获取所用函数的声明。

  ```
  char a_string[10];
  ```

- 11. 运行此代码时会输出什么字符串？（一如既往，假设此代码嵌入在完整且正确的程序中。）

  ```
  char song[10] = "I did it ";
  char franks_song[20];
  strcpy( franks_song, song );
  strcat( franks_song, "my way!" );
  cout << franks_song << endl;
  ```

- 12. 此代码有什么问题（如果有的话）？

  ```
  char a_string[20] = "How are you ? ";
  strcat(a_string, "Good, I hope.");
  ```

## C 字符串输入和输出

可以使用插入运算符 << 输出 C 字符串。事实上，我们一直在对带引号的字符串这样做。您可以以同样的方式使用 C 字符串变量，例如，

```
cout << news << "Wow.\n";
```

其中 news 是一个 C 字符串变量。

可以使用输入运算符 >> 填充 C 字符串变量，但有一点需要牢记。与所有其他数据类型一样，以这种方式读取 C 字符串时，会跳过所有空白（空格、制表符和换行符）。此外，每次读取输入都会在下一个空格或换行符处停止。例如，请考虑以下代码：

```
char a[80], b[80];
cout << "Enter some input:\n";
cin >> a >> b;
cout << a << b << " END OF OUTPUT\n";
```

当嵌入完整程序时，此代码会产生如下对话：

```
Enter some input:
Do be do to you!
Dobe END OF OUTPUT
```

C 字符串变量 a 和 b 各只接收输入中的一个单词：a 接收 C 字符串值 "Do"，因为 Do 后面的输入字符是一个空格；b 接收 "be"，因为 be 后面的输入字符是一个空格。

如果希望程序读取整行输入，可以使用提取运算符 >> 一次读取一个单词来读取该行。这可能很乏味，而且仍然无法读取行中的空格。有一种简单的方法可以读取整行输入并将生成的 C 字符串放入 C 字符串变量中：只需使用预定义的成员函数 getline，它是每个输入流（例如 cin 或文件输入流）的成员函数。函数 getline 有两个参数。第一个参数是用于接收输入的 C 字符串变量，第二个参数通常是 C 字符串变量的声明大小的整数。第二个参数告诉 getline 允许用字符填充的 C 字符串变量中的数组元素的最大数量。例如，请考虑以下代码：

```
char a[80];
cout << "Enter some input:\n";
cin.getline(a, 80);
cout << a << " END OF OUTPUT\n";
```

当嵌入完整程序时，此代码会产生如下对话：

