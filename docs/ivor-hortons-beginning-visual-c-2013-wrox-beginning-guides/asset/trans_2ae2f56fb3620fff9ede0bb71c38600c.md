

## 为什么使用指针？

此时脑海中通常会浮现一个问题：“为什么要使用指针呢？”毕竟，获取一个你已经知道的变量的地址并将其存入指针，以便能够解引用它，看起来似乎是可以省去的开销。指针之所以重要，有几个原因。

如你所见，可以使用指针表示法来操作存储在数组中的数据。另外，当你开始定义自己的函数时，你会发现指针被广泛用于在函数内部访问在函数外部定义的大块数据（例如数组）。最重要的是，你会发现可以为变量动态分配空间——即在程序执行期间分配。此功能允许你的程序根据输入调整其内存使用情况。因为你事先不知道将要动态创建多少个变量，所以做到这一点的方法是使用指针——因此请务必掌握这部分内容。

## 初始化指针

使用未初始化的指针极其危险。你可以很容易地通过未初始化的指针覆盖内存中的随机区域。造成的损害取决于你有多倒霉，因此初始化指针不仅仅是个好主意。将指针初始化为已定义变量的地址非常简单。这里可以看到，我只是通过将运算符 & 与变量名一起使用，就用变量 number 的地址初始化了指针 pnumber：

```
int number {};
int* pnumber {&number}; // Initialized integer variable
                             // Initialized pointer
```

用另一个变量的地址初始化指针时，请记住该变量必须在指针定义之前已经定义。

当然，定义指针时，你可能不想用特定变量的地址来初始化它。在这种情况下，可以使用指针的零等效值 nullptr 来初始化它，nullptr 是一个不指向任何内容的指针。可以使用以下语句定义并初始化指针：

```
int* pptr {nullptr}; // Pointer not pointing to anything
```

因为 nullptr 是指针的零等效值，空初始化列表同样有效。将指针设置为 nullptr 可确保它不包含会被视为有效的地址，并为指针提供一个可以在 if 语句中检查的值，例如：

```
if (pnumber == nullptr)
    cout << endl << "pnumber does not point to anything.";
```

在 nullptr 被添加到 C++ 之前，0 或 NULL（编译器会将其替换为 0 的宏）被用来初始化指针，当然，这些方法仍然有效。但是，使用 nullptr 要好得多。

> 注意 nullptr 被引入 C++ 是为了消除将字面量 0 作为整数值和作为指针之间的潜在混淆。0 具有双重含义在某些情况下会引起问题。nullptr 的类型是 std::nullptr_t，不能与任何其他类型的值混淆。nullptr 可以隐式转换为任何指针类型，但不能隐式转换为除类型 bool 以外的任何整数类型。

因为字面量 nullptr 可以隐式转换为类型 bool，你可以像这样检查指针 pnumber 的状态：

```
if (pnumber)
    cout << endl << "pnumber does not point to anything.";
```

nullptr 将布尔值转换为 false，而任何其他指针值转换为 true。因此，如果 pnumber 包含 nullptr，if 表达式将为 true，并导致消息写入输出流。

## 试一试：使用指针

你可以通过一个示例来尝试指针操作的各个方面：

```
// Ex4_06.cpp
// Exercising pointers
#include <iostream>
using std::cout;
using std::endl;
using std::hex;
using std::dec;

int main()
{
   long* pnumber {};        // Pointer definition & initialization
   long number1 (55), number2 (99);

   pnumber = &number1;      // Store address in pointer
   *pnumber += 11;          // Increment number1 by 11
   cout << endl
      << "\n number1 = " << number1
      << "\n &number1 = " << hex << pnumber;

   pnumber = &number2;      // Change pointer to address of number2
   number1 = *pnumber*10;   // 10 times number2

   cout << endl
      << "\n number1 = " << dec << number1
      << "\n pnumber = " << hex << pnumber
      << "\n *pnumber = " << dec << *pnumber;

   cout << endl;
   return 0;
}
```

你应该编译并执行此示例的发布版本。调试版本会添加用于调试目的的额外字节；这些字节会导致变量之间相隔 12 字节而不是 4 字节。在我的计算机上，此示例生成以下输出：

```
number1 = 66   &number1 = 003CF7F0
number1 = 990  pnumber = 003CF7F4  *pnumber = 99
```

## 工作原理

没有输入。所有操作都使用变量的初始值执行。将 number1 的地址存储在指针 pnumber 之后，number1 的值通过以下语句间接递增：

```
*pnumber += 11;    // Increment number1 by 11
```

间接运算符确定你正在将 11 添加到 pnumber 所指向的变量（即 number1）的内容中。如果你忘记了该语句中的 *，你将试图将 11 添加到指针中的地址。

将显示 number1 的值以及存储在 pnumber 中的 number1 的地址。你使用 hex 操作符以十六进制表示法生成地址输出。你可以使用 hex 操作符将普通整数变量的值作为十六进制输出。你以与 endl 相同的方式将其发送到输出流，其效果是所有后续输出都采用十六进制表示法。要恢复十进制输出，你在下一个输出语句中使用 dec 操作符，该操作符将输出切换回十进制模式。

第一行输出后，pnumber 被设置为 number2 的地址。然后将 number1 更改为 number2 值的 10 倍：

```
number1 = *pnumber*10;    // 10 times number2
```

这是通过指针间接访问 number2 的内容来计算的。第二行输出显示结果。

你在输出中看到的地址值可能与这里显示的不同，因为它们反映了程序在内存中的加载位置，这取决于你的操作系统环境的状态。

请注意，地址 &number1 和 &number2 相差四个字节。这表明 number1 和 number2 占据相邻的内存位置，因为每个 long 变量占据四个字节。输出表明一切都按预期工作。

## char 类型的指针

char* 类型的指针有一个有趣的属性，即可以用字符串字面量来初始化。例如，你可以使用以下语句定义并初始化这样的指针：

```
const char * proverb = "A miss is as good as a mile.";
```

这看起来类似于初始化 char 数组，但其实大不相同。这会创建一个字符串字面量（实际上是类型为 const char[] 的数组），其中引号之间的字符串以 '\0' 结尾，并将该字面量的地址存储在指针 proverb 中。字面量的地址将是其第一个字符的地址。如图 4-5 所示。

```
char* proverb {"A miss is as good as a mile."};
```

![](img/a15a882028969bf2beb78a417e3d0eec_190_0.png)

图 4-5

> 注意 你可以将字符串字面量的地址存储在非 const 指针中。C++11 标准已将其从 C++ 中删除，但 Visual C++ 编译器仍然允许这样做，以免破坏现有代码。将字符串字面量的地址存储在非 const 指针中是危险的；你不应该这样做。设置 /Zc:strictStrings 编译器选项会导致编译器强制执行标准。

## 试一试：使用指针的幸运之星

你可以使用指针而不是数组来重写幸运之星示例：

```
// Ex4_07.cpp
// Initializing pointers with strings
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   const char* petr1 {"Robert Redford"};
   const char* petr2 {"Hopalong Cassidy"};
   const char* petr3 {"Lassie"};
   const char* petr4 {"Slim Pickens"};
   const char* petr5 {"Boris Karloff"};
   const char* petr {"Oliver Hardy"};
   const char* pair {"Your lucky star is "};
   int dice {};

   cout << endl
      << "Pick a lucky star!"
      << "Enter a number between 1 and 6: ";
   cin >> dice;
   cout << endl;
```

