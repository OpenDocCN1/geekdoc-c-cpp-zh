

- 源文件名
- 源代码行号

在编写上述内容后，它会调用 abort 函数，该函数终止程序执行。

## 2. 数学函数 <math.h>

它声明了一系列数学函数。这些函数接收 double 类型的参数并返回 double 值。

### 示例 1

```
#include <math.h>
double sin(double x);
```

上述函数计算 x 的正弦值（以弧度为单位）。它以 double 形式返回正弦值。

### 示例 2

```
double exp(double x)
```

exp 函数计算 x 的指数。

### 示例 3

```
double log(double x)
```

log 函数计算 x 的自然对数。

### 示例 4

```
double log10 (double x)
```

log10 函数计算以 10 为底的 x 的对数。

### 示例 5

```
double pow (double x, double y)
```

pow 函数计算 x 的 y 次幂。

### 示例 6

```
double sqrt (double x)
```

它计算 x 的平方根。

### 三角函数

参数类型为 double

| acos(x) | asin(x) | atan(x) |
|---|---|---|
| cos(x) | sin(x) | tan(x) |
| cosh(x) | sinh(x) | tanh(x) |

## 3. 通用实用程序 <stdlib.h>

### 示例 1

```
#include <stdlib.h>
int rand(void)
```

rand 函数计算范围 0 到 RAND_MAX 之间的一系列伪随机整数。RAND_MAX 在库中定义。

### 示例 2

```
void *calloc (size_t nmemb, size_t size)
```

上述函数为 nmemb 个对象的数组分配空间，每个对象的大小为 size。该空间初始化为所有位均为零。calloc 返回指向分配空间的指针（如果分配成功）或返回空指针（如果不成功）。

### 示例 3

```
void *malloc (size_t size)
```

它为大小由 size 指定的对象分配空间。它返回空指针或指向分配空间的指针。

### 示例 4 free 函数

```
#include <stdlib.h>
void free (void * ptr)
```

free 函数使 ptr 指向的空间被释放。

### 示例 5

```
void abort (void)
```

abort 函数导致发生异常程序终止。

### 示例 6

```
void exit (int status)
```

exit 函数导致发生正常程序终止。

### 示例 7

### 二分查找

```
#include <stdlib.h>
void bsearch (const void * key, const void * base, size_t nmemb, size_t size, int (*compar) (const void*, const void*));
```

bsearch 函数在由 base 指向的初始元素开始的 nmemb 个对象的数组中搜索与 key 指向的对象匹配的元素。数组中每个元素的大小由 size 指定。

由 compar 指向的比较函数以指向键对象和数组元素的两个参数按该顺序被调用。如果键对象被认为分别小于、匹配或大于数组元素，则该函数应返回小于、等于或大于零的整数。数组应由所有小于键对象的元素、所有等于键对象的元素和所有大于键对象的元素按该顺序组成。

### 返回值

bsearch 函数返回指向数组中匹配元素的指针，如果未找到匹配项则返回空指针。

### 示例 8

### 快速排序函数

```
void qsort (void *base, size_t nmemb, size_t size, int (*compar) (const void *, const void *));
```

### 描述

qsort 函数对由 base 指向的初始元素开始的 nmemb 个对象的数组进行排序。每个对象的大小由 size 指定。

数组的内容按升序排序，根据指向比较函数的 compar，该函数以指向被比较对象的两个参数被调用。如果第一个参数被认为分别小于、等于或大于第二个参数，则该函数应返回小于、等于或大于零的整数。

### 示例 9

### 整数算术函数

### abs 函数

```
#include <stdlib.h>
int abs (int j);
```

### 描述

abs 函数计算整数 j 的绝对值。

## 4. 字符处理 <ctype.h>

头文件中的函数仅当 int 类型的参数 C 的值符合函数描述时才返回非零（真）。

例如，

```
#include <ctype.h>
int isalnum (int c)
```

isalnum 函数测试任何字符（参数 c），对于该字符 isalpha 或 isdigit 为真。如果接收到的字符是字母（A..Z, a..z），则 isalpha 函数为真。如果接收到的字符是数字（0..9），则 isdigit 函数为真。

ctype.h 中的其他函数

- isalpha(c)
- iscntrl(c) – 测试任何控制字符
- isdigit(c)
- isgraph(c) – 测试除空格外的任何可打印字符
- islower(c) – 小写字母
- ispunct(c) –
- isprint(c) – 测试包括空格在内的任何可打印字符
- ispunct(c) – 测试任何既不是空格也不是 isalnum 为真的字符的可打印字符。
- isspace
- isupper
- isxdigit(c) – 测试任何十六进制数字字符
- tolower(c) – 将大写字母转换为相应的小写字母
- toupper(c) – 将小写字母转换为相应的大写字母

## 5. 字符串处理 <string.h>

用于处理称为字符串的字符数组

### 示例 1

```
strcpy function
#include <string.h>
char *strcpy(char *s1, const char *s2, size_t n);
```

strcpy 函数从 s2 指向的数组复制不超过 n 个字符到 s1 指向的数组。

### 示例 2

```
strcat function
char *strcat(char *s1, const char *s2)
```

strcat 函数将 s2 指向的字符串的副本追加到 s1 指向的字符串的末尾。

### 示例 3

```
strncat (s1, s2, n)
```

从 s2 追加不超过 n 个字符到 s1 的末尾。

### 示例 4

```
strcmp (s1, s2)
```

比较字符串 s1 和 s2。如果返回的整数大于、等于或小于零，则字符串 s1 大于、等于或小于字符串 s2。

### 示例 5

```
strcpy (s1, s2)
```

将 s2 复制到 s1。

### 示例 6

```
strchr (s, c)
```

该函数定位字符串 s 中 c 的第一次出现。返回指向该字符的指针，如果 c 不在 s 中出现则返回 null。

### 示例 7

```
strstr (s1, s2)
```

该函数定位 s2 在 s1 中的第一次出现。它返回指向找到的字符串的指针，如果未找到则返回 null。

### 示例 8

```
strlen (s)
```

计算字符串 s 的长度。

## 6. 日期和时间 <time.h>

### 示例 1

```
#include <time.h>
time_t time (time_t *timer)
```

time 函数确定当前日历时间。

### 示例 2

```
char *asctime(const struct tm *timeptr)
```

asctime 函数将以下形式的时间转换为

Mon Dec 1 09:00:05 2003

### 示例 3

ctime – 将日历时间转换为字符串形式的本地时间。

### 示例 4

gmtime 将日历时间转换为表示协调世界时 (UTC) 的分解时间。

头文件 <time.h> 声明用于操作日期和时间的类型和函数。

- int tm_hour: 自午夜以来的小时数
- int tm_mday: 月份中的天数
- int tm_mon: 自一月以来的月份数
- int tm_year: 自 1900 年以来的年份数
- int tm_wday: 自周日以来的天数
- int tm_yday: 自 1 月 1 日以来的天数

clock_t clock(void)

Clock 返回程序自开始执行以来使用的处理器时间。

time_t time (time_t *tp)

Time 返回当前日历时间，如果时间不可用则返回 –1。

double difftime (time_t time2, time_t time1)

difftime 以秒为单位返回 time2 – time1。

## 7. 输入/输出 <stdio.h>

定义了以下内容

- BUFSIZ, EOF, FILE, NULL, size_t, stderr, stdin, stdout

int fflush (FILE *stream)

在输出流上，fflush 导致任何缓冲但未写入的数据被写入：fflush(NULL) 刷新所有输出流。

int fclose (FILE *stream)

刷新 stream 的任何未写入数据，丢弃任何未读取的缓冲输入，释放任何自动分配的缓冲区，然后关闭流。

int remove (const char *filename)

删除指定的文件。如果尝试失败，则返回非零。

int rename (const char *oldname, const char *newname)

更改文件的名称；如果尝试失败，则返回非零。

int feof (FILE *stream)

测试文件的文件结束指示器。仅当 stream 的文件结束指示器被设置时才返回非零。

