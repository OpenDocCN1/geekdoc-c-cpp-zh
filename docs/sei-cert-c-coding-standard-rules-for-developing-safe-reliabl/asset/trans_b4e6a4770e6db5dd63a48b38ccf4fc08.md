

## 9.3 MEM33-C. 动态分配和复制包含柔性数组成员的结构体

C 标准，6.7.2.1 节，第 18 段 [ISO/IEC 9899:2011] 规定

> 作为一种特殊情况，具有多个具名成员的结构体的最后一个元素可以具有不完整的数组类型；这称为柔性数组成员。在大多数情况下，柔性数组成员会被忽略。特别是，结构体的大小就好像省略了柔性数组成员一样，只是可能比省略所暗示的拥有更多的尾部填充。

以下是包含柔性数组成员的结构体示例：

```
struct flex_array_struct {
 int num;
 int data[];
 };
```

此定义意味着在计算此类结构体的大小时，仅考虑第一个成员 num。

除非在为结构体对象分配存储时显式添加了柔性数组成员的适当大小，否则访问非指针类型变量 struct flex_array_struct 的成员 data 的结果是未定义的。DCL38-C. 在声明柔性数组成员时使用正确的语法 描述了声明带有柔性数组成员的结构体的正确方式。

为避免未定义行为的潜在风险，包含柔性数组成员的结构体应始终动态分配。柔性数组结构体必须

- 具有动态存储持续时间（通过 malloc() 或其他动态分配函数分配）
- 使用 memcpy() 或类似函数动态复制，而非通过赋值
- 作为函数参数使用时，应通过指针传递，而非按值复制

### 9.3.1 不符合规范的代码示例（存储持续时间）

此不符合规范的代码示例对包含柔性数组成员的结构体使用了自动存储：

```
#include <stdio.h>
struct flex_array_struct {
 size_t num;
 int data[];
 };
void func(void) {
    struct flex_array_struct flex_struct;
    size_t array_size = 4;

    /* Initialize structure */
    flex_struct.num = array_size;

    for (size_t i = 0; i < array_size; ++i) {
        flex_struct.data[i] = 0;
    }
}
```

因为 `flex_struct` 的内存是在栈上保留的，未为 data 成员保留空间。访问 data 成员是未定义行为。

### 9.3.2 符合规范的解决方案（存储持续时间）

此符合规范的解决方案为 `flex_array_struct` 动态分配存储：

```
#include <stdio.h>

struct flex_array_struct {
    size_t num;
    int data[];
};

void func(void) {
    struct flex_array_struct *flex_struct;
    size_t array_size = 4;

    /* Dynamically allocate memory for the struct */
    flex_struct = (struct flex_array_struct *)malloc(
        sizeof(struct flex_array_struct)
        + sizeof(int) * array_size);
    if (flex_struct == NULL) {
        /* Handle error */
    }

    /* Initialize structure */
    flex_struct->num = array_size;

    for (size_t i = 0; i < array_size; ++i) {
        flex_struct->data[i] = 0;
    }
}
```

### 9.3.3 不符合规范的代码示例（复制）

此不符合规范的代码示例试图通过赋值复制包含柔性数组成员的结构体实例（`struct flex_array_struct`）：

```
#include <stddef.h>

struct flex_array_struct {
    size_t num;
    int data[];
};

void func(struct flex_array_struct *struct_a,
          struct flex_array_struct *struct_b) {
    *struct_b = *struct_a;
}
```

复制结构体时，未考虑柔性数组成员的大小，仅复制了结构体的第一个成员 num，数组内容保持不变。

### 9.3.4 符合规范的解决方案（复制）

此符合规范的解决方案使用 memcpy() 将 struct_a 的内容正确复制到 struct_b：

```
#include <string.h>

struct flex_array_struct {
    size_t num;
    int data[];
};

void func(struct flex_array_struct *struct_a,
          struct flex_array_struct *struct_b) {
    if (struct_a->num > struct_b->num) {
        /* Insufficient space; handle error */
        return;
    }
    memcpy(struct_b, struct_a,
           sizeof(struct flex_array_struct) + (sizeof(int) *
           * struct_a->num));
}
```

### 9.3.5 不符合规范的代码示例（函数参数）

在此不符合规范的代码示例中，柔性数组结构体按值传递给打印数组元素的函数：

```
#include <stdio.h>
#include <stdlib.h>

struct flex_array_struct {
    size_t num;
    int data[];
};

void print_array(struct flex_array_struct struct_p) {
    puts("Array is: ");
    for (size_t i = 0; i < struct_p.num; ++i) {
        printf("%d ", struct_p.data[i]);
    }
    putchar('\n');
}

void func(void) {
    struct flex_array_struct *struct_p;
    size_t array_size = 4;

    /* Space is allocated for the struct */
    struct_p = (struct flex_array_struct *)malloc(
        sizeof(struct flex_array_struct) +
        sizeof(int) * array_size);
    if (struct_p == NULL) {
        /* Handle error */
    }

    struct_p->num = array_size;

    for (size_t i = 0; i < array_size; ++i) {
        struct_p->data[i] = i;
    }
    print_array(*struct_p);
}
```

因为参数按值传递，复制结构体时未考虑柔性数组成员的大小，仅复制了结构体的第一个成员 num。

### 9.3.6 符合规范的解决方案（函数参数）

在此符合规范的解决方案中，结构体按引用传递而非按值传递：

```
#include <stdio.h>
#include <stdlib.h>

struct flex_array_struct {
    size_t num;
    int data[];
};

void print_array(struct flex_array_struct *struct_p) {
    puts("Array is: ");
    for (size_t i = 0; i < struct_p->num; ++i) {
        printf("%d ", struct_p->data[i]);
    }
    putchar('\n');
}

void func(void) {
    struct flex_array_struct *struct_p;
    size_t array_size = 4;

    /* Space is allocated for the struct and initialized... */
    print_array(struct_p);
}
```

### 9.3.7 风险评估

未能正确使用包含柔性数组成员的结构体可能导致未定义行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MEM33-C | 低 | 不太可能 | 低 | P3 | L3 |

### 9.3.8 相关指南

| CERT C 安全编码标准 | DCL38-C. 在声明柔性数组成员时使用正确的语法 |

### 9.3.9 参考文献

| [ISO/IEC 9899:2011] | 子条款 6.7.2.1，“结构和联合说明符” |
|---|---|
| [JTC1/SC22/WG14 N791] | 解决结构体黑客问题 |

## 9.4 MEM34-C. 仅释放动态分配的内存

C 标准，附录 J [ISO/IEC 9899:2011] 规定，程序行为在以下情况下为未定义：

> 传递给 free 或 realloc 函数的指针参数与内存管理函数先前返回的指针不匹配，或者该空间已通过调用 free 或 realloc 释放。

另请参见未定义行为 179。

释放非动态分配的内存可能导致堆损坏和其他严重错误。不要对除标准内存分配函数（如 malloc()、calloc()、realloc() 或 aligned_alloc()）返回的指针以外的指针调用 free()。

当 realloc() 被提供指向非动态分配内存的指针时，会出现类似情况。realloc() 函数用于调整动态内存块的大小。如果 realloc() 被提供指向非标准内存分配函数分配的内存的指针，行为是未定义的。后果之一是程序可能异常终止。

此规则不适用于空指针。C 标准保证，如果将空指针传递给 free()，则不会发生任何操作。

### 9.4.1 不符合规范的代码示例

此不符合规范的代码示例根据 argc 的值将 c_str 设置为引用动态分配的内存或静态分配的字符串字面量。在任一情况下，c_str 都作为参数传递给 free()。如果 c_str 引用的不是动态分配的内存，则调用 free(c_str) 是错误的。

```
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

enum { MAX_ALLOCATION = 1000 };

int main(int argc, const char *argv[]) {
    char *c_str = NULL;
    size_t len;

    if (argc == 2) {
        len = strlen(argv[1]) + 1;
        if (len > MAX_ALLOCATION) {
            /* Handle error */
        }

        c_str = (char *)malloc(len);
        if (c_str == NULL) {
            /* Handle error */
        }
```

