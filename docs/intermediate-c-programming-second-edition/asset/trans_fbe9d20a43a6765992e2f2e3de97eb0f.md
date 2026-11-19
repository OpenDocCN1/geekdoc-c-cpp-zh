

## 17.5 结构体中的结构体

结构体的属性可以是另一个结构体吗？可以。在这个示例中，我们将 Person 的出生日期从三个整数移动到一个 `Date` 对象中：

```c
// CH17:dateofbirth.h
#ifndef DATEOFBIRTH_H
#define DATEOFBIRTH_H
typedef struct
{
    int year;
    int month;
    int day;
} DateOfBirth;
DateOfBirth DateOfBirth_construct(int y, int m, int d);
void DateOfBirth_print(DateOfBirth d);
#endif
```

这是实现函数的文件：

```c
// CH17:dateofbirth.c
#include "dateofbirth.h"
#include <stdio.h>
DateOfBirth DateOfBirth_construct(int y, int m, int d)
{
    DateOfBirth dob;
    dob.year = y;
    dob.month = m;
    dob.day = d;
    return dob;
}
void DateOfBirth_print(DateOfBirth d)
{
    printf("Date of Birth: %d/%d/%d\n", d.year, d.month, d.day);
}
```

这是使用 DateofBirth 的 Person 的头文件：

```c
// CH17:person.h
#ifndef PERSON_H
#define PERSON_H
typedef struct
{
    char * name;
    DateOfBirth dob;
} Person;
Person * Person_construct(char * n, int y, int m, int d);
void Person_destruct(Person * p);
Person * Person_copy(Person * p);
Person * Person_assign(Person * p1, Person * p2);
void Person_print(Person * p);
#endif
```

这是 Person 的函数：

```c
// CH17:person6.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "dateofbirth.h"
#include "person6.h"
int main(int argc, char * argv[])
{
    Person * p1 = Person_construct("Amy", 1989, 8, 21);
    Person * p2 = Person_construct("Jennifer", 1991, 2, 17);
    Person * p3 = Person_copy(p1); // create p3
    Person_print(p1);
    Person_print(p2);
    Person_print(p3);
    p3 = Person_assign(p3, p2); // change p3
    Person_print(p3);
    Person_destruct(p1);
    Person_destruct(p2);
    Person_destruct(p3);
    return EXIT_SUCCESS;
}
Person * Person_construct(char * n, int y, int m, int d)
{
    Person * p;
    p = malloc(sizeof(Person));
    if (p == NULL)
    {
        printf("malloc fail\n");
        return NULL;
    }
    p -> name = strdup(n);
    p -> dob = DateOfBirth_construct(y, m, d);
    return p;
}
void Person_destruct(Person * p)
{
    // p must be released after p -> name has been released
    free (p -> name);
    free (p);
}
Person * Person_copy(Person * p)
{
    return Person_construct(p -> name, p -> dob.year,
                            p -> dob.month, p -> dob.day);
}
Person * Person_assign(Person * p1, Person * p2)
{
    free(p1 -> name);
    p1 -> dob = p2 -> dob;
    p1 -> name = strdup(p2 -> name);
    return p1;
}
void Person_print(Person * p)
{
    printf("Name: %s. ", p -> name);
    DateOfBirth_print(p -> dob);
}
```

这个程序创建了结构体的层次结构。一个结构体包含另一个结构体。Person_construct 调用 DateOfBirth_construct。Person_print 调用 DateOfBirth_print。当程序变得更加复杂时，这种方法有一个优势：这样的层次结构对组织很有帮助。创建一个包含所有内容的结构体可能不切实际且不清楚。相反，我们应该将相关数据放在一起并创建一个结构体，例如 DateOfBirth 结构体。我们可以在其他结构体中使用这个结构体。每个结构体都应该有一个构造函数来初始化所有属性。如果结构体有指向动态分配内存的指针，那么请确保也有一个析构函数。如果需要深拷贝（在大多数情况下都适用），请记住编写拷贝构造函数和赋值函数。

## 17.6 二进制文件与对象

本节解释如何将对象写入文件以及如何从文件读取对象。本节将讨论文本文件和二进制文件。示例中使用 Vector 作为结构体。以下程序包含两个写入函数和两个读取函数。Vector_writet 和 Vector_readt 使用文本文件。Vector_writeb 和 Vector_readb 使用二进制文件。使用文本文件时，读写对象就像依次读写一个属性一样简单。两个函数必须按相同的顺序处理属性。如果顺序不同，结果将是错误的。Vector_writeb 和 Vector_readb 在调用 fopen 时在第二个参数中添加 b 以二进制模式打开文件（即，"rb" 用于读取，"wb" 用于写入）。某些操作系统（包括 Linux）实际上会忽略 b。它主要用于不同系统之间的兼容性。表 17.5 描述了文本文件和二进制文件的不同函数。

| 操作 | 文本文件 | 二进制文件 |
| :--- | :--- | :--- |
| 打开文件 | fopen | fopen |
| 写入文件 | fprintf | fwrite |
| 读取 | fgetc, fgets, 或 fscanf | fread |

这个程序展示了如何读写文本文件和二进制文件。文本文件的函数 Vector_writet 和 Vector_readt 应该易于理解。二进制文件的函数 Vector_writeb 和 Vector_readb 使用 fwrite 和 fread。

```c
// CH17:vectorfile.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "vector.h"
Vector Vector_construct(int a, int b, int c)
{
    Vector v;
    v.x = a;
    v.y = b;
    v.z = c;
    return v;
}
void Vector_print(char * name, Vector v)
{
    printf("%s is (%d, %d, %d)\n", name, v.x, v.y, v.z);
}
void Vector_writet(char * filename, Vector v) // write to a text file
{
    FILE * fptr;
    fptr = fopen(filename, "w");
    if (fptr == NULL)
    {
        printf("Vector_writet fopen fail\n");
        return;
    }
    fprintf(fptr, "%d %d %d", v.x, v.y, v.z);
    fclose (fptr);
}
Vector Vector_readt(char * filename) // read from a text file
{
    Vector v = Vector_construct(0, 0, 0);
    FILE * fptr;
    fptr = fopen(filename, "r");
    if (fptr == NULL)
    {
        printf("Vector_readt fopen fail\n");
        return v;
    }
    if (fscanf(fptr, "%d %d %d", &v.x, &v.y, &v.z) != 3)
    {
        printf("fscanf fail\n");
    }
    fclose (fptr);
    return v;
}
void Vector_writeb(char * filename, Vector v) // write to a binary file
{
    FILE * fptr;
    fptr = fopen(filename, "w"); // "w" same as "wb" in Linux
    if (fptr == NULL)
    {
        printf("Vector_writeb fopen fail\n");
        return;
    }
    if (fwrite(&v, sizeof(Vector), 1, fptr) != 1)
    {
        printf("fwrite fail\n");
    }
    fclose (fptr);
}
Vector Vector_readb(char * filename) // read from a binary file
{
    FILE * fptr;
    Vector v; // not initialized
    fptr = fopen(filename, "rb"); // "r" same as "rb" in Linux
    if (fptr == NULL)
    {
        printf("Vector_readb fopen fail\n");
        return v;
    }
    if (fread(&v, sizeof(Vector), 1, fptr) != 1)
    {
        printf("fread fail\n");
        return v;
    }
}
int main(int argc, char * argv[])
{
    Vector v1 = Vector_construct(13, 206, -549);
    Vector v2 = Vector_construct(-15, 8762, 1897);
    Vector_print("v1", v1);
    Vector_print("v2", v2);
    printf("=============================\n");
    Vector_writeb("vectort.dat", v1);
    v2 = Vector_readb("vectort.dat");
    Vector_print("v1", v1);
    Vector_print("v2", v2);
    Vector v1 = Vector_construct(2089, -3357, 1234);
    v2 = Vector_construct(7658, 0, 1876);
    printf("=============================\n");
    Vector_print("v1", v1);
    Vector_print("v2", v2);
    Vector_writeb("vectorb.dat", v1);
    v2 = Vector_readb("vectorb.dat");
    printf("=============================\n");
    Vector_print("v1", v1);
    Vector_print("v2", v2);
    return EXIT_SUCCESS;
}
```

要写入二进制数据，使用 `fwrite`。该函数需要四个参数：

- 1. 对象的地址。如果是对象（而不是指针），则需要在对象前添加 `&`。
- 2. 对象的大小，使用 `sizeof` 来获取对象的大小。
- 3. 要写入的对象数量。本示例只写入一个对象，因此值为 1。如果程序写入对象数组，则此参数为数组中的元素数量。
- 4. FILE 指针。

`fwrite` 的返回值是写入的对象数量。这个数量可能与第三个参数不同，例如，磁盘可能已满或只写入了一些元素。检查返回值是否与第三个参数相同是良好的编程习惯。`fwrite` 写入的数据需要由 `fread` 读取，而不是 `fscanf`。`fread` 需要四个参数，参数顺序与 `fwrite` 相同。

文本文件和二进制文件各有优缺点。如果数据存储在文本文件中，则可以在终端中使用 `more` 命令或在文本编辑器中读取它。`Vector_read` 和 `Vector_write` 必须逐个处理属性。`Vector_write` 中的顺序必须与 `Vector_read` 中的顺序相同。如果向 `Vector` 添加了一个属性（例如，表示时间的 `t`），则 `Vector_read` 和 `Vector_write` 都必须更改。这些要求增加了出错的可能性：很容易改一个地方而忘记改另一个。相比之下，`Vector_writeb` 和 `Vector_readb` 自动处理属性的顺序。如果向 `Vector` 添加了属性，则无需更改 `Vector_readb` 和 `Vector_writeb`，因为 `sizeof` 反映了新的大小。二进制文件的缺点是无法直接编辑和查看。数据文件也特定于硬件，因为二进制数据的大小和格式可能会更改。

## 17.7 问题

### 17.7.1 结构体与指针

该程序的输出是什么？

```c
// CH17:strptr1.c
#include <stdio.h>
#include <stdlib.h>
#pragma pack(1) // do not to pad any space between attributes
typedef struct
{
    char a; // assume 1 byte
    char b; // assume 1 byte
    int c; // assume 4 byte
    double d; // assume 8 byte
    int e; // assume 4 byte
} Bag;
int main(int argc, char * argv[])
```

