

## 使用 std::cout 将格式化数据写入控制台

std::cout，你用它写入标准输出流，可能是本书迄今为止使用最多的流。是时候重新审视 cout 并使用一些操纵符来更改对齐和显示数据的方式了。

## 使用 std::cout 更改显示数字格式

可以要求 cout 以十六进制或八进制表示法显示整数。清单 27.1 演示了如何使用 cout 以多种格式显示输入的数字。

### 输入

### 清单 27.1 使用 cout 和 <iomanip> 标志以十进制、八进制和十六进制格式显示整数

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
  cout << "Enter an integer: ";
  int input = 0;
  cin >> input;

  cout << "Integer in octal: " << oct << input << endl;
  cout << "Integer in hexadecimal: " << hex << input << endl;

  cout << "Integer in hex using base notation: ";
  cout << setiosflags(ios_base::hex | ios_base::showbase | ios_base::uppercase);
  cout << input << endl;

  cout << "Integer after resetting I/O flags: ";
  cout << resetiosflags(ios_base::hex | ios_base::showbase | ios_base::uppercase);
  cout << input << endl;

  return 0;
}
```

### 输出

输入一个整数：253
八进制整数：375
十六进制整数：fd
使用基数表示法的十六进制整数：0XFD
重置 I/O 标志后的整数：253

### 分析

本示例使用表 27.2 中介绍的操纵符来更改 cout 显示用户提供的同一整数对象 input 的方式。请注意第 10 行和第 11 行中 oct 和 hex 操纵符的用法。在第 14 行，你指示 setiosflags() 以十六进制显示数字，并使用大写字母，因此 cout 将整数输入 253 显示为 0XFD。第 18 行中使用的 resetiosflags() 的效果体现在：cout 再次以十进制表示法显示该整数。

将用于显示整数的进制更改为十进制的另一种方法如下：

```cpp
cout << dec << input << endl; // displays in decimal
```

还可以格式化 cout 显示 pi 等数字的方式：你可以使用定点表示法指定精度，以指示要显示的小数位数，也可以使用科学计数法显示数字。清单 27.2 演示了这些内容及更多内容。

### 输入

### 清单 27.2 使用 cout 以定点和科学计数法显示圆周率和圆的面积

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
  const double Pi = (double)22.0 / 7;
  cout << "Pi = " << Pi << endl;

  cout << endl << "Setting precision to 7: " << endl;
  cout << setprecision(7);
  cout << "Pi = " << Pi << endl;
  cout << fixed << "Fixed Pi = " << Pi << endl;
  cout << scientific << "Scientific Pi = " << Pi << endl;

  cout << endl << "Setting precision to 10: " << endl;
  cout << setprecision(10);
  cout << "Pi = " << Pi << endl;
  cout << fixed << "Fixed Pi = " << Pi << endl;
  cout << scientific << "Scientific Pi = " << Pi << endl;
  cout << endl << "Enter a radius: ";
  double radius = 0.0;
  cin >> radius;
  cout << "Area of circle: " << 2*Pi*radius*radius << endl;

  return 0;
}
```

### 输出

Pi = 3.14286

设置精度为 7：
Pi = 3.142857
定点 Pi = 3.1428571
科学计数法 Pi = 3.1428571e+000

设置精度为 10：
Pi = 3.1428571429e+000
定点 Pi = 3.1428571429
科学计数法 Pi = 3.1428571429e+000

输入半径：9.99
圆的面积：6.2731491429e+002

### 分析

输出演示了如何在第 10 行将精度提高到 7、在第 16 行提高到 10，从而更改 pi 值的显示方式。还请注意，操纵符 `scientific` 导致计算出的圆面积显示为 `6.2731491429e+002`。

## 使用 std::cout 对齐文本并设置字段宽度

你可以使用 `setw()` 等操纵符来设置字段宽度（以字符为单位）。然后，向流中插入的任何内容都将在指定宽度内右对齐。同样，你可以使用 `setfill()` 来确定在这种情况下填充空区域的字符，如清单 27.3 所示。

### 输入

### 清单 27.3 通过 `setw()` 设置字段宽度并使用 `setfill()` 操纵符设置填充字符

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
  cout << "Hey - default!" << endl;

  cout << setw(35); // set field width to 25 columns
  cout << "Hey - right aligned!" << endl;

  cout << setw(35) << setfill('*');
  cout << "Hey - right aligned!" << endl;

  cout << "Hey - back to default!" << endl;

  return 0;
}
```

### 输出

嘿 - 默认！
               嘿 - 右对齐！
***************嘿 - 右对齐！
嘿 - 回到默认！

### 分析

输出演示了在第 8 行向 cout 提供 setw(35) 以及在第 11 行将 setfill('*') 与 setw(35) 一起提供的效果。你会发现，后者导致文本前的空闲空间以 setfill() 指定的星号显示。

## 使用 std::cin 进行输入

std::cin 功能多样，使你能够将输入读入到老式平庸数据类型，例如 int、double 和 char*，你也可以使用 getline() 等方法从屏幕读取行或字符。

## 使用 std::cin 将输入读入老式平庸数据类型

你可以通过 cin 直接从标准输入馈送整数、双精度浮点数和字符。清单 27.4 演示了如何使用 cin 从用户那里读取简单数据类型。

### 输入

### 清单 27.4 使用 cin 将输入读入 int、将使用科学计数法的浮点数读入 double、以及将三个字母读入 char

```cpp
#include<iostream>
using namespace std;

int main()
{
  cout << "Enter an integer: ";
  int inputNum = 0;
  cin >> inputNum;

  cout << "Enter the value of Pi: ";
  double Pi = 0.0;
  cin >> Pi;

  cout << "Enter three characters separated by space: " << endl;
  char char1 = '\0', char2 = '\0', char3 = '\0';
  cin >> char1 >> char2 >> char3;

  cout << "The recorded variable values are: " << endl;
  cout << "inputNum: " << inputNum << endl;
  cout << "Pi: " << Pi << endl;
  cout << "The three characters: " << char1 << char2 << char3 << endl;

  return 0;
}
```

### 输出

输入一个整数：32
输入 Pi 的值：0.314159265e1
输入由空格分隔的三个字符：
c + +
记录的变量值为：
inputNum: 32
Pi: 3.14159
三个字符：c++

### 分析

清单 27.4 最有趣的部分在于，你使用指数表示法输入了 pi 的值，这在输出中有所体现，并且 cin 将该数据填入 double Pi。请注意，你可以在单行内填充三个字符变量，如第 15 行所示。

## 使用 std::cin::get 将输入读入 char* 缓冲区

正如 cin 允许你直接写入 int 一样，你也可以对 C 风格的 char 数组执行相同操作：

```cpp
cout << "Enter a line: " << endl;
char charBuf[10]; // can contain max 10 chars
cin >> charBuf; // Danger: user may enter more than 10 chars
```

向 C 风格字符串缓冲区写入数据时，非常重要的一点是不要超出缓冲区边界，以避免崩溃或安全漏洞。因此，读入 C 风格 char 缓冲区的更好方法如下：

```cpp
cout << "Enter a line: " << endl;
char charBuf[10] = {0};
cin.get(charBuf, 9); // stop inserting at the 9th character
```

清单 27.5 演示了将文本插入 C 风格缓冲区的这种更安全的方法。

### 输入

### 清单 27.5 将文本插入 char 缓冲区而不超出其边界

```cpp
#include<iostream>
#include<string>
using namespace std;

int main()
{
    cout << "Enter a line: " << endl;
    char charBuf[10];
    cin.get(charBuf, 10);
    cout << "charBuf: " << charBuf << endl;

    return 0;
}
```

### 输出

输入一行：
测试我是否可以越过缓冲区的边界
charBuf: Testing I

### 分析

如输出所示，在这种情况下，由于在第 8 行使用了 cin.get，你只将用户输入的前九个字符读入 char 缓冲区。这是处理给定长度缓冲区的最安全方法。

