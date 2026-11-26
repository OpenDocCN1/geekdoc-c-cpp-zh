

## 7.5 ARR38-C. 保证库函数不形成无效指针

修改数组或对象的 C 库函数至少需要两个参数：指向数组或对象的指针，以及一个表示要操作的元素数量或字节数的整数。就本规则而言，指针的元素计数是其所指向对象的大小，以可访问的元素数量表示。向此类函数提供参数可能导致函数形成一个不指向对象内部或紧邻对象末尾的指针，从而导致未定义行为。

C 标准附录 J [ISO/IEC 9899:2011] 规定，如果“传递给库函数参数的指针没有这样的值，使得所有地址计算和对象访问都是有效的”，则属于未定义行为。（参见未定义行为 109。）

在以下代码中，

```c
int arr[5];
int *p = arr;

unsigned char *p2 = (unsigned char *)arr;
unsigned char *p3 = arr + 2;
void *p4 = arr;
```

指针 p 的元素计数是 sizeof(arr) / sizeof(arr[0])，即 5。在 sizeof(int) == 4 的实现上，指针 p2 的元素计数是 sizeof(arr)，即 20。在 sizeof(int) == 4 的实现上，指针 p3 的元素计数是 12，因为 p3 指向数组 arr 开始位置之后的两个元素。p4 的元素计数被视为 unsigned char * 而不是 void *，因此它与 p2 相同。

### 7.5.1 指针 + 整数

以下标准库函数接受一个指针参数和一个大小参数，约束是指针必须指向至少包含大小参数所指示元素数量的有效内存对象。

| fgets() | fgetws() | mbstowcs()² | wcstombs()² |
|---|---|---|---|
| mbtowc(1)³ | mbrtoc32(1)² | mbsrtowcs()² | wcsrtombs()² |
| mbtowc(1)³ | mbrtowc(1)² | mblen() | mbrlen() |
| memchr() | wmemchr() | memset() | wmemset() |
| strftime() | wcsftime() | strxfrm()¹² | wcsxfrm()¹² |

² 接受两个指针和一个整数，但整数仅指定输出缓冲区的元素计数，而不指定输入缓冲区的元素计数。
³ 接受两个指针和一个整数，但整数仅指定输入缓冲区的元素计数，而不指定输出缓冲区的元素计数。

| strncat()³ | wcscat()² | snprintf() | vsnprintf() |
| --- | --- | --- | --- |
| swprintf() | vswprintf() | setvbuf() | tmpnam_s() |
| snprintf_s() | sprintf_s() | vsnprintf_s() | vsprintf_s() |
| gets_s() | getenv_s() | wcstomb_s() | mbstowcs_s()⁴ |
| wcstombs_s()⁴ | memcpy_s()⁴ | memmove_s()⁴ | strcpy_s()⁴ |
| strncat_s()⁴ | strtok_s()³ | strerror_s() | strnlen_s() |
| asctime_s() | ctime_s() | vsnprintf_s() | vswprintf_s() |
| vsnwprintf_s() | vswprintf_s() | wcscpy_s()⁴ | wmemcpy_s()⁴ |
| wmemmove_s()⁴ | wcscat_s()⁴ | wcstok_s()³ | wcslen_s() |
| wctomb_s() | mbsrtowcs_s()⁴ | wcrtomb_s()⁴ | memset_s()⁵ |

对于接受指针和整数大小的调用，给定的大小不应大于指针的元素计数。

### 7.5.1.1 不符合规范的代码示例（元素计数）

在这个不符合规范的代码示例中，对 `wmemcpy()` 的调用使用了错误的元素计数。`sizeof` 运算符返回以字节表示的大小，但 `wmemcpy()` 使用基于 `wchar_t *` 的元素计数。

```c
#include <string.h>
#include <wchar.h>

static const char str[] = "Hello world";
static const wchar_t w_str[] = L"Hello world";

void func(void) {
  char buffer[32];
  wchar_t w_buffer[32];

  memcpy(buffer, str, sizeof(str)); /* Compliant */
  wmemcpy(w_buffer, w_str, sizeof(w_str)); /* Noncompliant */
}
```

### 7.5.1.2 符合规范的解决方案（元素计数）

在操作指向区域的函数时，程序员必须始终以函数期望的元素计数来表示整数大小。例如，`memcpy()` 期望以 `void *` 表示的元素计数，但 `wmemcpy()` 期望以 `wchar_t *` 表示的元素计数。与使用 `sizeof` 运算符不同，会调用返回字符串中元素数量的函数，这与复制函数期望的元素计数相匹配。在这个符合规范的解决方案中，如果参数是类型 T 的数组 A，可以使用表达式 sizeof(A) / sizeof(T)，或等价地 sizeof(A) / sizeof(*A)，来计算数组中的元素数量。

```c
#include <string.h>
#include <wchar.h>

static const char str[] = "Hello world";
static const wchar_t w_str[] = L"Hello world";
void func(void) {
  char buffer[32];
  wchar_t w_buffer[32];

  memcpy(buffer, str, strlen(str) + 1);
  wmemcpy(w_buffer, w_str, wcslen(w_str) + 1);
}
```

### 7.5.1.3 不符合规范的代码示例（指针 + 整数）

这个不符合规范的代码示例将大于可用内存字节数的值赋给 n，然后将其传递给 memset()：

```c
#include <stdlib.h>
#include <string.h>

void f1(size_t nchars) {
  char *p = (char *)malloc(nchars);
  /* ... */
  const size_t n = nchars + 1;
  /* ... */
  memset(p, 0, n);
}
```

### 7.5.1.4 符合规范的解决方案（指针 + 整数）

这个符合规范的解决方案确保 n 的值不大于指针 p 所指向的动态内存的字节数：

```c
#include <stdlib.h>
#include <string.h>

void f1(size_t nchars) {
  char *p = (char *)malloc(nchars);
  /* ... */
  const size_t n = nchars;
  /* ... */
  memset(p, 0, n);
}
```

### 7.5.1.5 不符合规范的代码示例（指针 + 整数）

在这个不符合规范的代码示例中，数组 a 的元素计数为 ARR_SIZE 个元素。因为 memset() 期望字节计数，所以数组的大小被错误地按 sizeof(int) 而不是 sizeof(long) 进行缩放，在 sizeof(int) != sizeof(long) 的架构上可能会形成无效指针。

```c
#include <string.h>

void f2(void) {
    const size_t ARR_SIZE = 4;
    long a[ARR_SIZE];
    const size_t n = sizeof(int) * ARR_SIZE;
    void *p = a;

    memset(p, 0, n);
}
```

### 7.5.1.6 符合规范的解决方案（指针 + 整数）

在这个符合规范的解决方案中，memset() 所需的元素计数被正确计算，而无需进行缩放：

```c
#include <string.h>

void f2(void) {
    const size_t ARR_SIZE = 4;
    long a[ARR_SIZE];
    const size_t n = sizeof(a);
    void *p = a;

    memset(p, 0, n);
}
```

### 7.5.2 两个指针 + 一个整数

以下标准库函数接受两个指针参数和一个大小参数，约束是两个指针都必须指向至少包含大小参数所指示元素数量的有效内存对象。

| memcpy() | wmemcpy() | memmove() | wmemmove() |
| :--- | :--- | :--- | :--- |
| strcpy() | wcscpy() | memcmp() | wmemcmp() |
| strncpy() | wcsncpy() | strcpy_s() | wcscpy_s() |
| strcat_s() | wcscat_s() | | |

对于接受两个指针和一个整数大小的调用，给定的大小不应大于任一指针的元素计数。

### 7.5.2.1 不符合规范的代码示例（两个指针 + 一个整数）

在这个不符合规范的代码示例中，`n` 的值被错误计算，允许读取 `q` 所引用对象末尾之后的内容：

```c
#include <string.h>

void f4() {
    char p[40];
    const char *q = "Too short";
    size_t n = sizeof(p);
    memcpy(p, q, n);
}
```

### 7.5.2.2 符合规范的解决方案（两个指针 + 一个整数）

这个符合规范的解决方案确保 `n` 等于字符数组的大小：

```c
#include <string.h>

void f4() {
    char p[40];
    const char *q = "Too short";
    size_t n = sizeof(p) < strlen(q) + 1 ? sizeof(p) : strlen(q) + 1;
    memcpy(p, q, n);
}
```

### 7.5.3 一个指针 + 两个整数

以下标准库函数接受一个指针参数和两个大小参数，约束是指针必须指向包含至少相当于两个大小参数乘积的字节数的有效内存对象。

| bsearch() | bsearch_s() | qsort() | qsort_s() |
| :--- | :--- | :--- | :--- |
| fread() | fwrite() | | |

对于接受一个指针和两个整数的调用，一个整数表示单个对象所需的字节数，第二个整数表示数组中的元素数量。两个整数的乘积不应大于将指针表示为 `unsigned char *` 时的元素计数。

### 7.5.3.1 不符合规范的代码示例（一个指针 + 两个整数）

这个不符合规范的代码示例分配可变数量的 `struct obj` 类型对象。该函数检查 `num_objs` 是否足够小以防止绕回，符合 INT30-C。确保无符号整数操作不绕回。假设 `struct obj` 的大小为 16 字节，以考虑填充以实现假设的 `long long` 对齐。

