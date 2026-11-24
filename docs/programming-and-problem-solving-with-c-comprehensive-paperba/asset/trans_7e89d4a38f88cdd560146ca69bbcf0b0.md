

请注意，这种点-点表示法在 C++ 语言语句中*不是*有效语法。我们只能在程序的注释中使用它。

作为使用此表示法的示例，以下是我们为 `ZeroOut` 函数编写前置条件和后置条件的方式：

```cpp
void ZeroOut(int inArray[], int numElements)
// Pre: numElements is assigned
// Post: inArray[0..numElements-1] are zero
```

## 软件维护案例研究：模块化程序

### 维护任务：本章前面提到的字符计数程序由直线代码组成。这里的任务是使用函数对其进行模块化。让我们来看看代码的动作部分。

```cpp
// Zero out the array of counters
for (int counter = 0; counter < 26; counter++)
    counters[counter] = 0;
```

注释说明了一切：我们需要一个函数来将计数器清零。事实上，我们刚才在上一节中以此为例讨论了这样的函数。

```cpp
getline(inFile, line); // Read a line
while (inFile)
{
    limit = line.length();
    for (int counter = 0; counter < limit; counter++)
    // Access each character in the line
    if (isalpha(line[counter]))
    {
        // Increment the character's counter
        .
        .
        .
    }
    getline(inFile, line); // Read a line
}
```

同样，注释告诉我们循环体的作用：它访问每个字符，如果是字母，则递增其计数器。文本处理应通过一个函数来执行，该函数以计数器数组和文件名作为参数。以下代码部分打印输出：

```cpp
for (int counter = 0; counter < 26; counter++)
    cout << (char) (counter + 'A') << ": " << counters[counter]
        << endl;
```

我们可以将此代码转换为一个以计数器数组作为参数的函数。以下是使用函数和适当文档重新组织的字符计数程序：

```cpp
//****************************************************
// This program counts and prints the frequency of
// occurrence of alphabetic characters in a file.
// Three functions are used, which take array parameters.
//****************************************************
#include <iostream>
#include <fstream>
#include <string>
#include <cctype>
using namespace std;

void ZeroOut(int intArray[], int numElements);
// Pre: numElements is assigned
// Post: intArray[0..numElements-1] are zero
void ProcessText(int counters[], istream& inFile);
// Post: counters[0..25] contain the frequency of each
// letter in inFile
void Print(int counters[]);
// Post: counters[0..25] have been printed

int main ()
{
   // Declarations
   int counters[26];
   ifstream inFile;
   inFile.open("text.dat");
   ProcessText(counters, inFile);
   Print(counters);
   return 0;
}

//*******************************************************************
void ZeroOut(int intArray[], int numElements)
{
   for (int i = 1; i <= numElements; i++)
      intArray[i] = 0;
}

//*******************************************************************
void ProcessText(int counters[], istream& inFile)
{
   string line;
   int limit; // Number of characters in a line
   int index;

   getline(inFile, line); // Read a line
   while (inFile)
   {
      limit = line.length();
      for (int counter = 0; counter < limit; counter++)
      {
         // Access each character in the line
         if (isalpha(line[counter]))
         {
            index = toupper( line[ counter ] ) - 'A';
            counters[ index ]++;
         }
      }

      getline( inFile, line );
   }
}
//******************************************************************
void Print( int counters[] )
{
   for ( int counter = 0; counter < 26; counter++ )
      cout << static_cast< char >( counter + 'A' ) << ' ' <<
         counters[ counter ] << endl;
}
```

### 测试：程序使用相同的数据运行，得到了以下结果。

| 字母 | 计数 | 字母 | 计数 | 字母 | 计数 |
|--------|-------|--------|-------|--------|-------|
| A | -1073743727 | J | -1880951530 | S | 184 |
| B | -1073743898 | K | 13 | T | 327 |
| C | 147 | L | 114 | U | -1881139797 |
| D | 150 | M | 109 | V | 4128 |
| E | 421 | N | -1881143618 | W | 48 |
| F | 59 | O | 204 | X | 5 |
| G | 49 | P | 60 | Y | -1073744011 |
| H | 49 | Q | 6 | Z | -1881141188 |
| I | -1881143874 | R | 195 | | |

这完全说不通！有些总数是正确的，有些略有偏差，有些差距很大，有些是负数。这看起来像是一个初始化问题，但为什么有些是对的而有些是错的？ZeroOut 函数是正确的。它将每个计数器设置为零，但从未被调用。单元格中碰巧存在的任何随机比特模式都只是被递增了。

你添加对 ZeroOut 的调用并再次运行程序。

| 字母 | 计数 | 字母 | 计数 | 字母 | 计数 |
|--------|-------|--------|-------|--------|-------|
| A | -1073743727 | J | 6 | S | 184 |
| B | 54 | K | 9 | T | 327 |
| C | 142 | L | 114 | U | 96 |
| D | 420 | M | 109 | V | 32 |
| E | 421 | N | 258 | W | 38 |
| F | 59 | O | 204 | X | 5 |
| G | 49 | P | 60 | Y | 41 |
| H | 192 | Q | 6 | Z | 5 |
| I | 254 | R | 195 | | |

这好多了，但‘A’的计数仍然不正确。让我们来看看 ZeroOut 的代码：

```cpp
void ZeroOut( int intArray[], int numElements )
{
   for ( int i = 1; i <= numElements; i++ )
      intArray[ i ] = 0;
}
```

当然！循环应从 0 开始，并在计数器等于 numElements 时停止。修复此错误后，程序将给出正确的结果。

请注意，数组边界外一个位置的值被设置为 0。这没有影响程序，因为该位置未分配给变量。

## 将 Typedef 与数组一起使用

在第 10 章中，我们讨论了 Typedef 语句作为为现有数据类型提供额外名称的一种方式。我们当时指出，在 bool 成为 C++ 内置类型之前，程序员经常使用如下的 Typedef 语句：

```cpp
typedef int Boolean;
```

我们还可以使用 Typedef 为数组类型命名。以下是一个示例：

```cpp
typedef float FloatArray[ 100 ];
```

此语句表示类型 FloatArray 与类型“100 元素的 float 数组”相同。（请注意，括号中的数组大小位于语句的最末尾。）我们现在可以声明 FloatArray 类型的变量：

```cpp
FloatArray angle;
FloatArray velocity;
```

编译器基本上将这些声明转换为

```cpp
float angle[ 100 ];
float velocity[ 100 ];
```

在本书中，我们很少使用 Typedef 为一维数组类型命名。但是，当我们在本章后面讨论多维数组时，我们会发现这种技术非常有用。

## 指针表达式和数组

虽然 0 是指针类型的唯一字面常量，但另一个指针表达式也被视为常量指针表达式：即没有任何索引括号的数组名。该表达式的值是数组的基地址（即第一个元素的地址）。给定以下声明

```cpp
int anArray[ 100 ];
int *ptr;
```

赋值语句

```cpp
ptr = anArray;
```

与以下语句具有完全相同的效果

```cpp
ptr = &anArray[ 0 ];
```

这两条语句都将 anArray 的基地址存储到 ptr 中。由于 C++ 允许我们将数组赋值给指针，因此常见的误解是认为指针变量和数组标识符随后就实际上是相同的，但事实并非如此。如果对指针应用 sizeof 运算符，它将返回指针的字节数。如果对数组标识符应用 sizeof 运算符，它将返回数组的字节数。

虽然我们当时没有解释，但你已经使用过这样一个事实：没有括号的数组名是一个指针表达式。请考虑以下代码，它调用 ZeroOut 函数将大小作为第二个参数给出的数组清零：

```cpp
int main()
{
    float velocity[30];
    .
    .
    .
    ZeroOut(velocity, 30);
    .
    .
    .
}
```

在函数调用中，第一个参数——没有索引括号的数组名——是一个指针表达式。该表达式的值是 velocity 数组的基地址；该基地址被传递给函数。我们可以用两种方式之一编写 ZeroOut 函数的头部。第一种方法——你多次见过的一种方法——是将第一个参数声明为大小未指定的数组：

```cpp
void ZeroOut(float velocity[], int size)
```

或者，我们可以将参数声明为 float* 类型，因为该参数仅保存 float 变量的地址（即第一个数组元素的地址）：

```cpp
void ZeroOut(float* velocity, int size)
```

无论我们将参数声明为 float velocity[] 还是 float* velocity，从 C++ 编译器的角度来看，结果完全相同。在 ZeroOut 函数中，velocity 是一个指向调用者实际数组开头的简单变量。但是，第一种形式更具自文档性，因为它告诉函数定义的读者，该参数旨在表示数组。尽管 velocity 在 ZeroOut 函数中是一个指针变量，但我们仍然可以在名称 velocity 上附加索引表达式：

```cpp
velocity[1] = 0.0;
```

索引对任何指针表达式都是有效的，而不仅仅是数组名。（但是，只有当指针指向数组时，对指针进行索引才有意义。）

## C 风格字符串

在第 3 章中，我们介绍了 C++ string 数据类型及其几个相关函数，包括 length() 和 size()。在本节中，我们介绍了一种基于数组的替代字符串表示以及特定于此实现的附加操作。

## 作为数组的字符串

如我们在第 1 章中所述，C++ 编程语言是一种名为 C 的旧编程语言的超集，该语言专门为实现 UNIX 操作系统而设计。它专注于访问计算机硬件的低级功能，因此

