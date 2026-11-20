

### NOTE

当你使用输入设备（例如键盘）输入 C 字符串时，除非双引号是字符串的一部分，否则不需要在其周围包含双引号。例如，C 字符串 "Hello" 输入为 Hello。

回顾一下，提取运算符 `>>` 会跳过所有前导空白字符，并在发现第一个空白字符或无效数据时立即停止将数据读入当前变量。因此，包含空格的 C 字符串无法使用提取运算符 `>>` 读取。例如，如果名和姓之间用空格分隔，则无法将它们读入 `name`。

如何将包含空格的 C 字符串输入到字符数组中？再次，函数 `get` 来解救。回顾一下，函数 `get` 用于读取字符数据。到目前为止，你使用过的函数 `get` 的形式（第 3 章）只读取单个字符。但是，函数 `get` 也可以用于读取字符串。要读取 C 字符串，你使用带有两个参数的函数 `get` 的形式。第一个参数是 C 字符串变量；第二个参数指定要读入字符串变量的字符数。

要读取 C 字符串，`get` 函数的一般形式（语法）连同输入流变量（例如 `cin`）如下：

```
cin.get(str, m + 1);
```

该语句将接下来的 `m` 个字符，或直到找到换行符 `'\n'` 为止的所有字符，存储到 `str` 中。换行符不会存储在 `str` 中。如果输入的 C 字符串少于 `m` 个字符，则读取在换行符处停止。

考虑以下语句：

```
char str[31];
cin.get(str, 31);
```

如果输入是：

William T. Johnson

则 "William T. Johnson" 存储在 `str` 中。假设输入是：

Hello there. My name is Mickey Blair.

这是一个长度为 37 的字符串。因为 `str` 最多可以存储 30 个字符，所以 C 字符串 "Hello there. My name is Mickey" 存储在 `str` 中。

现在，假设我们有以下语句：

```
char str1[26];
char str2[26];
char discard;
```

和两行输入：

Summer is warm.
Winter will be cold.

此外，假设我们想将第一个 C 字符串存储在 `str1` 中，第二个 C 字符串存储在 `str2` 中。`str1` 和 `str2` 都可以存储长度最多为 25 个字符的 C 字符串。因为第一行的字符数为 15，读取在 `'\n'` 处停止。现在换行符仍留在输入缓冲区中，必须手动丢弃。因此，你必须读取并丢弃第一行末尾的换行符，才能将第二行存储到 `str2` 中。以下语句序列将第一行存储到 `str1`，第二行存储到 `str2`。

```
cin.get(str1, 26);
cin.get(discard);
cin.get(str2, 26);
```

要读取并存储一行输入（包括空白字符），你也可以使用流函数 `getline`。假设你有以下声明：

```
char textLine[100];
```

以下语句将读取并存储接下来的 99 个字符，或直到换行符，存入 `textLine`。空字符将自动附加为 `textLine` 的最后一个字符。

```
cin.getline(textLine, 100);
```

## String Output

C 字符串的输出是允许对数组进行聚合操作的另一个地方。你可以使用输出流变量（例如 `cout`）连同插入运算符 `<<` 来输出 C 字符串。例如，语句：

```
cout << name;
```

将 `name` 的内容输出到屏幕上。插入运算符 `<<` 将继续写入 `name` 的内容，直到找到空字符。因此，如果 `name` 的长度为 4，上述语句仅输出四个字符。如果 `name` 不包含空字符，则你会看到奇怪的输出，因为插入运算符将继续输出 `name` 相邻内存中的数据，直到找到 `'\0'`。例如，请参见以下程序的输出。（请注意，在你的计算机上，你可能会得到不同的输出。）

```
#include <iostream>
using namespace std;
int main()
{
    char name[5] = {'a', 'b', 'c', 'd', 'e'};
    int x = 50;
    int y = -30;
    cout << name << endl;
    return 0;
}
```

### Output:

```
abcde@@@@@@@@@@@o@►: I
```

## Specifying Input/Output Files at Execution Time

在第 3 章中，你学习了如何从文件读取数据。在后续章节中，输入文件的名称包含在 `open` 语句中。这样做，程序始终从同一个输入文件接收数据。在实际应用中，数据可能实际上在多个地点收集并存储在单独的文件中。此外，为了比较目的，有人可能希望分别处理每个文件，然后将输出存储在单独的文件中。为了高效完成此任务，用户更倾向于在执行时而不是在编程代码中指定输入和/或输出文件的名称。C++ 允许用户这样做。

考虑以下语句：

```
ifstream infile;
ofstream outfile;

char fileName[51];    //assume that the file name is at most
                        //50 characters long
```

以下语句提示并允许用户在执行时指定输入和输出文件：

```
cout << "Enter the input file name: ";
cin >> fileName;

infile.open(fileName);    //open the input file
.
.
.
cout << "Enter the output file name: ";
cin >> fileName;

outfile.open(fileName);   //open the output file
```

本章稍后给出的编程示例：代码检测，进一步说明了如何在程序执行期间指定输入和输出文件的名称。

## string Type and Input/Output Files

在第 7 章中，我们讨论了数据类型 `string`。我们现在想指出，`string` 类型的值（即字符串）不是以空字符结尾的。`string` 类型的变量也可以用于读取和存储输入/输出文件的名称。但是，函数 `open` 的参数必须是以空字符结尾的字符串——即 C 字符串。因此，如果我们使用 `string` 类型的变量读取输入/输出文件的名称，然后使用此变量打开文件，则该变量的值必须（首先）转换为 C 字符串（即以空字符结尾的字符串）。头文件 `string` 包含函数 `c_str`，它将 `string` 类型的值转换为以空字符结尾的字符数组（即 C 字符串）。使用函数 `c_str` 的语法是：

```
strVar.c_str()
```

其中 `strVar` 是 `string` 类型的变量。

以下语句说明了如何在程序执行期间使用 `string` 类型的变量读取输入/输出文件的名称并打开这些文件：

```
ifstream infile;
string fileName;
cout << "Enter the input file name: ";
cin >> fileName;
infile.open(fileName.c_str()); //open the input file
```

当然，你还必须在程序中包含头文件 `string`。输出文件有类似的约定。

## Parallel Arrays

如果两个（或更多）数组的对应组件包含相关信息，则称它们为并行数组。

假设你需要跟踪学生的课程成绩及其 ID 号，以便在学期末张贴成绩。此外，假设一个班级最多有 50 名学生，他们的 ID 长度为 5 位数。因为可能有 50 名学生，你需要 50 个变量来存储学生的 ID 和 50 个变量来存储他们的成绩。你可以声明两个数组：`studentId` 类型为 `int`，`courseGrade` 类型为 `char`。每个数组有 50 个组件。此外，`studentId[0]` 和 `courseGrade[0]` 将存储第一个学生的 ID 和课程成绩，`studentId[1]` 和 `courseGrade[1]` 将存储第二个学生的 ID 和课程成绩，依此类推。

```
int studentId[50];
char courseGrade[50];
```

声明这两个数组。

假设你需要将数据输入到这些数组中，并且数据以以下形式存储在文件中：

```
studentId courseGrade
```

例如，示例数据集是：

```
23456 A
86723 B
22356 C
92733 B
11892 D
.
.
.
```

假设输入文件使用 `ifstream` 变量 `infile` 打开。因为每个数组的大小为 50，最多可以将 50 个元素存储到每个数组中。此外，班级中可能少于 50 名学生。因此，

