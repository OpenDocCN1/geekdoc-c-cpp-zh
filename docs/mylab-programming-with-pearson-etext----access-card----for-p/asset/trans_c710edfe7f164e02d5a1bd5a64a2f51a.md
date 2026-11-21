

请注意，函数 close 不接受任何参数。如果程序正常结束但未关闭文件，系统会自动为你关闭文件。不过，养成关闭文件的习惯是有好处的，至少有两个原因。首先，只有当程序正常结束时，系统才会为你关闭文件。如果程序因错误而异常结束，文件将不会被关闭，可能会处于损坏状态。如果程序在使用完文件后立即关闭它们，文件损坏的可能性就会降低。关闭文件的第二个原因是，你可能希望程序将输出发送到文件，然后再将该输出读回程序。为此，程序在完成对文件的写入后应关闭文件，然后程序应使用函数将文件连接到输入流。

### DISPLAY 6.1 简单文件输入/输出

```
1 //Reads three numbers from the file infile.dat, sums the numbers,
2 //and writes the sum to the file outfile.dat.
3 //(A better version of this program will be given in Display 6.2.)
4 #include <fstream>
5 int main( )
6 {
7     using namespace std;
8     ifstream in_stream;
9     ofstream out_stream;
10
11   in_stream.open("infile.dat");
12   out_stream.open("outfile.dat");
13   int first, second, third;
14   in_stream >> first >> second >> third;
15   out_stream << "The sum of the first 3\n"
16            << "numbers in infile.dat\n"
17            << "is " << (first + second + third)
18            << endl;
19   in_stream.close( );
20   out_stream.close( );
21   return 0;
22 }
```

| infile.dat |
|---|
| (程序未更改。) |
| 1 |
| 2 |
| 3 |
| 4 |

| outfile.dat |
|---|
| (程序运行后。) |
| The sum of the first 3 |
| numbers in infile.dat |
| is 6 |

屏幕上没有输出，键盘上也没有输入。

打开。（可以同时以输入和输出方式打开文件，但这采用略有不同的方法，我们不会讨论这种替代方案。）

## 类和对象简介

上一节讨论的流 in_stream 和 out_stream 以及预定义流 cin 和 cout 都是对象。对象是既包含函数又包含与其关联的数据的变量。例如，流 in_stream 和 out_stream 都有一个名为 open 的与其关联的函数。下面给出了这些函数的两个示例调用，以及对象 in_stream 和 out_stream 的声明：

```
ifstream in_stream;
ofstream out_stream;
in_stream.open("infile.dat");
out_stream.open("outfile.dat");
```

这种奇特的写法是有原因的。与对象 in_stream 关联的名为 open 的函数，与与对象 out_stream 关联的名为 open 的函数是不同的函数。一个函数以输入方式打开文件，另一个函数以输出方式打开文件。当然，这两个函数是相似的。它们都“打开文件”。当我们给两个函数相同的名称时，是因为这两个函数具有某种直观的相似性。然而，这两个名为 open 的函数是不同的函数，即使它们可能只有细微差别。当编译器看到对名为 open 的函数的调用时，它必须决定你指的是哪个名为 open 的函数。编译器通过查看点号前面的对象名称来确定这一点，在这里，要么是 in_stream，要么是 out_stream。与对象关联的函数称为成员函数。因此，例如，open 是对象 in_stream 的成员函数，另一个名为 open 的函数是对象 out_stream 的成员。

正如我们刚才看到的，不同的对象可以有不同的成员函数。这些函数可能具有相同的名称，就像名为 open 的函数那样，或者它们可能有完全不同的名称。对象的类型决定了对象具有哪些成员函数。如果两个对象属于同一类型，它们可能有不同的值，但它们将具有相同的成员函数。例如，假设你声明以下声明：

```
ifstream in_stream, in_stream2;
ofstream out_stream, out_stream2;
```

函数 in_stream.open 和 in_stream2.open 是同一个函数。同样，out_stream.open 和 out_stream2.open 是同一个函数（但它们不同于函数 in_stream.open 和 in_stream2.open）。

变量为对象的类型——例如 ifstream 和 ofstream——称为类。由于对象的成员函数完全由其类（即其类型）确定，这些函数被称为类的成员函数（也称为对象的成员）。例如，类 ifstream 有一个名为 open 的成员函数，而类 ofstream 有一个不同的名为 open 的成员函数。类 ofstream 还有一个名为 precision 的成员函数，但类 ifstream 没有名为 precision 的成员函数。你已经在流 cout 上使用过成员函数 precision 了，但我们将在稍后更详细地讨论它。

当你在程序中调用成员函数时，始终需要指定一个对象，通常是通过在函数名之前写上对象名和一个点号来实现，如下例所示：
in_stream.open("infile.dat");

### 调用成员函数

命名对象的一个原因是，该函数可能会对对象产生一些影响。在前面的示例中，对函数 open 的调用将文件 infile.dat 连接到流 in_stream，因此需要知道这个流的名称。

在函数调用中，例如
in_stream.open("infile.dat");

该点称为点运算符，点号前面的对象称为调用对象。在某些方面，调用对象就像函数的一个额外参数——函数可以像改变参数一样改变调用对象——但调用对象在函数调用中扮演着更大的角色。调用对象决定了函数名的含义。编译器使用调用对象的类型来确定函数名的含义。例如，在先前对 open 的调用中，对象 in_stream 的类型决定了函数名 open 的含义。

### 调用成员函数

**语法**
调用对象.成员函数名(参数列表);

**示例**
in_stream.open("infile.dat");
out_stream.open("outfile.dat");
out_stream.precision(2);

成员函数名的含义由调用对象的类（即调用对象的类型）决定。

### 类和对象

对象是具有与其关联的函数的变量。这些函数称为成员函数。类是变量为对象的类型。对象的类（即对象的类型）决定了对象具有哪些成员函数。

![](img/5a11fc34633840a56950175c34ea4b9c_344_0.png)

函数名 close 与 open 类似。类 ifstream 和 ofstream 各自都有一个名为 close 的成员函数。它们都“关闭文件”，但关闭方式不同，因为文件的打开和操作方式不同。我们将在本章后面讨论类 ifstream 和 ofstream 的更多成员函数。

### 编程提示 检查文件是否成功打开

对 open 的调用可能出于多种原因而不成功。例如，如果你打开一个输入文件，但不存在你指定的外部名称的文件，那么对 open 的调用将失败。当这种情况发生时，你可能不会收到错误消息，你的程序可能会简单地继续执行一些意外的操作。因此，你应该始终在对 open 的调用后跟随一个测试，以查看对 open 的调用是否成功，如果调用不成功，则结束程序（或采取其他适当措施）。

### 成员函数 fail

你可以使用名为 fail 的成员函数来测试流操作是否失败。类 ifstream 和 ofstream 各自都有一个 fail 成员函数。fail 函数不接受参数并返回一个 bool 值。对名为 in_stream 的流调用 fail 函数如下所示：

```
in_stream.fail()
```

这是一个布尔表达式，可用于控制 while 循环或 if-else 语句。

你应该在每次对 open 的调用后立即放置一个对 fail 的调用；如果对 open 的调用失败，函数 fail 将返回 true（即布尔表达式将得到满足）。例如，如果以下对 open 的调用失败，那么程序将输出一条错误消息并结束；如果对 open 的调用成功，fail 函数返回 false，因此程序将继续。

```
in_stream.open("stuff.dat");
if (in_stream.fail())
{
    cout << "Input file opening failed.\n";
    exit(1); // Ends the program
}
```

fail 是一个成员函数，因此它是使用流名和一个点号来调用的。当然，对 in_stream.fail 的调用仅指形式为 in_stream.open 的对 open 的调用，而不指以任何其他流作为调用对象的对函数 open 的任何调用。

