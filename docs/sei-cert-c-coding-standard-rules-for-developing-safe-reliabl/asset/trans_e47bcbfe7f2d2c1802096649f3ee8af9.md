

```c
/* Handle error */
}
c = getc(fptr);
if (c == EOF) {
/* Handle error */
}

if (fclose(fptr) == EOF) {
/* Handle error */
}
}
```

### 10.8.3 不符合规范的代码示例（putc())

在此不符合规范的示例中，`putc()` 以表达式作为流参数进行调用。如果 `putc()` 实现为宏，则该表达式可能会被多次求值。

```c
#include <stdio.h>

void func(const char *file_name) {
    FILE *fptr = NULL;
    int c = 'a';

    while (c != 'z') {
        if (putc(c++, fptr ? fptr :
                (fptr = fopen(file_name, "w"))) == EOF) {
        /* Handle error */
        }
    }

    if (fclose(fptr) == EOF) {
    /* Handle error */
    }
}
```

即使 `putc()` 宏多次对其流参数求值，此不符合规范的代码示例看起来也可能是安全的，因为三元条件表达式表面上防止了对 `fopen()` 的多次调用。然而，对 `fptr` 的赋值以及将 `fptr` 作为三元条件表达式的控制表达式进行求值，可能发生在相同的序列点之间，从而导致未定义行为（违反 EXP30-C. 不要依赖副作用的求值顺序）。此代码还违反了 ERR33-C. 检测并处理标准库错误，因为它未检查 `fopen()` 的返回值。

### 10.8.4 符合规范的解决方案（putc())

在此符合规范的解决方案中，传递给 `putc()` 的流参数不再具有副作用：

```c
#include <stdio.h>

void func(const char *file_name) {
    int c = 'a';
    FILE *fptr = fopen(file_name, "w");

    if (fptr == NULL) {
        /* Handle error */
    }

    while (c <= 'z') {
        if (putc(c++, fptr) == EOF) {
            /* Handle error */
        }
    }

    if (fclose(fptr) == EOF) {
        /* Handle error */
    }
}
```

表达式 `c++` 完全安全，因为 `putc()` 保证对其字符参数只求值一次。

注意：此符合规范的解决方案的输出取决于字符集。例如，在使用 ISO-8859 或 Unicode 等 ASCII 派生代码集的机器上运行时，此解决方案将输出英文字母表的 26 个小写字母。但是，如果使用基于 EBCDIC 的代码集（如 Codepage 037 或 Codepage 285）运行，字母之间可能会输出标点符号或符号。

### 10.8.5 风险评估

将具有副作用的表达式用作 `getc()`、`putc()` 或 `getwc()` 的流参数，可能导致意外行为和程序异常终止。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO41-C | 低 | 不太可能 | 中等 | P2 | L3 |

### 10.8.6 相关指南

| CERT C 安全编码标准 | |
|---|---|
| | FIO24-C. 不要打开已经打开的文件 |
| | EXP30-C. 不要依赖副作用的求值顺序 |

## 10.9 FIO42-C. 不再需要文件时关闭它们

对 `fopen()` 或 `freopen()` 函数的调用必须与对 `fclose()` 的调用相匹配，且应在存储该调用返回值的最后一个指针的生命周期结束之前或正常程序终止之前（以先发生者为准）进行。

通常，此规则也应应用于其他具有打开和关闭资源的函数，例如 POSIX `open()` 和 `close()` 函数，或 Microsoft Windows `CreateFile()` 和 `CloseHandle()` 函数。

### 10.9.1 不符合规范的代码示例

此代码示例不符合规范，因为由 `fopen()` 调用打开的文件在函数 `func()` 返回之前未被关闭：

```c
#include <stdio.h>

int func(const char *filename) {
  FILE *f = fopen(filename, "r");
  if (NULL == f) {
    return -1;
  }

  /* ... ... */

  return 0;
}
```

### 10.9.2 符合规范的解决方案

在此符合规范的解决方案中，由 `f` 指向的文件在返回给调用者之前被关闭：

```c
#include <stdio.h>

int func(const char *filename) {
  FILE *f = fopen(filename, "r");
  if (NULL == f) {
    return -1;
  }

  /* ... ... */

  if (fclose(f) == EOF) {
    return -1;
  }

  return 0;
}
```

### 10.9.3 不符合规范的代码示例（exit())

此代码示例不符合规范，因为由 fopen() 调用分配的资源在程序终止前未被关闭。虽然 exit() 会关闭文件，但程序无法确定在刷新或关闭文件时是否发生错误。

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *f = fopen(filename, "w");
    if (NULL == f) {
        exit(EXIT_FAILURE);
    }

    /* ... ... */

    exit(EXIT_SUCCESS);
}
```

### 10.9.4 符合规范的解决方案（exit())

在此符合规范的解决方案中，程序在调用 exit() 之前显式关闭 f，从而允许适当处理在刷新或关闭文件时可能发生的任何错误：

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *f = fopen(filename, "w");
    if (NULL == f) {
        /* Handle error */
    }

    /* ... */
    if (fclose(f) == EOF) {
        /* Handle error */
    }

    exit(EXIT_SUCCESS);
}
```

### 10.9.5 不符合规范的代码示例（POSIX）

此代码示例不符合规范，因为由 open() 调用分配的资源在函数 func() 返回前未被关闭：

```c
#include <stdio.h>
#include <fcntl.h>

int func(const char *filename) {
    int fd = open(filename, O_RDONLY, S_IRUSR);
    if (-1 == fd) {
        return -1;
    }
/* ... */
return 0;
}
```

### 10.9.6 符合规范的解决方案（POSIX）

在此符合规范的解决方案中，`fd` 在返回给调用者之前被关闭：

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int func(const char *filename) {
    int fd = open(filename, O_RDONLY, S_IRUSR);
    if (-1 == fd) {
        return -1;
    }

    /* ... */

    if (-1 == close(fd)) {
        return -1;
    }

    return 0;
}
```

### 10.9.7 不符合规范的代码示例（Windows）

在此不符合规范的代码示例中，由 Microsoft Windows CreateFile() 函数打开的文件在 func() 返回前未被关闭：

```c
#include <Windows.h>

int func(LPCTSTR filename) {
    HANDLE hFile = CreateFile(filename, GENERIC_READ, 0, NULL,
                              OPEN_EXISTING,
                              FILE_ATTRIBUTE_NORMAL, NULL);

    if (INVALID_HANDLE_VALUE == hFile) {
        return -1;
    }

    /* ... */

    return 0;
}
```

### 10.9.8 符合规范的解决方案（Windows）

在此符合规范的解决方案中，hFile 在返回给调用者之前通过调用 CloseHandle() 函数被关闭：

```c
#include <Windows.h>

int func(LPCTSTR filename) {
    HANDLE hFile = CreateFile(filename, GENERIC_READ, 0, NULL,
                              OPEN_EXISTING,
                              FILE_ATTRIBUTE_NORMAL, NULL);
    if (INVALID_HANDLE_VALUE == hFile) {
        return -1;
    }
    /* ... ... */
    if (!CloseHandle(hFile)) {
        return -1;
    }

    return 0;
}
```

### 10.9.9 风险评估

未能正确关闭文件可能允许攻击者耗尽系统资源，并增加在发生异常程序终止时写入内存中文件缓冲区的数据无法被刷新的风险。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO42-C | 中等 | 不太可能 | 中等 | P4 | L3 |

### 10.9.10 相关指南

| 指南 | 描述 |
|---|---|
| SEI CERT C++ 编码标准 | FIO51-CPP. 不再需要文件时关闭它们 |
| CERT Oracle Java 安全编码标准 | FIO04-J. 不再需要资源时释放它们 |
| ISO/IEC TS 17961:2013 | 不再需要文件或动态内存时未关闭文件或释放动态内存 [fileclose] |
| MITRE CWE | CWE-404，不当的资源关闭或释放 |

### 10.9.11 参考文献

| 参考文献 | 详情 |
|---|---|
| [IEEE Std 1003.1:2013] | XSH，系统接口，open |

## 10.10 FIO44-C. 仅使用从 fgetpos() 返回的值作为 fsetpos() 的参数

C 标准 7.21.9.3 [ISO/IEC 9899:2011] 为 `fsetpos()` 定义了以下行为：

> `fsetpos` 函数根据 `pos` 所指向对象的值，设置由 `stream` 指向的流的 `mbstate_t` 对象（如果有）和文件位置指示符，其中 `pos` 应为先前对与同一文件关联的流成功调用 `fgetpos` 函数所获得的值。

使用任何其他值作为 `pos` 调用 `fsetpos()` 函数是未定义行为。

### 10.10.1 不符合规范的代码示例

此不符合规范的代码示例试图从文件中读取三个值，然后将文件位置指针重新设置到文件开头：

```c
#include <stdio.h>
#include <string.h>

int opener(FILE *file) {
int rc;
fpos_t offset;

memset(&offset, 0, sizeof(offset));

if (file == NULL) {
return -1;
}

/* Read in data from file */
rc = fsetpos(file, &offset);
if (rc != 0) {
return rc;
}

return 0;
}
```

只有 `fgetpos()` 调用的返回值才是 `fsetpos()` 的有效参数；以任何其他方式创建的 `fpos_t` 类型值作为参数传递是未定义行为。

