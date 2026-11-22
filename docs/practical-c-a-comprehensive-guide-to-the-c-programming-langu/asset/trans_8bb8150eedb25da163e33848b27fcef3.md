

## 2.19 流（STREAMS）

流是 C 编程语言中用于数据传输的抽象接口。在本章中，我们将深入探讨流的细节，讨论其类型，并学习如何在 C 编程中使用它们。

### C 中的标准流

在 C 中，有三个作为标准库 `stdio.h` 一部分的预定义文件指针。它们分别代表标准输入（`stdin`）、标准输出（`stdout`）和标准错误（`stderr`）。

- `stdin`: 这是标准输入流，通常是键盘。`scanf()`、`getchar()`、`fgets()` 等函数使用 `stdin` 从键盘获取输入数据。这里是一个示例：

C:

```c
#include <stdio.h>
int main() {
int number;
printf("Enter a number: ");
scanf("%d", &number);
printf("You entered: %d\n", number);
return 0;
}
```

在此程序中，`scanf()` 从标准输入（`stdin`）读取一个整数并将其存储在变量 `number` 中。

- `stdout`: 这代表标准输出流，通常在计算机屏幕上显示。`printf()`、`putchar()`、`puts()` 等函数将数据输出到 `stdout`。这里是一个示例：

C:

```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

在此程序中，`printf()` 将字符串 "你好，世界！" 及换行符写入标准输出（`stdout`）。

- `stderr`: 这是标准错误流，是错误消息的默认输出，通常在计算机屏幕上显示。这里是一个示例：

C:

```c
#include <stdio.h>

int main() {
    int dividend = 5;
    int divisor = 0;
    if (divisor == 0) {
        fprintf(stderr, "Error: Division by zero is not allowed.\n");
        return 1;
    }
    printf("The result is %d\n", dividend / divisor);
    return 0;
}
```

在此程序中，当尝试除以零时，`fprintf()` 将错误消息写入 `stderr`。

### C 中的文件流

除了 `stdin`、`stdout` 和 `stderr` 之外，C 允许定义其他流。这些额外的流通常与文件或其他输入/输出设备相关联，需要在程序中使用 C 标准 I/O 库函数显式打开和关闭。

`fopen()` 函数可用于以读取、写入或两者兼用的方式打开文件。该函数返回一个 `FILE *` 指针，可与其他标准 I/O 函数一起使用。

这里是一个示例，其中打开文件、向其中写入内容，然后关闭它：

C:

```c
#include <stdio.h>
int main() {
    FILE *fp;
    fp = fopen("test.txt", "w");
    if (fp == NULL) {
        printf("Error opening file!\n");
        return 1;
    }
    fprintf(fp, "This is some text.\n");
    fclose(fp);
    return 0;
}
```

在此示例中，`fp` 是一个文件流。`fprintf()` 函数向流写入内容，`fclose()` 用于在使用后关闭它。务必始终关闭打开的任何流，以防止资源泄漏。

### 重定向流以及将文件函数与 stdin 和 stdout 一起使用

在 C 中，你还可以重定向流，并将 `stdin` 和 `stdout` 与文件函数一起使用。例如，你可以将 `stdin` 与 `fscanf()` 函数一起用于从用户读取输入：

C:

```c
#include <stdio.h>

int main() {
    int number;
    printf("Enter a number: ");
    fscanf(stdin, "%d", &number);
    printf("You entered: %d\n", number);

    return 0;
}
```

在上述示例中，`fscanf()` 从标准输入（`stdin`）读取一个整数并将其存储在变量 `number` 中。

同样，你可以将 `stdout` 与 `fprintf()` 函数一起用于向屏幕写入输出：

C:

```c
#include <stdio.h>

int main() {
    int number = 10;
    fprintf(stdout, "The number is: %d\n", number);
    return 0;
}
```

在此示例中，`fprintf()` 将字符串 "数字是： " 后跟 `number` 的值和一个换行符写入标准输出（`stdout`）。

总的来说，理解流在 C 编程中至关重要，因为它们提供了一种处理输入和输出操作的便捷方式。无论是从键盘读取还是向文件写入，流都使该过程变得无缝且高效。

## 2.20 缓冲区溢出管理与流重定向

在 C 编程中使用流时，必须关注缓冲区管理。处理不当可能导致缓冲区溢出等问题，这可能导致错误或安全漏洞。在本章中，我们将讨论有效的缓冲区管理方法、处理不当的风险，以及如何利用流重定向进行更通用和健壮的编码。

### C 中的缓冲区管理

缓冲区管理是 C 编程中的一个关键方面。处理不当可能导致缓冲区溢出，即程序向缓冲区写入的数据超过了其处理能力，可能导致应用程序崩溃，或者更糟的是，造成安全漏洞。

考虑使用 `fgets()` 函数。它从输入流读取数据并将其存储到字符数组（即缓冲区）中。与某些其他函数（如 `gets()`）相比，使用 `fgets()` 的优势在于 `fgets()` 允许指定要读取的最大数据大小，从而防止缓冲区溢出。

这里是一个示例，`fgets()` 从文件读取数据而不会冒缓冲区溢出的风险：

```c
#include <stdio.h>
int main() {
FILE *fp;
char buffer[100];
fp = fopen("test.txt", "r");
if (fp == NULL) {
printf("Error opening file\n");
return 1;
}
while (fgets(buffer, sizeof(buffer), fp) != NULL) {
printf("%s", buffer);
}
fclose(fp);
return 0;
}
```

在此代码中，`fgets(buffer, sizeof(buffer), fp)` 从 `fp` 读取一行，但永远不会读入超过 `buffer` 所能容纳的字符数，从而防止缓冲区溢出。

### 缓冲区溢出的风险以及使用 fgets() 而非 gets()

考虑另一个函数 `gets()`，它从 `stdin` 读取一行到缓冲区。`gets()` 函数没有限制输入大小的方法，这使其容易发生缓冲区溢出。这就是为什么不鼓励使用它，并且它已从最新版本的 C 标准中移除。

让我们观察使用 `gets()` 的示例：

C:

```c
#include <stdio.h>
int main() {
char buffer[5];

    printf("Enter some text: ");
    gets(buffer);
    printf("You entered: %s\n", buffer);

    return 0;
}
```

在此代码中，如果用户输入超过 4 个字符（为空字符留出空间），`gets(buffer)` 函数调用将导致缓冲区溢出，这可能导致崩溃或允许恶意用户执行任意代码。

为防止这种情况，可以使用 `fgets()` 从 `stdin` 读取：

C:

```c
#include <stdio.h>
int main() {
char buffer[5];

    printf("Enter some text: ");
    fgets(buffer, sizeof(buffer), stdin);
    printf("You entered: %s\n", buffer);

    return 0;
}
```

使用 `fgets(buffer, sizeof(buffer), stdin)`，你现在正在控制读取的最大输入量以防止缓冲区溢出。

### 结论

流重定向结合安全的数据处理实践，在创建健壮且高效的 C 应用程序中发挥着重要作用。这些实践提供了一种可靠的方式来处理输入和输出操作，防止缓冲区溢出，并能够构建安全且通用的代码。因此，理解和使用 `fgets()` 等函数而非 `gets()` 是成为熟练 C 程序员的重要步骤。

## 第 3 章：实用 C

随着我们深入 C 编程领域，我们将遇到提供更大控制力和灵活性的概念和技术。本章专门介绍这些高级主题，它们将使你能够充分发挥 C 的强大功能，编写更复杂且高效的程序。

我们将首先探讨 C 中的结构体。结构体是将相关变量分组在一起的一种方式，使你能够以更有条理、更直观的方式管理复杂数据。我们将讨论如何声明和使用结构体，以及如何处理结构体数组和包含指针的结构体。

接下来，我们将深入探讨 C 中的文件处理，特别是如何将结构体写入文件和从文件读取结构体。这是许多实际应用中的关键技能，因为它允许你的程序在运行之间持久化数据，并与其他程序交换数据。

接着，我们将探讨位操作技术。位操作是一种强大的工具，允许你直接操作内存中数据的单个位。虽然这是一个难以掌握的概念，但理解位操作可以带来更高效、更紧凑的代码，并且对于设备驱动程序和嵌入式系统等特定类型的编程至关重要。

最后，我们将讨论关键字 enum、const、volatile 和 const volatile。这些关键字允许你进一步控制代码的行为及其与内存的交互方式。理解这些关键字将使你更深入地了解 C，并能够编写更健壮且高效的代码。

本章结束时，你将牢固掌握高级 C 概念，并做好充分准备来应对复杂的编程挑战。

