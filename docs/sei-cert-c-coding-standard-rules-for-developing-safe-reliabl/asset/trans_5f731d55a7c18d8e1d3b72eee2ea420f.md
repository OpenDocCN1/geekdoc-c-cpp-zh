

| | |
|---|---|
| [Lea 2000] | 1.3.2，“活性” |
| | 3.2.2，“监视器机制” |

## 15 杂项 (MSC)

### 15.1 MSC30-C. 不要使用 rand() 函数生成伪随机数

伪随机数生成器使用数学算法生成具有良好统计特性的一组数字，但生成的数字并非真正随机。

C 标准的 rand() 函数不对所生成随机序列的质量作出任何保证。某些 rand() 实现生成的数字周期较短，且数字可能可预测。对伪随机数有强烈需求的应用程序必须使用已知足以满足其需求的生成器。

### 15.1.1 不符合规范的代码示例

以下不符合规范的代码生成一个 ID，其数字部分通过调用 rand() 函数生成。生成的 ID 可预测且随机性有限。

```c
#include <stdio.h>
#include <stdlib.h>

enum { len = 12 };

void func(void) {
/*
 * id will hold the ID, starting with the characters
 * "ID" followed by a random integer.
 */
char id[len];
int r;
int num;

/* ... */
r = rand(); /* Generate a random integer */
num = snprintf(id, len, "ID%d", r); /* Generate the ID */
/* ... */
}
```

### 15.1.2 符合规范的解决方案 (POSIX)

此符合规范的解决方案使用 POSIX random() 函数替换 rand() 函数：

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

enum { len = 12 };

void func(void) {
/*
 * id will hold the ID, starting with the characters
 * "ID" followed by a random integer.
 */
char id[len];
int r;
int num;
/* ... */
struct timespec ts;
if (timespec_get(&ts, TIME_UTC) == 0) {
/* Handle error */
}
srandom(ts.tv_nsec ^ ts.tv_sec); /* Seed the PRNG */
/* ... */
r = rand(); /* Generate a random integer */
num = snprintf(id, len, "ID%d", r); /* Generate the ID */
/* ... */
}
```

POSIX random() 函数是一个更好的伪随机数生成器。尽管在某些平台上，rand() 生成的低位几位会经历循环模式，但 random() 生成的所有位都可用。rand48 函数族为伪随机数提供了另一种替代方案。

尽管 POSIX 未规定，但 arc4random() 是支持它的系统的另一种可能性。arc4random(3) 手册页 [OpenBSD] 说明

> ... 所提供的数据质量高于 rand(3)、random(3) 和 drand48(3) 中所述的内容。

为了获得尽可能好的随机数，必须使用特定于实现的函数。当不可预测性至关重要且速度不是问题时（例如在创建强加密密钥时），应使用真实熵源，例如 /dev/random，或能够生成随机数的硬件设备。如果没有足够的事件发生来产生足够的熵，/dev/random 设备可能会长时间阻塞。

### 15.1.3 符合规范的解决方案 (Windows)

在 Windows 平台上，可以使用 CryptGenRandom() 函数生成加密级强随机数。实现的具体细节未知，包括例如 CryptGenRandom() 使用的熵源。Microsoft 开发者网络 CryptGenRandom() 参考 [MSDN] 说明，如果应用程序可以访问良好的随机源，则可以在调用 `CryptGenRandom()` 之前使用一些随机数据填充 `pbBuffer` 缓冲区。然后 CSP [加密服务提供程序] 使用这些数据进一步随机化其内部种子。在调用 `CryptGenRandom()` 之前，可以省略初始化 `pbBuffer` 缓冲区的步骤。

```c
#include <Windows.h>
#include <wincrypt.h>
#include <stdio.h>

void func(void) {
HCRYPTPROV prov;
if (CryptAcquireContext(&prov, NULL, NULL,
PROV_RSA_FULL, 0)) {
long int li = 0;
if (CryptGenRandom(prov, sizeof(li), (BYTE *)&li)) {
printf("%s Random number: %ld\n", li);
} else {
/* Handle error */
}
if (!CryptReleaseContext(prov, 0)) {
/* Handle error */
}
} else {
/* Handle error */
}
}
```

### 15.1.4 风险评估

使用 `rand()` 函数可能导致可预测的随机数。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC30-C | 中等 | 不太可能 | 低 | P6 | L2 |

### 15.1.5 相关指南

| 指南 | 参考 |
|---|---|
| SEI CERT C++ 编码标准 | MSC50-CPP. 不要使用 std::rand() 生成伪随机数 |
| CERT Oracle Java 安全编码标准 | MSC02-J. 生成强随机数 |
| MITRE CWE | CWE-327. 使用已损坏或有风险的加密算法 CWE-330. 使用随机性不足的值 CWE-331. 熵不足 |

### CWE-338. 使用加密级弱伪随机数生成器 (PRNG)

### 15.1.6 参考文献

| [MSDN] | “CryptGenRandom 函数” |
| --- | --- |
| [OpenBSD] | arc4random() |

### 15.2 MSC32-C. 正确为伪随机数生成器设置种子

伪随机数生成器 (PRNG) 是一种确定性算法，能够生成近似随机数特性的数字序列。每个序列完全由 PRNG 的初始状态和更改状态的算法决定。大多数 PRNG 都可以设置初始状态，也称为 *种子状态*。设置初始状态称为为 PRNG *设置种子*。

在相同的初始状态下调用 PRNG（无论是未显式设置种子，还是使用相同的值设置种子），都会导致程序不同运行中生成相同的随机数序列。考虑一个使用某个初始种子值设置种子并连续调用以生成随机数序列 s 的 PRNG 函数。如果随后使用相同的初始种子值为 PRNG 设置种子，则它将生成相同的序列 s。

因此，在未正确设置种子的 PRNG 首次运行后，攻击者可以预测未来运行中将生成的随机数序列。未正确为 PRNG 设置种子或未设置种子可能导致 *漏洞*，尤其是在安全协议中。

解决方案是确保 PRNG 始终正确设置种子。正确设置种子的 PRNG 每次运行时都会生成不同的随机数序列。

并非所有随机数生成器都可以设置种子。依赖硬件生成完全不可预测结果的真随机数生成器不需要且无法设置种子。某些高质量的 PRNG，例如某些 UNIX 系统上的 /dev/random 设备，也无法设置种子。此规则仅适用于可以设置种子的算法伪随机数生成器。

### 15.2.1 不符合规范的代码示例 (POSIX)

此不符合规范的代码示例使用 random() 函数生成 10 个伪随机数的序列。当 random() 未设置种子时，它的行为类似于 rand()，即每次运行使用它的程序时都会生成相同的随机数序列。

```c
#include <stdio.h>
#include <stdlib.h>

void func(void) {
    for (unsigned int i = 0; i < 10; ++i) {
        /* Always generates the same sequence */
        printf("%d, ", random());
    }
}
```

输出如下：

```
1st run:  1804289383,  846930886,  1681692777,  1714636915,
          1957747793,  424238335,  719885386,  1649760492,
          596516649,  1189641421,
2nd run:  1804289383,  846930886,  1681692777,  1714636915,
          1957747793,  424238335,  719885386,  1649760492,
          596516649,  1189641421,
...
nth run:  1804289383,  846930886,  1681692777,  1714636915,
          1957747793,  424238335,  719885386,  1649760492,
          596516649,  1189641421,
```

### 15.2.2 符合规范的解决方案 (POSIX)

在调用 `random()` 之前调用 `srand()` 为 `random()` 生成的随机序列设置种子。此符合规范的解决方案每次调用函数时都会生成不同的随机数序列，具体取决于系统时钟的分辨率：

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

void func(void) {
  struct timespec ts;
  if (timespec_get(&ts, TIME_UTC) == 0) {
    /* Handle error */
  } else {
    srand(ts.tv_nsec ^ ts.tv_sec);
    for (unsigned int i = 0; i < 10; ++i) {
      /* Generates different sequences at different runs */
      printf("%d, ", random());
    }
  }
}
```

