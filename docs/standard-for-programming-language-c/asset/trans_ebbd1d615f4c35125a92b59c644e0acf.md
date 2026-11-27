

## 附录 D（规范性）

### 兼容性特性

[depr]

1 本条款描述了与现有实现兼容而指定的 C++ 标准特性。

2 这些是已弃用特性，其中已弃用（deprecated）定义为：对本国际标准当前版本具有规范性，但已被识别为未来修订版中移除的候选项。实现可以将本节中描述的库名称和实体声明为废弃属性（7.6.4）。

### D.1 静态 constexpr 数据成员的重复声明 [depr.static_constexpr]

1 为与先前的 C++ 国际标准兼容，constexpr 静态数据成员可以在类外无初始化器地冗余重复声明。此用法已弃用。[示例：

```
struct A {
  static constexpr int n = 5; // definition (declaration in C++ 2014)
};
constexpr int A::n; // redundant declaration (definition in C++ 2014)
— 示例结束]
```

### D.2 拷贝函数的隐式声明 [depr.impldec]

1 如果类具有用户声明的拷贝赋值运算符或用户声明的析构函数，则将拷贝构造函数隐式定义为默认的已弃用。如果类具有用户声明的拷贝构造函数或用户声明的析构函数，则将拷贝赋值运算符隐式定义为默认的已弃用（12.4, 12.8）。在本国际标准的未来修订版中，这些隐式定义可能变为删除的（8.4）。

### D.3 已弃用的异常说明 [depr.except.spec]

1 noexcept 说明符 throw() 已弃用。

### D.4 C 标准库头文件 [depr.c.headers]

1 为与 C 标准库兼容，C++ 标准库提供表 142 所示的 C 头文件。

表 142 — C 头文件

| <assert.h> | <inttypes.h> | <signal.h> | <stdbool.h> | <wchar.h> |
| --- | --- | --- | --- | --- |
| <complex.h> | <iso646.h> | <stdalign.h> | <stdint.h> | <wctype.h> |
| <ctype.h> | <limits.h> | <stdarg.h> | <string.h> | |
| <errno.h> | <locale.h> | <stdbool.h> | <ctgmath.h> | |
| <fenv.h> | <math.h> | <stddef.h> | <time.h> | |
| <float.h> | <setjmp.h> | <stdint.h> | <uchar.h> | |

2 使用任何 C++ 头文件 <ccomplex>、<cstdalign>、<cstdbool> 或 <ctgmath> 均已弃用。

3 头文件 <complex.h> 的行为就好像它只是包含头文件 <ccomplex>。

4 每个其他 C 头文件，每个都具有 name.h 形式的名称，其行为就好像每个由相应的 cname 头文件放置在标准库命名空间中的名称都被放置在全局命名空间作用域内，但 26.9.5 中描述的函数除外。未指定这些名称是否首先在命名空间 std 的命名空间作用域（3.3.6）中声明或定义，然后通过显式使用声明（7.3.3）注入到全局命名空间作用域中。

5 [示例：头文件 <cstdlib> 确保在命名空间 std 中提供其声明和定义。它也可能在全局命名空间中提供这些名称。头文件 <stdlib.h> 确保在全局命名空间中提供相同的声明和定义，很大程度上与 C 标准相同。它也可能在命名空间 std 中提供这些名称。— 示例结束]

### D.5 char* 流 [depr.str.strstreams]

1 头文件 <strstream> 定义三种类型，将流缓冲区与字符数组对象关联，并协助读写此类对象。

#### D.5.1 类 strstreambuf [depr.strstreambuf]

```
namespace std {
class strstreambuf : public basic_streambuf<char> {
public:
explicit strstreambuf(streamsize alsize_arg = 0);
strstreambuf(void* (*palloc_arg)(size_t), void (*pfree_arg)(void*));
strstreambuf(char* gnext_arg, streamsize n, char* pbeg_arg = 0);
strstreambuf(const char* gnext_arg, streamsize n);

strstreambuf(signed char* gnext_arg, streamsize n,
signed char* pbeg_arg = 0);
strstreambuf(const signed char* gnext_arg, streamsize n);
strstreambuf(unsigned char* gnext_arg, streamsize n,
unsigned char* pbeg_arg = 0);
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
using strstate = T1; // exposition only
static const strstate allocated; // exposition only
static const strstate constant; // exposition only
static const strstate dynamic; // exposition only
static const strstate frozen; // exposition only
strstate strmode; // exposition only
streamsize alsize; // exposition only
void* (*palloc)(size_t); // exposition only
void (*pfree)(void*); // exposition only
};
}
```

类 strstreambuf 将输入序列，以及可能的输出序列，与某种字符数组类型的对象关联，该对象的元素存储任意值。数组对象具有多个属性。

[注释：为便于说明，这些属性表示为掩码类型（此处表示为 T1）的元素，称为 strstate。这些元素为：

- (2.1) — allocated，在已分配动态数组对象时设置，因此应由 strstreambuf 对象的析构函数释放；
- (2.2) — constant，在数组对象具有 const 元素时设置，因此输出序列不可写入；
- (2.3) — dynamic，在数组对象根据需要分配（或重新分配）以容纳可变长度字符序列时设置；
- (2.4) — frozen，在程序请求不更改、重新分配或释放数组对象时设置。

[注释结束]

[注释：为便于说明，此处呈现的维护数据为：

- (3.1) — strstate strmode，与 strstreambuf 对象关联的数组对象的属性；
- (3.2) — int alsize，动态数组对象的建议最小大小；
- (3.3) — void* (*palloc)(size_t)，指向用于分配动态数组对象的函数；
- (3.4) — void (*pfree)(void*)，指向用于释放动态数组对象的函数。

[注释结束]

类 strstreambuf 的每个对象都有一个由指针 seeklow 和 seekhigh 界定的可寻址区域。如果 gnext 是空指针，则可寻址区域未定义。否则，seeklow 等于 gbeg，而 seekhigh 等于 pend（如果 pend 不是空指针），或者等于 gend。

#### D.5.1.1 strstreambuf 构造函数

```
explicit strstreambuf(streamsize alsize_arg = 0);
```

作用：构造类 strstreambuf 的一个对象，使用 streambuf() 初始化基类。本函数的后条件在表 143 中指示。

表 143 — strstreambuf(streamsize) 作用

| 元素 | 值 |
|---|---|
| strmode | dynamic |
| alsize | alsize_arg |
| palloc | 空指针 |
| pfree | 空指针 |

```
strstreambuf(void* (*palloc_arg)(size_t), void (*pfree_arg)(void*));
```

作用：构造类 strstreambuf 的一个对象，使用 streambuf() 初始化基类。本函数的后条件在表 144 中指示。

表 144 — strstreambuf(void* (*)(size_t), void (*)(void*)) 作用

| 元素 | 值 |
|---|---|
| strmode | dynamic |
| alsize | 未指定的值 |
| palloc | palloc_arg |
| pfree | pfree_arg |

```
strstreambuf(char* gnext_arg, streamsize n, char* pbeg_arg = 0);
strstreambuf(signed char* gnext_arg, streamsize n,
signed char* pbeg_arg = 0);
strstreambuf(unsigned char* gnext_arg, streamsize n,
unsigned char* pbeg_arg = 0);
```

作用：构造类 strstreambuf 的一个对象，使用 streambuf() 初始化基类。本函数的后条件在表 145 中指示。

表 145 — strstreambuf(charT*, streamsize, charT*) 作用

| 元素 | 值 |
|---|---|
| strmode | 0 |
| alsize | 未指定的值 |
| palloc | 空指针 |
| pfree | 空指针 |

gnext_arg 应指向一个数组对象的首元素，该数组对象的元素个数 N 确定如下：

- 如果 n > 0，N 为 n。
- 如果 n == 0，N 为 std::strlen(gnext_arg)。
- 如果 n < 0，N 为 INT_MAX。331)

如果 pbeg_arg 是空指针，则函数执行：

```
setg(gnext_arg, gnext_arg, gnext_arg + N);
```

否则，函数执行：

```
setg(gnext_arg, gnext_arg, pbeg_arg);
setp(pbeg_arg, pbeg_arg + N);
```

```
strstreambuf(const char* gnext_arg, streamsize n);
strstreambuf(const signed char* gnext_arg, streamsize n);
strstreambuf(const unsigned char* gnext_arg, streamsize n);
```

作用：与 strstreambuf((char*)gnext_arg,n) 的行为相同，但构造函数还在 strmode 中设置 constant。

```
virtual ~strstreambuf();
```

作用：销毁类 strstreambuf 的一个对象。仅当 (strmode & allocated) != 0 且 (strmode & frozen) == 0 时，该函数才释放动态分配的数组对象。（D.5.1.3 描述了如何

331) 函数签名 strlen(const char*) 在 <cstring>（21.5.3）中声明。宏 INT_MAX 在 <climits>（18.3.5）中定义。

