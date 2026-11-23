

## 操纵符

操纵符是一种以非传统方式调用的函数。进而，操纵符函数调用一个成员函数。操纵符放置在插入运算符 << 之后，就像操纵符函数调用是一个要输出的项目一样。与传统函数一样，操纵符可能带有参数，也可能不带参数。我们已经见过一个操纵符，endl。在本小节中，我们将讨论两个名为 setw 和 setprecision 的操纵符。

操纵符 setw 和成员函数 width（你已经见过）的作用完全相同。你通过在插入运算符 << 之后编写 setw 操纵符来调用它，就像它要被发送到输出流一样，这进而调用成员函数 width。例如，以下内容输出数字 10、20 和 30，使用指定的字段宽度：

```cpp
cout << "Start" << setw(4) << 10
<< setw(4) << 20 << setw(6) << 30;
```

前面的语句将产生以下输出：

```
Start 10 20 30
```

（10 前面有两个空格，20 前面有两个空格，30 前面有四个空格。）

操纵符 setprecision 的作用与成员函数 precision（你已经见过）完全相同。但是，对 setprecision 的调用写在插入运算符 << 之后，方式与调用 setw 操纵符类似。例如，以下内容输出列出的数字，使用 setprecision 调用所指示的小数点后位数：

```cpp
cout.setf(ios::fixed);
cout.setf(ios::showpoint);
cout << "$" << setprecision(2) << 10.3 << endl
<< "$" << 20.5 << endl;
```

上面的语句将产生以下输出：

```
$10.30
$20.50
```

当你使用操纵符 setprecision 设置小数点后的位数时，就像成员函数 precision 的情况一样，该设置将保持有效，直到你通过另一次对 setprecision 或 precision 的调用将其重置为其他数字。

要使用操纵符 setw 或 setprecision 中的任何一个，你必须在程序中包含以下指令：

```cpp
#include <iomanip>
```

你的程序还应包含以下内容：

```cpp
using namespace std;
```

## 自我测试练习

12. 执行以下行时会产生什么输出（假设这些行嵌入在带有适当包含指令的完整正确程序中）？

```cpp
cout << "\n";
cout.width(5);
cout << 123
<< "\n" << 123 << "\n" << endl;
cout << "\n" << setw(5) << 123
<< "\n" << 123 << "\n" << endl;
```

13. 执行以下行时会产生什么输出（假设这些行嵌入在带有适当包含指令的完整正确程序中）？

```cpp
cout << "\n" << setw(5) << 123;
cout.setf(ios::left);
cout << "\n" << setw(5) << 123;
cout.setf(ios::right);
cout << "\n" << setw(5) << 123 << "\n" << endl;
```

14. 执行以下行时会产生什么输出（假设这些行嵌入在带有适当包含指令的完整正确程序中）？

```cpp
cout << "\n" << setw(5) << 123 << "\n"
<< 123 << "\n" << endl;
cout.setf(ios::showpos);
cout << "\n" << setw(5) << 123 << "\n"
<< 123 << "\n" << endl;
cout.unsetf(ios::showpos);
cout.setf(ios::left);
cout << "\n" << setw(5) << 123 << "\n"
<< setw(5) << 123 << "\n" << endl;
```

15. 执行以下行时会向文件 stuff.dat 发送什么输出（假设这些行嵌入在带有适当包含指令的完整正确程序中）？

```cpp
ofstream fout;
fout.open("stuff.dat");
fout << "\n" << setw(5) << 123 << "\n"
<< 123 << "\n" << endl;
fout.setf(ios::showpos);
fout << "\n" << setw(5) << 123 << "\n"
<< 123 << "\n" << endl;
fout.unsetf(ios::showpos);
fout.setf(ios::left);
fout << "\n" << setw(5) << 123 << "\n"
<< setw(5) << 123 << "\n" << endl;
```

16. 执行以下行时会产生什么输出（假设该行嵌入在带有适当包含指令的完整正确程序中）？

```cpp
cout << "\n" << setw(3) << 12345 << "\n" << endl;
```

17. 在格式化输出中，以下标志常量与流成员函数 setf 一起使用。每个有什么效果？

- a. ios::fixed
- b. ios::scientific
- c. ios::showpoint
- d. ios::showpos
- e. ios::right
- f. ios::left

18. 以下是一个从 infile.dat 读取输入并将输出发送到 outfile.dat 的代码段。需要做哪些更改才能使输出发送到屏幕？（输入仍应来自 infile.dat。）

```cpp
//Problem for Self Test. Copies three int numbers
//between files.
#include <fstream>
int main()
{
    using namespace std;

    ifstream instream;
    ofstream outstream;

    instream.open("infile.dat");
    outstream.open("outfile.dat");
    int first, second, third;
    instream >> first >> second >> third;
    outstream << "The sum of the first 3" << endl
    << "numbers in infile.dat is " << endl
    << (first + second + third) << endl;
    instream.close();
    outstream.close();
    return 0;
}
```

### 流参数必须按引用传递

## 作为函数参数的流

流可以作为函数的参数。唯一的限制是函数形式参数必须是按引用传递。流参数不能是按值传递的参数。例如，显示 6.6 中的函数 make_neat 有两个流参数：一个是 ifstream 类型，用于连接到输入文件的流；另一个是 ofstream 类型，用于连接到输出文件的流。我们将在接下来的两个小节中讨论显示 6.6 中程序的其他特性。

## 编程提示 检查文件结束

> 这就全部了，没有更多了。
>
> 埃塞尔·巴里摩尔（1879–1959）

当你编写一个从文件读取输入的程序时，你通常希望程序读取文件中的所有数据。例如，如果文件包含数字，你可能希望程序计算文件中所有数字的平均值。由于你可能在不同时间使用不同的数据文件运行程序，程序不能假设它知道文件中有多少个数字。你希望编写程序，使其从文件中不断读取数字，直到没有更多数字可读为止。如果 in_stream 是连接到输入文件的流，那么计算此平均值的算法可以如下说明：

```
double next, sum = 0;
int count = 0;
while (There are still numbers to be read)
{
    in_stream >> next;
    sum = sum + next;
    count++;
}
```

平均值是 sum / count。

此算法几乎已经是 C++ 代码了，但我们仍必须用 C++ 表达以下测试：

```
(There are still numbers to be read)
```

即使乍一看可能不正确，表达上述测试的一种方法如下：

```
(in_stream >> next)
```

因此，前面的算法可以重写为以下 C++ 代码（加上最后一行伪代码，这里不是问题所在）：

## 显示 6.6 格式化输出（第 1 部分，共 2 部分）

```cpp
//Illustrates output formatting instructions.
//Reads all the numbers in the file rawdata.dat and writes the numbers
//to the screen and to the file neat.dat in a neatly formatted way.
#include <iostream>
#include <fstream>
#include <cstdlib>
#include <iomanip>
using namespace std;
void make_neat(ifstream& messy_file, ofstream& neat_file,
    int number_after_decimalpoint, int field_width);
//Precondition: The streams messy_file and neat_file have been connected
//to files using the function open.
//Postcondition: The numbers in the file connected to messy_file have been
//written to the screen and to the file connected to the stream neat_file.
//The numbers are written one per line, in fixed-point notation (that is, not in
//e-notation), with number_after_decimalpoint digits after the decimal point;
//each number is preceded by a plus or minus sign and each number is in a field
//of width field_width. (This function does not close the file.)

int main( )
{
    ifstream fin;
    ofstream fout;

    fin.open("rawdata.dat");
    if (fin.fail( ))
    {
        cout << "Input file opening failed.\n";
        exit(1);
    }

    fout.open("neat.dat");
    if (fout.fail( ))
    {
        cout << "Output file opening failed.\n";
        exit(1);
    }

    make_neat(fin, fout, 5, 12);

    fin.close( );
    fout.close( );

    cout << "End of program.\n";
    return 0;
}
```

