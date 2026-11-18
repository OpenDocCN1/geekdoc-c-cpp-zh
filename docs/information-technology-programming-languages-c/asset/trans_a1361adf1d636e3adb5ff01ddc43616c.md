

system，或对源自其他位置的错误的实现定义的 error_category 对象的引用。实现应为每个这些错误类别定义 value() 的可能值。[示例：对于基于 POSIX 的操作系统，实现应将 std::system_category() 的值定义为与 POSIX errno 值相同，并附加操作系统文档中定义的值。对于非基于 POSIX 的操作系统的实现，应定义与操作系统值相同的值。对于不源自操作系统的错误，实现可以为相关值提供枚举。— 示例结束]

### 20.5.5.15 库类型的移动后状态

- 1 C++ 标准库中定义的类型的对象可以被移动自（15.8）。移动操作可以被显式指定或隐式生成。除非另有说明，此类移动后的对象应被置于有效但未指定的状态。

## 21 语言支持库 [language.support]

### 21.1 总则 [support.general]

1 本章描述在某些 C++ 程序执行期间被隐式调用的函数签名，以及被隐式生成的对象类型。它还描述声明这些函数签名并定义任何相关类型的头文件。

2 以下小节描述贯穿整个库使用的常见类型定义、预定义类型的特性、支持 C++ 程序启动和终止的函数、对动态内存管理的支持、对动态类型识别的支持、对异常处理的支持、对初始化列表的支持以及其他运行时支持，如表 32 所总结。

表 32 — 语言支持库摘要

| 小节 | 头文件 |
| :--- | :--- |
| 21.2 常见定义 | <cstddef> |
| 21.3 实现属性 | <limits> <cfloat> |
| 21.4 整数类型 | <cstdint> |
| 21.5 启动和终止 | <cstdlib> |
| 21.6 动态内存管理 | <new> |
| 21.7 类型识别 | <typeinfo> |
| 21.8 异常处理 | <exception> |
| 21.9 初始化列表 | <initializer_list> |
| 21.10 其他运行时支持 | <csignal> <csetjmp> <cstdarg> <cstdint> |

### 21.2 常见定义 [support.types]

### 21.2.1 头文件 <cstddef> 概要 [cstddef.syn]

```
namespace std {
using ptrdiff_t = see below;
using size_t = see below;
using max_align_t = see below;
using nullptr_t = decltype(nullptr);

enum class byte : unsigned char;

// 21.2.5, byte type operations
template <class IntType>
constexpr byte& operator<<=(byte& b, IntType shift) noexcept;
template <class IntType>
constexpr byte operator<<(byte b, IntType shift) noexcept;
template <class IntType>
constexpr byte& operator>>=(byte& b, IntType shift) noexcept;
template <class IntType>
constexpr byte operator>>(byte b, IntType shift) noexcept;
constexpr byte& operator<<=(byte& b, byte r) noexcept;
constexpr byte operator<<(byte b, byte r) noexcept;
constexpr byte& operator>>=(byte& b, byte r) noexcept;
constexpr byte operator>>(byte b, byte r) noexcept;
constexpr byte& operator&=(byte& b, byte r) noexcept;
constexpr byte operator&(byte b, byte r) noexcept;
constexpr byte& operator|=(byte& b, byte r) noexcept;
constexpr byte operator|(byte b, byte r) noexcept;
constexpr byte& operator^=(byte& b, byte r) noexcept;
constexpr byte operator^(byte b, byte r) noexcept;
constexpr byte operator~(byte b) noexcept;
constexpr IntType to_integer(byte b) noexcept;
}
```

```
#define NULL see below
#define offsetof(P, D) see below
```

1 头文件 <cstdlib> 的内容和含义与 C 标准库头文件 <stdlib.h> 相同，但它不声明类型 wchar_t，它还声明类型 byte 及其相关操作（21.2.5），并且如在 21.2.3 和 21.2.4 中所述。

另请参见：ISO C 7.19

### 21.2.2 头文件 <cstdlib> 概要

```
namespace std {
using size_t = see below;
using div_t = see below;
using ldiv_t = see below;
using lldiv_t = see below;
}
```

```
#define NULL see below
#define EXIT_FAILURE see below
#define EXIT_SUCCESS see below
#define RAND_MAX see below
#define MB_CUR_MAX see below
```

```
namespace std {
// Exposition only function type aliases
extern "C" using c-atexit-handler = void(); // exposition only
extern "C++" using atexit-handler = void(); // exposition only
extern "C" using c-compare-pred = int(const void*, const void*); // exposition only
extern "C++" using compare-pred = int(const void*, const void*); // exposition only

// 21.5, start and termination
[[noreturn]] void abort() noexcept;
int atexit(c-atexit-handler* func) noexcept;
int atexit(atexit-handler* func) noexcept;
int at_quick_exit(c-atexit-handler* func) noexcept;
int at_quick_exit(atexit-handler* func) noexcept;
[[noreturn]] void exit(int status);
[[noreturn]] void _Exit(int status) noexcept;
[[noreturn]] void quick_exit(int status) noexcept;
char* getenv(const char* name);
int system(const char* string);
}
```

```
// 23.10.11, C library memory allocation
void* aligned_alloc(size_t alignment, size_t size);
void* calloc(size_t nmemb, size_t size);
void free(void* ptr);
void* malloc(size_t size);
void* realloc(void* ptr, size_t size);
```

```
double atof(const char* nptr);
int atoi(const char* nptr);
long int atol(const char* nptr);
long long int atoll(const char* nptr);
double strtod(const char* nptr, char** endptr);
float strtof(const char* nptr, char** endptr);
long double strtold(const char* nptr, char** endptr);
long int strtol(const char* nptr, char** endptr, int base);
long long int strtoll(const char* nptr, char** endptr, int base);
unsigned long int strtoul(const char* nptr, char** endptr, int base);
unsigned long long int strtoull(const char* nptr, char** endptr, int base);
```

```
// 21.5.6, multibyte / wide string and character conversion functions
int mblen(const char* s, size_t n);
int mbtowc(wchar_t* pwc, const char* s, size_t n);
int wctomb(char* s, wchar_t wchar);
size_t mbstowcs(wchar_t* pwcs, const char* s, size_t n);
size_t wcstombs(char* s, const wchar_t* pwcs, size_t n);
```

```
// 28.8, C standard library algorithms
void* bsearch(const void* key, const void* base, size_t nmemb, size_t size,
    c-compare-pred* compar);
void* bsearch(const void* key, const void* base, size_t nmemb, size_t size,
    compare-pred* compar);
void qsort(void* base, size_t nmemb, size_t size, c-compare-pred* compar);
void qsort(void* base, size_t nmemb, size_t size, compare-pred* compar);
```

```
// 29.6.9, low-quality random number generation
int rand();
void srand(unsigned int seed);
```

```
// 29.9.3, absolute values
int abs(int j);
long int abs(long int j);
long long int abs(long long int j);
float abs(float j);
double abs(double j);
long double abs(long double j);
long int labs(long int j);
long long int llabs(long long int j);
```

```
div_t div(int numer, int denom);
ldiv_t ldiv(long int numer, long int denom);    // see 20.2
lldiv_t div(long long int numer, long long int denom); // see 20.2
ldiv_t ldiv(long int numer, long int denom);
lldiv_t lldiv(long long int numer, long long int denom);
}
```

1 头文件 <cstdlib> 的内容和含义与 C 标准库头文件 <stdlib.h> 相同，但它不声明类型 wchar_t，并且除在 21.2.3、21.2.4、21.5、23.10.11、21.5.6、28.8、29.6.9 和 29.9.3 中所述者外。[注：本文档中几个函数有额外的重载，但它们与 C 标准库中的行为相同（20.2）。— 注结束]
另请参见：ISO C 7.22

### 21.2.3 空指针 [support.types.nullptr]

1 类型 nullptr_t 是 nullptr 表达式类型的同义词，并具有在 6.9.1 和 7.11 中描述的特性。[注：虽然不能取 nullptr_t 的地址，但可以取另一个是左值的 nullptr_t 对象的地址。— 注结束]
另请参见：ISO C 7.19

2 宏 NULL 是实现定义的空指针常量。186

### 21.2.4 大小、对齐和偏移 [support.types.layout]

1 宏 offsetof(type, member-designator) 与 C 标准库头文件 <stddef.h> 中相应宏的语义相同，但在本文档中接受一组受限的类型参数。将 offsetof 宏与除标准布局类（第 12 章）以外的类型一起使用是有条件支持的。187 表达式 offsetof(type, member-designator) 永远不是类型依赖的（17.6.2.2），并且当且仅当 type 是依赖类型时它才是值依赖的（17.6.2.3）。将 offsetof 宏应用于静态数据成员或函数成员的结果是未定义的。offsetof 宏调用的任何操作都不应抛出异常，或者 noexcept(offsetof(type, member-designator)) 应为 true。

2 类型 ptrdiff_t 是实现定义的有符号整数类型，可以容纳数组对象中两个下标的差，如在 8.7 中所述。

3 类型 size_t 是实现定义的无符号整数类型，足够大以容纳任何对象的字节大小（8.3.3）。

4 [注：建议实现为 ptrdiff_t 和 size_t 选择整数转换等级（7.15）不大于 signed long int 的类型，除非需要更大的大小来容纳所有可能的值。— 注结束]

5 类型 max_align_t 是一种 POD 类型，其对齐要求至少与每个标量类型的对齐要求一样大，并且其对齐要求在每个上下文中都受支持（6.11）。
另请参见：ISO C 7.19

### 21.2.5 byte 类型操作 [support.types.byteops]

```
template <class IntType>
constexpr byte operator<<(byte b, IntType shift) noexcept;
```

1 备注：除非 is_integral_v<IntType> 为 true，否则此函数不参与重载决议。

2 效果：等效于：return b = byte(static_cast<unsigned char>(b) << shift);

```
template <class IntType>
constexpr byte operator<<(byte b, IntType shift) noexcept;
```

186) 可能的定义包括 0 和 0L，但不包括 (void*)0。

187) 注意，即使对涉及的任何类型重载了一元运算符 &，offsetof 也必须按指定工作。

