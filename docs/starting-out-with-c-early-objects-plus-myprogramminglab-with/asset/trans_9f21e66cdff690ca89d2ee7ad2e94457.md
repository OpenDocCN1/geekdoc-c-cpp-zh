

- 14. ______ 函数最多将一个字符串中的若干个字符复制到另一个字符串中。
- 15. ______ 函数返回将字符串转换为整数后的值。
- 16. ______ 函数返回将字符串转换为长整数后的值。
- 17. ______ 函数返回将字符串转换为双精度浮点数后的值。
- 18. ______ 函数将整数转换为字符串。

## Algorithm Workbench

- 19. 编写一个函数，其原型为

char lastChar(const char *str)

该函数以非空 C 字符串作为参数，并返回字符串中的最后一个字符。例如，调用 lastChar("abc") 将返回字符 c。

## Predict the Output

```
#include <iostream>
using namespace std;
int main()
{
    cout << ("hello")[1];
    return 0;
}
```

```
#include <iostream>
using namespace std;
int main()
{
    cout << *("hello");
    return 0;
}
```

```
#include <iostream>
using namespace std;
int main()
{
    cout << *("C++ is fun" + 5);
    return 0;
}
```

```
#include <iostream>
#include <string>
using namespace std;
int main()
{
    cout << string("fantastic").size();
    return 0;
}
```

```
#include <iostream>
#include <cstring>
using namespace std;
int main()
{
    cout << strcmp("a", "b");
    return 0;
}
```

```
25. #include <iostream>
using namespace std;
int main()
{
    if ("a" == "a")
        cout << "equal";
    else
        cout << "not equal";
    return 0;
}
```

```
26. #include <iostream>
#include <string>
using namespace std;
int main()
{
    string s(5, 'a');
    s.append(3, 'b');
    s.insert(6, "xyz");
    cout << s;
    return 0;
}
```

```
27. #include <iostream>
#include <cstring>
using namespace std;
int main()
{
    char name[20] = "abracadabra";
    strcpy(name + 4, "sion");
    cout << name;
    return 0;
}
```

```
28. #include <iostream>
#include <cstring>
using namespace std;
int main()
{
    char name[20] = "John ";
    strcat(name, "Smith");
    cout << name;
    return 0;
}
```

## Find the Errors

- 29. 以下每个程序或程序段都有错误。尽可能找出所有错误。

- A) char string[] = "Stop";
   if (isupper(string) == "STOP")
       exit(0);

- B) char numeric[5];
   int x = 123;
   numeric = atoi(x);

- C) char string1[] = "Billy";
   char string2[] = "Bob Jones";
   strcat(string1, string2);

- D) char x = 'a', y = 'a';
   if (strcmp(x, y) == 0)
       exit(0);

## Soft Skills

- 30. 你是新 C++ 标准标准化委员会的成员，桌面上有一项提案，建议从语言中删除 C 字符串，仅支持 C++ string 类。请说明你是反对还是支持该提案，并解释原因。

## Programming Challenges

### 1. 字数统计器

编写一个函数，接受一个 C 字符串作为参数，并返回字符串中包含的单词数。例如，如果字符串参数是 “Four score and seven years ago”，则该函数应返回数字 6。在程序中演示该函数，该程序提示用户输入一个字符串，然后将其传递给函数。字符串中的单词数应显示在屏幕上。

### 2. 每个单词的平均字母数

修改你为问题 1（字数统计器）编写的程序，使其还显示每个单词的平均字母数。

### 3. 句子大写化器

编写一个函数，接受一个 C 字符串作为参数，并将字符串中每个句子的首字符大写。例如，如果字符串参数是 “hello. my name is Joe. what is your name?”，则该函数应操作字符串使其包含 “Hello. My name is Joe. What is your name?”。在程序中演示该函数，该程序提示用户输入一个字符串，然后将其传递给函数。修改后的字符串应显示在屏幕上。

### 4. 元音和辅音

编写一个函数，接受一个 C 字符串作为其参数。该函数应计算字符串中出现的元音字母数量并返回该数量。

编写另一个函数，接受一个 C 字符串作为其参数。该函数应计算字符串中出现的辅音字母数量并返回该数量。

在程序中演示这两个函数，该程序执行以下步骤：

- 1. 提示用户输入一个字符串。
- 2. 程序显示以下菜单：
- A) 统计字符串中的元音字母数量
- B) 统计字符串中的辅音字母数量
- C) 统计字符串中的元音字母和辅音字母数量
- D) 输入另一个字符串
- E) 退出程序
- 3. 程序执行用户选择的操作，并重复，直到用户选择 E 以退出程序。

### 5. 名称排列器

编写一个程序，询问用户的名、中间名和姓。这些名称应存储在三个不同的字符数组中。然后，程序应在第四个数组中存储按以下方式排列的名称：姓，后跟一个逗号和一个空格，后跟名和一个空格，后跟中间名。例如，如果用户输入了 “Carol Lynn Smith”，则应在第四个数组中存储 “Smith, Carol Lynn”。在屏幕上显示第四个数组的内容。

### 6. 字符串中数字之和

编写一个程序，提示用户输入一系列没有任何分隔符的单个数字。将输入读取为 C 字符串或 string 对象。程序应显示字符串中所有单个数字的和。例如，如果用户输入 2514，则程序应显示 12，即 2、5、1 和 4 的和。程序还应显示字符串中最高和最低的数字。

### 7. 出现频率最高的字符

编写一个函数，接受指向 C 字符串的指针或 string 对象作为其参数。该函数应返回字符串中出现频率最高的字符。在完整程序中演示该函数。

### 8. replaceSubstring 函数

编写一个名为 replaceSubstring 的函数。该函数应接受三个 C 字符串或 string 对象参数。我们将它们称为 string1、string2 和 string3。它应在 string1 中搜索 string2 的所有出现。当它找到 string2 的一个出现时，应将其替换为 string3。例如，假设三个参数具有以下值：

string1: "the dog jumped over the fence"
string2: "he"
string3: "that"

使用这三个参数，该函数将返回值为 “that dog jumped over that fence” 的 string 对象。在完整程序中演示该函数。

### 9. 大小写操作器

编写一个带有三个函数的程序：upper、lower 和 flip。upper 函数应接受一个 C 字符串作为参数。它应遍历字符串中的所有字符，将每个字符转换为大写。lower 函数也应接受一个指向 C 字符串的指针作为参数。它应遍历字符串中的所有字符，将每个字符转换为小写。与 upper 和 lower 类似，flip 也应接受一个 C 字符串。在遍历字符串时，它应测试每个字符以确定其是大写还是小写。如果字符是大写，则应将其转换为小写。如果字符是小写，则应将其转换为大写。

通过在 main 函数中请求一个字符串，然后按以下顺序将其传递给这些函数来测试这些函数：flip、lower 和 upper。

### 10. 密码验证器

假设你正在开发一个要求用户输入自己密码的软件包。你的软件要求用户的密码满足以下标准：

- 密码长度应至少为六个字符。
- 密码应至少包含一个大写字母和一个小写字母。
- 密码应至少包含一个数字。

编写一个程序，要求输入密码，然后验证其是否满足上述标准。如果不满足，程序应显示一条消息，告诉用户原因。

### 11. 电话号码列表

编写一个程序，包含至少 10 个 string 对象的数组，用于存储人们的姓名和电话号码。你可以自行编写字符串或使用以下字符串：

- "Becky Warren, 678-1223"
- "Joe Looney, 586-0097"
- "Geri Palmer, 223-8787"
- "Lynn Presnell, 887-1212"
- "Holly Gaddis, 223-8878"
- "Sam Wiggins, 486-0998"
- "Bob Kain, 586-8717"
- "Tim Haynes, 586-7676"
- "Warren Gaddis, 223-9037"
- "Jean James, 678-4939"
- "Ron Palmer, 486-2783"

程序应提示用户输入要在数组中搜索的姓名或部分姓名。数组中与输入字符串匹配的任何条目都应显示。例如，如果用户输入 “Palmer”，则程序应显示列表中的以下姓名：

```
Geri Palmer, 223-8787
Ron Palmer, 486-2783
```

### 12. 支票编写器

编写一个程序，显示一张模拟支票。程序应提示用户输入日期、收款人姓名和支票金额。然后，它应显示一张模拟支票，其中美元金额拼写出来，如下所示：

```
Date: 12/24/2012

Pay to the Order of: John Phillips          $1920.85

One thousand nine hundred twenty and 85 cents
```

你可以假设金额不超过 $10000。请务必以固定点表示法格式化支票的数值，精度为两位小数。请务必始终显示小数点，即使数字为零或没有小数部分。在此程序中使用 C 字符串或 string 类对象。

