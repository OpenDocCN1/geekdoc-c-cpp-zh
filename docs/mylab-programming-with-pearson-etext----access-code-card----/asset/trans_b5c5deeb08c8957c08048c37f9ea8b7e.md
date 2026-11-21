

7 size_t getSize( double * ); // prototype
8
9 int main()
10 {
11 double numbers[ 20 ]; // 20 doubles; occupies 160 bytes on our system
12
13 cout << "The number of bytes in the array is " << sizeof( numbers );
14
15 cout << "\nThe number of bytes returned by getSize is "
16 << getSize( numbers ) << endl;
17 // end main
18
19 // return size of ptr
20 size_t getSize( double *ptr )
21 {
22 return sizeof( ptr );
23 } // end function getSize

数组中的字节数为 160
getSize 返回的字节数为 4

**图 8.13** | 当对内置数组名应用 sizeof 运算符时，返回内置数组中的字节数
（第 2 部分，共 2 部分）。

可以使用两个 sizeof 运算的结果来确定内置数组中的元素数量。例如，要确定内置数组
numbers 中的元素数量，请使用以下表达式（在编译时求值）：

```
sizeof numbers / sizeof( numbers[ 0 ] )
```

该表达式将 numbers 中的字节数（160，假设双精度浮点数为 8 字节）除以
内置数组第 0 个元素的字节数（8），从而得到 numbers 中的元素数量（20）。

## 确定基本类型、内置数组和指针的大小

图 8.14 使用 sizeof 计算存储许多标准数据类型所用的字节数。该输出是在 Windows 7 计算机上使用 Visual C++ 2012 的默认设置生成的。类型大小取决于平台。在另一个系统上，例如，double 和 long double 的大小可能不同。

```
1 // Fig. 8.14: fig08_14.cpp
2 // sizeof operator used to determine standard data type sizes.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 char c; // variable of type char
9 short s; // variable of type short
int i; // variable of type int
long l; // variable of type long
long ll; // variable of type long long
float f; // variable of type float
double d; // variable of type double
long double ld; // variable of type long double
int array[ 20 ]; // built-in array of int
int *ptr = array; // variable of type int *

cout << "sizeof c = " << sizeof c
<< " sizeof(char) = " << sizeof( char )
<< "\nsizeof s = " << sizeof s
<< " sizeof( short ) = " << sizeof( short )
<< "\nsizeof i = " << sizeof i
<< " sizeof( int ) = " << sizeof( int )
<< "\nsizeof l = " << sizeof l
<< " sizeof( long ) = " << sizeof( long )
<< "\nsizeof ll = " << sizeof ll
<< " sizeof( long long ) = " << sizeof( long long )
<< "\nsizeof f = " << sizeof f
<< " sizeof( float ) = " << sizeof( float )
<< "\nsizeof d = " << sizeof d
<< " sizeof( double ) = " << sizeof( double )
<< "\nsizeof ld = " << sizeof ld
<< " sizeof( long double ) = " << sizeof( long double )
<< "\nsizeof array = " << sizeof array
<< " sizeof ptr = " << sizeof ptr << endl;
} // end main
```

sizeof c = 1 sizeof(char) = 1
sizeof s = 2 sizeof( short ) = 2
sizeof i = 4 sizeof( int ) = 4
sizeof l = 4 sizeof( long ) = 4
sizeof ll = 8 sizeof( long long ) = 8
sizeof f = 4 sizeof( float ) = 4
sizeof d = 8 sizeof( double ) = 8
sizeof ld = 8 sizeof( long double ) = 8
sizeof array = 80
sizeof ptr = 4

**图 8.14** | 用于确定标准数据类型大小的 sizeof 运算符。（第 2 部分，共 2 部分）

> **可移植性提示 8.1**
> 
> 存储特定数据类型所用的字节数在不同系统中可能有所不同。编写依赖于数据类型大小的程序时，请始终使用 sizeof 来确定存储数据类型所用的字节数。

sizeof 运算符可以应用于任何表达式或类型名。当 sizeof 应用于变量名（不是内置数组的名称）或其他表达式时，将返回存储该表达式特定类型所用的字节数。仅当类型名（例如 int）作为其操作数提供时，才需要使用 sizeof 伴随的括号。当 sizeof 的操作数是表达式时，不需要括号。请记住，sizeof 是编译时运算符，因此 sizeof 的操作数不会被求值。

## 8.8 指针表达式和指针运算

本节描述了可以将指针作为操作数的运算符以及这些运算符如何与指针一起使用。C++ 支持指针运算——可以对指针执行少数几个算术运算。指针运算仅适用于指向内置数组元素的指针。

可以对指针执行递增 (++) 或递减 (--)，可以向指针添加整数 (+ 或 +=) 或从指针减去整数 (- 或 -=)，也可以用同一类型的另一个指针减去一个指针——此特定操作仅适用于两个指向同一内置数组元素的指针。

> **可移植性提示 8.2**
> 当今大多数计算机具有四字节或八字节整数。由于指针运算的结果取决于指针所指向对象的大小，因此指针运算取决于机器。

假设已声明 int v[5] 且其首元素位于内存位置 3000。假设指针 vPtr 已初始化为指向 v[0]（即 vPtr 的值为 3000）。图 8.15 说明了四字节整数机器上的这种情况。可以使用以下任一语句将变量 vPtr 初始化为指向 v（因为内置数组的名称求值为其第 0 个元素的地址）：

```
int *vPtr = v;
int *vPtr = &v[ 0 ];
```

![](img/0310f3cd20c160f0738f75124d000f05_388_0.png)

**图 8.15** | 内置数组 v 和指向 v 的指针变量 int *vPtr。

## 向指针添加整数和从指针减去整数

在常规算术中，加法 3000 + 2 得出的值是 3002。指针运算通常不是这种情况。当向指针添加整数或从指针减去整数时，指针并不是简单地按该整数递增或递减，而是按该整数乘以指针所引用对象的大小进行递增或递减。字节数取决于对象的数据类型。例如，语句

```
vPtr += 2;
```

将产生 3008（来自计算 3000 + 2 * 4），假设 int 占用四字节内存。在内置数组 v 中，vPtr 现在将指向 v[2]（图 8.16）。如果 int 占用八字节内存，则上述计算将导致内存位置 3016（3000 + 2 * 8）。

![](img/0310f3cd20c160f0738f75124d000f05_389_0.png)

**图 8.16** | 指针运算后的指针 vPtr。

如果 vPtr 已递增到 3016（指向 v[4]），则语句
vPtr -= 4;
将把 vPtr 重新设置为 3000——即内置数组的开头。如果指针按 1 递增或递减，可以使用递增 (++) 和递减 (--) 运算符。

```
++vPtr;
vPtr++;
```

使指针递增以指向内置数组的下一个元素。下列每条语句

```
--vPtr;
vPtr--;
```

使指针递减以指向内置数组的前一个元素。

> **错误预防提示 8.5**
> 指针运算没有边界检查。必须确保每个向指针添加整数或从指针减去整数的指针运算都生成一个引用内置数组范围内元素的指针。

## 减去指针

指向同一内置数组的指针变量可以相互相减。例如，如果 vPtr 包含地址 3000 而 v2Ptr 包含地址 3008，则语句

```
x = v2Ptr - vPtr;
```

将把 vPtr 到 v2Ptr 之间的内置数组元素数量（在此例中为 2）赋给 x。指针运算仅对指向内置数组的指针有意义。除非两个同类型变量是内置数组的相邻元素，否则不能假设它们在内存中是连续存储的。

> **常见编程错误 8.4**
> 减去或比较不引用同一内置数组元素的两个指针是逻辑错误。

