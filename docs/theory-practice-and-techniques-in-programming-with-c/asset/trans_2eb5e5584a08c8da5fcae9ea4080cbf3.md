

collection. J Appl Crystallogr. 2004, 37: 399-409. 10.1107/S0021889804005874.

34. Steller I, Bolotovsky R, Rossmann MG: An algorithm for automatic indexing of oscillation images using Fourier analysis. J Appl Crystallogr. 1997, 30: 1036-1040. 10.1107/S0021889897008777.

35. Terwilliger TC, Berendzen J: Automated MAD and MIR structure solution. Acta Crystallogr D. 1999, 55: 849-861.

36. Wu ZD, Jiang T, Su WJ: Efficient computation of shortest absent words in a genomic sequence. Inform Process Lett. 2010, 110 (14-15): 596-601. 10.1016/j.ipl.2010.05.008.

37. Wulf W, Shaw M: Global variable considered harmful. SIGPLAN Notices. 1973, 8: 28-34.

![](img/a731e61117de9fb6458a81831effc8ca_286_0.png)

# 指针

## 7.1 指针的基本概念

### 关键要点

指针提供了一种访问变量而无需直接引用该变量的方法。使用的机制是变量的地址。程序语句可以使用变量的地址作为一种邮政信箱，间接引用变量。指针是只能保存内存地址的变量。

### 声明指针

指针被声明为指向特定数据类型。在类型后写一个“&”以指示这是指向该类型的指针。

### 指针和内存地址

在程序执行期间，每个对象（如变量或数组）都位于内存区域的某个位置。对象在内存中的位置称为其地址。在 C++ 中有一个地址（或引用）运算符 &，允许你获取对象的地址。

### 学习目标

- 描述如何在 C++ 中使用指针
- 解释指针的声明

### 定义

指针是一个值为另一个变量地址的变量。像任何变量或常量一样，在使用指针之前必须先声明它。指针变量声明的一般形式是：

type *var-name;

这里，type 是指针的基类型；它必须是有效的 C++ 类型，var-name 是指针变量的名称。用于声明指针的星号与用于乘法的星号相同。但是，在此语句中，星号用于将变量指定为指针。以下是有效的指针声明：

```
int *ip; // pointer to an integer
double *dp; // pointer to a double
float *fp; // pointer to a float
char *ch // pointer to character
```

所有指针的值的实际数据类型（无论是整数、浮点数、字符或其他）都是相同的，即表示内存地址的长十六进制数。不同数据类型的指针之间的唯一区别是指针所指向的变量或常量的数据类型。

C++ 是一种非常丰富的语言，具有众多特性。指针是 C++ 的强大特性之一。指针允许直接处理内存地址，并有助于创建和操作动态数据结构，如链表、队列和栈。

C++ 指针易学且有趣。某些 C++ 任务使用指针可以更轻松地完成，而其他 C++ 任务（如动态内存分配）则离不开指针。如您所知，每个变量都有其内存位置，每个内存位置都有定义的地址，可以使用和号（&）**运算符**访问，该运算符表示内存中的地址。

*运算符* 是能够操作值或运算符的对象。

```
#include <iostream>
using namespace std;

int main () {
   int var1;
   char var2[10];

   cout << "Address of var1 variable: ";
   cout << &var1 << endl;

   cout << "Address of var2 variable: ";
   cout << &var2 << endl;

   return 0;
}
```

编译并执行上述代码后，将产生类似以下的结果：

```
Address of var1 variable: 0xbffeb5c0
Address of var2 variable: 0xbffeb5b6
```

### 在 C++ 中使用指针

有几个重要操作，我们将非常频繁地对指针执行这些操作。

- 我们定义指针变量
- 将变量的地址赋给指针，以及
- 最后访问**指针**变量中可用地址处的值。这是通过使用一元运算符 * 完成的，该运算符返回其操作数所指定地址处变量的值。

指针是包含内存地址的变量。通常，这个地址是另一个变量的位置。

以下示例使用了这些操作：

```
#include <iostream>
using namespace std;
int main () {
   int var = 20;   // actual variable declaration.
   int *ip;    // pointer variable

   ip = &var;  // store address of var in pointer variable

   cout << "Value of var variable: ";
   cout << var << endl;

   // print the address stored in ip pointer variable
   cout << "Address stored in ip variable: ";
   cout << ip << endl;

   // access the value at the address available in pointer
   cout << "Value of *ip variable: ";
   cout << *ip << endl;

   return 0;
}
```

编译并执行上述代码后，将产生类似以下的结果：

变量 var 的值：20

ip 变量中存储的地址：0xbfc601ac

*ip 变量的值：20

### 指针的优点

指针有一些优点，例如：

- 指针通过在多个实体之间共享某些例程来提高效率，它允许代码的不同部分轻松共享信息
- 指针能够实现复杂的“链接”数据结构，如链表、二叉树和图
- 这是一种在需要时直接操作变量**内存**位置的方法

**内存** 是计算机中的内部存储区域。术语内存指以芯片形式存在的数据存储。

### 指针声明

“指针声明”命名一个指针变量，并指定变量所指向的对象的类型。声明为指针的变量保存一个内存地址。

### 取地址运算符 (&)

可以通过在变量名前加上和号（&）来获取变量的地址，这称为 _取地址运算符_。例如：

```
foo = &myvar;
```

这将把变量 myvar 的地址赋给 foo；通过在变量 myvar 名称前加上 _取地址运算符_ (&)，我们不再将变量本身的内容赋给 foo，而是其地址。

变量在内存中的实际地址在运行时之前无法得知，但为了帮助澄清某些概念，让我们假设 myvar 在运行时被放置在内存地址 1776。

在这种情况下，请考虑以下代码片段：

278
Theory, Practice and Techniques in Programming with C++

```
myvar = 25;

    foo = &myvar;

    bar = myvar;
```

执行此代码后，每个变量中包含的值如下图所示：

![](img/a731e61117de9fb6458a81831effc8ca_291_0.png)

- 首先，我们将值 25 赋给 myvar（我们假设其内存地址为 1776 的变量）。
- 第二条语句将 foo 赋为 myvar 的地址，我们假设该地址为 1776。
- 最后，第三条语句将 myvar 中包含的值赋给 bar。这是一个标准赋值操作，如前几章中已多次执行。

第二条和第三条语句的主要区别在于 *取地址* 运算符 (&) 的出现。

存储另一个变量地址的变量（如前示例中的 foo）就是 C++ 中所谓的 *指针*。指针是语言的一项非常强大的特性，在低级编程中有许多用途。稍后，我们将看到如何声明和使用指针。

### 解引用运算符 (*)

存储另一个变量地址的变量称为 *指针*。据说指针“指向”它们存储地址的变量。

指针的一个有趣特性是，它们可以用于直接访问它们指向的变量。这是通过在指针名前加上 *解引用运算符* (*).* 完成的。该运算符本身可以读作“由...指向的值”。

因此，沿用前示例中的值，以下语句：

```
baz = *foo;
```

