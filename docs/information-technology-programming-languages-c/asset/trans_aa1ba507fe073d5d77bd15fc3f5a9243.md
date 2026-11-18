

## 附录 D（规范性）兼容性特性 [depr]

1 本章描述了 C++ 标准中为与现有实现兼容而指定的特性。

2 这些是废弃特性，其中 *废弃* 定义为：对本国际标准当前版本具有规范性，但已被识别为未来修订版中移除的候选项。实现可以使用废弃属性（10.6.4）声明本节中描述的库名称和实体。

### D.1 重新声明 static constexpr 数据成员 [depr.static_constexpr]

1 为与早期 C++ 国际标准兼容，constexpr 静态数据成员可以在类外无初始化器地冗余重新声明。此用法已废弃。[示例：

```
struct A {
static constexpr int n = 5; // definition (declaration in C++ 2014)
};
constexpr int A::n; // redundant declaration (definition in C++ 2014)
— 示例结束]
```

### D.2 隐式声明复制函数 [depr.impldec]

1 如果类具有用户声明的复制赋值运算符或用户声明的析构函数，则将复制构造函数隐式定义为默认已废弃。如果类具有用户声明的复制构造函数或用户声明的析构函数，则将复制赋值运算符隐式定义为默认已废弃（15.4, 15.8）。在本国际标准的未来修订版中，这些隐式定义可能变为删除（11.4）。

### D.3 已废弃的异常规范 [depr.except.spec]

1 noexcept 说明符 throw() 已废弃。

### D.4 C++ 标准库头文件 [depr.cpp.headers]

1 为与早期 C++ 国际标准兼容，C++ 标准库提供头文件 <ccomplex>（D.4.1）、<cstdalign>（D.4.2）、<cstdbool>（D.4.3）和 <ctgmath>（D.4.4）。使用这些头文件已废弃。

### D.4.1 头文件 <ccomplex> 概要 [depr.ccomplex.syn]

```
#include <complex>
```

1 头文件 <ccomplex> 的行为就好像它只是包含头文件 <complex>（29.5.1）。

### D.4.2 头文件 <cstdalign> 概要 [depr.cstdalign.syn]

```
#define __alignas_is_defined 1
```

1 头文件 <cstdalign> 的内容与 C 标准库头文件 <stdalign.h> 相同，有以下更改：头文件 <cstdalign> 和头文件 <stdalign.h> 不得定义名为 alignas 的宏。

另请参见：ISO C 7.15

### D.4.3 头文件 <cstdbool> 概要 [depr.cstdbool.syn]

```
#define __bool_true_false_are_defined 1
```

头文件 <cstdbool> 的内容与 C 标准库头文件 <stdbool.h> 相同，有以下更改：头文件 <cstdbool> 和头文件 <stdbool.h> 不得定义名为 bool、true 或 false 的宏。

另请参见：ISO C 7.18

### D.4.4 头文件 <ctgmath> 概要 [depr.ctgmath.syn]

```
#include <complex>
#include <cmath>
```

- 1. 头文件 <ctgmath> 只是包含头文件 <complex>（29.5.1）和 <cmath>（29.9.1）。
- 2. [注：C 中由类型泛型宏提供的重载已由 <complex> 和 <cmath> 通过“足够”的额外重载提供。——注结束]

### D.5 C 标准库头文件 [depr.c.headers]

为与 C 标准库兼容，C++ 标准库提供表 141 所示的 C 头文件。

| 元素 | 值 |
| --- | --- |
| <assert.h> | <inttypes.h> | <signal.h> | <stdio.h> | <wchar.h> |
| <complex.h> | <iso646.h> | <stdalign.h> | <stdbool.h> | <wctype.h> |
| <ctype.h> | <limits.h> | <stdarg.h> | <string.h> | |
| <errno.h> | <locale.h> | <stdbool.h> | <tgmath.h> | |
| <fenv.h> | <math.h> | <stddef.h> | <time.h> | |
| <float.h> | <setjmp.h> | <stdint.h> | <uchar.h> | |

- 2. 头文件 <complex.h> 的行为就好像它只是包含头文件 <ccomplex>。头文件 <tgmath.h> 的行为就好像它只是包含头文件 <ctgmath>。
- 3. 其他每个 C 头文件，其名称形式为 name.h，其行为就好像由相应的 cname 头文件放入标准库命名空间中的每个名称都被放置在全局命名空间作用域内，但 29.9.5 中描述的函数、`std::byte`（21.2.1）的声明以及 21.2.5 中描述的函数和函数模板除外。未指定这些名称是否首先在命名空间 std 的命名空间作用域（6.3.6）中声明或定义，然后通过显式 using-声明（10.3.3）注入到全局命名空间作用域中。
- 4. [示例：头文件 <cstdint> 确保在命名空间 std 中提供其声明和定义。它也可能在全局命名空间中提供这些名称。头文件 <stdint.h> 确保在全局命名空间中提供相同的声明和定义，例如在 C 标准中。它也可能在命名空间 std 中提供这些名称。——示例结束]

### D.6 char* 流 [depr.str.strstreams]

头文件 <strstream> 定义了三种类型，这些类型将流缓冲区与字符数组对象关联，并协助读写此类对象。

### D.6.1 类 strstreambuf [depr.strstreambuf]

```
namespace std {
class strstreambuf : public basic_streambuf<char> {
public:
    explicit strstreambuf(streamsize alsize_arg = 0);
    strstreambuf(void* (*palloc_arg)(size_t), void (*pfree_arg)(void*));
    strstreambuf(char* gnext_arg, streamsize n, char* pbeg_arg = nullptr);
    strstreambuf(const char* gnext_arg, streamsize n);

    strstreambuf(signed char* gnext_arg, streamsize n,
                 signed char* pbeg_arg = nullptr);
    strstreambuf(const signed char* gnext_arg, streamsize n);
    strstreambuf(unsigned char* gnext_arg, streamsize n,
                 unsigned char* pbeg_arg = nullptr);
    strstreambuf(const unsigned char* gnext_arg, streamsize n);

    virtual ~strstreambuf();

    void freeze(bool freezefl = true);
    char* str();

    int pcount();

protected:
    int_type overflow(int_type c = EOF) override;
    int_type pbackfail(int_type c = EOF) override;
    int_type underflow() override;
    pos_type seekoff(off_type off, ios_base::seekdir way,
                     ios_base::openmode which
                     = ios_base::in | ios_base::out) override;
    pos_type seekpos(pos_type sp,
                     ios_base::openmode which
                     = ios_base::in | ios_base::out) override;
    streambuf* setbuf(char* s, streamsize n) override;

private:
    using strstate = T1;          // exposition only
    static const strstate allocated;  // exposition only
    static const strstate constant;   // exposition only
    static const strstate dynamic;    // exposition only
    static const strstate frozen;     // exposition only
    strstreambuf strmode;             // exposition only
    streamsize alsize;                // exposition only
    void* (*palloc)(size_t);          // exposition only
    void (*pfree)(void*);             // exposition only
};
```

1 类 strstreambuf 将输入序列，以及可能的输出序列，与某种字符数组类型的对象关联，其元素存储任意值。该数组对象具有多个属性。

2 [注：为便于说明，这些被表示为名为 strstate 的位掩码类型（此处指示为 T1）的元素。这些元素是：

- (2.1) — allocated，在动态数组对象已被分配时设置，因此应由 strstreambuf 对象的析构函数释放；
- (2.2) — constant，在数组对象具有 const 元素时设置，因此输出序列不能写入；
- (2.3) — dynamic，在数组对象根据需要分配（或重新分配）以容纳可变长度字符序列时设置；
- (2.4) — frozen，在程序请求不更改、重新分配或释放数组对象时设置。
——注结束]

3 [注：为便于说明，维护的数据在此呈现为：

- (3.1) — strmode，与 strstreambuf 对象关联的数组对象的属性；
- (3.2) — int alsize，动态数组对象的建议最小大小；
- (3.3) — void* (*palloc)(size_t)，指向用于分配动态数组对象的函数的指针；
- (3.4) — void (*pfree)(void*)，指向用于释放动态数组对象的函数的指针。
——注结束]

4 类 strstreambuf 的每个对象都有一个可寻址区域，由指针 seeklow 和 seekhigh 界定。如果 gnext 是空指针，则可寻址区域未定义。否则，seeklow 等于 gbeg，而 seekhigh 要么是 pend（如果 pend 不是空指针），要么是 gend。

### D.6.1.1 strstreambuf 构造函数

```
explicit strstreambuf(streamsize alsize_arg = 0);
```

1 效果：构造类 strstreambuf 的对象，使用 streambuf() 初始化基类。此函数的后条件在表 142 中指示。

| 元素 | 值 |
| --- | --- |
| strmode | dynamic |
| alsize | alsize_arg |
| palloc | 空指针 |
| pfree | 空指针 |

```
strstreambuf(void* (*palloc_arg)(size_t), void (*pfree_arg)(void*));
```

2 效果：构造类 strstreambuf 的对象，使用 streambuf() 初始化基类。此函数的后条件在表 143 中指示。

| 元素 | 值 |
| --- | --- |
| strmode | dynamic |
| alsize | 未指定的值 |
| palloc | palloc_arg |
| pfree | pfree_arg |

```
strstreambuf(char* gnext_arg, streamsize n, char* pbeg_arg = nullptr);
strstreambuf(signed char* gnext_arg, streamsize n,
signed char* pbeg_arg = nullptr);
strstreambuf(unsigned char* gnext_arg, streamsize n,
unsigned char* pbeg_arg = nullptr);
```

3 效果：构造类 strstreambuf 的对象，使用 streambuf() 初始化基类。此函数的后条件在表 144 中指示。

