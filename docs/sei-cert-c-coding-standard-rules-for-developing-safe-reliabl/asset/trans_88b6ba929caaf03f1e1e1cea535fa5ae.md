

## 4.8 EXP39-C. 不要通过不兼容类型的指针访问变量

通过不兼容类型的指针（`unsigned char` 除外）修改变量可能导致不可预测的结果。C 标准第 6.2.7 款规定，两种类型可能不同但兼容，并明确说明了两种不同类型何时兼容。

此问题通常由违反别名规则引起。C 标准 6.5 第 7 段 [ISO/IEC 9899:2011] 指定了对象可能或不可能被别名的情况。

> 对象的存储值只能通过具有以下类型之一的左值表达式来访问：
> - 与对象的有效类型兼容的类型，
> - 与对象的有效类型兼容的类型的限定版本，
> - 与对象的有效类型对应的有符号或无符号类型，
> - 与对象的有效类型的限定版本对应的有符号或无符号类型，
> - 包含上述类型之一作为其成员的聚合类型或联合类型（包括递归地包含子聚合或包含的联合的成员），或
> - 字符类型。

通过任何其他左值表达式（`unsigned char` 除外）访问对象是未定义行为 37。

### 4.8.1 不符合规范的代码示例

在这个不符合规范的示例中，类型为 `float` 的对象通过 `int *` 进行递增。程序员可以使用末位单位来获取浮点类型的下一个可表示值。但是，通过不兼容类型的指针访问对象是未定义行为。

```
#include <stdio.h>

void f(void) {
    if (sizeof(int) == sizeof(float)) {
        float f = 0.0f;
        int *ip = (int *)&f;
        (*ip)++;
        printf("*ip is %f\n", f);
    }
}
```

### 4.8.2 符合规范的解决方案

在这个符合规范的解决方案中，使用标准 C 函数 `nextafterf()` 向最高可表示浮点值舍入：

```
#include <float.h>
#include <math.h>
#include <stdio.h>

void f(void) {
  float f = 0.0f;
  f = nextafterf(f, FLT_MAX);
  printf("float is %f\n", f);
}
```

### 4.8.3 不符合规范的代码示例

在这个不符合规范的代码示例中，两个类型为 `short` 的值的数组被视为整数并赋予整数值。结果值是不确定的。

```
#include <stdio.h>

void func(void) {
  short a[2];
  a[0]=0x1111;
  a[1]=0x1111;

  *(int *)a = 0x22222222;

  printf("%s %x\n", a[0], a[1]);
}
```

在翻译此代码时，实现可以假设，通过整数指针的访问无法更改由 short 组成的数组 a。因此，`printf()` 可能会使用 `a[0]` 和 `a[1]` 的原始值被调用。

### 4.8.3.1 实现细节

GCC 的最新版本在 `-O2` 时默认启用选项 `-fstrict-aliasing`（允许基于别名的优化）。某些架构随后将打印“1111 1111”作为结果。未优化时，可执行文件生成*预期*输出“2222 2222。”

要为有缺陷的旧代码禁用基于别名分析的优化，可以使用选项 `-fno-strict-aliasing` 作为变通方法。选项 `-Wstrict-aliasing`（包含在 `-Wall` 中）在 `-fstrict-aliasing` 启用时，会警告一些但不是全部的别名规则违反情况。

当 GCC 3.4.6 带优化编译此代码时，通过别名指针的赋值实际上被消除了。

### 4.8.4 符合规范的解决方案

这个符合规范的解决方案使用一个 `union` 类型，该类型包含与对象的有效类型兼容的类型：

```
#include <stdio.h>

void func(void) {
    union {
        short a[2];
        int i;
    } u;

    u.a[0]=0x1111;
    u.a[1]=0x1111;
    u.i = 0x22222222;

    printf("%x %x\n", u.a[0], u.a[1]);

    /* ... */
}
```

在这个符合规范的解决方案中，`printf()` 的行为是未指定的，但通常被接受为实现扩展。（参见未指定行为 11。）

此函数通常输出“2222 2222”。但是，即使在定义了未指定行为的实现上，也不能保证这会成立；类型 `short` 的值不必与类型 `int` 的值具有相同的表示。

### 4.8.5 不符合规范的代码示例

在这个不符合规范的代码示例中，分配了一个 `gadget` 对象，然后调用 `realloc()` 使用 `gadget` 对象的内存来创建一个 `widget` 对象。虽然重用内存来更改类型是可以接受的，但访问从原始对象复制的内存是未定义行为。

```
#include <stdlib.h>

struct gadget {
    int i;
    double d;
    char *p;
};

struct widget {
    char *gp;
    int j;
    double e;
};

void func(void) {
  struct gadget *gp;
  struct widget *wp;

  gp = (struct gadget *)malloc(sizeof(struct gadget));
  if (!gp) {
    /* Handle error */
  }

  /* ... Initialize gadget ... */
  wp = (struct widget *)realloc(gp, sizeof(struct widget));
  if (!wp) {
    free(gp);
    /* Handle error */
  }

  if (wp->j == 12) {
    /* ... */
  }
}
```

### 4.8.6 符合规范的解决方案

这个符合规范的解决方案重用 `gadget` 对象的内存，但在读取之前将内存重新初始化为一致状态：

```
#include <stdlib.h>
#include <string.h>

struct gadget {
  int i;
  double d;
  char *p;
};

struct widget {
  char *gp;
  int j;
  double e;
};

void func(void) {
  struct gadget *gp;
  struct widget *wp;

  gp = (struct gadget *)malloc(sizeof (struct gadget));
  if (!gp) {
    /* Handle error */
  }
/* ... */
wp = (struct widget *)realloc(gp, sizeof(struct widget));
if (!wp) {
    free(gp);
    /* Handle error */
}
memset(wp, 0, sizeof(struct widget));
/* ... Initialize widget ... */
if (wp->j == 12) {
    /* ... */
}

```

### 4.8.7 不符合规范的代码示例

根据 C 标准 6.7.6.2 [ISO/IEC 9899:2011]，在表达式中使用两个或多个不兼容的数组是未定义行为。（另请参见未定义行为 76。）

要使两个数组类型兼容，两者都应具有兼容的底层元素类型，并且两个大小说明符都应具有相同的常量值。如果违反其中任何属性，则结果行为是未定义的。

在这个不符合规范的代码示例中，两个数组 `a` 和 `b` 未能满足数组兼容性的相等大小说明符标准。因为 `a` 和 `b` 不相等，写入被认为是 `a` 的有效成员的位置可能会超过其定义的内存边界，导致任意内存覆盖。

```
enum { ROWS = 10, COLS = 15 };
void func(void) {
    int a[ROWS][COLS];
    int (*b)[ROWS] = a;
}
```

大多数编译器会在表达式中使用的两个数组类型不兼容时生成警告诊断。

### 4.8.8 符合规范的解决方案

在这个符合规范的解决方案中，`b` 被声明为指向与 `a` 具有相同元素数量的数组，满足数组兼容性的大小说明符标准：

```
enum { ROWS = 10, COLS = 15 };
void func(void) {
    int a[ROWS][COLS];
    int (*b)[COLS] = a;
}
```

### 4.8.9 风险评估

为性能优化可能导致很难检测的别名错误。此外，如前面的示例所示，意外结果可能导致缓冲区溢出攻击、绕过安全检查或意外执行。

| 建议 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| EXP39-C | 中等 | 不太可能 | 高 | P2 | L3 |

### 4.8.10 相关指南

| ISO/IEC TS 17961 | 通过指向不兼容类型的指针访问对象 [ptrcomp] |
|---|---|
| MITRE CWE | CWE-119，内存缓冲区边界内操作限制不当 CWE-123，写-何-何条件 CWE-125，越界读取 |

### 4.8.11 参考文献

| [Acton 2006] | “理解严格别名” |
|---|---|
| GCC 已知缺陷 | “C 缺陷，向不兼容类型强制转换时的别名问题” |
| [ISO/IEC 9899:2011] | 6.5. “表达式” 6.7.6.2, “数组声明符” |
| [Walfridsson 2003] | 别名，指针强制转换和 GCC 3.3 |

