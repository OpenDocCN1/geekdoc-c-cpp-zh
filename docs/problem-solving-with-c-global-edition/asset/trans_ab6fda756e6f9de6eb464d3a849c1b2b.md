

## 自我测试练习

1. 以下哪些声明是等价的?

```cpp
char string_var[10] = "Hello";
char string_var[10] = {'H', 'e', 'l', 'l', 'o', '\0'};
char string_var[10] = {'H', 'e', 'l', 'l', 'o', 'o'};
char string_var[6] = "Hello";
char string_var[] = "Hello";
```

2. 运行以下代码后，singing_string 中将存储什么 C 字符串?

```cpp
char singing_string[20] = "DoBeDo";
strcat(singing_string, " to you");
```

假设代码嵌入在完整正确的程序中，且程序文件中包含 <cstring> 的包含指令。

3. 以下代码有什么问题（如果有的话）?

```cpp
char string_var[] = "Hello";
strcat(string_var, " and Good-bye.");
cout << string_var;
```

假设代码嵌入在完整程序中，且程序文件中包含 <cstring> 的包含指令。

4. 假设函数 strlen（返回其字符串参数的长度）尚未为你定义。为 strlen 提供一个函数定义。注意 strlen 只有一个参数，即一个 C 字符串。不要添加额外参数；它们不是必需的。

5. 以下声明声明的字符串变量中可以存放的字符串最大长度是多少？解释。

```cpp
char s[6];
```

6. 以下每个字符和字符串常量中有多少个字符？

- a. '\n'
- b. 'n'
- c. "Mary"
- d. "M"
- e. "Mary\n"

7. 由于字符串只是 char 数组，为什么文本提醒你不要混淆以下声明和初始化？

```cpp
char short_string[] = "abc";
char short_string[] = {'a', 'b', 'c'};
```

8. 鉴于字符串变量的以下声明和初始化，编写一个循环，将 'X' 赋给该字符串变量的所有位置，保持长度不变。

```cpp
char our_string[15] = "Hi there!";
```

9. 鉴于 C 字符串变量的声明，其中 SIZE 是一个定义的常量：

```cpp
char our_string[SIZE];
```

C 字符串变量 our_string 已在未在此显示的代码中赋值。对于正确的 C 字符串变量，以下循环将 our_string 的所有位置重新赋值为 'X'，保持长度与之前相同。假设此代码片段嵌入在其他完整正确的程序中。回答此代码片段后的问题：

```cpp
int index = 0;
while (our_string[index] != '\0')
{
    our_string[index] = 'X';
    index++;
}
```

- a. 解释此代码如何破坏数组末端以外的内存内容。
- b. 修改此循环以防止意外更改数组末端以外的内存。

10. 编写使用库函数的代码，将字符串常量 "Hello" 复制到下面声明的字符串变量中。确保包含必要的头文件以获取所用函数的声明。

```cpp
char a_string[10];
```

11. 运行此代码时将输出什么字符串？（一如既往，假设此代码嵌入在完整正确的程序中。）

```cpp
char song[10] = "I did it ";
char franks_song[20];
strcpy( franks_song, song );
strcat( franks_song, "my way!");
cout << franks_song << endl;
```

12. 此代码有什么问题（如果有）？

```cpp
char a_string[20] = "How are you? ";
strcat(a_string, "Good, I hope.");
```

## C 字符串输入和输出

C 字符串可以使用插入运算符 << 输出。事实上，我们已经用带引号的字符串这样做了。你可以以同样的方式使用 C 字符串变量，例如：

```cpp
cout << news << "Wow.\n";
```

其中 news 是一个 C 字符串变量。

可以使用输入运算符 >> 填充 C 字符串变量，但有一点需要牢记。与所有其他数据类型一样，以这种方式读取 C 字符串时，所有空白（空格、制表符和换行符）都会被跳过。此外，每次输入读取在下一个空格或换行符处停止。例如，考虑以下代码：

```cpp
char a[80], b[80];
cout << "Enter some input:\n";
cin >> a >> b;
cout << "a = " << b << " END OF OUTPUT\n";
```

当嵌入完整程序时，此代码会产生如下对话：

```
Enter some input:
Do be do to you!
Dobedo END OF OUTPUT
```

C 字符串变量 a 和 b 各只接收输入中的一个单词：a 接收 C 字符串值 "Do"，因为 Do 后面的输入字符是空格；b 接收 "be"，因为 be 后面的输入字符是空格。

如果你希望程序读取整行输入，可以使用提取运算符 >> 一次读取一个单词。这可能很乏味，而且仍然不会读取行中的空格。有一种简单的方法可以读取整行输入，并将生成的 C 字符串放入 C 字符串变量中。只需使用预定义的成员函数 getline，它是每个输入流（如 cin 或文件输入流）的成员函数。函数 getline 有两个参数。第一个参数是用于接收输入的 C 字符串变量，第二个参数是一个整数，通常是 C 字符串变量的声明大小。第二个参数告诉 getline 允许用字符填充的 C 字符串变量中的数组元素的最大数量。例如，考虑以下代码：

```cpp
char a[80];
cout << "Enter some input:\n";
cin.getline(a, 80);
cout << a << " END OF OUTPUT\n";
```

当嵌入完整程序时，此代码会产生如下对话：

```
Enter some input:
Do be do to you!
Do be do to you!END OF OUTPUT
```

使用函数 cin.getline，将读取整行。读取在行结束时结束，即使生成的 C 字符串可能比第二个参数指定的最大字符数短。

执行 getline 时，读取在 C 字符串数组中填充了第二个参数给定的字符数后停止，即使行末尚未到达。例如，考虑以下代码：

```cpp
char short_string[5];
cout << "Enter some input:\n";
cin.getline(short_string, 5);
cout << "short_string < " << short_string << " END OF OUTPUT\n";
```

当嵌入完整程序时，此代码会产生如下对话：

```
Enter some input:
dobedowap
dobe END OF OUTPUT
```

请注意，即使第二个参数是 5，也只有四个（而非五个）字符被读入 C 字符串变量 short_string。这是因为空字符 '\0' 占用一个数组位置。每个 C 字符串在存储到 C 字符串变量时都以空字符结尾，这始终会消耗一个数组位置。

我们为 cout 和 cin 说明的 C 字符串输入和输出技术，同样适用于文件的输入和输出。输入流 cin 可以替换为连接到文件的输入流。输出流 cout 可以替换为连接到文件的输出流。（文件 I/O 在第 6 章中讨论。）

## getline

成员函数 getline 可用于读取一行输入，并将该行上的 C 字符串字符放入 C 字符串变量中。

### 语法

```cpp
cin.getline(String_Var, Max_Characters + 1);
```

从流 input_Stream 读取一行输入，生成的 C 字符串放入 String_Var。如果行长超过 Max_Characters，则只读取行上的前 Max_Characters 个字符。（需要 +1 是因为每个 C 字符串都会在末尾添加空字符 '\0'，因此存储在 String_Var 中的字符串比读入的字符数多 1。）

### 示例

```cpp
char one_line[80];
cin.getline(one_line, 80);
```

（你可以使用连接到文本文件的输入流来代替 cin。）

## 自我测试练习

13. 考虑以下代码（并假设它嵌入在完整正确的程序中并运行）：

```cpp
char a[80], b[80];
cout << "Enter some input:\n";
cin >> a >> b;
cout << "a = " << b << " END OF OUTPUT\n";
```

如果对话如下开始，下一行输出将是什么？

Enter some input:
The time is now.

14. 考虑以下代码（并假设它嵌入在完整正确的程序中并运行）：

```cpp
char my_string[80];
cout << "Enter a line of input:\n";
cin.getline(my_string, 6);
cout << my_string << "<END OF OUTPUT";
```

如果对话如下开始，下一行输出将是什么？

Enter a line of input:
May the hair on your toes grow long and curly.

## C 字符串到数字的转换和健壮输入

C 字符串 "1234" 和数字 1234 不是同一回事。前者是字符序列；后者是数字。在日常生活中，我们

