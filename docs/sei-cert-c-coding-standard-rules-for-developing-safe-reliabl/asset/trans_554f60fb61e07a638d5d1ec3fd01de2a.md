

}
strcpy(c_str, argv[1]);
} else {
    c_str = "usage: $>a.exe [string]";
    printf("%s\n", c_str);
}
free(c_str);
return 0;
}

## 9.4.2 合规解决方案

该合规解决方案消除了将 c_str 传递给 free() 时引用未动态分配内存的可能性：

```
#include <stdlib.h>
#include <string.h>
#include <stdio.h>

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

        strcpy(c_str, argv[1]);
    } else {
        printf("%s\n", "usage: $>a.exe [string]");
        return EXIT_FAILURE;
    }

    free(c_str);
    return 0;
}
```

### 9.4.3 不符合标准的代码示例 (realloc())

在这个不符合标准的示例中，传递给 `realloc()` 的指针参数 `buf` 不指向动态分配的内存：

```
#include <stdio.h>

enum { BUF_SIZE = 256 };

void f(void) {
    char buf[BUF_SIZE];
    char *p = (char *)realloc(buf, 2 * BUF_SIZE);
    if (p == NULL) {
        /* Handle error */
    }
}
```

### 9.4.4 合规解决方案 (realloc())

在这个合规解决方案中，`buf` 指向动态分配的内存：

```
#include <stdio.h>

enum { BUF_SIZE = 256 };

void f(void) {
    char *buf = (char *)malloc(BUF_SIZE * sizeof(char));
    char *p = (char *)realloc(buf, 2 * BUF_SIZE);
    if (p == NULL) {
        /* Handle error */
    }
}
```

请注意，即使 `malloc()` 失败，`realloc()` 也能正常工作，因为当给定空指针时，`realloc()` 的行为类似于调用 `malloc()`。

### 9.4.5 风险评估

此错误的后果取决于实现，但如果该内存被 `malloc()` 重用，后果可能从无影响到任意代码执行不等。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MEM34-C | 高 | 可能 | 中等 | P1 | L1 |

### 9.4.5.1 相关漏洞

CVE-2015-0240 描述了一个漏洞，其中未初始化的指针被传递给 `TALLOC_FREE()`，这是 Samba 特有的内存释放宏，用于封装 `talloc_free()` 函数。`talloc_free()` 的实现会访问未初始化的指针，导致远程利用。

### 9.4.6 相关指南

| 标准 | 描述 |
|---|---|
| CERT C 安全编码标准 | MEM31-C. 不再需要时释放动态分配的内存 |
| SEI CERT C++ 编码标准 | MEM51-CPP. 正确释放动态分配的资源 |
| ISO/IEC TS 17961 | 重新分配或释放未动态分配的内存 [xfree] |
| MITRE CWE | CWE-590，释放非堆内存 |

### 9.4.7 参考文献

| 参考文献 | 标题 |
|---|---|
| [ISO/IEC 9899:2011] | 小节 J.2，“未定义行为” |
| [Seacord 2013b] | 第 4 章，“动态内存管理” |

## 9.5 MEM35-C. 为对象分配足够的内存

用作 malloc()、calloc()、realloc() 或 aligned_alloc() 大小参数的整数表达式类型必须具有足够的范围来表示要存储的对象的大小。如果大小参数不正确或可能被攻击者操纵，则可能发生缓冲区溢出。大小参数不正确、范围检查不足、整数溢出或截断可能导致分配大小不足的缓冲区。

通常，要分配的内存量将是要分配的对象类型的大小。为数组分配空间时，对象大小将乘以数组的边界。为包含灵活数组成员的结构体分配空间时，必须将数组成员的大小加到结构体的大小上。（参见 MEM33-C. 动态分配和复制包含灵活数组成员的结构体。）计算要分配的内存大小时，请使用对象的正确类型。

STR31-C. 保证字符串存储有足够的空间存放字符数据和空终止符是本规则的一个具体实例。

### 9.5.1 不符合标准的代码示例 (整数)

在这个不符合标准的代码示例中，分配了一个 long 数组并将其赋值给 p。代码符合 INT32-C 的要求检查无符号整数溢出，确保有符号整数的操作不会导致溢出，并且确保 len 不等于零。（参见 MEM04-C. 谨防零长度分配。）但是，因为计算大小时使用的是 sizeof(int) 而不是 sizeof(long)，在 sizeof(long) 大于 sizeof(int) 的实现上，可能会分配不足的内存。

```
#include <stdint.h>
#include <stdlib.h>

void function(size_t len) {
  long *p;

  if (len == 0 || len > SIZE_MAX / sizeof(long)) {
    /* Handle overflow */
  }

  p = (long *)malloc(len * sizeof(int));
  if (p == NULL) {
    /* Handle error */
  }

  free(p);
}
```

### 9.5.2 合规解决方案 (整数)

这个合规解决方案使用 sizeof(long) 来正确确定内存分配的大小：

```
#include <stdint.h>
#include <stdio.h>

void function(size_t len) {
  long *p;
  if (len == 0 || len > SIZE_MAX / sizeof(long)) {
    /* Handle overflow */
  }

  p = (long *)malloc(len * sizeof(long));
  if (p == NULL) {
    /* Handle error */
  }

  free(p);
}
```

### 9.5.3 合规解决方案 (整数)

或者，可以使用 sizeof(*p) 来正确确定分配的大小：

```
#include <stdint.h>
#include <stdio.h>

void function(size_t len) {
  long *p;
  if (len == 0 || len > SIZE_MAX / sizeof(*p)) {
    /* Handle overflow */
  }

  p = (long *)malloc(len * sizeof(*p));
  if (p == NULL) {
    /* Handle error */
  }

  free(p);
}
```

### 9.5.4 不符合标准的代码示例 (指针)

在这个不符合标准的代码示例中，为 struct tm 对象分配的空间不足，因为使用指针的大小来确定所指对象的大小：

```
#include <stdio.h>
#include <time.h>

struct tm *make_tm(int year, int mon, int day, int hour,
                   int min, int sec) {
  struct tm *tmb;
  tmb = (struct tm *)malloc(sizeof(tmb));
  if (tmb == NULL) {
    return NULL;
  }
  *tmb = (struct tm) {
    .tm_sec = sec, .tm_min = min, .tm_hour = hour,
    .tm_mday = day, .tm_mon = mon, .tm_year = year
  };
  return tmb;
}
```

### 9.5.5 合规解决方案 (指针)

在这个合规解决方案中，为 `struct tm` 对象分配了正确数量的内存。为单个对象分配空间时，将（解引用的）指针类型传递给 `sizeof` 运算符是分配足够内存的一种简单方法。因为 `sizeof` 运算符不求值其操作数，所以在这种情况下对未初始化或空指针进行解引用是定义良好的行为。

```
#include <stdlib.h>
#include <time.h>

struct tm *make_tm(int year, int mon, int day, int hour,
                   int min, int sec) {
    struct tm *tmb;
    tmb = (struct tm *)malloc(sizeof(*tmb));
    if (tmb == NULL) {
        return NULL;
    }
    *tmb = (struct tm) {
        .tm_sec = sec, .tm_min = min, .tm_hour = hour,
        .tm_mday = day, .tm_mon = mon, .tm_year = year
    };
    return tmb;
}
```

### 9.5.6 风险评估

向内存分配函数提供无效的大小参数可能导致缓冲区溢出，并以易受攻击进程的权限执行任意代码。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MEM35-C | 高 | 可能 | 高 | P6 | L2 |

### 9.5.7 相关指南

| 标准 | 指南 |
|---|---|
| CERT C 安全编码标准 | ARR01-C. 获取数组大小时不要对指针应用 sizeof 运算符 INT31-C. 确保整数转换不会导致数据丢失或被误解 INT32-C. 确保对有符号整数的操作不会导致溢出 INT18-C. 在比较或赋值给该大小之前，先在更大的大小中求值整数表达式 MEM04-C. 谨防零长度分配 |
| ISO/IEC TR 24772:2013 | 缓冲区边界违反（缓冲区溢出）[HCB] |
| ISO/IEC TS 17961:2013 | 获取指针大小以确定所指类型的大小 [sizeofptr] |
| MITRE CWE | CWE-131，缓冲区大小计算不正确 CWE-190，整数溢出或回绕 CWE-467，对指针类型使用 sizeof() |

### 9.5.8 参考文献

| 参考文献 | 标题 |
|---|---|
| [Coverity 2007] | 第 2.1.1 节，“尊重内存边界” |
| [Drepper 2006] | 第 4 章，“动态内存管理” |
| [Seacord 2013] | 第 4 章，“动态内存管理” 第 5 章，“整数安全” |
| [Viega 2005] | 第 5.6.8 节，“对指针类型使用 sizeof()” |
| [xorl 2009] | CVE-2009-0587：Evolution Data Server Base64 整数溢出 |

