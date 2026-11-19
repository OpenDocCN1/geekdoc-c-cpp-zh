

} printVector(* p); // need to add * before p
}

int main(int argc, char *argv[])
{
    Vector v1;
    v1.x = 3;
    v1.y = 6;
    v1.z = -2;
    printVector(v1);
    changeVector(&v1); // address of v1
    printVector(v1);

    return EXIT_SUCCESS;
}

函数 changeVector 的参数是一个指针：

```
void changeVector(Vector * p)
```

这意味着 p 是函数 changeVector 帧中的一个指针。如果你回头查看表 4.4，这种使用 * 的方式会使 p 成为一个指针。在第 21 行调用 changeVector 时，main 提供了一个 Vector 对象的地址，即 &v1。通过显示调用栈可以理解这一点：

| 帧 | 符号 | 地址 | 值 | 值 | 值 | 值 | 值 |
|---|---|---|---|---|---|---|---|
| changeVector | p | 208 | A100 | | | | |
| | RL | 200 | 第 22 行 | | | | |
| main | v1.z | 108 | -2 | -3 | 7 | | |
| | v1.y | 104 | 6 | 5 | 第 9 行 | 第 10 行 | 第 11 行 |
| | v1.x | 100 | 3 | | | | |

与复制整个对象（逐个属性）不同，参数 p 仅存储对象 v1 的地址。这是第一个属性的地址。-> 符号（第 9-11 行）获取地址处的值，然后获取对象的相应属性。指针常与结构体一起使用，C 语言有这种特殊语法 ->。

```
p -> x
```

等同于

```
(*p).x
```

这首先对 p 进行解引用，然后对 x 应用 . 运算符。解引用是使用 * 的另一种方式，如表 4.4 所述。如果 -> 位于赋值语句的左侧（LHS），则会修改该属性（即写入）。如果 -> 位于赋值语句的右侧（RHS），则会读取该属性。

在第 12 行，当 changeVector 调用 printVector 时，我们需要在 p 前面加上 *。在 changeVector 中，p 是一个指针。然而，printVector 期望一个对象，因为该行中没有 *：

void printVector(Vector v)

在 changeVector 中，在 p 前面加上 * 会对指针进行解引用，如表 4.4 所述。因此，存储在地址 100-112 的对象会被复制到 printVector 的参数中。我们如何知道对象被复制了？在 C 语言中，传递参数给函数时，参数总是被复制。如果参数是 Vector *，则复制地址。如果 printVector 中 Vector 后面没有 *，则参数是一个对象。结果，对象被复制。如果在 printVector 内部更改了 v 的属性，那么当函数结束时，这些更改将丢失。使用对象的语法是：

- 如果 p 的值是对象的地址，请使用 p -> x。允许在 -> 前面或后面加空格，但 - 和 > 之间不能加空格。
- 如果 v 是一个对象（而不是地址），请使用 v.x。

函数可以返回一个 Vector 对象。以下示例展示了一个构造函数，用于创建并初始化一个新对象：

```
// CH17:vectorconstruct.c
#include <stdio.h>
#include <stdlib.h>
#include "vector.h"
Vector Vector_construct(int a, int b, int c)
{
    Vector v;
    v.x = a;
    v.y = b;
    v.z = c;
    return v;
}
void Vector_print(Vector v)
{
    printf("The vector is (%d, %d, %d).\n", v.x, v.y, v.z);
}
int main(int argc, char * argv[])
{
    Vector v1 = Vector_construct(3, 6, -2);
    Vector_print(v1);
    return EXIT_SUCCESS;
}
```

构造函数有几个优点：它使程序更易于阅读。三个参数提醒程序员，Vector 对象有三个属性。构造函数应保证始终初始化所有属性。未初始化的变量可能导致程序以令人惊讶的方式运行。在调用构造函数之前，v1 已经位于 main 函数帧的调用栈上。当构造函数返回对象时，v（来自构造函数）的属性会逐个复制到 v1 的属性中。然后，构造函数的帧被弹出，v 不再存在。当构造函数返回时，属性会被复制到调用函数（main）中的对象。如果对象有许多属性，这个构造函数效率低下，因为需要复制属性。一种解决方案是将构造的对象保留在堆内存中，而不复制属性，如下所示。

```
// CH17:vectormalloc.c
#include <stdio.h>
#include <stdlib.h>
#include "vector.h"

Vector * Vector_construct(int a, int b, int c) // notice *
{
    Vector * v;
    v = malloc(sizeof(Vector)); // pay attention to sizeof
    if (v == NULL) // allocation fail
    {
        printf("malloc fail\n");
        return NULL;
    }
    v -> x = a;
    v -> y = b;
    v -> z = c;
    return v;
}

void Vector_destruct(Vector * v)
{
    free (v);
}

void Vector_print(Vector * v)
{
    printf("The vector is (%d, %d, %d).\n", v -> x, v -> y, v -> z);
}

int main(int argc, char * argv[])
{
    Vector * v1;
    v1 = Vector_construct(3, 6, -2);
// RL
    if (v1 == NULL) { return EXIT_FAILURE; }
    Vector_print(v1);
    Vector_destruct(v1); // remember to free
    return EXIT_SUCCESS;
}
```

该程序在第 29 行创建一个 Vector 指针。它将获得由 Vector_construct 返回的堆内存地址。调用 malloc 会分配一块位于堆中的内存。其大小足以容纳三个整数。假设 malloc 返回 A60000。表 17.2 显示了栈和堆内存。

指针采用调用 malloc 返回的地址。由于它是一个指针，程序使用 -> 来访问属性。这些语句：

```
v -> x = a;
v -> y = b;
v -> z = c;
```

### 表 17.2：Vector_construct 调用 malloc 分配堆内存。

| 帧 | 符号 | 地址 | 值 | 地址 | 值 |
|---|---|---|---|---|---|
| | v | 228 | A60000 | 60000 | 垃圾值 |
| | c | 224 | -2 | 60004 | 垃圾值 |
| Vector_construct | b | 220 | 6 | 60000 | 垃圾值 |
| | a | 216 | 3 | | |
| | VA | 208 | A100 | | |
| | RL | 200 | RL | | |
| main | v1 | 100 | 垃圾值 | | |
| | | 栈内存 | | 堆内存 | |

分别将地址 60000、60004 和 60008 处的值修改为 3、6 和 -2。当 Vector_construct 返回时，v 的值被写入返回地址 100。因此，调用栈变为：

| 帧 | 符号 | 地址 | 值 |
|---|---|---|---|
| main | v1 | 100 | A60000 |

必须通过调用 free 来释放堆内存。这就是析构函数 Vector_destruct 的目的。构造函数和析构函数的概念将在下文进一步说明。

## 17.4 构造函数和析构函数

有时对象需要包含管理动态分配内存的指针。请考虑以下示例：

```
// CH17:person.h
#ifndef PERSON_H
#define PERSON_H
typedef struct
{ // date of birth
    int year;
    int month;
    int day;
    char * name; // this is a pointer
} Person;
Person * Person_construct(int y, int m, int d, char * n);
void Person_destruct(Person * p);
void Person_print(Person * p);
#endif
```

每个 Person 对象有四个属性，三个用于出生日期，一个用于姓名。姓名是一个指针，因为一个人的姓名长度未知。如果姓名是以固定长度创建的，那么该属性必须使用最长的可能姓名，当姓名较短时会浪费内存。按需分配姓名长度更高效。这是一种良好的编程习惯。

```
// CH17:personconstruct.c
#include "person.h"
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
Person * Person_construct(int y, int m, int d, char * n)
{
    Person * p = NULL;
    p = malloc(sizeof(Person));
    if (p == NULL) { return NULL; } // malloc fail
    p -> year = y;
    p -> month = m;
    p -> day = d;
    p -> name = strdup(n); // malloc + strcpy
    if ((p -> name) == NULL) // malloc fail
    {
        free(p);
        return NULL;
    }
    return p;
}
```

请注意，构造函数按与头文件中声明相同的顺序初始化属性。这是一种良好的编程习惯。为了清晰起见，尽量保持一致性。这种习惯可以防止意外忘记初始化属性。以下是析构函数：

```
// CH17:persondestruct.c
#include "person.h"
#include <stdlib.h>
void Person_destruct(Person * p)
{
    free (p -> name); // p -> name must be freed before p is freed
    free (p);
}
```

构造函数调用 strdup，而 strdup 调用 malloc。请注意，析构函数释放内存的顺序与构造函数分配内存的顺序相反。如果析构函数在 free (p -> name) 之前调用 free (p)，那么 free (p -> name) 将无效。如果析构函数不调用 free (p -> name)，那么程序会泄漏内存。请记住，每个 malloc 都必须有对应的 free。以下是 Person_print 函数的实现：

```
// CH17:personprint.c
#include "person.h"
#include <stdio.h>
void Person_print(Person * p)

