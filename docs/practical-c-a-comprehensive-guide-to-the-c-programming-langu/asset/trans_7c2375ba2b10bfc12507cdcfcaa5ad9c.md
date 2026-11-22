

```c
return 0;
}
```

## 计算字符串长度：`strlen()`

`strlen()` 函数计算字符串的长度。

- 输入：要计算长度的字符串。
- 输出：字符串的长度（不包括空终止字符）。

C 语言：

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "Hello, World!";
    size_t length = strlen(str);

    printf("Length of string is %zu\n", length);

    return 0;
}
```

## 复制字符串：`strcpy()`、`strncpy()`

`strcpy()` 函数将一个字符串的内容复制到另一个字符串中。

`strncpy()` 函数从源字符串复制最多 n 个字符到目标字符串中。

- 输入：两个字符串——目标字符串和源字符串。对于 `strncpy()`，还需要一个额外的大小参数。
- 输出：指向目标字符串的指针。

C 语言：

```c
#include <stdio.h>
#include <string.h>

int main() {
    char src[] = "Hello, World!";
    char dest[20];

    strcpy(dest, src);
    printf("Copied string: %s\n", dest);

    strncpy(dest, "Hello", 5);
    dest[5] = '\0'; // add null-terminating char
    printf("Copied string with strncpy: %s\n", dest);

    return 0;
}
```

## 连接字符串：`strcat()`、`strncat()`

`strcat()` 函数将源字符串追加到目标字符串末尾。

`strncat()` 函数将源字符串中最多 n 个字符追加到目标字符串末尾。

- 输入：两个字符串——目标字符串和源字符串。对于 `strncat()`，还需要一个额外的大小参数。
- 输出：指向目标字符串的指针。

C 语言：

```c
#include <stdio.h>
#include <string.h>

int main() {
    char dest[20] = "Hello";
    char src[] = ", World!";

    strcat(dest, src);
    printf("Concatenated string: %s\n", dest);

    strcpy(dest, "Hello"); // reset dest
    strncat(dest, src, 6); // append only 6 characters
    printf("Concatenated string with strncat: %s\n", dest);
}
```

## 比较字符串：`strcmp()`、`strncmp()`

`strcmp()` 函数按字典顺序比较两个字符串。

`strncmp()` 函数比较两个字符串中最多 n 个字符。

- 输入：要比较的两个字符串。对于 `strncmp()`，还需要一个额外的大小参数。
- 输出：一个整数，如果第一个字符串分别小于、等于或大于第二个字符串，则该整数小于、等于或大于零。

C 语言：

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str1[] = "Hello";
    char str2[] = "World";
    int result;

    result = strcmp(str1, str2);
    if(result < 0) {
        printf("str1 is less than str2\n");
    } else if(result == 0) {
        printf("str1 is equal to str2\n");
    } else {
        printf("First four characters of str1 are greater than those of str2\n");
    }
    return 0;
}
```

## 内存操作函数：`memcpy()`、`memmove()`、`memset()`

`memcpy()` 函数将 n 个字节从源内存区域复制到目标内存区域，并返回指向目标的指针。它不处理重叠区域。

- 输入：两个内存区域（目标和源），以及一个 size_t n。
- 输出：指向目标内存区域的指针。

`memmove()` 函数也将 n 个字节从源复制到目标，但它能安全地处理重叠内存区域。它返回指向目标内存区域的指针。

- 输入：两个内存区域（目标和源），以及一个 size_t n。
- 输出：指向目标内存区域的指针。

`memset()` 函数用常量字节 c 填充由 s 指向的内存区域的前 n 个字节，并返回指向该内存区域的指针。

- 输入：一个内存区域、一个常量字节和一个 size_t n。
- 输出：指向该内存区域的指针。

C 语言：

```c
#include <stdio.h>
#include <string.h>

int main() {
    char src[] = "Hello, world!";
    char dest1[20];
    char dest2[20];
    char dest3[20];

    memcpy(dest1, src, strlen(src) + 1);
    memmove(dest2, src, strlen(src) + 1);
    memset(dest3, '$', 5);

    printf("After memcpy: %s\n", dest1);
    printf("After memmove: %s\n", dest2);
    printf("After memset: %s\n", dest3);
    return 0;
}
```

通过了解如何使用这些函数，您可以在 C 程序中有效地操作字符串和内存区域。请记住检查并处理这些函数可能产生的任何错误，以确保程序的健壮性。

有了对 C 语言字符串函数的这种理解，您就具备了对字符串执行各种操作以满足程序要求的能力。

## 2.18.4 输入/输出函数

一旦在程序中包含库（stdio.h），即可使用 I/O 函数。

### 打开和关闭文件：`fopen()`、`fclose()`

`fopen()` 函数打开一个文件并返回指向它的指针。`fclose()` 函数关闭一个已打开的文件。

- 输入：对于 `fopen()`，文件名和模式。模式可以是用于读取的 "r"、用于写入的 "w"、用于追加的 "a" 等。对于 `fclose()`，指向文件的指针。
- 输出：对于 `fopen()`，指向已打开文件的指针。对于 `fclose()`，成功时返回零，出错时返回 EOF。

C 语言：

```c
#include <stdio.h>

int main() {
    FILE* fp = fopen("test.txt", "r");
    if (fp == NULL) {
        printf("Failed to open file\n");
        return 1;
    }

    // file operations go here

    fclose(fp);
    return 0;
}
```

### 从文件读取和写入文件：`fread()`、`fwrite()`

`fread()` 函数将数据从文件读取到缓冲区中。`fwrite()` 函数将数据从缓冲区写入文件。

- 输入：对于两个函数，指向缓冲区的指针、元素大小、元素计数和指向文件的指针。
- 输出：对于两个函数，成功读取或写入的元素计数。

C 语言：

```c
#include <stdio.h>

int main() {
FILE* fp = fopen("test.bin", "wb");
int data[5] = {1, 2, 3, 4, 5};
fwrite(data, sizeof(int), 5, fp);
fclose(fp);

fp = fopen("test.bin", "rb");
int buffer[5];
fread(buffer, sizeof(int), 5, fp);
for (int i = 0; i < 5; i++) {
printf("%d ", buffer[i]);
}
fclose(fp);

return 0;
}
```

### 逐字符从文件读取和写入文件：`fgetc()`、`fputc()`

`fgetc()` 函数从文件读取一个字符。`fputc()` 函数将一个字符写入文件。

- 输入：对于 `fgetc()`，指向文件的指针。对于 `fputc()`，一个字符和指向文件的指针。
- 输出：对于 `fgetc()`，成功时返回读取的字符，文件结束或出错时返回 EOF。对于 `fputc()`，成功时返回写入的字符，出错时返回 EOF。

C 语言：

```c
#include <stdio.h>

int main() {
FILE* fp = fopen("test.txt", "w");
fputc('A', fp);
fclose(fp);
}
```

```c
fp = fopen("test.txt", "r");
char ch = fgetc(fp);
printf("%c\n", ch);
fclose(fp);

return 0;
}
```

### 逐行从文件读取和写入文件：`fgets()`、`fputs()`

`fgets()` 函数从文件读取一行。`fputs()` 函数将一行写入文件。

- 输入：对于 `fgets()`，指向缓冲区的指针、要读取的最大字符数和指向文件的指针。对于 `fputs()`，指向字符串的指针和指向文件的指针。
- 输出：对于 `fgets()`，成功时返回指向缓冲区的指针，文件结束或出错时返回 NULL。对于 `fputs()`，成功时返回非负值，出错时返回 EOF。

C 语言：

```c
#include <stdio.h>

int main() {
    FILE* fp = fopen("test.txt", "w");
    fputs("Hello, world!\n", fp);
    fclose(fp);

    fp = fopen("test.txt", "r");
    char buffer[256];
    fgets(buffer, sizeof(buffer), fp);
    printf("%s", buffer);
    fclose(fp);

    return 0;
}
```

### 格式化输入和输出：`fprintf()`、`fscanf()`

