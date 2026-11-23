
## DISPLAY 8.2 C 字符串转整数（第 1 部分，共 2 部分）

```cpp
//Demonstrates the function read_and_clean.
#include <iostream>
#include <cstdlib>
#include <cctype>

void read_and_clean(int& n)
//Reads a line of input. Discards all symbols except the digits. Converts
//the C string to an integer and sets n equal to the value of this integer.

void new_line( );
//Discards all the input remaining on the current input line.
//Also discards the '\n' at the end of the line.

int main( )
{
    using namespace std;
    int n;
    char ans;
    do
    {
        cout << "Enter an integer and press Return: ";
        read_and_clean(n);
        cout << "That string converts to the integer " << n << endl;
        cout << "Again? (yes/no): ";
        cin >> ans;
        new_line( );
    } while (ans == 'y' || ans == 'Y');
    return 0;
}

//Uses iostream, cstdlib, and cctype:
void read_and_clean(int& n)
{
    using namespace std;
    const int ARRAY_SIZE = 6;
    char digit_string[ARRAY_SIZE];

    char next;
    cin.get(next);
    int index = 0;
    while (next != '\n')
    {
        if ((isdigit(next)) && (index < ARRAY_SIZE - 1))
        {
            digit_string[index] = next;
            index++;
        }
    }
}
```

## DISPLAY 8.2 C 字符串转整数（第 2 部分，共 2 部分）

```cpp
47         cin.get(next);
48     }
49     digit_string[index] = '\0';
50     n = atoi(digit_string);
51 }
52 //Uses iostream:
53 void new_line( )
54 {
55     using namespace std;
    //The rest of the definition of new_line is given in Display 6.7.
```

## 示例对话

请输入一个整数并按回车：$ 100
该字符串转换为整数 100
再来一次？(yes/no)：yes
请输入一个整数并按回车：100
该字符串转换为整数 100
再来一次？(yes/no)：yes
请输入一个整数并按回车：99%
该字符串转换为整数 99
再来一次？(yes/no)：yes
请输入一个整数并按回车：23% &&$ *12
该字符串转换为整数 23512
再来一次？(yes/no)：no

## DISPLAY 8.3 健壮输入函数（第 1 部分，共 2 部分）

```cpp
1 //Demonstration program for improved version of get_int.
2 #include <iostream>
3 #include <cstdlib>
4 #include <cctype>
5 void read_and_clean(int& n);
6 //Reads a line of input. Discards all symbols except the digits. Converts
7 //the C string to an integer and sets n equal to the value of this integer.
8 void new_line( );
9 //Discards all the input remaining on the current input line.
10 //Also discards the '\n' at the end of the line.
11 void get_int(int& input_number);
12 //Gives input_number a value that the user approves of.
```

## DISPLAY 8.3 健壮输入函数（第 2 部分，共 2 部分）

```cpp
int main( )
{
    using namespace std;
    int input_number;
    get_int(input_number);
    cout << "Final value read in = " << input_number << endl;
    return 0;
}
```

```cpp
//Uses iostream and read_and_clean:
void get_int(int& input_number)
{
    using namespace std;
    char ans;
    do
    {
        cout << "Enter input number: ";
        read_and_clean(input_number);
        cout << "You entered " << input_number
             << " Is that correct? (yes/no): ";
        cin >> ans;
        new_line( );
    } while (ans != 'y' && ans != 'Y');
}
```

//read_and_clean 的其余定义见显示 8.2。

```cpp
//Uses iostream:
void new_line( )
```

//new_line 的其余定义见显示 8.2。

## 示例对话

请输入数字：57
你输入了 57，是否正确？(yes/no)：no
请输入数字：77*5xa
你输入了 775，是否正确？(yes/no)：no
请输入数字：77
你输入了 77，是否正确？(yes/no)：no
请输入数字：775
你输入了 77，是否正确？(yes/no)：yes
最终读取的值 = 75

## 8.2 标准字符串类

> > 我努力捕捉你我说的每一句话、每一个词，并迅速将它们全部锁进我的文学仓库，因为它们可能会派上用场。
> > 安东·契诃夫，《海鸥》

在第 8.1 节中，我们介绍了 C 字符串。这些 C 字符串只是以空字符 '\0' 结尾的字符数组。要操作这些 C 字符串，你需要担心处理数组的所有细节。例如，当你想要向 C 字符串添加字符而数组中没有足够空间时，你必须创建另一个数组来容纳这个更长的字符串。简而言之，C 字符串要求程序员跟踪 C 字符串在内存中存储的所有底层细节。这需要大量额外工作，也是程序员错误的来源。最新的 ANSI/ISO C++ 标准规定，C++ 现在也必须有一个 string 类，允许程序员将字符串视为基本数据类型，而无需担心实现细节。在本节中，我们将向你介绍这种 string 类型。

### 标准类 string 简介

类 string 定义在名为 <string> 的库中，定义放置在 std 命名空间中。因此，要使用类 string，你的代码必须包含以下内容（或大致等价的内容）：

```cpp
#include <string>
using namespace std;
```

类 string 允许你将字符串值和字符串表达式非常像简单类型的值来处理。你可以使用 = 运算符将值赋给字符串变量，并可以使用 + 符号连接两个字符串。例如，假设 s1、s2 和 s3 是 string 类型的对象，且 s1 和 s2 都有字符串值。那么 s3 可以设置为 s1 中的字符串值后跟 s2 中的字符串值的连接，如下所示：

+ 运算符执行连接

```cpp
s3 = s1 + s2;
```

s3 为其新字符串值过小的危险不存在。如果 s1 和 s2 的长度之和超过 s3 的容量，则会自动为 s3 分配更多空间。

如前所述，引号字符串实际上是 C 字符串，因此它们不严格属于 string 类型。但是，C++ 提供了将引号字符串自动转换为 string 类型值的机制。因此，你可以使用引号字符串，就好像它们是 string 类型的字面值一样，我们（以及大多数其他人）也常常将引号字符串称为 string 类型的值。例如，

```cpp
s3 = "Hello Mom!";
```

这行将字符串变量 s3 的值设置为一个字符串对象，该对象具有与 C 字符串 "Hello Mom!" 相同的字符。

类 string 具有一个默认构造函数，用于将字符串对象初始化为空字符串。类 string 还有一个第二个构造函数，它接受一个参数，该参数是标准 C 字符串，因此可以是引号字符串。第二个构造函数将字符串对象初始化为表示与其 C 字符串参数相同字符串的值。例如。

```cpp
string phrase;
string noun("ants");
```

第一行声明字符串变量 phrase 并将其初始化为空字符串。第二行声明 noun 为 string 类型，并将其初始化为等效于 C 字符串 "ants" 的字符串值。大多数程序员在随意说话时会说 "noun 被初始化为 "ants""，但这里确实存在类型转换。引号字符串 "ants" 是 C 字符串，而不是 string 类型的值。变量 noun 接收一个字符串值，该值具有与 "ants" 相同的字符且顺序与 "ants" 相同，但该字符串值不是以空字符 '\0' 结尾。至少在理论上，你不知道也不关心 noun 的字符串值是存储在数组中还是其他数据结构中。

声明字符串变量和调用构造函数有一种替代表示法。以下两行完全等价：

```cpp
string noun("ants");
string noun = "ants";
```

关于类 string 的这些基本细节在显示 8.4 中有所说明。请注意，如这里所示，你可以使用运算符 << 输出字符串值。

考虑显示 8.4 中的以下行：

```cpp
phrase = "I love " + adjective + " " + noun + "!";
```

将 C 字符串常量转换为 string 类型

C++ 必须做大量工作，以便你能以这种简单自然的方式连接字符串。字符串常量 "I love" 不是 string 类型的对象。像 "I love" 这样的字符串常量存储为 C 字符串（换句话说，作为以空字符结尾的字符数组）。当 C++ 将 "I love" 视为 + 的参数时，它会找到适用于诸如 "I love" 这样的值的 + 的定义（或重载）。+ 运算符有重载版本，左侧是 C 字符串且右侧是 string，也有相反的位置。甚至还有一个版本，+ 的两侧都是 C 字符串，并返回一个 string 对象作为值。当然，还有你预期的重载，两个操作数都是 string 类型。

C++ 其实不需要为 + 提供所有这些重载情况。如果没有提供这些重载，C++ 会查找能够执行类型转换的构造函数，以将 C 字符串 "I love" 转换为适用 + 的值。在这种情况下，带有一个 C 字符串参数的构造函数将执行这样的转换。但是，这些额外的重载大概更高效。

类 string 通常被视为 C 字符串的现代替代品。但是，在 C++ 中，当你使用类 string 进行编程时，你不容易避免同时使用 C 字符串。
