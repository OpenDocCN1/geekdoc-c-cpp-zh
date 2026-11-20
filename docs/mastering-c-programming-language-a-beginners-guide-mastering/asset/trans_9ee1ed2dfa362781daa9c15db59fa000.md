

```
return 0;
}
```

### 输出:

```
c1.x = 5
c2.x = 5
```

## 析构函数

析构函数是另一种负责销毁或删除对象的成员函数。它会释放对象不再需要时所占用的空间。当对象超出作用域且不再需要时，会自动调用析构函数。析构函数的名称与类名相同，唯一的区别是名称前带有一个波浪号 ~。

### 语法:

```
~test1
```

类中必须只有一个析构函数。析构函数没有返回类型和参数。如果在类中未指定析构函数，编译器会生成一个默认析构函数。默认析构函数通常工作正常，除非类中动态分配了内存或声明了指针。析构函数在以下情况被调用：

- 函数结束
- 程序关闭

- 程序中调用了 delete 运算符。
- 包含局部变量的代码块结束

### 源代码:

```
#include <iostream>
using namespace std;
class test1 {
public:
int a, b;
test1()
{
a = 5;
b = 10;
}
~test1() { }
};
int main()
{
test x;
cout <<"the sum is: "<< x.a+x.b;
return 1;
}
```

### 输出:

15

## 虚析构函数

析构函数的唯一变体是将析构函数设为虚函数。在存在继承关系时需要这样做。在继承过程中，普通析构函数的行为不明确。为修复此问题，基类析构函数必须声明为虚函数。

```
class base1 {
public:
    base1() {
        cout<<"Base Constructor \n"; }
    virtual ~base1() {
        cout<<"Base Destructor" ; }
};
```

## C++ 中的基本输入/输出

C++ 标准库提供了广泛的输入/输出功能，我们将在后续章节中探讨。本章将介绍 C++ 编程中最基本且最常用的 I/O 操作。

C++ 中的 I/O 在流中进行，流是字节序列。从键盘、磁盘驱动器或网络连接等设备到主内存的字节流称为输入，而从主内存到显示屏、打印机、磁盘驱动器或网络连接等设备的字节流称为输出。

### I/O 库的头文件

C++ 程序需要以下头文件：

| 序号 | 头文件 & 功能 |
| :--- | :--- |
| 1 | `<iostream>`<br>该文件定义了 cin、cout、cerr 和 clog 对象，它们分别对应标准输入流、标准输出流、无缓冲标准错误流和缓冲标准错误流： |
| 2 | `<iomanip>`<br>该文件指定了可用于使用参数化流操纵符（如 setw 和 setprecision）进行格式化 I/O 的服务。 |
| 3 | `<fstream>`<br>该文件定义了用户控制的文件处理服务。 |

### (cout) 标准输出流

ostream 类由预定义对象 cout 表示。标准输出设备（通常是显示屏）被认为“附加到” cout 对象。如以下示例所示，cout 与流插入运算符结合使用，该运算符表示为两个小于号。

### 示例:

```
#include <iostream>
using namespace std;
int main() {
   char str[] = "Hi everyone";
   cout << "The value of str: " << str << endl;
}
```

构建并运行上述代码后，将获得以下结果：

The value of str: Hi Everyone

此外，C++ 编译器会识别要打印的变量的数据类型，并选择合适的流插入运算符来显示值。为了输出整型、浮点型、双精度型、字符串和指针值等内置类型的数据项，该运算符被重载。

如上所示，插入运算符可以在单个语句中多次使用，而 endl 用于在行尾添加新行。

### (cin) 标准输入流

istream 类由预定义对象 cin 表示。常规输入设备（通常是键盘）与 cin 对象相关联。如以下示例所示，cin 与流提取运算符一起使用，该运算符表示为 >>，即两个大于号。

### 示例:

```
#include <iostream>
using namespace std;
int main()
{
    char n[30];
    cout << "Enter your name : ";
    cin >> n;
    cout << "Your name. " << n << endl;
}
```

编译并运行上述代码后，它会要求你输入姓名。要查看以下结果，请输入一个值然后按回车。

```
Enter your name: cp
Your name: cp
```

C++ 编译器还会识别输入值的数据类型，并使用适当的流提取操作来提取并将值存储在变量中。

### (cerr) 标准错误流

ostream 类有一个名为 cerr 的预设对象。cerr 对象被认为附加到标准错误设备（也是显示屏），但 cerr 对象是无缓冲的，每次流插入都会导致 cerr 的输出立即显示。

如以下示例所示，cerr 也可以与流插入运算符一起使用。

### 示例:

```
#include <iostream>
using namespace std;
int main() {
    char str[] = "Un-able to read";
    cerr << "Error: " << str << endl;
}
```

构建并运行给定代码后，将获得以下结果：

Error: Un-able to read

### (clog) 标准日志流

ostream 类有一个名为 clog 的预设对象。标准错误设备（也是显示屏）与 clog 对象相关联，该对象是缓冲的。这意味着每次向 clog 添加内容时，输出可能会保留在缓冲区中，直到缓冲区满或被刷新。

如以下示例所示，clog 也可以与流插入运算符一起使用。

### 示例:

```
#include <iostream>
using namespace std;
int main() {
    char str[] = "Un-able to read";
    clog << "Error: " << str << endl;
}
```

构建并运行前面的代码后，结果如下：

Error: Un-able to read

通过这些简短示例，你可能无法看出 cout、cerr 和 clog 之间的区别，但在开发和执行大型程序时，这种区别会变得明显。因此，在显示错误消息时应使用 cerr 流，而在显示其他日志消息时应使用 clog。

## C++ 数据结构

结构是一种用户定义的数据类型，允许你组合不同类型的数据项。C/C++ 数组允许你构建混合多个相同类型数据项的变量，而结构是另一种用户定义的数据类型，允许组合其他类型的数据项。

结构用于表示记录。例如，假设你想跟踪你的图书馆书籍。

你可能希望记录每本书的以下特征。

- 标题
- 作者
- 主题
- 书籍 ID

### 结构定义

struct 语句用于定义结构。struct 命令为你的应用程序创建一个带有多个成员的新数据类型。struct 语句的格式如下：

### 语法:

```
struct [struc tag] {
   member definition;
   ...
   member definition;
};
```

每个成员定义都是常规变量定义，例如 int float d; 或任何其他可接受的变量定义，或者结构标签是可选的。你可以在结构声明结束的最后一个分号之前指定一个或多个结构变量，但这也是可选的。以下是声明 Book 结构的方法：

### 示例:

```
struct books {
 char title[70];
 char author[60];
 char subject[90];
 int book_id;
} book;
```

### 使用成员访问结构成员

成员访问运算符用于访问结构的任何成员。成员访问运算符是结构变量名与要访问的结构成员名之间的句点。struct 关键字用于定义结构类型的变量。以下是使用结构的示例：

### 示例:

```
#include <iostream>
#include <cstring>

using namespace std;

struct books {
 char title[70];
 char author[60];
 char subject[90];
 int book_id;
};

int main() {
 struct books book1; //
 Declare Book1 of type Book
```

