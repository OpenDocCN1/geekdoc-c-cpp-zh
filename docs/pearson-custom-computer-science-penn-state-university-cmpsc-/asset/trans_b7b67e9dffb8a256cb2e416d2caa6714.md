
## 表 12

| 流操纵器 | 描述 |
|---|---|
| setw(n) | 建立一个宽度为 n 个空格的打印字段。 |
| fixed | 以定点表示法显示浮点数。 |
| showpoint | 即使没有小数部分，也会显示小数点和尾随零。 |
| setprecision(n) | 设置浮点数的精度。 |
| left | 使随后的输出左对齐。 |
| right | 使随后的输出右对齐。 |

## 检查点

- 17 编写带有流操纵器的 cout 语句，执行以下操作：
  - A) 在九个空格的字段中以两位小数精度显示数字 34.789。
  - B) 在五个空格的字段中以三位小数精度显示数字 7.0。
  - 应显示小数点和任何尾随零。
  - C) 以定点表示法显示数字 5.789e+12。
  - D) 在七个空格的字段中左对齐显示数字 67。

- 18 以下程序无法编译，因为各行已被打乱。

  ```
  #include <iostream>
  }
  cout << person << endl;
  string person = "Wolfgang Smith";
  int main()
  {
      cout << person << endl;
      }
  #include <iostream>
  return 0;
  cout << left;
  using namespace std;
  cout << setw(20);
  cout << right;
  ```

  当各行正确排列时，程序应显示以下内容：
  Wolfgang Smith
  Wolfgang Smith

  请按正确顺序重新排列各行。在计算机上输入、编译并运行该程序进行测试。

以下程序骨架要求输入角度（度数）并将其转换为弧度。最终输出的格式由你决定。

```
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    const double PI = 3.14159;
    double degrees, radians;

    cout << "Enter an angle in degrees and I will convert it\n";
    cout << " to radians for you: ";
    cin >> degrees;
    radians = degrees * PI / 180;
    // Display the value in radians left justified, in fixed
    // point notation, with 4 places of precision, in a field
    // 5 spaces wide, making sure the decimal point is always
    // displayed.
    return 0;
}
```

## 使用字符和 string 对象

概念：存在用于处理字符和 string 对象的特殊函数。

虽然可以使用 cin 配合 >> 运算符来输入字符串，但这可能会导致你需要注意的问题。当 cin 读取输入时，它会跳过并忽略任何前导空白字符（空格、制表符或换行符）。一旦遇到第一个非空白字符并开始读取，它将在遇到下一个空白字符时停止读取。程序 18 说明了此问题。

## 程序 18

```
// This program illustrates a problem that can occur if
// cin is used to read character data into a string object.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string name;
   string city;

   cout << "Please enter your name: ";
   cin >> name;
   cout << "Enter the city you live in: ";
   cin >> city;
   cout << "Hello, " << name << endl;
   cout << "You live in " << city << endl;
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

请输入您的姓名：Kate Smith [回车]
您居住的城市是：Hello, Kate
您居住在 Smith

请注意，用户从未有机会输入城市。在第一个输入语句中，当 cin 遇到 Kate 和 Smith 之间的空格时，它停止读取，仅将 Kate 存储为 name 的值。在第二个输入语句中，cin 使用了键盘缓冲区中找到的剩余字符，并将 Smith 存储为 city 的值。

为了解决此问题，你可以使用名为 getline 的 C++ 函数。getline 函数读取整行（包括前导空格和嵌入空格），并将其存储在 string 对象中。getline 函数如下所示，其中 cin 是我们正在读取的输入流，inputLine 是接收输入的 string 对象的名称。

```
getline(cin, inputLine);
```

程序 19 说明了使用 getline 函数。

## 程序 19

```
// This program demonstrates using the getline function
// to read character data into a string object.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string name;
   string city;

   cout << "Please enter your name: ";
   getline(cin, name);
   cout << "Enter the city you live in: ";
   getline(cin, city);

   cout << "Hello, " << name << endl;
   cout << "You live in " << city << endl;
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

请输入您的姓名：Kate Smith [回车]
您居住的城市是：Raleigh [回车]
Hello, Kate Smith
您居住在 Raleigh

## 输入字符

有时你只想读取单个字符的输入。例如，有些程序会显示一个供用户选择的菜单项列表。通常，选项由字母 A、B、C 等表示。用户通过键入一个字符来从菜单中选择一个项目。读取单个字符的最简单方法是使用 `cin` 和 `>>` 运算符，如程序 20 所示。

## 程序 20

```
// This program reads a single character into a char variable.
#include <iostream>
using namespace std;

int main()
{
   char ch;

   cout << "Type a character and press Enter: ";
   cin >> ch;
   cout << "You entered " << ch << endl;
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

键入一个字符并按回车： **A [回车]**
您输入了 A

## 使用 cin.get

然而，与字符串输入一样，有时使用 `cin >>` 读取字符无法达到你想要的效果。例如，由于它会跳过所有前导空白，因此无法使用 `cin >>` 仅输入一个空格或 `[回车]`。程序不会在 `cin` 语句之后继续，直到按下空格键、制表符键或 `[回车]` 键以外的某个字符为止。（输入此类字符后，程序继续到下一语句之前，仍必须按下 `[回车]` 键。）因此，要求用户“按 **回车** 键继续”的程序无法使用 `>>` 运算符仅读取 `[回车]` 键的按下。

在这种情况下，`cin` 对象有一个名为 `get` 的内置函数非常有用。由于 `get` 函数内置于 `cin` 对象中，我们说它是 `cin` 的 **_成员函数_**。`get` 成员函数读取单个字符，包括任何空白字符。如果程序需要存储正在读取的字符，`get` 成员函数可以以下列两种方式之一调用。在两个示例中，假设 `ch` 是正在读取字符的 `char` 变量的名称。

```
cin.get(ch);
ch = cin.get();
```

如果程序使用 cin.get 函数仅为了在按下 [回车] 键之前暂停屏幕，且不需要存储字符，则函数也可以这样调用：

```
cin.get();
```

程序 21 说明了使用 cin.get 函数的所有三种方式。

## 程序 21

```
1 // This program demonstrates three ways
2 // to use cin.get() to pause a program.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 char ch;
9
10 cout << "This program has paused. Press Enter to continue.";
11 cin.get(ch);
12 cout << "It has paused a second time. Please press Enter again.";
13 ch = cin.get();
14 cout << "It has paused a third time. Please press Enter again.";
15 cin.get();
16 cout << "Thank you!";
17 return 0;
18 }
```

### 程序输出（示例输入以粗体显示）

此程序已暂停。按回车键继续。 [回车]
它已第二次暂停。请再次按回车。 [回车]
它已第三次暂停。请再次按回车。 [回车]
谢谢！

## 混合使用 cin >> 和 cin.get

混合使用 cin >> 和 cin.get 可能会引起一个令人恼怒且难以查找的问题。例如，请参阅程序 22。

## 程序 22

```
1 // This program demonstrates a problem that occurs
2 // when you mix cin >> with cin.get().
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 char ch; // Define a character variable
9 int number; // Define an integer variable
10
```
