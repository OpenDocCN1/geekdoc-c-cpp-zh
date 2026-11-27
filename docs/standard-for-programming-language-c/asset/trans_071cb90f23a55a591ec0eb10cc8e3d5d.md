
ostrstream(char* s, int n, ios_base::openmode mode = ios_base::out);

- 效果：构造 ostrstream 类的对象，使用 ostrstream(&sb) 初始化基类，并使用以下两个构造函数之一初始化 sb：
- (2.1) 如果 (mode & app) == 0，则 s 应指定包含 n 个元素的数组的第一个元素。构造函数是 strstreambuf(s, n, s)。
- (2.2) 如果 (mode & app) != 0，则 s 应指定包含 n 个元素的数组的第一个元素，该数组包含一个 NTBS，其第一个元素由 s 指定。构造函数是 strstreambuf(s, n, s + std::strlen(s))。333

## D.5.3.2 成员函数 [depr.ostrstream.members]

```
strstreambuf* rdbuf() const;
1 Returns: (strstreambuf*)&sb.
void freeze(bool freezefl = true);
2 Effects: Calls rdbuf()->freeze(freezefl).
char* str();
3 Returns: rdbuf()->str().
int pcount() const;
4 Returns: rdbuf()->pcount().
```

## D.5.4 类 strstream [depr.strstream]

```
namespace std {
class strstream
: public basic_istream<char> {
public:
// Types
using char_type = char;
using int_type = char_traits<char>::int_type;
using pos_type = char_traits<char>::pos_type;
using off_type = char_traits<char>::off_type;
// constructors/destructor
strstream();
strstream(char* s, int n,
ios_base::openmode mode = ios_base::in|ios_base::out);
virtual ~strstream();
// Members:
strstreambuf* rdbuf() const;
void freeze(bool freezefl = true);
int pcount() const;
char* str();
private:
strstreambuf sb; // exposition only
};
```

333) 函数签名 strlen(const char*) 在 <cstring> (21.5.3) 中声明。

类 strstream 支持从 strstreambuf 类的对象进行读取和写入。它提供一个 strstreambuf 对象来控制关联的数组对象。出于说明目的，此处维护的数据表示为：

- sb，strstreambuf 对象。

## D.5.4.1 strstream 构造函数

```
strstream();
```

- 效果：构造 strstream 类的对象，使用 iostream(&sb) 初始化基类。

```
strstream(char* s, int n,
ios_base::openmode mode = ios_base::in|ios_base::out);
```

- 效果：构造 strstream 类的对象，使用 iostream(&sb) 初始化基类，并使用以下两个构造函数之一初始化 sb：
- 如果 (mode & app) == 0，则 s 应指定包含 n 个元素的数组的第一个元素。构造函数是 strstreambuf(s,n,s)。
- 如果 (mode & app) != 0，则 s 应指定包含 n 个元素的数组的第一个元素，该数组包含一个 NTBS，其第一个元素由 s 指定。构造函数是 strstreambuf(s,n,s + strlen(s))。

## D.5.4.2 strstream 析构函数

```
virtual ~strstream();
```

- 效果：销毁 strstream 类的对象。

## D.5.4.3 strstream 操作

```
strstreambuf* rdbuf() const;
```

- 返回：&sb。

```
void freeze(bool freezefl = true);
```

- 效果：调用 rdbuf()->freeze(freezefl)。

```
char* str();
```

- 返回：rdbuf()->str()。

```
int pcount() const;
```

- 返回：rdbuf()->pcount()。

## D.6 uncaught_exception

头文件 <exception> 有以下补充：

```
namespace std {
bool uncaught_exception() noexcept;
}
```

```
bool uncaught_exception() noexcept;
```

- 返回：uncaught_exceptions() > 0。

## D.7 旧可适配函数绑定 [depr.func.adaptor.binding]

### D.7.1 弱结果类型 [depr.weak.result_type]

调用包装器 (20.14.2) 可能具有一个*弱结果类型*。如果有，其成员类型 `result_type` 的类型基于包装器目标对象的类型 `T`：

- (1.1) 如果 `T` 是指向函数类型的指针，`result_type` 应为 `T` 的返回类型的同义词；
- (1.2) 如果 `T` 是指向成员函数的指针，`result_type` 应为 `T` 的返回类型的同义词；
- (1.3) 如果 `T` 是类类型且限定 ID `T::result_type` 有效并表示一种类型 (14.8.2)，则 `result_type` 应为 `T::result_type` 的同义词；
- (1.4) 否则不得定义 `result_type`。

### D.7.2 支持函数绑定器的 typedef [depr.func.adaptor.typedefs]

为使旧函数适配器能够操作接受一个或两个参数的函数对象，本国际标准中的许多函数对象相应地为接受一个参数的函数对象提供 `typedef` 名称 `argument_type` 和 `result_type`，并为接受两个参数的函数对象提供 `first_argument_type`、`second_argument_type` 和 `result_type`。

除第 20.14 条规定的名称外，还定义了以下成员名称：

```
namespace std {
template<class T> struct owner_less<shared_ptr<T>> {
using result_type = bool;
using first_argument_type = shared_ptr<T>;
using second_argument_type = shared_ptr<T>;
};

template<class T> struct owner_less<weak_ptr<T>> {
using result_type = bool;
using first_argument_type = weak_ptr<T>;
using second_argument_type = weak_ptr<T>;
};

template <class T> class reference_wrapper {
public :
using result_type = see below; // not always defined
using argument_type = see below; // not always defined
using first_argument_type = see below; // not always defined
using second_argument_type = see below; // not always defined
};

template <class T> struct plus {
using first_argument_type = T;
using second_argument_type = T;
using result_type = T;
};

template <class T> struct minus {
using first_argument_type = T;
using second_argument_type = T;
using result_type = T;
};

template <class T> struct multiplies {
using first_argument_type = T;
using second_argument_type = T;
using result_type = T;
};

template <class T> struct divides {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = T;
};

template <class T> struct modulus {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = T;
};

template <class T> struct negate {
    using argument_type = T;
    using result_type = T;
};

template <class T> struct equal_to {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};

template <class T> struct not_equal_to {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};

template <class T> struct greater {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};

template <class T> struct less {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};

template <class T> struct greater_equal {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};

template <class T> struct less_equal {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};

template <class T> struct logical_and {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};

template <class T> struct logical_or {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = bool;
};

template <class T> struct logical_not {
    using argument_type = T;
    using result_type = bool;
};

template <class T> struct bit_and {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = T;
};

template <class T> struct bit_or {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = T;
};

template <class T> struct bit_xor {
    using first_argument_type = T;
    using second_argument_type = T;
    using result_type = T;
};

template <class T> struct bit_not {
    using argument_type = T;
    using result_type = T;
};

template<class R, class T1>
class function<R(T1)> {
public:
    using argument_type = T1;
};

template<class R, class T1, class T2>
class function<R(T1, T2)> {
public:
    using first_argument_type = T1;
    using second_argument_type = T2;
};
```

