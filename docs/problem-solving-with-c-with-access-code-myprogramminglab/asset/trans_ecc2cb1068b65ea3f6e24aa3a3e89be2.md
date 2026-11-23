

## 自我测试练习

34. 假设 `ins` 是一个已通过成员函数 `open` 连接到文件的文件输入流。假设你的程序刚刚读取了文件中的最后一个字符。此时，`ins.eof()` 的值为 `true` 还是 `false`？

35. 编写一个名为 `text_to_screen` 的 void 函数定义，该函数具有一个名为 `file_stream` 的形参，类型为 `ifstream`。该函数的前置条件和后置条件如下：

```
//Precondition: The stream file_stream has been connected
//to a file with a call to the member function open.
//Postcondition: The contents of the file connected to
//file_stream have been copied to the screen character by
//character, so that the screen output is the same as the
//contents of the text in the file.
//(This function does not close the file.)
```

## 编程示例 编辑文本文件

本节讨论的程序是将文本编辑应用于文件的一个非常简单的示例。它可能被一家软件公司用于更新其广告材料。该公司一直在销售 C 编程语言的编译器，并最近推出了一系列 C++ 编译器。该程序可用于从现有的 C 广告材料自动生成 C++ 广告材料。该程序从包含关于 C 的赞美之词的广告文案的文件中读取输入，并在另一个文件中写入关于 C++ 的类似广告文案。包含 C 广告文案的文件名为 cad.dat，接收 C++ 广告文案的新文件名为 cplusad.dat。该程序如显示 6.8 所示。

该程序只是读取文件 cad.dat 中的每个字符，并将字符复制到文件 cplusad.dat。每个字符都原样复制，但当从输入文件读取大写字母 'C' 时，程序会将字符串 "C++" 写入输出文件。该程序假设，只要输入文件中出现字母 'C'，它就指代 C 编程语言；因此，这种更改正是生成更新后的广告文案所需的。

请注意，当程序从输入文件读取字符并将字符写入输出文件时，换行符会被保留。换行符 '\n' 被视为与其他任何字符一样。它使用成员函数 get 从输入文件中读取，并使用插入运算符 << 写入输出文件。我们必须使用成员函数 get 来读取输入。如果改用提取运算符 >> 来读取输入，程序将跳过所有空白字符，这意味着输入文件中不会读取任何空格和任何换行符 '\n'，因此它们不会被复制到输出文件。还请注意，成员函数 eof 用于检测输入文件的结束并结束 while 循环。

## 预定义字符函数

在文本处理中，你经常希望将小写字母转换为大写字母，或反之亦然。预定义函数 toupper 可用于将小写字母转换为大写字母。例如，toupper('a') 返回 'A'。如果传递给函数 toupper 的参数不是小写字母，则 toupper 只会原样返回该参数。因此，toupper('A') 也返回 'A'。函数 tolower 类似，只不过它将大写字母转换为其小写版本。

函数 toupper 和 tolower 位于头文件 cctype 的库中，因此任何使用这些函数或该库中任何其他函数的程序都必须包含以下 #include 指令：

```
#include <cctype>
```

## 显示 6.8 编辑文本文件（第 1 部分，共 2 部分）

```
1 //Program to create a file called cplusad.dat that is identical to the file
2 //cad.dat, except that all occurrences of 'C' are replaced by "C++".
3 //Assumes that the uppercase letter 'C' does not occur in cad.dat except
4 //as the name of the C programming language.
5
6 #include <fstream>
7 #include <iostream>
8 #include <cstdlib>
9 using namespace std;
10 void add_plus_plus(ifstream& in_stream, ofstream& out_stream);
11 //Precondition: in_stream has been connected to an input file with open.
12 //Postcondition: The contents of the file connected to in_stream have been
13 //copied into the file contents to out_stream, but with each 'C' replaced
14 //by "C++". (The files are not closed by this function.)
15
16 int main( )
17 {
18     ifstream fin;
19     ofstream fout;
20     cout << "Begin editing files.\n";
21     fin.open("cad.dat");
22     if (fin.fail( ))
   {
23      cout << "Input file opening failed.\n";
24      exit(1);
25   }
26   fout.open("cplusad.dat");
27   if (fout.fail())
28   {
29      cout << "Output file opening failed.\n";
30      exit(1);
31   }
32
33   add_plus_plus(fin, fout);
34   fin.close();
35   fout.close();
36   cout << "End of editing files.\n";
37   return 0;
38 }
39
40 void add_plus_plus(ifstream& in_stream, ofstream& out_stream)
41 {
42      char next;
43      in_stream.get(next);
44      while (!in_stream.eof())
45   {
46      if (next == 'C')
47         out_stream << "C++";
48      else
49         out_stream << next;
50      in_stream.get(next);
51   }
```

## cad.dat

（程序未更改。）

> C 是世界上最现代的编程语言之一。没有哪种语言像 C 这样多功能，使用 C 也很有趣。

## cplusad.dat

（程序运行后。）

> C++ 是世界上最现代的编程语言之一。没有哪种语言像 C++ 这样多功能，使用 C++ 也很有趣。

## 屏幕输出

> 开始编辑文件。
> 编辑文件结束。

显示 6.9 包含库 cctype 中一些最常用函数的描述。

如果参数是空白字符，函数 isspace 返回 true。

如果传递给 isspace 的参数不是空白字符，则 isspace 返回 false。因此，isspace(' ') 返回 true，而 isspace('a') 返回 false。

例如，以下代码读取以句号结尾的句子，并将所有空白字符替换为符号 '-' 后回显字符串：

```
char next;
do
{
    cin.get(next);
    if (isspace(next)) // True if the character in
        cout << ' ';    // next is whitespace
    else
        cout << next;
} while (next != '.');
```

例如，如果将以下输入给上面的代码：

Ahhdo be do.

然后它将产生以下输出：

Ahh---do-be-do.

## 陷阱 toupper 和 tolower 的返回值

在许多方面，C++ 将字符视为整数，类似于 int 类型的数字。每个字符都被分配一个数字，当字符存储在 char 类型的变量中时，放入计算机内存的是这个数字。在 C++ 中，你可以将 char 类型的值用作数字——例如，将其放入 int 类型的变量中。你也可以将 int 类型的数字存储在 char 类型的变量中（前提是数字不太大）。因此，char 类型既可用作字符的类型，也可用作小整数的类型。

通常你无需关心这一细节，只需将 char 类型的值视为字符，而不必担心其作为数字的用法。但是，在使用 cctype 中的函数时，这一细节可能很重要。函数 toupper 和 tolower 实际上返回 int 类型的值，而不是 char 类型的值；也就是说，它们返回我们认为它们返回的字符对应的数字，而不是字符本身。因此，以下代码不会输出字母 'A'，而是会输出分配给 'A' 的数字：

```
cout << toupper('a');
```

## 显示 6.9 cctype 中的一些预定义字符函数

| 函数 | 描述 | 示例 |
| :--- | :--- | :--- |
| `toupper(Char_Exp)` | 返回 `Char_Exp` 的大写版本。 | `char c = toupper('a');<br>cout << c;<br>Outputs: A` |
| `tolower(Char_Exp)` | 返回 `Char_Exp` 的小写版本。 | `char c = tolower('A');<br>cout << c;<br>Outputs: a` |
| `isupper(Char_Exp)` | 如果 `Char_Exp` 是大写字母，则返回 true；否则，返回 false。 | `if (isupper(c))<br>cout << c << c<br><< " isuppercase.";<br>else<br>cout << c<br><< " is not uppercase.";` |
| `islower(Char_Exp)` | 如果 `Char_Exp` 是小写字母，则返回 true；否则，返回 false。 | `char c = 'a';<br>if (islower(c))<br>cout << c << c<< " islowercase.";<br>Outputs: a is lowercase.` |
| `isalpha(Char_Exp)` | 如果 `Char_Exp` 是字母表中的字母，则返回 true；否则，返回 false。 | `char c = '5';<br>if (isalpha(c))<br>cout << c << c << " is a letter.";<br>else<br>cout << c<br><< " is not a letter.";<br>Outputs: 5 is not a letter.` |
| `isdigit(Char_Exp)` | 如果 `Char_Exp` 是 '0' 到 '9' 之间的数字之一，则返回 true；否则，返回 false。 | `if (isdigit('3'))<br>cout << "It's a digit.";<br>else<br>cout << "It's not a digit.";<br>Outputs: It's a digit.` |
| `isspace(Char_Exp)` | 如果 `Char_Exp` 是空白字符（例如空格或换行符），则返回 true；否则，返回 false。 | `//Skips over one "word" and<br>//sets c equal to the first<br>//whitespace character after<br>//the "word":<br>do<br>{<br>cin.get(c);<br>} while ( ! isspace(c));` |

