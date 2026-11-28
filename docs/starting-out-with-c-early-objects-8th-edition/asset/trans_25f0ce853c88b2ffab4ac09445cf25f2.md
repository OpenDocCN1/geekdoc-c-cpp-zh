

- 12.2 4

- 12.3 祝你愉快
- 美好的一天

- 12.4 strcpy(composer, "Beethoven");

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main()
{
   char place[] = "The Windy City";
   if (strstr(place, "Windy"))
      cout << "Windy found.\n";
   else
      cout << "Windy not found.\n";
   return 0;
}
```

- 12.6 A) 负数
- B) 负数
- C) 负数
- D) 正数

```cpp
if (strcmp(iceCream, "Chocolate") == 0)
   cout << "Chocolate: 9 fat grams.\n";
else if (strcmp(iceCream, "Vanilla") == 0)
   cout << "Vanilla: 10 fat grams.\n";
else if (strcmp(iceCream, "Pralines and Pecan") == 0)
   cout << "Pralines and Pecan: 14 fat grams.\n";
else
   cout << "That's not one of our flavors!\n";
```

| 函数 | 描述 |
| --- | --- |
| atoi | 接受一个 C 字符串作为参数。该函数将字符串转换为整数并返回该值。 |
| atol | 接受一个 C 字符串作为参数。该函数将字符串转换为长整数并返回该值。 |
| atof | 接受一个 C 字符串作为参数。该函数将字符串转换为双精度浮点数并返回该值。 |
| itoa | 将整数转换为 C 字符串。第一个参数是整数。结果将存储在第二个参数指向的位置。第三个参数是一个整数。它指定转换后的整数应以何种进制表示。（8 = 八进制，10 = 十进制，16 = 十六进制，等等。） |

- 12.9 num = atoi("10");

- 12.10 num = atol("10000");

- 12.11 num = atof("7.2389");

- 12.12 itoa(127, strValue, 10);

- 12.13 汤姆·塔尔伯特试图乘火车
- 多姆·达尔伯特晾干了排水管

## 第 13 章

- 13.1 istream、istringstream 和 ifstream

- 13.2 ostream、ostringstream 和 ofstream

- 13.3 用于指定文件打开模式。

- 13.4 尽早关闭文件而非拖延，可以释放操作系统资源，并防止在发生异常终止时丢失写入文件的数据。

- 13.5 ios::app

- 13.6 ios::trunc

- 13.7 将创建一个指定名称的新文件并以输出模式打开。

- 13.8 文件内容将被丢弃，文件以输出模式打开。

```cpp
int a, b;
cout << "Enter two octal numbers " ;
cin >> oct >> a >> b;
cout << "The octal sum is " << oct << a + b;
```

```cpp
int a, b;
cout << "Enter hexadecimal numbers" ;
cin >> hex >> a >> b;
cout << "The hexadecimal sum is " << hex << a + b << endl;
cout << "The decimal sum is " << dec << a + b;
```

```cpp
fstream fileObj("myfile.txt", ios::in);
```

```cpp
#include <cstdlib>
#include <iostream>
#include <iomanip>

using namespace std;

int main(int argc, char** argv)
{
    const int SIZE = 5;
    string names[SIZE] = {"Alfonso", "Bella", "Clinton",
                          "Dave", "Elaine"};
    int numbers[SIZE] = {12, 56, 23, -45, 9};

    for (int k = 0; k < SIZE; k++)
    {
        cout << left << setw(20) << names[k]
             << right << setw(10) << numbers[k] << endl;
    }
    return 0;
}
```

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    fstream outFile;
    outFile.open("output.txt", ios::out);
    outFile << "Today is the first day\n";
    outFile << "of the rest of your life.\n";
    return 0;
}
```

当遇到文件末尾时，它会报告。

- 运行
- 斯波特
- 运行
- 看
- 斯波特
- 运行

>> 运算符将空白字符视为分隔符且不读取它们。getline() 成员函数会读取空白字符。

getline 函数读取一行文本；get 函数读取一个字符。

将一个字符写入文件。

- 1e+002 1.7 8.6 7.8 5.1

```cpp
#include <cstdlib>
#include <iostream>
#include <fstream>
#include <cctype> // Needed for toupper
using namespace std;
int main()
{
    cout << "This program allows you to add names and phone\n";
    cout << "numbers to phones.dat.\n";
    fstream namesFile("phones.dat", ios::out|ios::app);
    if (!namesFile){ cout << "Error "; return 1;}
    string name, phone;
    char add;
    do
    {
    cout << "Do you wish to add an entry? ";
    cin >> add;
    cin.ignore();
    if (toupper(add) == 'Y')
    {
    cout << "Name: ";
    getline(cin, name);
    namesFile << name << " ";
    cout << "Phone Number: ";
    getline(cin, phone);
    namesFile << phone << endl;
    }
} while (toupper(add) == 'Y');
namesFile.close();
return 0;
}
```

- 13.21
```cpp
#include <cstdlib>
#include <iostream>
#include <fstream>

using namespace std;

int main(int argc, char** argv)
{
   fstream data1("data1.txt", ios::in);
   fstream data2("data2.txt", ios::in);
   fstream data3("data3.txt", ios::out);
   if (!data1 || !data2 || !data3)
   {
      cout << "Trouble opening files.";
      return 1;
   }

   for (char ch = data1.get(); ch != EOF; ch = data1.get())
      data3.put(ch);
   data1.close();
   for (char ch = data2.get(); ch != EOF; ch = data2.get())
      data3.put(ch);
   data2.close();
   data3.close();

   return 0;
}
```

- 13.22 字符表示："479"
- ASCII 码：52 55 57

- 13.23 << 运算符将文本写入文件。write 成员函数将二进制数据写入文件。

- 13.24 第一个参数是要写入文件的内存部分的起始地址。第二个参数是要写入的项目的大小（以字节为单位）。

- 13.25 第一个参数是存储从文件读取的信息的内存部分的起始地址。第二个参数是要读取的项目的大小（以字节为单位）。

- 13.26 字段是关于单个项目的单独信息。记录由字段组成，是关于单个项目的完整信息集。

- 13.27 file.write(reinterpret_cast<char*>(&cust), sizeof(cust));

- 13.28 seekg 移动文件的读取位置（用于输入），seekp 移动文件的写入位置（用于输出）。

- 13.29 tellg 报告文件的读取位置，tellp 报告文件的写入位置。

- 13.30 ios::beg 偏移量从文件开头开始计算
- ios::end 偏移量从文件末尾开始计算
- ios::curr 偏移量从当前位置开始计算

- 13.31 0

- 13.32 file.seekp(100L, ios::beg);
  将写入位置移动到距文件开头第 101 个字节（字节 100）。
- file.seekp(-10L, ios::end);
  将写入位置移动到距文件末尾 10 字节处。
- file.seekp(-25L, ios::cur);
  将写入位置从当前位置向后移动 25 字节。
- file.seekp(30L, ios::cur);
  将写入位置从当前位置向前移动 30 字节。

- 13.33 file.open("info.dat", ios::in | ios::out);
  输入和输出
- file.open("info.dat", ios::in | ios::app);
  输入和输出。输出将追加到文件末尾。
- file.open("info.dat", ios::in | ios::out | ios::ate);
  输入和输出。如果文件已存在，程序会立即跳转到文件末尾。
- file.open("info.dat", ios::in | ios::out | ios::binary);
  输入和输出，二进制模式

## 第 14 章

- 14.1 可以不使用递归即可求解的问题的一种简单情况。
- 14.2 函数调用自身且没有停止方式。这会产生无限递归。
- 14.3 10
- 14.4 在直接递归中，递归函数调用自身。在间接递归中，函数 A 调用函数 B，而函数 B 又调用函数 A。

## 第 15 章

- 15.1 设 p 为指向继承层次结构中某个类的对象 ob 的指针。通常，p 将是某个基类 B 的指针，而对象 ob 将是从 B 派生的类 D 的实例。设 f 为 B 的成员函数，并在 D 中被重写。如果进行调用 p->f()，静态绑定将调用类 B 中的 f 版本。静态绑定将根据指针的类型选择要调用的函数，并在编译时完成。动态绑定将等到运行时，并选择 D（即对象所属类）中的 f 版本。

- 15.2 动态地

- 15.3 1 5

- 15.4 2 2

- 15.5 2 1

- 15.6 2

- 15.7 函数体被替换为 = 0；

- 15.8 它不能用于实例化对象。

- 15.9 A) 不可访问 B) 受保护 C) 受保护 D) 不可访问 E) 受保护 F) 公有 G) 私有 H) 受保护 I) 公有

## 第 16 章

- 16.1 try 块包含一个或多个可能直接或间接抛出异常的语句。catch 块包含处理或响应异常的代码。

- 16.2 整个程序将中止执行。

- 16.3 每个异常必须是不同的类型。参数与异常数据类型匹配的 catch 块处理该异常。

- 16.4 在 try/catch 结构之后的第一条语句处

- 16.5 通过为异常类添加一个成员变量，并将所需信息存储在该变量中。throw 语句创建异常类的一个实例，该实例必须由 catch 语句捕获。随后，catch 块可以检查该成员变量的内容。

- 16.6 当它遇到对函数的调用时

```cpp
template <class T>
int minPosition(T arr[], int size)
{
    int minPos = 0;
    for (int k = 1; k < size; k++)
    {
        if (arr[k] < arr[minPos])
            minPos = k;
    }
    return minPos;
}
```
