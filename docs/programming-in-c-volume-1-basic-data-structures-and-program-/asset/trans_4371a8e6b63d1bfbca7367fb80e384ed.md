

## 2 字符函数

要使用字符函数（参见表 C.2），我们应在源文件中使用以下预处理命令。

```
#include <ctype.h> or #include "ctype.h"
```

表 C.2：字符函数。

| 名称 | 原型 | 功能 | 返回值 |
| :--- | :--- | :--- | :--- |
| isalnum | int isalnum (int ch); | 检查 ch 是否为字母或数字。 | 如果 ch 是数字或字母，则返回 1，否则返回 0 |
| isalpha | int isalpha (int ch); | 检查 ch 是否为字母。 | 如果 ch 是字母，则返回 1，否则返回 0 |
| iscntrl | int iscntrl (int ch); | 检查 ch 是否为控制字符（ASCII 值在 0 到 0x1F 之间，包含两端）。 | 如果 ch 是控制字符，则返回 1，否则返回 0 |
| isdigit | int isdigit (int ch); | 检查 ch 是否为数字。 | 如果 ch 是数字，则返回 1，否则返回 0 |
| isgraph | int isgraph (int ch); | 检查 ch 是否具有图形表示（ASCII 值在 0x21 到 0x7e 之间，包含两端）。 | 如果 ch 具有图形表示，则返回 1，否则返回 0 |
| islower | int islower (int ch); | 检查 ch 是否为小写字母。 | 如果 ch 是小写字母，则返回 1，否则返回 0 |
| isprint | int isprint (int ch); | 检查 ch 是否为可打印字符（ASCII 值在 0x20 到 0x7e 之间，包含两端）。 | 如果 ch 是可打印字符，则返回 1，否则返回 0 |
| ispunct | int ispunct (int ch); | 检查 ch 是否为标点字符（可打印字符，但不包括字母、数字和空格）。 | 如果 ch 是标点字符，则返回 1，否则返回 0 |
| isspace | int isspace (int ch); | 检查 ch 是否为空白字符（空格、制表符或换行符）。 | 如果 ch 是空白字符，则返回 1，否则返回 0 |
| isupper | int isupper (int ch); | 检查 ch 是否为大写字母。 | 如果 ch 是大写字母，则返回 1，否则返回 0 |
| isxdigit | int isxdigit (int ch); | 检查 ch 是否为十六进制数字（0~9、A~F、a~f）。 | 如果 ch 是十六进制数字，则返回 1，否则返回 0 |
| tolower | int tolower (int ch); | 将 ch 转换为小写。 | ch 的小写字母 |
| toupper | int toupper (int ch); | 将 ch 转换为大写。 | ch 的大写字母 |

## 3 字符串函数

要使用字符串函数（参见表 C.3），我们应在源文件中使用以下预处理命令。

```
#include <string.h> or #include "string.h"
```

表 C.3：字符串函数。

| 名称 | 原型 | 功能 | 返回值 |
| :--- | :--- | :--- | :--- |
| memchr | void *memchr(void *buf, char ch, unsigned count); | 在内存块 buf 的前 count 个字符中查找 ch 的第一次出现。 | 指向 buf 所指内存块中 ch 第一次出现位置的指针。如果未找到 ch，则函数返回 NULL。 |
| memcmp | int memcmp(void *buf1, void *buf2, unsigned count); | 比较 buf1 所指内存块的前 count 个字节与 buf2 所指的前 num 个字节。 | 如果 buf1<buf2，返回负数；如果 buf1=buf2，返回 0；如果 buf1>buf2，返回正数 |
| memcpy | void *memcpy (void *to, void *from, unsigned count); | 将 from 所指位置的 count 个字节的值直接复制到 to 所指内存块。数组不应重叠。 | to |
| memmove | void *memmove (void *to, void *from, unsigned count); | 将 from 所指位置的 count 个字节的值直接复制到 to 所指内存块。数组可以重叠。 | to |
| memset | void *memset (void *buf, char ch, unsigned count); | 将 buf 所指内存块的前 count 个字节设置为指定字符 ch。 | buf |
| strcat | char *strcat(char *str1, char *str2); | 将字符串 str2 的副本追加到 str1。str2 的第一个字符会覆盖 str1 中的终止空字符 '\0'。 | str1 |
| strchr | char *strchr(char *str, int ch); | 在字符串 str 中查找 ch 的第一次出现。 | 指向 str 中 ch 第一次出现位置的指针。如果未找到 ch，则函数返回 NULL。 |
| strcmp | int strcmp(char *str1, char *str2); | 比较字符串 str1 和字符串 str2。 | 如果 str1<str2，返回负数；如果 str1=str2，返回 0；如果 str1>str2，返回正数 |
| strcpy | char *strcpy(char *str1, char *str2); | 将 str2 所指字符串（包括终止空字符）复制到 str1 所指数组中。 | str1 |
| strlen | unsigned int strlen(char *str); | 返回字符串 str 的长度（不包括 '\0'）。 | 字符串的长度 |
| strncat | char *strncat(char *str1, char *str2, unsigned count); | 将 str2 的前 count 个字符追加到 str1，并加上终止空字符。 | str1 |
| strncmp | int strncmp(char *str1, char *str2, unsigned count); | 比较 C 字符串 str1 和 C 字符串 str2 的前 count 个字符。 | 如果 str1<str2，返回负数；如果 str1=str2，返回 0；如果 str1>str2，返回正数 |
| strncpy | char *strncpy(char *str1, char *str2, unsigned count); | 将 str2 的前 count 个字符复制到 str1。 | str1 |
| strnset | void *strnset(char *buf, char ch, unsigned count); | 将字符串 buf 的前 count 个字符设置为字符 ch。 | buf |
| strset | char *strset(char *buf, char ch); | 将字符串 buf 的所有字符设置为字符 ch。 | buf |
| strstr | char *strstr(char *str1, char *str2); | 在 str1 中查找 str2 的第一次出现。 | 指向 str1 中 str2 所指定的完整字符序列第一次出现位置的指针；如果该序列不存在于 str1 中，则返回空指针。 |

## 4 输入/输出函数

要使用输入/输出函数（参见表 C.4），我们应在源文件中使用以下预处理命令。

```
#include <stdio.h> or #include "stdio.h"
```

表 C.4：输入/输出函数。

| 名称 | 原型 | 功能 | 返回值 |
| :--- | :--- | :--- | :--- |
| clearerr | void clearerr (FILE *fp); | 重置文件流 fp 的错误和 eof 指示符。 | 无 |
| eof | int eof(int fp); | 检查 fp 所指文件是否已到达末尾。 | 如果文件结束，返回 1，否则返回 0 |
| fclose | int fclose(FILE *fp); | 关闭与 fp 关联的文件，并释放缓冲区。 | 如果成功关闭，返回 0，否则返回非零值 |
| feof | int feof(FILE *fp); | 检查与 fp 关联的 eof 指示符是否被设置。 | 如果被设置，返回非零值，否则返回 0 |
| ferror | int ferror(FILE *fp); | 检查与 fp 关联的错误指示符是否被设置。 | 如果被设置，返回非零值，否则返回 0 |
| fflush | int fflush(FILE *fp); | 保存 fp 所指文件的所有控制信息和数据。 | 如果成功保存，返回 0，否则返回非零值 |
| fgets | char *fgets(char *buf, int n, FILE *fp); | 从 fp 读取字符，并将其作为 C 字符串存储到 buf，直到已读取 (n - 1) 个字符。 | 成功时返回 buf。如果到达文件末尾或发生错误，则返回 EOF。 |
| fgetc | int fgetc(FILE *fp); | 返回指定 fp 的内部文件位置指示符当前所指的字符。 | 返回读取的字符。如果发生错误，则返回 EOF。 |
| fopen | FILE *fopen(char *filename, char *mode); | 以指定模式打开名为 filename 的文件。 | 成功时返回指向文件的指针，否则返回 0 |
| fprintf | int fprintf(FILE *fp, char *format, args, ... ); | 将 format 所指 C 字符串写入 fp。 | 写入的字符总数 |
| fputc | int fputc(char ch, FILE *fp); | 将字符 ch 写入 fp。 | 成功时返回写入的字符，如果发生错误则返回 EOF |
| fputs | int fputs(char *str, FILE *fp); | 将 str 所指 C 字符串写入 fp。 | 成功时返回 0，出错时返回 EOF |
| fread | int fread(char *ptr, unsigned size, unsigned n, FILE *fp); | 从 fp 读取 n 个元素的数组，每个元素大小为 size 个字节，并将其存储在 ptr 指定的内存块中。 | 返回成功读取的元素总数。如果发生错误或到达文件末尾，则返回 0。 |
| fscanf | int fscanf(FILE *fp, char *format, args, ... ); | 从 fp 读取数据，并根据参数 format 将其存储到 args 所指位置。 | 成功填充的项目数 |
| fseek | int fseek(FILE *fp, long offset, int base); | 将与 fp 关联的位置指示符设置为新位置（base + offset）。 | 成功时返回当前位置，否则返回 -1 |
| ftell | long ftell(FILE *fp); | 返回 fp 的位置指示符的当前值。 | 成功时返回当前位置，否则返回 0 |
| fwrite | int fwrite(char *ptr, unsigned size, unsigned n, FILE *fp); | 将 ptr 所指内存块中的 n 个元素（每个大小为 size 个字节）写入 fp 的当前位置。 | 返回成功写入的元素总数 |
| getc | int getc(FILE *fp); | 返回 fp 的内部文件位置指示符当前所指的字符。 | 成功时返回读取的字符，如果到达文件末尾或发生错误则返回 -1。 |
| getchar | int getchar(); | 从标准输入返回下一个字符。 | 成功时返回读取的字符，如果到达文件末尾或发生错误则返回 -1。 |
| gets | char *gets(char *str); | 从标准输入读取字符，并将其作为 C 字符串存储到 str。 | 成功时返回 str，否则返回 NULL [注意：C11 标准引入了更安全的函数 gets_s() 来替代 gets()]。 |
| printf | int printf(char *format, args, ... ); | 将 format 所指 C 字符串写入标准输出。format 之后的附加参数将被格式化并插入到生成的字符串中，替换各自的说明符。 | 成功时返回写入的字符总数，出错时返回负数。 |
| putc | int putc(int ch, FILE *fp); | 将字符 ch 写入 fp 并推进位置指示符。 | 成功时返回写入的字符，出错时返回 EOF |
| putchar | int putchar(char ch); | 将字符 ch 写入标准输出。 | 成功时返回写入的字符，出错时返回 EOF |

