
displays

```
1.23
351.34
```

```
cout << left;
cout << setw(8) << 1.23;
cout << setw(8) << 351.34 << endl;
```

displays

```
1.23 351.34
```

![](img/a3e51f581794c1a71fc8822a36605679_168_0.png)

- 4.22 要使用流操纵符，必须包含哪个头文件？

- 4.23 显示以下语句的输出。

```
cout << setw(10) << "C++" << setw(6) << 101 << endl;
cout << setw(8) << "Java" << setw(5) << 101 << endl;
cout << setw(6) << "HTML" << setw(4) << 101 << endl;
```

- 4.24 显示以下语句的输出：

```
double number = 93123.1234567;
cout << setw(10) << setprecision(5) << number;
cout << setw(10) << setprecision(4) << number;
cout << setw(10) << setprecision(3) << number;
cout << setw(10) << setprecision(8) << number;
```

- 4.25 显示以下语句的输出：

```
double monthlyPayment = 1345.4567;
double totalPayment = 866.887234;
cout << setprecision(7);
cout << monthlyPayment << endl;
cout << totalPayment << endl;
cout << fixed << setprecision(2);
cout << setw(8) << monthlyPayment << endl;
cout << setw(8) << totalPayment << endl;
```

- 4.26 显示以下语句的输出：

```
cout << right;
cout << setw(6) << 21.23 << endl;
cout << setw(6) << 51.34 << endl;
```

- 4.27 显示以下语句的输出。

```
cout << left;
cout << setw(6) << 21.23 << endl;
cout << setw(6) << 51.34 << endl;
```

## 4.11 简单文件输入和输出

![](img/a3e51f581794c1a71fc8822a36605679_168_1.png)

您可以将数据保存到文件中，以后再从文件读取数据。

您使用 cin 从键盘读取输入，使用 cout 将输出写入控制台。您也可以从文件读取/写入数据。本节介绍简单的文件输入和输出。第 13 章将详细介绍文件输入和输出。

### 4.11.1 向文件写入

要向文件写入数据，首先声明 ofstream 类型的变量：

```
ofstream output;
```

要指定文件，请从 output 对象调用 open 函数，如下所示：

```
output.open("numbers.txt");
```

此语句创建一个名为 numbers.txt 的文件。如果该文件已存在，则其内容将被销毁并创建一个新文件。调用 open 函数是将文件与流关联。在第 13 章中，您将学习如何在创建文件之前检查文件是否存在。

或者，您可以在一条语句中创建文件输出对象并打开文件，如下所示：

```
ofstream output("numbers.txt");
```

要写入数据，请使用流插入运算符 (<<)，方式与将数据发送到 cout 对象相同。例如，

```
output << 95 << " " << 56 << " " << 34 << endl;
```

此语句将数字 95、56 和 34 写入文件。数字之间用空格分隔，如图 4.3 所示。

![](img/a3e51f581794c1a71fc8822a36605679_169_0.png)

使用完文件后，请从 output 调用 close 函数，如下所示：

```
output.close();
```

调用 close 函数是必要的，以确保程序退出前数据已写入文件。

清单 4.9 提供了向文件写入数据的完整程序。

### 清单 4.9 SimpleFileOutput.cpp

```
1 #include <iostream>
2 #include <fstream>
3
4 using namespace std;
5
6 int main()
7 {
8 ofstream output;
9
10 // Create a file
11 output.open("numbers.txt");
12
13 // Write numbers
14 output << 95 << " " << 56 << " " << 34;
15
16 output.close();
17
18 cout << "Done" << endl;
19
20 return 0;
21 }
```

包括 <fstream> 头文件。由于 ofstream 定义在 fstream 头文件中，第 2 行包含此头文件。

### 4.11.2 从文件读取

要从文件读取数据，首先声明 ifstream 类型的变量：

```
ifstream input;
```

要指定文件，请从 input 调用 open 函数，如下所示：

```
input.open("numbers.txt");
```

此语句打开名为 numbers.txt 的文件用于输入。如果您尝试打开的文件不存在，可能会出现意外错误。在第 13 章中，您将学习如何在打开文件进行输入时检查文件是否存在。

或者，您可以在一条语句中创建文件输入对象并打开文件，如下所示：

```
ifstream input("numbers.txt");
```

要读取数据，请使用流提取运算符 (>>)，方式与从 cin 对象读取数据相同。例如，

```
input >> score1;
input >> score2;
input >> score3;
```

或

```
input >> score1 >> score2 >> score3;
```

这些语句将三个数字从文件读入变量 score1、score2 和 score3，如图 4.4 所示。

```
input >> score1; input >> score2; input >> score3;

scores.txt
file
95 56 34
```

图 4.4 输入流从文件读取数据。

使用完文件后，请从 input 调用 close 函数，如下所示：

```
input.close();
```

清单 4.10 提供了向文件写入数据的完整程序：

### 清单 4.10 SimpleFileInput.cpp

```
1 #include <iostream>
2 #include <fstream>
3 using namespace std;
4
5 int main()
6 {
7  ifstream input;
8  // Open a file
9  input.open("numbers.txt");
10
11  int score1, score2, score3;
12
13  // Read data
14  input >> score1;
15  input >> score2;
16  input >> score3;
17
18  cout << "Total score is " << score1 + score2 + score3 << endl;
19
20  // Close file
21  input.close();
22
23  cout << "Done" << endl;
24
25  return 0;
26 }
```

```
Total score is 185
Done
```

由于 `ifstream` 定义在 `fstream` 头文件中，第 2 行包含此头文件。您可以使用以下一条语句简化第 15–17 行的语句：

`input >> score1 >> score2 >> score3;`

- **4.28** 如何创建用于从文件 test.txt 读取数据的对象？如何创建用于向文件 test.txt 写入数据的对象？

- **4.29** 能否使用一条语句替换清单 4.10 中第 7–10 行的语句？

- **4.30** 如果在打开文件进行输出时文件已存在，会发生什么情况？

## 关键术语

| ASCII 码 142 | 转义序列 145 |
| :--- | :--- |
| char 类型 142 | 实例函数 155 |
| 空字符串 155 | 子字符串运算符 155 |
| 编码 142 | 空白字符 143 |
| 转义字符 143 | |

## 章节摘要

- 1. C++ 提供 sin、cos、tan、asin、acos、atan、exp、log、log10、pow、sqrt、ceil、floor、min、max 和 abs 等数学函数，用于执行数学运算。

- 2. 字符类型 (char) 表示单个字符。

- 3. 字符 \ 是转义字符，转义序列以转义字符开头，后跟另一个字符或一组数字。

- 4. C++ 允许您使用转义序列表示特殊字符，例如 `'\t'` 和 `'\n'`。

- 5. 字符 `' '`、`'\t'`、`'\f'`、`'\r'` 和 `'\n'` 被称为空白字符。

- 6. C++ 提供 `isdigit`、`isalpha`、`isalnum`、`islower`、`isupper` 和 `isspace` 函数，用于测试字符是否为数字、字母、数字或字母、小写、大写和空白。它还包含 `tolower` 和 `toupper` 函数，用于返回小写或大写字母。

- 7. 字符串是字符序列。字符串值用匹配的双引号 (`""`) 括起来。字符值用匹配的单引号 (`'`) 括起来。

- 8. 您可以使用 `string` 类型声明字符串对象。从特定对象调用的函数称为 _实例函数_。

- 9. 您可以通过调用其 `length()` 函数获取字符串的长度，并使用 `at(index)` 检索字符串中指定 `index` 处的字符。

- 10. 您可以使用下标运算符检索或修改字符串中的字符，并可以使用 `+` 运算符连接两个字符串。

- 11. 您可以使用关系运算符比较两个字符串。

- 12. 您可以使用 `iomanip` 头文件中定义的流操纵符格式化输出。

- 13. 您可以创建 `ifstream` 对象从文件读取数据，并创建 `ofstream` 对象向文件写入数据。

## 测验

在 www.cs.armstrong.edu/liang/cpp3e/quiz.html 在线回答本章测验。

## 编程练习

### 第 4.2 节

4.1 (几何：五边形面积) 编写一个程序，提示用户输入从五边形中心到顶点的长度，并计算五边形的面积，如下图所示。

![](img/a3e51f581794c1a71fc8822a36605679_172_0.png)
