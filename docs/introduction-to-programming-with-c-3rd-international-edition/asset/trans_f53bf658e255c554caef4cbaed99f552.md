
{
cout << "File does not exist" << endl;
cout << "Exit program" << endl;
return 0;
}

// Read data
string city;

while (!input.eof()) // Continue if not end of file
{
getline(input, city, '#');
cout << city << endl;
}

input.close();

cout << "Done" << endl;

return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_524_0.png)

调用 `getline(input, city, '#')`（第 23 行）将字符读取到字符串 `city` 中，直到遇到 `#` 字符或文件末尾。

另外两个有用的函数是 `get` 和 `put`。你可以在输入对象上调用 `get` 函数来读取一个字符，并在输出对象上调用 `put` 函数来写入一个字符。

### get 函数

`get` 函数有两个版本：

```cpp
char get(); // Return a char
ifstream* get(char& ch) // Read a character to ch
```

第一个版本从输入中返回一个字符。第二个版本传递一个字符引用参数，从输入中读取一个字符并将其存储在 `ch` 中。该函数还返回正在使用的输入对象的引用。

### put 函数

`put` 函数的头部为

```cpp
void put(char ch)
```

它将指定字符写入输出对象。

清单 13.7 给出了使用这两个函数的示例。该程序提示用户输入一个文件，并将其复制到新文件中。

### 清单 13.7 CopyFile.cpp

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{

```

```cpp
8 // Enter a source file
9 cout << "Enter a source file name: ";
10 string inputFilename;
11 cin >> inputFilename;
12
13 // Enter a target file
14 cout << "Enter a target file name: ";
15 string outputFilename;
16 cin >> outputFilename;
17
18 // Create input and output streams
19 ifstream input(inputFilename.c_str());
20 ofstream output(outputFilename.c_str());
21
22 if (input.fail())
23 {
24 cout << inputFilename << " does not exist" << endl;
25 cout << "Exit program" << endl;
26 return 0;
27 }
28
29 char ch = input.get();
30 while (!input.eof()) // Continue if not end of file
31 {
32 output.put(ch); // put function
33 ch = input.get(); // Read next character
34 }
35
36 input.close(); // close file
37 output.close(); // close file
38
39 cout << "\nCopy Done" << endl;
40
41 return 0;
42 }
```

![](img/ee1edca5e149dc7b6a059a942086b278_525_0.png)

该程序在第 11 行提示用户输入源文件名，在第 16 行提示用户输入目标文件名。在第 19 行为 `inputFilename` 创建输入对象，在第 20 行为 `outputFilename` 创建输出对象。文件名必须是 C 字符串。`inputFilename.c_str()` 从字符串 `inputFilename` 返回一个 C 字符串。

第 22-27 行检查输入文件是否存在。第 30-34 行使用 `get` 函数反复逐字符读取字符，并使用 `put` 函数将字符写入输出文件。

假设将第 29-34 行替换为以下代码：

```cpp
while (!input.eof()) // Continue if not end of file
{
    output.put(input.get());
}
```

会发生什么？如果使用这段新代码运行程序，你会发现新文件比原文件大一个字节。新文件末尾包含一个额外的垃圾字符。这是因为当使用 `input.get()` 从输入文件读取最后一个字符时，`input.eof()` 仍为 false。之后，程序尝试读取另一个字符；`input.eof()` 此时变为 true。但是，多余的垃圾字符已经被发送到输出文件中。

清单 13.7 中的正确代码读取一个字符（第 29 行）并检查 `eof()`（第 30 行）。如果 `eof()` 为 true，则不将字符输出；否则，将其复制（第 32 行）。此过程持续到 `eof()` 返回 true。

- 13.7 `getline` 和 `get` 函数有什么区别？
- 13.8 使用什么函数来写入一个字符？

## 13.5 fstream 和文件打开模式

可以使用 `fstream` 创建一个同时用于输入和输出的文件对象。

在前面的章节中，你使用 `ofstream` 写入数据，使用 `ifstream` 读取数据。或者，你可以使用 `fstream` 类创建输入或输出流。如果程序需要使用同一个流对象进行输入和输出，使用 `fstream` 非常方便。要打开 `fstream` 文件，必须指定文件打开模式，以告诉 C++ 文件将如何使用。文件模式列于表 13.1 中。

| 模式 | 说明 |
|---|---|
| `ios::in` | 以输入模式打开文件。 |
| `ios::out` | 以输出模式打开文件。 |
| `ios::app` | 将所有输出追加到文件末尾。 |
| `ios::ate` | 以输出模式打开文件。如果文件已存在，则移动到文件末尾。数据可以写入文件中的任何位置。 |
| `ios::trunc` | 如果文件已存在，则丢弃文件内容。（这是 `ios::out` 的默认操作。） |
| `ios::binary` | 以二进制输入和输出模式打开文件。 |

> 注意
> 某些文件模式也可以与 `ifstream` 和 `ofstream` 对象一起用于打开文件。例如，你可以使用 `ios::app` 模式与 `ofstream` 对象一起打开文件，以便向文件追加数据。但是，为了一致性和简单性，最好将文件模式与 `fstream` 对象一起使用。

> 注意
> 可以使用 `|` 运算符组合多个模式。这是一个按位包含 OR 运算符。有关更多详细信息，请参见附录 E。例如，要以追加数据的方式打开名为 `city.txt` 的输出文件，可以使用以下语句：
> `stream.open("city.txt", ios::out | ios::app);`

清单 13.8 给出了一个程序，该程序创建一个名为 `city.txt` 的新文件（第 11 行）并向文件写入数据。然后程序关闭文件并重新打开它以追加新数据（第 19 行），而不是覆盖它。最后，程序从文件中读取所有数据。

### 清单 13.8 AppendFile.cpp

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;
int main()
{
  fstream inout;
  // Create a file
  inout.open("city.txt", ios::out);
  // Write cities
  inout << "Dallas" << " " << "Houston" << " " << "Atlanta" << " ";
  inout.close();
  // Append to the file
  inout.open("city.txt", ios::out | ios::app);
  // Write cities
  inout << "Savannah" << " " << "Austin" << " " << "Chicago";
  inout.close();
  string city;
  // Open the file
  inout.open("city.txt", ios::in);
  while (!inout.eof()) // Continue if not end of file
  {
    inout >> city;
    cout << city << " ";
  }
  inout.close();
  return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_527_0.png)

该程序在第 8 行创建一个 `fstream` 对象，并在第 11 行使用文件模式 `ios::out` 以输出模式打开文件 `city.txt`。在第 14 行写入数据后，程序在第 16 行关闭流。

该程序使用同一个流对象在第 19 行以组合模式 `ios::out | ios::app` 重新打开文本文件。然后程序在第 22 行将新数据追加到文件末尾，并在第 24 行关闭流。

最后，该程序使用同一个流对象在第 29 行以输入模式 `ios::in` 重新打开文本文件。然后程序从文件中读取所有数据（第 30-34 行）。

- 13.9 如何打开文件以便向其中追加数据？
- 13.10 文件打开模式 `ios::trunc` 是什么？

## 13.6 测试流状态

函数 `eof()`、`fail()`、`good()` 和 `bad()` 可用于测试流操作的状态。

你已使用 `eof()` 函数和 `fail()` 函数来测试流的状态。C++ 在流中提供了几个用于测试流状态的其他函数。每个流对象包含一组充当标志的位。这些位值（0 或 1）指示流的状态。表 13.2 列出了这些位。

| 位 | 说明 |
|---|---|
| `ios::eofbit` | 当到达输入流末尾时设置。 |
| `ios::failbit` | 当操作失败时设置。 |
| `ios::hardfail` | 当发生不可恢复错误时设置。 |
| `ios::badbit` | 当尝试无效操作时设置。 |
| `ios::goodbit` | 如果前面的位都未设置，则设置。 |

I/O 操作的状态由这些位表示。直接访问这些位不方便。C++ 在 I/O 流对象中提供成员函数来测试它们。这些函数列于表 13.3 中。

| 函数 | 说明 |
|---|---|
| `eof()` | 如果设置了 `eofbit` 标志，则返回 `true`。 |
| `fail()` | 如果设置了 `failbit` 或 `hardfail` 标志，则返回 `true`。 |
| `bad()` | 如果设置了 `badbit`，则返回 `true`。 |
| `good()` | 如果设置了 `goodbit`，则返回 `true`。 |
| `clear()` | 清除所有标志。 |

清单 13.9 给出了检测流状态的示例。

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

void showState(const fstream&);

int main()
{
    fstream inout;

    // Create an output file
    inout.open("temp.txt", ios::out);
    inout << "Dallas";
    cout << "Normal operation (no errors)" << endl;
    showState(inout);
    inout.close();
}
```
