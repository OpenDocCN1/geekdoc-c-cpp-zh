

输出如下：

```
1st run: 198682410, 2076262355, 910374899, 428635843,
2084827500, 1558698420, 4459146, 733695321,
2044378618, 1649046624,

2nd run: 1127071427, 252907983, 1358798372, 2101446505,
1514711759, 229790273, 954268511, 1116446419,
368192457,
1297948050,

3rd run: 2052868434, 1645663878, 731874735, 1624006793,
938447420, 1046134947, 1901136083, 418123888,
836428296,
2017467418,
```

此输出可能不足以支持并发执行所需的随机性，这可能导致不同线程中生成的序列相关。根据应用程序和所需的安全级别，程序员可以选择其他方式为 PRNG 设置种子。一般来说，硬件比软件更能生成真正的随机数（例如，通过采样二极管的热噪声）。

### 15.2.3 合规解决方案 (Windows)

`CryptGenRandom()` 函数没有未正确设置种子的风险，因为其参数充当种子设置器：

```
#include <Windows.h>
#include <wincrypt.h>
#include <stdio.h>

void func(void) {
    HCRYPTPROV hCryptProv;
    long rand_buf;

    /* Example of instantiating the CSP */
    if (CryptAcquireContext(&hCryptProv, NULL, NULL,
        PROV_RSA_FULL, 0)) {
        printf("CryptAcquireContext succeeded.\n");
    } else {
        printf("Error during CryptAcquireContext!\n");
    }

    for (unsigned int i = 0; i < 10; ++i) {
        if (!CryptGenRandom(hCryptProv, sizeof(rand_buf),
            (BYTE *)&rand_buf)) {
            printf("Error!\n");
        } else {
            printf("%ld, ", rand_buf);
        }
    }
}
```

```
1st run: -1597837311, 906130682, -1308031886, 1048837407, -931041900, -658114613, -1709220953, -1019697289,
1802206541, 406505841,
2nd run: 885904119, -687379556, -1782296854, 1443701916, -624291047, 2049692692, -990451563, -142307804,
1257079211, 897185104,
3rd run: 190598304, -1537409464, 1594174739, -424401916, -1975153474, 826912927, 1705549595, -1515331215,
474951399, 1982500583,
```

### 15.2.4 风险评估

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC32-C | 中等 | 可能 | 低 | P18 | L1 |

### 15.2.5 相关指南

| CERT C 安全编码标准 | MSC30-C. 不要使用 rand() 函数生成伪随机数 |
|---|---|
| SEI CERT C++ 编码标准 | MSC51-CPP. 确保你的随机数生成器已正确设置种子 |
| MITRE CWE | CWE-327, 使用已损坏或有风险的加密算法 CWE-330, 使用随机性不足的值 CWE-331, 熵不足 CWE-338, 使用加密学上薄弱的伪随机数生成器 (PRNG) |

### 15.2.6 参考文献

| [MSDN] | "CryptGenRandom 函数" |
|---|---|

## 15.3 MSC33-C. 不要将无效数据传递给 asctime() 函数

C 标准，7.27.3.1 [ISO/IEC 9899:2011]，提供了 asctime() 函数的以下示例实现：

```
char *asctime(const struct tm *timetr) {
    static const char wday_name[7][3] = {
        "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"
    };
    static const char mon_name[12][3] = {
        "Jan", "Feb", "Mar", "Apr", "May", "Jun",
        "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"
    };
    static char result[26];
    sprintf(
        result,
        "%.3s %.3s%3d %.2d:%.2d:%.2d %d\n",
        wday_name[timetr->tm_wday],
        mon_name[timetr->tm_mon],
        timetr->tm_mday, timetr->tm_hour,
        timetr->tm_min, timetr->tm_sec,
        1900 + timetr->tm_year
    );
    return result;
}
```

此函数应输出最多 26 个字符的字符串（包括终止空字符）。如果计算格式指示符指示的长度，则为 25。考虑到终止空字符，该字符串的数组大小似乎足够。

但是，此实现假设 struct tm 数据的值在正常范围内，并不强制执行范围限制。如果任何值打印的字符数超过预期，sprintf() 函数可能会溢出 result 数组。例如，如果 tm_year 的值为 12345，则将打印 27 个字符（包括终止空字符），从而导致缓冲区溢出。

> 这些函数仅为了与旧实现兼容而保留。如果生成的字符串过长，它们具有未定义行为，因此应避免使用这些函数。在不检测输出字符串长度溢出的实现上，有可能以这种方式溢出输出缓冲区，导致应用程序失败或可能的系统安全违规。此外，这些函数不支持本地化的日期和时间格式。为避免这些问题，应用程序应使用 strftime() 从分解时间生成字符串。

C 标准，附录 K，还定义了 `asctime_s()`，可将其用作 `asctime()` 的安全替代品。

`asctime()` 函数出现在 MSC24-C 的过时函数列表中。不要使用已弃用或过时的函数。

### 15.3.1 不符合要求的代码示例

此不符合要求的代码示例使用可能未经过清理的数据调用 `asctime()` 函数：

```
#include <time.h>

void func(struct tm *time_tm) {
    char *time = asctime(time_tm);
    /* ... */
}
```

### 15.3.2 合规解决方案 (strftime())

`strftime()` 函数允许程序员指定更严格的格式，并指定生成的时间字符串的最大大小：

```
#include <time.h>

enum { maxsize = 26 };

void func(struct tm *time) {
    char s[maxsize];

    /* Current representation for locale */
    const char *format = "%c";

    size_t size = strftime(s, maxsize, format, time);
}
```

此调用与 `asctime()` 具有相同的效果，但还确保打印的字符数不超过 `maxsize`，从而防止缓冲区溢出。

### 15.3.3 合规解决方案 (asctime_s())

C 标准，附录 K，定义了 `asctime_s()` 函数，它可作为 `asctime()` 函数的近似替代品，但需要一个额外参数来指定生成的时间字符串的最大大小：

```
#define __STDC_WANT_LIB_EXT1__ 1
#include <time.h>

enum { maxsize = 26 };

void func(struct tm *time_tm) {
    char buffer[maxsize];

    if (asctime_s(buffer, maxsize, &time_tm)) {
        /* Handle error */
    }
}
```

### 15.3.4 风险评估

在不检测输出字符串长度溢出的实现上，有可能溢出输出缓冲区。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MSC33-C | 高 | 可能 | 低 | P27 | L1 |

### 15.3.5 相关指南

| CERT C 安全编码标准 | MSC24-C. 不要使用已弃用或过时的函数 |
| :--- | :--- |

### 15.3.6 参考文献

| [IEEE Std 1003.1:2013] | XSH，系统接口，asctime |
| [ISO/IEC 9899:2011] | 7.27.3.1，“asctime 函数” |

## 15.4 MSC37-C. 确保控制永远不会到达非 void 函数的末尾

如果控制在未执行 return 语句的情况下到达非 void 函数的右花括号 (})，则使用函数调用的返回值是未定义行为。（参见未定义行为 88。）

### 15.4.1 不符合要求的代码示例

在此不符合要求的代码示例中，当传递给 strcmp() 的两个字符串不相等时，控制到达 checkpass() 函数的末尾，从而导致未定义行为。许多编译器会为 checkpass() 函数生成代码，在未定义 return 语句的执行路径上返回各种值。

```
#include <string.h>
#include <stdio.h>

int checkpass(const char *password) {
  if (strcmp(password, "pass") == 0) {
    return 1;
  }
}

void func(const char *userinput) {
  if (checkpass(userinput)) {
    printf("Success\n");
  }
}
```

编译器经常会诊断此错误。（参见 MSC00-C. 在高警告级别下干净编译。）

### 15.4.2 合规解决方案

此合规解决方案确保 checkpass() 函数始终返回一个值：

```
#include <string.h>
#include <stdio.h>

int checkpass(const char *password) {
  if (strcmp(password, "pass") == 0) {
    return 1;
  }
  return 0;
}

void func(const char *userinput) {
  if (checkpass(userinput)) {

