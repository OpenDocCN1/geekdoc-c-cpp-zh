

它具有特定的年份、品牌和颜色。我的汽车也有这些属性，但值不同（例如车牌号）。

- “Desk”是一个结构体。每张桌子都有属性，例如宽度、高度、抽屉数量、重量、材质、位置等。你办公室里的桌子是一个实例。它是一张特定的桌子，这些属性具有特定的值；这些值（例如位置）与你家里的桌子不同。

这是一个为向量创建新类型的示例。向量有三个属性：x、y 和 z。这个新类型称为 Vector，它将这些属性组合在一起。

```c
// CH17:vector.h
#ifndef VECTOR_H
#define VECTOR_H
typedef struct
{
    int x;
    int y;
    int z;
} Vector; // remember ; after the name
#endif
```

该类型以 typedef struct 开头；这告诉 gcc 在这里定义了一个新类型。该类型包含多个属性，它们构成一个结构体。在右花括号之后，Vector 是新类型的名称。在本书中，新类型的名称以大写字母 V 开头。通常每个头文件中只有一个结构体，文件名与结构体名称相同，但为小写（vector.h）。结构体 Vector 定义在头文件 vector.h 中。在下面的程序中，v1 是一个 Vector 对象。该对象有三个属性。要访问属性，需要在 v1 后加一个句点，例如 v1.x 和 v1.y。

```c
// CH17:vector.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "vector.h" // use " ", not < >
int main(int argc, char *argv[])
{
    Vector v1;
    v1.x = 3;
    v1.y = 6;
    v1.z = -2;
    printf("The vector is (%d, %d, %d).\n", v1.x, v1.y, v1.z);
    return EXIT_SUCCESS;
}
```

程序的输出如下：

```
The vector is (3, 6, -2).
```

第 8 行实际上做什么？它在调用栈上创建一个对象。类型 Vector 需要三个整数，调用栈存储这三个整数。每个属性是一个 int，占用 4 字节。属性未初始化，值为垃圾值。第 9 行将地址 100 处的值更改为 3。

表 17.1：第 8 行在栈内存中创建一个名为 v1 的 Vector 对象；属性未初始化。第 9 行将 3 赋值给 v1.x。

| 符号 | 地址 | 值 | 值 |
|---|---|---|---|
| v1.z | 108 | 垃圾值 | 垃圾值 |
| v1.y | 104 | 垃圾值 | 垃圾值 |
| v1.x | 100 | 垃圾值 | 垃圾值 → 3 |

对象的地址表示为 &v1。这也是第一个属性的地址，即 &v1.x。它们指向同一个内存地址，但类型不同：&v1 的类型是 Vector *，&v1.x 的类型是 int *。第二个属性 v1.y 的地址是第一个属性 &v1.x 的地址加上第一个属性的大小 sizeof(v1.x)。一般来说，以下两个等式成立：(1) 对象的地址与对象第一个属性的地址相同。(2) 第 i 个属性的地址是对象的地址加上第一个、第二个、...、(i - 1) 个属性的大小。

可以将一个 Vector 对象复制到另一个 Vector 对象，如下例所示。

```c
// CH17:vector2.c
#include <stdio.h>
#include <stdlib.h>
#include "string.h"
#include "vector.h"
int main(int argc, char * argv[])
{
Vector v1;
v1.x = 3;
v1.y = 6;
v1.z = -2;
printf("The vector is (%d, %d, %d).\n", v1.x, v1.y, v1.z);
Vector v2 = {0};
printf("The vector is (%d, %d, %d).\n", v2.x, v2.y, v2.z);
v2 = v1; // copy v1's attributes to v2's attributes
printf("The vector is (%d, %d, %d).\n", v2.x, v2.y, v2.z);
v1.x = -4;
v2.y = 5;
printf("The vector is (%d, %d, %d).\n", v1.x, v1.y, v1.z);
printf("The vector is (%d, %d, %d).\n", v2.x, v2.y, v2.z);
return EXIT_SUCCESS;
}
```

程序的输出是：

```
The vector is (3, 6, -2).
The vector is (0, 0, 0).
The vector is (3, 6, -2).
The vector is (-4, 6, -2).
The vector is (3, 5, -2).
```

第 13 行创建一个名为 v2 的 Vector 对象，并将每个属性初始化为零。请记住，C 语言不会初始化属性。必须显式初始化属性。第 15 行将 v1 的属性复制到 v2 的属性。属性从 v1 逐个复制到 v2。第 15 行等效于

```c
v2.x = v1.x;
v2.y = v1.y;
v2.z = v1.z;
```

两个对象的属性值相同：v2.x 是 3，v2.y 是 6，v2.z 是 -2。由于 v1 和 v2 在调用栈中占据不同的地址，更改 v1 的属性不会影响 v2 的属性，反之亦然。第 17 行更改 v1.x；第 18 行更改 v2.y。影响仅限于相应的地址。因此，第 19 行和第 20 行打印不同的值。

第 15、17 和 18 行类似于下面使用 int 的示例。尽管在 int c = a; 之后 a 和 c 具有相同的值，但它们的值可以在随后的行中独立修改。

```c
int a = 5;
int c = a; // c and a have the same value, 5
a = -6; // a is -6, c is still 5
c = 19; // c is 19, a is still -6
```

尽管 Vector 是一种类型并且支持赋值 =，但该类型不具有所有内置类型（int、char、double 等）的属性。例如，我们不能使用 == 或 != 来比较两个 Vector 对象：

```c
Vector v1;
Vector v2;
v1.x = 1;
v1.y = 2;
v1.z = 3;
v2.x = 0;
v2.y = -1;
v2.z = -2;
if (v1 != v2)
{
    printf("v1 and v2 are different.\n");
}
```

编译此函数时，gcc 会报错：

```
invalid operands to binary !=
```

如果我们想比较两个 Vector 对象，必须编写一个比较属性的函数，例如，

```c
int equalVector(Vector v1, Vector v2)
// return 0 if any attribute is different, 1 if all attributes are equal
{
    if (v1.x != v2.x) { return 0; }
    if (v1.y != v2.y) { return 0; }
    if (v1.z != v2.z) { return 0; }
    return 1;
}
```

## 17.2 作为参数的对象

可以将 Vector 对象作为函数参数传递。当将对象作为参数传递时，所有属性都会被复制到被调用函数的参数中。这与传递其他类型的对象（例如 int 和 double）相同。传递的是参数的副本。下面的示例显示了一个用于打印 Vector 对象的独立打印函数：

| 帧 | 符号 | 地址 | 值 |
|---|---|---|---|
| printVector | v.z | 216 | -2 |
| | v.y | 212 | 6 |
| | v.x | 208 | 3 |
| | RL | 200 | 第 16 行 |
| main | v1.z | 108 | -2 |
| | v1.y | 104 | 6 |
| | v1.x | 100 | 3 |

```c
// CH17:vectorarg.c
#include <stdio.h>
#include <stdlib.h>
#include "vector.h"
void printVector(Vector v)
{
    printf("The vector is (%d, %d, %d).\n", v.x, v.y, v.z);
}
int main(int argc, char *argv[])
{
    Vector v1;
    v1.x = 3;
    v1.y = 6;
    v1.z = -2;
    printVector(v1);
    return EXIT_SUCCESS;
}
```

我们怎么知道属性被复制了？在下面的程序中，changeVector 更改传递给它的 Vector 对象。但是，在 main 内部，v1 的属性保持不变。

```c
// CH17:vectorarg2.c
#include <stdio.h>
#include <stdlib.h>
#include "vector.h"
void printVector(Vector v)
{
    printf("The vector is (%d, %d, %d).\n", v.x, v.y, v.z);
}
void changeVector(Vector v)
{
    v.x = 5;
    v.y = -3;
    v.z = 7;
    printVector(v);
}
int main(int argc, char * argv[])
{
    Vector v1;
    v1.x = 3;
    v1.y = 6;
    v1.z = -2;
    printVector(v1);
    changeVector(v1);
    printVector(v1);
    return EXIT_SUCCESS;
}
```

此程序的输出是：

```
The vector is (3, 6, -2).
The vector is (5, -3, 7).
The vector is (3, 6, -2).
```

调用 changeVector 会将一个新帧压入调用栈。参数是一个具有三个属性的对象。值从调用函数复制到新帧中。函数 changeVector 更改其自身帧中对象的属性。当 changeVector 结束时，帧被弹出，程序在 main 中恢复。main 中 v1 的属性保持不变。

## 17.3 对象和指针

可以在函数内更改对象的属性，并在函数返回后保留更改。为此，我们需要使用指针。考虑此示例。

```c
// CH17:vectortr.c
#include <stdio.h>
#include <stdlib.h>
#include "vector.h"

void printVector(Vector v)
{
    printf("The vector is (%d, %d, %d).\n", v.x, v.y, v.z);
}

void changeVector(Vector * p)
{
    p->x = 5;
    p->y = -3;
    p->z = 7;
```

