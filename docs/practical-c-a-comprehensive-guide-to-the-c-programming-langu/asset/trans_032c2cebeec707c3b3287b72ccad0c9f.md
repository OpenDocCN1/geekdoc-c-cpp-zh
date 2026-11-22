

#include <stdio.h>
#include <math.h>

int main() {
    double num = 2.0;

    printf("exp(%f) = %f\n", num, exp(num));

    return 0;
}

### 对数函数：`log()`、`log10()`

`log()` 函数计算一个数的自然对数（底数为 `e`），而 `log10()` 函数计算一个数的常用对数（底数为 10）。
- 输入：要计算对数的 `double` 值。
- 输出：表示输入值的自然对数或常用对数的 `double` 值。

C：

```
#include <stdio.h>
#include <math.h>

int main() {
    double num = 10.0;

    printf("log(%f) = %f\n", num, log(num));
    printf("log10(%f) = %f\n", num, log10(num));

    return 0;
}
```

### 平方根函数：`sqrt()`

`sqrt()` 函数计算一个数的平方根。
- 输入：要计算平方根的 `double` 值。
- 输出：是输入值平方根的 `double` 值。

C：

```
#include <stdio.h>
#include <math.h>

int main() {
    double num = 16.0;

    printf("sqrt(%f) = %f\n", num, sqrt(num));

    return 0;
}
```

### 舍入函数：`ceil()`、`floor()`

`ceil()` 函数将一个数向上舍入到不小于输入的最小整数，而 `floor()` 函数将一个数向下舍入到不大于输入的最大整数。
- 输入：要向上或向下舍入的 `double` 值。
- 输出：向上或向下舍入后的整数的 `double` 值。

C：

```
#include <stdio.h>
#include <math.h>

int main() {
    double num = 10.7;

    printf("ceil(%f) = %f\n", num, ceil(num));
    printf("floor(%f) = %f\n", num, floor(num));

    return 0;
}
```

### 幂函数：`pow()`

`pow()` 函数计算一个数的指数幂。
- 输入：两个 `double` 值。第一个是底数，第二个是指数。
- 输出：将底数提升到指数幂的结果的 `double` 值。

C：

```
#include <stdio.h>
#include <math.h>

int main() {
    double base = 2.0, exponent = 3.0;

    printf("pow(%f, %f) = %f\n", base, exponent, pow(base, exponent));

    return 0;
}
```

这些函数为 C 语言中的数学运算提供了坚实的基础。了解如何有效地使用它们，可以大大增强你在物理、工程等多个领域的问题解决能力。

## 2.18.2 时间库函数

C 编程语言提供了几个与时间相关的函数，这些函数在时间库（`time.h`）中提供。在本章中，我们将深入探讨四个这样的函数：`time()`、`clock()`、`difftime()` 和 `asctime()`。这些函数对于在 C 程序中管理和操作时间信息至关重要。

### 当前日历时间：`time()`

`time()` 函数获取当前日历时间。
- 输入：指向 `time_t` 变量的指针。如果该参数不是 `NULL`，函数会将结果存储在指定位置。如果它是 `NULL`，函数不会存储结果。
- 输出：表示当前日历时间的 `time_t` 值。如果函数失败，它将返回 `-1`。

C：

```
#include <stdio.h>
#include <time.h>

int main() {
    time_t current_time = time(NULL);

    printf("Current time is %ld\n", current_time);

    return 0;
}
```

### 处理器时间：`clock()`

`clock()` 函数计算自程序开始以来已使用的处理器时间。
- 输入：无
- 输出：表示程序使用的处理器时间的 `clock_t` 值，如果时间不可用，则返回 `-1`。

C：

```
#include <stdio.h>
#include <time.h>

int main() {
    clock_t start = clock();
    // Execute some code here
    clock_t end = clock();

    double cpu_time_used = ((double) (end - start)) / CLOCKS_PER_SEC;
    printf("CPU time used is %f seconds\n", cpu_time_used);

    return 0;
}
```

### 两个时间点之间的差值：`difftime()`

`difftime()` 函数计算两个时间点之间的差值。
- 输入：表示两个时间点的两个 `time_t` 值。
- 输出：两个时间点之间秒数的 `double` 值。

C：

```
#include <stdio.h>
#include <time.h>

int main() {
    time_t start = time(NULL);
    // Execute some code here
    time_t end = time(NULL);

    double difference = difftime(end, start);
    printf("Time elapsed is %f seconds\n", difference);
    return 0;
}
```

### 将时间结构转换为字符串：`asctime()`

`asctime()` 函数将 `struct tm`（时间结构）转换为格式为："Day Mon DD HH:MM:SS YYYY\n" 的字符串。
- 输入：指向 `struct tm` 的指针。
- 输出：表示结构中包含的时间和日期信息的字符串。如果结构无法转换，它将返回 `NULL`。

C：

```
#include <stdio.h>
#include <time.h>

int main() {
    time_t current_time = time(NULL);
    struct tm *time_info = localtime(&current_time);

    printf("Current time is %s", asctime(time_info));

    return 0;
}
```

理解这些函数为在 C 程序中处理时间提供了一套强大的工具集。它们在各种应用中很有用，例如日志记录、性能测试等。

## 2.18.3 字符串库函数

C 编程语言包含一组专门用于处理字符串的函数，这些函数在字符串库（`string.h`）中提供。这些函数提供了对字符串执行各种操作的功能，例如查找字符或子字符串、将字符串拆分为标记、复制字符串等。

### 在字符串中查找字符：`strchr()`、`strrchr()`

`strchr()` 函数返回字符串中字符第一次出现的位置的指针。

另一方面，`strrchr()` 函数返回字符串中字符最后一次出现的位置的指针。
- 输入：一个字符串和要在字符串中查找的字符。
- 输出：字符串中字符第一次（或最后一次）出现的位置的指针，如果未找到字符，则返回 `NULL`。

C：

```
#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "Hello, World!";
    char *p;

    p = strchr(str, 'o');
    if(p) {
        printf("First occurrence of 'o' is at position: %d\n", p-str+1);
    }

    p = strrchr(str, 'o');
    if(p) {
        printf("Last occurrence of 'o' is at position: %d\n", p-str+1);
    }
    return 0;
}
```

### 在字符串中查找子字符串：`strstr()`

`strstr()` 函数在字符串中查找子字符串。
- 输入：两个字符串 - 主字符串和要查找的子字符串。
- 输出：子字符串在字符串中第一次出现的位置的指针，如果未找到子字符串，则返回 `NULL`。

C：

```
#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "Hello, World!";
    char *p;

    p = strstr(str, "World");

    if(p) {
        printf("Substring 'World' found at position: %d\n", p-str+1);
    }

    return 0;
}
```

### 将字符串拆分为标记：`strtok()`

`strtok()` 函数将字符串拆分为标记，标记是由分隔符分隔的字符序列。
- 输入：要拆分的字符串和包含分隔符字符的字符串。
- 输出：下一个标记的指针，如果没有更多标记，则返回 `NULL`。

C：

```
#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "Hello, World!";
    char *token = strtok(str, " ");

    while(token) {
        printf("Token: %s\n", token);
        token = strtok(NULL, " ");
    }

    return 0;
}
```

### 复制字符串：`strdup()`

`strdup()` 函数创建字符串的新副本。
- 输入：要复制的字符串。
- 输出：新字符串的指针，如果无法复制字符串（例如，无法分配内存），则返回 `NULL`。

C：

```
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main() {
    char str[] = "Hello, World!";
    char *copy = strdup(str);

    if(copy) {
        printf("Copied string: %s\n", copy);
        free(copy);
    }
}

