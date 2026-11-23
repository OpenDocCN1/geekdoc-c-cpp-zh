

当与 ofstream 类型的流一起使用时，成员函数 open 会在输出文件不存在时创建该文件。如果输出文件已存在，成员函数 open 会丢弃文件的内容，以便在调用 open 后输出文件为空。

在通过调用 open 将文件连接到流 out_stream 后，程序可以使用插入运算符 << 向该文件发送输出。例如，以下代码将两个字符串以及变量 one_number 和 another_number 的内容写入与流 out_stream 连接的文件（在本示例中，该文件名为 outfile.dat）：

```
out_stream << "one_number = " << one_number
           << " another_number = " << another_number;
```

请注意，当程序处理文件时，仿佛文件有两个名称。一个是操作系统使用的通常文件名。这个名称称为外部文件名。在我们的示例代码中，外部文件名是 infile.dat 和 outfile.dat。外部文件名在某种意义上是文件的“真实名称”。它是操作系统使用的名称。这些外部文件名的拼写约定因系统而异；你需要从你的教师或其他本地专家那里学习这些约定。我们在示例中使用的 infile.dat 和 outfile.dat 可能看起来像你系统上的文件名，也可能不像。你应该遵循系统使用的任何约定来命名文件。虽然外部文件名是文件的真实名称，但它通常在程序中只使用一次。外部文件名作为参数传递给函数 open，但在文件打开后，文件始终通过命名与文件连接的流来引用。因此，在程序中，流名称充当文件的第二个名称。

## 文件有两个名称

程序使用的每个输入文件和每个输出文件都有两个名称。外部文件名是文件的真实名称，但它仅在调用函数 open 时使用，该调用将文件连接到流。在调用 open 后，你始终使用流名称作为文件的名称。

当程序完成从文件获取输入或向文件发送输出后，应关闭每个文件。关闭文件会断开流与文件的连接。通过调用函数 close 来关闭文件。显示 6.1 程序中的以下行说明了如何使用函数 close：

```
in_stream.close( );
out_stream.close( );
```

请注意，函数 close 不接受任何参数。如果程序正常结束但未关闭文件，系统会自动为你关闭文件。然而，养成关闭文件的习惯是有好处的，至少有两个原因。首先，只有当程序正常结束时，系统才会为你关闭文件。如果程序因错误而异常结束，文件将不会被关闭，可能会处于损坏状态。如果程序在使用完文件后立即关闭它们，文件损坏的可能性就会降低。关闭文件的第二个原因是，你可能希望程序将输出发送到文件，然后再将该输出读回程序。为此，程序在完成向文件写入后应关闭文件，然后再使用函数 open 将文件连接到输入流。（可以同时以输入和输出方式打开文件，但这需要稍微不同的方法，我们不会讨论这种替代方案。）

## 显示 6.1 简单文件输入/输出

```
//Reads three numbers from the file infile.dat, sums the numbers,
//and writes the sum to the file outfile.dat.
//(A better version of this program will be given in Display 6.2.)
#include <fstream>
int main( )
{
    using namespace std;
    ifstream in_stream;
    ofstream out_stream;

    in_stream.open("infile.dat");
    out_stream.open("outfile.dat");

    int first, second, third;
    in_stream >> first >> second >> third;
    out_stream << "The sum of the first 3\n"
    << "numbers in infile.dat\n"
    << "is " << (first + second + third)
    << endl;
    in_stream.close( );
    out_stream.close( );
    return 0;
}
```

| infile.dat |
|:---|
| (程序未更改。) |
| 1 |
| 2 |
| 3 |
| 4 |

| outfile.dat |
|:---|
| (程序运行后。) |
| infile.dat 中前 3 个数字的和为 6 |

没有屏幕输出，也没有键盘输入。

## 类和对象简介

上一节讨论的流 in_stream 和 out_stream 以及预定义的流 cin 和 cout 都是对象。对象是一个既有函数又有关联数据的变量。例如，流 in_stream 和 out_stream 都有一个名为 open 的关联函数。下面给出了这些函数的两个示例调用，以及对象 in_stream 和 out_stream 的声明：

```
ifstream in_stream;
ofstream out_stream;
in_stream.open("infile.dat");
out_stream.open("outfile.dat");
```

这种奇特的记法是有原因的。与对象 in_stream 关联的名为 open 的函数与与对象 out_stream 关联的名为 open 的函数是不同的函数。一个函数以输入方式打开文件，另一个函数以输出方式打开文件。当然，这两个函数是相似的。它们都“打开文件”。当我们给两个函数相同的名称时，是因为这两个函数具有某种直观的相似性。然而，这两个名为 open 的函数是不同的函数，即使它们可能只有细微差别。当编译器看到对名为 open 的函数的调用时，它必须决定你指的是这两个名为 open 的函数中的哪一个。编译器通过查看点号前面的对象名称来确定这一点。在这种情况下，要么是 in_stream，要么是 out_stream。与对象关联的函数称为成员函数。因此，例如，open 是对象 in_stream 的成员函数，另一个名为 open 的函数是对象 out_stream 的成员。

正如我们刚才看到的，不同的对象可以有不同的成员函数。这些函数可能具有相同的名称，就像名为 open 的函数那样，或者它们可能有完全不同的名称。对象的类型决定了对象具有哪些成员函数。如果两个对象是同一类型，它们可能有不同的值，但它们将具有相同的成员函数。例如，假设你声明了以下流对象：

```
ifstream in_stream, in_stream2;
ofstream out_stream, out_stream2;
```

函数 in_stream.open 和 in_stream2.open 是同一个函数。同样，out_stream.open 和 out_stream2.open 是同一个函数（但它们与函数 in_stream.open 和 in_stream2.open 不同）。

变量为对象的类型（例如 ifstream 和 ofstream）称为类。由于对象的成员函数完全由其类（即其类型）确定，这些函数被称为类的成员函数（也称为对象的成员）。例如，类 ifstream 有一个名为 open 的成员函数，而类 ofstream 有一个不同的名为 open 的成员函数。类 ofstream 还有一个名为 precision 的成员函数，但类 ifstream 没有名为 precision 的成员函数。你已经在流 cout 上使用过成员函数 precision，但我们将在稍后更详细地讨论它。

在程序中调用成员函数时，你始终需要指定一个对象，通常是在函数名之前写上对象名称和一个点号，如下例所示：

```
in_stream.open("infile.dat");
```

命名对象的一个原因是该函数可能会对对象产生一些影响。在前面的示例中，对函数 open 的调用将文件 infile.dat 连接到流 in_stream，因此需要知道这个流的名称。

在函数调用中，例如

```
in_stream.open("infile.dat");
```

这个点称为点运算符，点号前面的对象称为调用对象。在某些方面，调用对象就像函数的一个额外参数——函数可以像改变参数一样改变调用对象——但调用对象在函数调用中起着更大的作用。调用对象决定了函数名的含义。编译器使用调用对象的类型来确定函数名的含义。例如，在前面对 open 的调用中，对象 in_stream 的类型决定了函数名 open 的含义。

## 调用成员函数

### 语法

```
Calling_Object.Member_Function_Name(Argument_List);
```

### 示例

```
in_stream.open("infile.dat");
out_stream.open("outfile.dat");
out_stream.precision(2);
```

Member_Function_Name 的含义由 Calling_Object 的类（即类型）决定。

## 类和对象

对象是一个具有关联函数的变量。这些函数称为成员函数。类是变量为对象的类型。对象的类（即对象的类型）决定了对象具有哪些成员函数。

