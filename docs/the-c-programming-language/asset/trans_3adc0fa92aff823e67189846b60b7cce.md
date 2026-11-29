
大多数 **realloc()** 的用法最好使用 **vector** 来完成（§31.4.1）。**mem-** 函数位于 <cstring> 中，分配函数位于 **cstdlib** 中。

## 43.6 日期与时间

在 <ctime> 中，你可以找到若干与日期和时间相关的类型和函数：

| **日期与时间类型** | |
| --- | --- |
| `clock_t` | 用于保存短时间间隔的算术类型（可能只有几分钟） |
| `time_t` | 用于保存长时间间隔的算术类型（可能长达几个世纪） |
| `tm` | 用于保存日期时间的 **struct**（自 1900 年以来） |

**struct tm** 的定义如下：

```cpp
struct tm {
    int tm_sec;      // second of minute [0;61]; 60 and 61 represent leap seconds
    int tm_min;      // minute of hour [0;59]
    int tm_hour;     // hour of day [0;23]
    int tm_mday;     // day of month [1;31]
    int tm_mon;      // month of year [0;11]; 0 means January (note: not [1;12])
    int tm_year;     // year since 1900; 0 means year 1900, and 115 means 2015
    int tm_wday;     // days since Sunday [0;6]; 0 means Sunday
    int tm_yday;     // days since January 1 [0;365]; 0 means January 1
    int tm_isdst;    // hours of daylight savings time
};
```

系统时钟由函数 **clock()** 支持，并有少数几个函数赋予其返回类型 **clock_t** 以含义。

| **日期与时间函数** | |
| --- | --- |
| `t=clock()` | t 是程序启动以来的时钟滴答数；t 是 `clock_t` |
| `t=time(pt)` | t 是当前日历时间；pt 是 `time_t` 或 **nullptr** |
| `d=difftime(t2,t1)` | d 是表示 t2-t1 的秒数的 **double** |
| `ptm=localtime(pt)` | 如果 pt==**nullptr**，则 ptm=**nullptr**；否则 ptm 指向 *pt 的本地时间 |
| `ptm=gmtime(pt)` | 如果 pt==**nullptr**，则 ptm=**nullptr**；否则 ptm 指向 *pt 的格林尼治标准时间（GMT）tm |
| `t=mktime(ptm)` | *ptm 的 time_t，或 time_t(-1) |
| `p=asctime(ptm)` | p 是 *ptm 的 C 风格字符串表示 |
| `p=ctime(t)` | p=asctime(localtime(t)) |
| `n=strftime(p,max,fmt,ptm)` | 将 *ptm 复制到 [p,p+max+1)，由格式字符串 fmt 控制；超出 [p,p+max) 的字符将被丢弃；出错时 n==0；p[n]==0 |

调用 `asctime()` 的结果示例为

`"Sun Sep 16 01:03:52 1973\n"`

下面是一个使用 `clock()` 为函数计时的示例：

```cpp
int main(int argc, char* argv[])
{
    int n = atoi(argv[1]);

    clock_t t1 = clock();
    if (t1 == clock_t(-1)) {        // if clock_t(-1) means "clock() didn't work"
        cerr << "sorry, no clock\n";
        exit(1);
    }

    for (int i = 0; i<n; i++)
        do_something();             // timing loop
    clock_t t2 = clock();
    if (t2 == clock_t(-1)) {
        cerr << "sorry, clock overflow\n";
        exit(2);
    }
    cout << "do_something() " << n << " times took "
         << double(t2-t1)/CLOCKS_PER_SEC << " seconds"
         << " (measurement granularity: " << CLOCKS_PER_SEC
         << " of a second)\n";
}
```

在相除之前进行显式转换 `double(t2-t1)` 是必要的，因为 `clock_t` 可能是整数。对于由 `clock()` 返回的值 `t1` 和 `t2`，`double(t2-t1)/CLOCKS_PER_SEC` 是系统对两次调用之间以秒计的时间的最佳近似。

将 `<ctime>` 与 `<chrono>` 中提供的设施进行比较；参见 §35.2。

如果某个处理器不提供 `clock()`，或者时间间隔太长而无法测量，`clock()` 将返回 `clock_t(-1)`。

`strftime()` 函数使用 `printf()` 格式字符串来控制 `tm` 的输出。例如：

```cpp
void almost_C()
{
    const int max = 80;
    char str[max];
    time_t t = time(nullptr);
    tm* pt = localtime(&t);
    strftime(str,max,"%D, %H:%M (%d-%M%p)\n",pt);
    printf(str);
}
```

输出类似于：

`06/28/12, 15:38 (03:38PM)`

`strftime()` 的格式化字符几乎构成了一门小型编程语言：

| 日期与时间格式化 | |
| --- | --- |
| %a | 缩写的星期名称 |
| %A | 完整的星期名称 |
| %b | 缩写的月份名称 |
| %B | 完整的月份名称 |
| %c | 日期和时间表示 |
| %C | 年份除以 100 并截断为十进制整数 [00:99] |
| %d | 月份中的日期，以十进制数表示 [01:31] |
| %D | 等价于 %m/%d/%y |
| %e | 月份中的日期，以十进制数表示 [1:31]；单个数字前有一个空格 |
| %F | 等价于 %Y-%m-%d；ISO 8601 日期格式 |
| %g | 基于周的年份的最后两位数字，以十进制数表示 [00:99] |
| %G | 基于周的年份，以十进制数表示（例如 2012） |
| %h | 等价于 %b |
| %H | 小时（24 小时制），以十进制数表示 [00:23] |
| %I | 小时（12 小时制），以十进制数表示 [01:12] |
| %j | 一年中的第几天，以十进制数表示 [001:366] |
| %m | 月份，以十进制数表示 [01:12] |
| %M | 分钟，以十进制数表示 [00:59] |
| %n | 换行符 |
| %p | 12 小时制下区域设置的 AM/PM 等价表示 |
| %r | 12 小时制时间 |
| %R | 等价于 %H:%M |
| %S | 秒，以十进制数表示 [00:60] |
| %t | 水平制表符 |
| %T | 等价于 %H:%M:%S；ISO 8601 时间格式 |
| %u | ISO 8601 星期，以十进制数表示 [1:7]；星期一为 1 |
| %U | 一年中的周数（第一个星期日作为第 1 周的第一天），以十进制数表示 [00:53] |
| %V | ISO 8601 周数，以十进制数表示 [01:53] |
| %w | 星期，以十进制数表示 [0:6]；星期日为 0 |
| %W | 一年中的周数（第一个星期一作为第 1 周的第一天），以十进制数表示 [00:53] |
| %x | 区域设置的适当日期表示 |
| %X | 区域设置的适当时间表示 |
| %y | 年份的最后两位数字，以十进制数表示 [00:99] |
| %Y | 年份，以十进制数表示（例如 2012） |
| %z | 与 UTC 的偏移量，采用 ISO 8601 格式 -0430（比 UTC/格林尼治晚 4.5 小时）；如果无法确定时区，则不输出字符 |
| %Z | 区域设置的时区名称或缩写；如果不知道时区，则不输出任何内容 |
| %% | 字符 % |

这里提到的区域设置是程序的全局区域设置。

某些转换说明符可以通过 **E** 或 **O** 修饰符进行修改，表示替代的、与实现相关且与区域设置相关的格式化。例如：

| **日期与时间格式修饰符示例** | |
| --- | --- |
| **%EC** | 区域设置替代表示中的基准年（周期）名称 |
| **%Ec** | 区域设置的替代日期和时间表示 |
| **%OH** | 小时（24 小时制），使用区域设置的替代数字符号 |
| **%Oy** | 年份的最后两位数字，使用区域设置的替代数字符号 |

**strftime()** 被 **put_time** 刻面（§39.4.4.1）使用。有关 C++ 风格的时间设施，参见 §35.2。

## 43.7 其他

在 `<cstdlib>` 中，我们可以找到：

| **其他 `<cstdlib>` 函数** | |
| --- | --- |
| **abort()** | 以“异常”方式终止程序 |
| **exit(n)** | 以值 n 终止程序；<br>n==0 表示成功终止 |
| **system(s)** | 将字符串 s 作为命令执行（取决于系统） |
| **qsort(b,n,s,cmp)** | 使用比较函数 cmp 对从 b 开始、包含 n 个大小为 s 的元素数组进行排序 |
| **bsearch(k,b,n,s,cmp)** | 使用比较函数 cmp 在从 b 开始、包含 n 个大小为 s 的元素的已排序数组中搜索 k |
| **d=rand()** | d 是范围 [0:RAND_MAX] 内的伪随机数 |
| **srand(d)** | 使用 d 作为种子开始一个伪随机数序列 |

**qsort()** 和 **bsearch()** 使用的比较函数（**cmp**）必须具有类型

```cpp
int (*cmp)(const void* p, const void* q);
```

也就是说，排序函数不知道任何类型信息，它们只是将数组参数“看作”字节序列。返回的整数为

- 如果认为 `*p` 小于 `*q`，则为负数
- 如果认为 `*p` 等于 `*q`，则为零
- 如果认为 `*p` 大于 `*q`，则为正数

这与使用常规 `<` 的 **sort()** 不同。

注意，**exit()** 和 **abort()** 不会调用析构函数。如果你希望为已构造的对象调用析构函数，请抛出异常（§13.5.1）。

类似地，来自 `<csetjmp>` 的 **longjmp()** 是一种非局部 **goto**，它会展开栈，直到找到匹配的 **setjmp()** 的结果。它不会调用析构函数。如果程序中同一位置处的 **throw** 会调用析构函数，则其行为未定义。绝不要在 C++ 程序中使用 **setjmp()**。
