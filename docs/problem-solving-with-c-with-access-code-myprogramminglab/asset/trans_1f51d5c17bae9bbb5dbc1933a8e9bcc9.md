

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_341_0.png)

函数名 close 与 open 类似。类 ifstream 和 ofstream 各自都有一个名为 close 的成员函数。它们都“关闭文件”，但关闭方式不同，因为文件的打开和操作方式不同。我们将在本章后面讨论类 ifstream 和 ofstream 的更多成员函数。

## 编程提示 检查文件是否成功打开

调用 open 可能出于多种原因而不成功。例如，如果你打开一个输入文件，但不存在你指定的外部名称的文件，那么调用 open 将失败。在这种情况下，你可能不会收到错误消息，而程序可能只是继续执行一些意外的操作。因此，你应该始终在调用 open 后跟随一个测试，以查看调用 open 是否成功，并在调用 open 不成功时结束程序（或采取其他适当措施）。

### 成员函数 fail

你可以使用名为 fail 的成员函数来测试流操作是否失败。类 ifstream 和 ofstream 各自都有一个 fail 成员函数。fail 函数不接受参数并返回一个 bool 值。对名为 in_stream 的流调用 fail 函数如下：

```
in_stream.fail()
```

这是一个布尔表达式，可用于控制 while 循环或 if-else 语句。

你应该在每次调用 open 后立即放置对 fail 的调用；如果调用 open 失败，函数 fail 将返回 true（即布尔表达式将被满足）。例如，如果下面的调用 open 失败，则程序将输出错误消息并结束；如果调用成功，fail 函数返回 false，因此程序将继续。

```
in_stream.open("stuff.dat");
if (in_stream.fail())
{
    cout << "Input file opening failed.\n";
    exit(1); <--- Ends the program
}
```

fail 是一个成员函数，因此它是使用流名和一个点来调用的。当然，对 in_stream.fail 的调用仅指形式为 in_stream.open 的 open 调用，而不指以任何其他流作为调用对象的对函数 open 的任何调用。

前面显示的 exit 语句与类无关，也与流没有直接关系，但在这种上下文中经常使用。exit 语句会导致程序立即结束。exit 函数将其参数返回给操作系统。要使用 exit 语句，你的程序必须包含以下 include 指令：

```
#include <cstdlib>
```

使用 exit 时，你的程序还必须包含以下内容，通常放在文件开头或使用 exit 的函数体开头：

```
using namespace std;
```

函数 exit 是一个预定义函数，接受一个整数参数。按照惯例，如果调用 exit 是由于错误，则参数为 1，否则为 0。1 对于我们的目的，你使用什么整数都无所谓，但遵循这一惯例是有好处的，因为它在更高级的编程中很重要。

> **exit 语句**
> 
> exit 语句的写法如下
> 
> `exit(Integer_Value);`
> 
> 执行 exit 语句时，程序会立即结束。可以使用任何 Integer_Value，但按照惯例，由错误导致的 exit 调用使用 1，其他情况使用 0。exit 语句是对函数 exit 的调用，该函数位于头文件名为 cstdlib 的库中。因此，任何使用 exit 语句的程序都必须包含以下指令：
> 
> `#include <cstdlib>`
> `using namespace std;`
> 
> （这些指令不必紧挨着放在一起。它们放置在我们见过的类似指令所在的位置。）

显示 6.2 包含了对显示 6.1 中程序的重写，以添加检查输入和输出文件是否成功打开的测试。它处理文件的方式与显示 6.1 中的程序完全相同。特别是，假设文件 infile.dat 存在且包含显示 6.1 中所示的内容，那么显示 6.2 中的程序将创建显示 6.1 中所示的文件 outfile.dat。但是，如果出了问题并且某次调用 open 失败，那么显示 6.2 中的程序将结束并向屏幕发送适当的错误消息。例如，如果没有名为 infile.dat 的文件，那么对 in_stream.open 的调用将失败，程序将结束，并且错误消息将写入屏幕。

请注意，我们使用 cout 输出错误消息；这是因为我们希望错误消息发送到屏幕，而不是文件。由于此程序使用 cout 向屏幕输出（以及进行文件 I/O），我们已添加头文件 iostream 的 include 指令。（实际上，当程序包含 #include <fstream> 时，你的程序不需要 #include <iostream>，但包含它也不会造成任何问题，并且它会提醒你该程序除了文件 I/O 之外还在使用屏幕输出。）

## 文件 I/O 技术

如前所述，运算符 >> 和 << 对于连接到文件的流与对 cin 和 cout 的工作方式相同。但是，文件 I/O 的编程风格与使用屏幕和键盘进行 I/O 的编程风格不同。从键盘读取输入时，你应该提示输入并回显输入，如下所示：

```
cout << "Enter the number: ";
cin >> the_number;
cout << "The number you entered is " << the_number;
```

当程序从文件获取输入时，不应包含此类提示行或输入回显，因为没有人在那里读取并响应提示和回显。从文件读取输入时，你必须确定文件中的数据正是程序所期望的数据类型。然后你的程序只需读取输入文件，假设所需数据在请求时会存在。如果 in_file 是连接到输入文件的流变量，并且你希望用连接到 in_file 的文件的输入来替换前面显示的键盘/屏幕 I/O，那么你将用以下行替换那三行：

```
in_file >> the_number;
```

你可以打开任意数量的输入或输出流。因此，一个程序可以同时从键盘和一个或多个文件获取输入。同一个程序可以将输出发送到屏幕和一个或多个文件。或者，一个程序可以从键盘获取所有输入，并将输出同时发送到屏幕和一个文件。允许任何输入和输出流的组合。本书中的大多数示例将使用 cin 和 cout 进行键盘和屏幕 I/O，但很容易修改这些程序，使程序从文件获取输入和/或将输出发送到文件。

## 显示 6.2 带有 open 检查的文件 I/O

```
//Reads three numbers from the file infile.dat, sums the numbers,
//and writes the sum to the file outfile.dat.
#include <fstream>
#include <iostream>
#include <cstdlib>
int main()
{
    using namespace std;
    ifstream in_stream;
    ofstream out_stream;
    in_stream.open("infile.dat");
    if (in_stream.fail())
    {
        cout << "Input file opening failed.\n";
        exit(1);
    }
    out_stream.open("outfile.dat");
    if (out_stream.fail())
    {
        cout << "Output file opening failed.\n";
        exit(1);
    }
    int first, second, third;
    in_stream >> first >> second >> third;
    out_stream << "The sum of the first 3\n"
               << "numbers in infile.dat\n"
               << " is " << (first + second + third)
               << endl;
    in_stream.close();
    out_stream.close();
    return 0;
}
```

屏幕输出（如果文件 infile.dat 不存在）
输入文件打开失败。

## 文件 I/O 语句总结

在此示例中，输入来自名为 infile.dat 的文件，输出发送到名为 outfile.dat 的文件。

- 在程序文件中放置以下 #include 指令：
  
  #include <fstream> ------- 用于文件 I/O
  #include <iostream> ------- 用于 cout
  #include <cstdlib> ------- 用于 exit

- 为输入流选择一个流名（例如 in_stream），并将其声明为 ifstream 类型的变量。为输出文件选择一个流名（例如 out_stream），并将其声明为 ofstream 类型：
  
  using namespace std;
  ifstream in_stream;
  ofstream out_stream;

- 使用成员函数 open 将每个流连接到文件，并以外部文件名作为参数。请记住使用成员函数 fail 来测试调用 open 是否成功：
  
  in_stream.open("infile.dat");
  if (in_stream.fail())
  {
      cout << "Input file opening failed.\n";
      exit(1);
  }
  
  out_stream.open("outfile.dat");
  if (out_stream.fail())
  {
      cout << "Output file opening failed.\n";
      exit(1);
  }

- 使用流 in_stream 从文件 infile.dat 获取输入，就像使用 cin 从键盘获取输入一样。例如：
  
  in_stream >> some_variable >> some_other_variable;

- 使用流 out_stream 将输出发送到文件 outfile.dat，就像使用 cout 将输出发送到屏幕一样。例如：
  
  out_stream << "some_variable = "
      << some_variable << endl;

- 使用函数 close 关闭流：
  
  in_stream.close();
  out_stream.close();

