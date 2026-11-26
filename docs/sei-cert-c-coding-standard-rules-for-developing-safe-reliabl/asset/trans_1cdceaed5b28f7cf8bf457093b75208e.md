

```c
printf("%s, %s!\n", salutation().a, addressee().a);
return 0;
}
```

### 4.5.2 符合规范的解决方案

此符合规范的解决方案在调用 `printf()` 函数之前存储了 `addressee()` 调用返回的结构体。因此，该程序同时符合 C99 和 C11 标准。

```c
#include <stdio.h>

struct X { char a[8]; };

struct X salutation(void) {
    struct X result = { "Hello" };
    return result;
}

struct X addressee(void) {
    struct X result = { "world" };
    return result;
}

int main(void) {
    struct X my_salutation = salutation();
    struct X my_addressee = addressee();

    printf("%s, %s!\n", my_salutation.a, my_addressee.a);
    return 0;
}
```

### 4.5.3 不符合规范的代码示例

此不符合规范的代码示例试图获取一个数组并递增数组的第一个值。该数组是由函数调用返回的结构体的一部分。因此，该数组具有临时生存期，修改该数组是未定义行为。

```c
#include <stdio.h>

struct X { int a[6]; };

struct X addressee(void) {
    struct X result = { 1, 2, 3, 4, 5, 6 };
    return result;
}

int main(void) {
    printf("%*x", ++(addressee().a[0]));
    return 0;
}
```

### 4.5.4 符合规范的解决方案

此符合规范的解决方案在调用 `printf()` 函数之前，将 `addressee()` 调用返回的结构体存储为 `my_x`。当数组被修改时，其生存期不再是临时的，而是与 `main()` 中的块的生存期相匹配。

```c
#include <stdio.h>

struct X { int a[6]; };

struct X addressee(void) {
    struct X result = { 1, 2, 3, 4, 5, 6 };
    return result;
}

int main(void) {
    struct X my_x = addressee();
    printf("%d", ++(my_x.a[0]));
    return 0;
}
```

### 4.5.5 风险评估

尝试修改数组或在其生存期结束后访问它，可能导致程序行为错误。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| EXP35-C | 低 | 可能 | 中等 | P4 | L3 |

### 4.5.6 相关指南

- ISO/IEC TR 24772:2013
- 指向栈帧的悬垂引用 [DCM]
- 副作用与求值顺序 [SAM]

### 4.5.7 参考文献

- [ISO/IEC 9899:2011]
- 6.2.4，“对象的存储持续时间”

## 4.6 EXP36-C. 不要将指针转换为更严格对齐的指针类型

不要将指针值转换为比引用类型对齐更严格的指针类型。不同类型的对象可能具有不同的对齐方式。如果通过显式转换覆盖了类型检查系统，或者将指针转换为 void 指针（void *）再转换为其他类型，则对象的对齐方式可能会更改。

C 标准，6.3.2.3，第 7 段 [ISO/IEC 9899:2011] 规定

> 指向对象或不完全类型的指针可以转换为指向不同对象或不完全类型的指针。如果生成的指针未针对引用类型正确对齐，则行为是未定义的。

参见未定义行为 25。

如果对未对齐的指针进行解引用，程序可能会异常终止。在某些架构上，仅进行转换就可能导致信息丢失，即使未对值进行解引用，只要涉及的类型具有不同的对齐要求。

### 4.6.1 不符合规范的代码示例

在此不符合规范的示例中，char 指针 c 被转换为对齐更严格的 int 指针 ip。在某些实现中，cp 将不匹配 sc。因此，如果将一种对象类型的指针转换为另一种对象类型的指针，则第二种对象类型不得要求比第一种更严格的对齐。

```c
#include <assert.h>

void func(void) {
    char c = 'x';
    int *ip = (int *)&c; /* This can lose information */
    char *cp = (char *)ip;

    /* Will fail on some conforming implementations */
    assert(cp == &c);
}
```

### 4.6.2 符合规范的解决方案（中间对象）

在此符合规范的解决方案中，char 值被存储到 int 类型的对象中，以便指针的值能够正确对齐：

```c
#include <assert.h>

void func(void) {
    char c = 'x';
    int i = c;
    int *ip = &i;
    assert(ip == &i);
}
```

### 4.6.3 不符合规范的代码示例

C 标准允许将任何对象指针转换为 `void *` 及其相反转换。因此，可以通过将指针存储或转换为 `void *`，再将其存储或转换为最终类型，从而在编译器未诊断问题的情况下，静默地从一种指针类型转换为另一种。在此不符合规范的代码示例中，`loop_function()` 接收 `char` 指针 `loop_ptr`，但返回 `int` 指针类型的对象：

```c
int *loop_function(void *v_pointer) {
/* ... */
return v_pointer;
}

void func(char *loop_ptr) {
int *int_ptr = loop_function(loop_ptr);
/* ... */
}
```

该示例在 Ubuntu Linux 14.04 上使用 GCC 4.8 编译时无警告。但是，`v_pointer` 可能比 `int *` 类型的对象具有更严格的对齐方式。

### 4.6.4 符合规范的解决方案

由于输入参数直接影响返回值，并且 `loop_function()` 返回 `int *` 类型的对象，因此形参 `v_pointer` 被重新声明为仅接受 `int *` 类型的对象：

```c
int *loop_function(int *v_pointer) {
/* ... */
return v_pointer;
}

void func(int *loop_ptr) {
int *int_ptr = loop_function(loop_ptr);
/* ... */
}
```

### 4.6.5 不符合规范的代码示例

某些架构要求在访问大于一个字节的对象时，指针必须正确对齐。但是，在系统代码中，未对齐的数据（例如，网络协议栈）通常需要被复制到正确对齐的内存位置，如本不符合规范的代码示例所示：

```c
#include <string.h>

struct foo_header {
    int len;
    /* ... */
};

void func(char *data, size_t offset) {
    struct foo_header *tmp;
    struct foo_header header;

    tmp = (struct foo_header *)(data + offset);
    memcpy(&header, tmp, sizeof(header));

    /* ... */
}
```

将未对齐的值赋给引用需要对齐的类型的指针是未定义行为。实现可能会注意到，例如，tmp 和 header 必须对齐，并使用内联 memcpy()，该函数使用假设数据已对齐的指令。

### 4.6.6 符合规范的解决方案

此符合规范的解决方案避免使用 foo_header 指针：

```c
#include <string.h>

struct foo_header {
    int len;
    /* ... */
};

void func(char *data, size_t offset) {
    struct foo_header header;
    memcpy(&header, data + offset, sizeof(header));

    /* ... */
}
```

### 4.6.7 异常

EXP36-C-EX1：某些硬件架构对指针对齐的要求较为宽松。使用未正确对齐的指针由架构正确处理，尽管可能会有性能损失。在这样的架构上，允许不正确的指针对齐，但这仍然是一个效率问题。

EXP36-C-EX2：如果已知指针已正确对齐到目标类型，则允许转换为该类型。存在多种情况，其中已知指针已正确对齐到目标类型。该指针可能指向使用合适的对齐说明符声明的对象。它可能指向由 `aligned_alloc()`、`calloc()`、`malloc()` 或 `realloc()` 返回的对象，依据 C 标准，第 7.22.3 节，第 1 段 [ISO/IEC 9899:2011]。

此符合规范的解决方案使用 C11 中新引入的对齐说明符，将 `char` 对象 `c` 声明为与 `int` 类型对象具有相同的对齐方式。因此，两个指针引用对齐方式相同的指针类型：

```c
#include <stdalign.h>
#include <assert.h>

void func(void) {
  /* Align c to the alignment of an int */
  alignas(int) char c = 'x';
  int *ip = (int *)&c;
  char *cp = (char *)ip;
  /* Both cp and &c point to equally aligned objects */
  assert(cp == &c);
}
```

### 4.6.8 风险评估

访问未正确对齐的指针或对象可能导致程序崩溃或提供错误信息，或者导致指针访问变慢（如果架构允许未对齐访问）。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| EXP36-C | 低 | 可能 | 中等 | P4 | L3 |

### 4.6.9 相关指南

| SEI CERT C++ 编码标准 | EXP56-CPP. 不要将指针转换为更严格对齐的指针类型 |
|---|---|
| ISO/IEC TR 24772:2013 | 指针转换和指针类型更改 [HFC] |
| ISO/IEC TS 17961 | 将指针值转换为更严格对齐的指针类型 [alignconv] |

