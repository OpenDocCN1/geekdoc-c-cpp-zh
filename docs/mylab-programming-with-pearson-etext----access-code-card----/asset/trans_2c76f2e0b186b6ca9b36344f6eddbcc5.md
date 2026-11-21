

函数体，因此应将其声明为 const 以确保它不会更改。由于内置数组仅用于显示，它也应声明为 const。这一点尤其重要，因为内置数组始终按引用传递，并且可能在被调用的函数中轻易更改。尝试修改 const 值是编译错误。

> **软件工程观察 8.2**
> 如果传递给函数的值在函数体中不（或不应）更改，则应将该参数声明为 const。

> **错误预防提示 8.4**
> 在使用函数之前，请检查其函数原型，以确定它可以和不可以修改的参数。

将指针传递给函数有四种方式：指向非常量数据的非常量指针、指向常量数据的非常量指针（图 8.11）、指向非常量数据的常量指针（图 8.12）。每种组合提供不同级别的访问权限。

## 8.6.1 指向非常量数据的非常量指针

指向非常量数据的非常量指针授予最高访问权限——数据可以通过解引用指针进行修改，并且指针可以被修改以指向其他数据。此类指针的声明（例如，int *countPtr）不包含 const。

## 8.6.2 指向常量数据的非常量指针

指向常量数据的非常量指针是可以修改以指向适当类型的任何数据项的指针，但通过该指针指向的数据不能被修改。此类指针可能用于接收传递给函数的内置数组参数，该函数应允许读取元素，但不允许修改它们。在函数中任何尝试修改数据的行为都会导致编译错误。指针的声明将 const 放在指针类型的左侧，如下所示

```cpp
const int *countPtr;
```

该声明从右到左读取为“countPtr 是指向整数常量的指针”或更准确地说，“countPtr 是指向整数常量的非常量指针。”图 8.10 演示了尝试编译接收指向常量数据的非常量指针的函数，然后试图使用该指针修改数据时，GNU C++ 产生的编译错误消息。

```cpp
1 // Fig. 8.10: fig08_10.cpp
2 // Attempting to modify data through a
3 // nonconstant pointer to constant data.
4 
5 void f( const int * ); // prototype
6 
7 int main()
8 {
int y = 0;
f( &y ); // f will attempt an illegal modification
} // end main
// constant variable cannot be modified through xPtr
void f( const int *xPtr )
{
    *xPtr = 100; // error: cannot modify a const object
} // end function f
```

GNU C++ 编译器错误消息：

```
fig08_10.cpp: In function 'void f(const int*)':
fig08_10.cpp:17:12: error: assignment of read-only location '*xPtr'
```

图 8.10 | 尝试通过指向 const 数据的非常量指针修改数据。（第 2 部分，共 2 部分）

当以内置数组作为参数调用函数时，其内容实际上是按引用传递，因为内置数组的名称可以隐式转换为内置数组第一个元素的地址。但是，默认情况下，数组和向量等对象是按值传递的——会传递整个对象的副本。这需要在运行时为对象中的每个数据项制作副本并将其存储在函数调用栈上，从而产生开销。当传递指向对象的指针时，只需制作对象地址的副本——对象本身不会被复制。

> **性能提示 8.1**
> 如果被调用的函数不需要修改它们，请使用指向常量数据的指针或指向常量数据的引用来传递大型对象，以获得按引用传递的性能优势并避免按值传递的复制开销。

> **软件工程观察 8.3**
> 使用指向常量数据的指针或指向常量数据的引用来传递大型对象，提供了按值传递的安全性。

> **软件工程观察 8.4**
> 除非调用者明确要求被调用的函数能够直接修改调用者中的值，否则应使用按值传递来传递基本类型参数（例如，int、double 等）给函数。这是最小权限原则的另一个示例。

## 8.6.3 指向非常量数据的常量指针

指向非常量数据的常量指针是始终指向同一内存位置的指针，并且该位置的数据可以通过指针进行修改。声明为 const 的指针必须在声明时初始化，但如果指针是函数参数，则它会用传递给函数的指针进行初始化。

图 8.11 的程序尝试修改常量指针。第 11 行将指针 ptr 声明为 int * const 类型。该声明从右到左读取为“ptr 是指向非常量整数的常量指针”。指针用整数变量 x 的地址进行初始化。第 14 行尝试将 y 的地址赋给 ptr，但编译器会生成错误消息。当第 13 行将值 7 赋给 *ptr 时不会发生错误——ptr 指向的非常量值可以使用解引用的 ptr 进行修改，即使 ptr 本身已被声明为 const。

```cpp
// Fig. 8.11: fig08_11.cpp
// Attempting to modify a constant pointer to nonconstant data.

#include <iostream>
int main()
{
   int x, y;

   // ptr is a constant pointer to an integer that can
   // be modified through ptr, but ptr always points to the
   // same memory location.
   int * const ptr = &x; // const pointer must be initialized

   *ptr = 7; // allowed: *ptr is not const
   ptr = &y; // error: ptr is const; cannot assign to it a new address
} // end main
```

Microsoft Visual C++ 编译器错误消息：

不能向 const 变量赋值

图 8.11 | 尝试修改指向非常量数据的常量指针。

## 8.6.4 指向常量数据的常量指针

指向常量数据的常量指针授予最低访问权限。此类指针始终指向同一内存位置，并且该位置的数据不能通过指针进行修改。这是将内置数组传递给仅从内置数组读取（使用数组下标表示法）且不修改内置数组的函数的方式。图 8.12 的程序将指针变量 ptr 声明为 const int * const 类型（第 13 行）。该声明从右到左读取为“ptr 是指向整数常量的常量指针。”该图显示了 Xcode LLVM 编译器生成的错误消息，当尝试修改 ptr 指向的数据（第 17 行）以及尝试修改指针变量中存储的地址（第 18 行）时会生成这些消息——这些消息会在 Xcode 文本编辑器中出现错误的代码行上。在第 15 行，当程序尝试解引用 ptr 或尝试输出 ptr 指向的值时，不会发生错误，因为该语句中既没有修改指针，也没有修改它指向的数据。

```cpp
// Fig. 8.12: fig08_12.cpp
// Attempting to modify a constant pointer to constant data.
#include <iostream>
using namespace std;

int main()
{
   int x = 5, y;

   // ptr is a constant pointer to a constant integer.
   // ptr always points to the same location; the integer
   // at that location cannot be modified.
   const int *const ptr = &x;

   cout << *ptr << endl;

   *ptr = 7; // error: *ptr is const; cannot assign new value
   ptr = &y; // error: ptr is const; cannot assign new address
} // end main
```

Xcode LLVM 编译器错误消息：

只读变量不可赋值
只读变量不可赋值

图 8.12 | 尝试修改指向常量数据的常量指针。（第 2 部分，共 2 部分）

## 8.7 sizeof 运算符

编译时一元运算符 sizeof 在程序编译期间确定内置数组或任何其他数据类型、变量或常量的字节大小。当应用于内置数组的名称时，如图 8.13（第 13 行）所示，sizeof 运算符以 size_t 类型的值返回内置数组中的总字节数。我们用于编译此程序的计算机将 double 类型的变量存储在 8 字节内存中，并且 numbers 被声明为具有 20 个元素（第 11 行），因此它在内存中使用 160 字节。当应用于接收内置数组作为参数的函数中的指针参数（第 22 行）时，sizeof 运算符返回指针的字节大小（在我们使用的系统上为 4 字节）——而不是内置数组的大小。

常见编程错误 8.3
在函数中使用 sizeof 运算符来查找内置数组参数的字节大小，结果是指针的字节大小，而不是内置数组的字节大小。

```cpp
// Fig. 8.13: fig08_13.cpp
// sizeof operator when used on a built-in array's name
// returns the number of bytes in the built-in array.
#include <iostream>
using namespace std;
```

图 8.13 | 当应用于内置数组的名称时，sizeof 运算符返回内置数组中的字节数。（第 1 部分，共 2 部分）

