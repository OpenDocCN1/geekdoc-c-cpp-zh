

## 26 数值库 [numerics]

### 26.1 总则 [numerics.general]

1 本章描述了C++程序可用于执行半数值运算的组件。

2 以下小节描述了用于复数类型、随机数生成、数值（一次n个）数组、广义数值算法以及从ISO C库中包含的设施的组件，如表114所总结。

表114 — 数值库摘要

| 小节 | 头文件 |
| :--- | :--- |
| 26.2 要求 | |
| 26.3 浮点环境 | <cfenv> |
| 26.4 复数 | <complex> |
| 26.5 随机数生成 | <random> |
| 26.6 数值数组 | <valarray> |
| 26.7 广义数值运算 | <numeric> |
| 26.8 C库 | <cmath><br><ctgmath><br><tgmath.h><br><cstdlib> |

### 26.2 数值类型要求 [numeric.requirements]

1 complex和valarray组件由其包含和操作的信息类型参数化。C++程序只能使用满足以下要求的类型T来实例化这些组件：272)

- T不是抽象类（它没有纯虚成员函数）；
- T不是引用类型；
- T不是cv限定的；
- 如果T是类，它具有公共默认构造函数；
- 如果T是类，它具有签名为T::T(const T&)的公共拷贝构造函数；
- 如果T是类，它具有公共析构函数；
- 如果T是类，它具有公共赋值运算符，其签名为T& T::operator=(const T&)或T& T::operator=(T)
- 如果T是类，其赋值运算符、拷贝和默认构造函数以及析构函数应在以下意义上相互对应：使用默认构造函数初始化原始存储，然后进行赋值，在语义上等同于使用拷贝构造函数初始化原始存储。销毁对象，然后使用拷贝构造函数初始化其原始存储，在语义上等同于对原对象进行赋值。

272) 换句话说，值类型。这些包括算术类型、指针、库类complex以及用于值类型的valarray实例化。

> [注意：本规则指出，初始化与赋值的语义不应存在任何细微差别。这为实现提供了相当大的灵活性，用于数组的初始化。— 结束注意]

> [示例：实现可以通过使用new运算符分配存储（这意味着为每个元素调用默认构造函数）来初始化valarray，然后为每个元素赋予其值。或者，实现可以分配原始存储并使用拷贝构造函数初始化每个元素。— 结束示例]

如果对于某个类，初始化与赋值的区别很重要，或者它不满足上述任何其他条件，程序员应为该类使用vector（23.3.6）而不是valarray；— 结束注意

- 如果T是类，它不重载一元运算符&。

2 如果对T的任何操作抛出异常，则效果未定义。

3 此外，valarray<T>的许多成员和相关函数可以成功实例化并表现出明确定义的行为，当且仅当T满足为每个此类成员或相关函数指定的附加要求。

4 [示例：实例化valarray<complex>是有效的，但operator>()不会为valarray<complex>操作数成功实例化，因为complex没有任何排序运算符。— 结束示例]

### 26.3 浮点环境

#### 26.3.1 头文件<cfenv>概要

```
namespace std {
 // types
 typedef object type fenv_t;
 typedef integer type fexcept_t;

 // functions
 int feclearexcept(int except);
 int fegetexceptflag(fexcept_t *pflag, int except);
 int feraiseexcept(int except);
 int fesetexceptflag(const fexcept_t *pflag, int except);
 int fetestexcept(int except);

 int fegetround(void);
 int fesetround(int mode);

 int fegetenv(fenv_t *penv);
 int feholdexcept(fenv_t *penv);
 int fesetenv(const fenv_t *penv);
 int feupdateenv(const fenv_t *penv);
}
```

1 该头文件还定义了宏：

- FE_ALL_EXCEPT
- FE_DIVBYZERO
- FE_INEXACT
- FE_INVALID
- FE_OVERFLOW
- FE_UNDERFLOW
- FE_DOWNWARD
- FE_TONEAREST
- FE_TOWARDZERO
- FE_UPWARD
- FE_DFL_ENV

该头文件定义的所有函数、类型和宏与C标准第7.6节相同。

浮点环境具有线程存储持续时间（3.7.2）。线程的浮点环境的初始状态是构造相应std::thread对象（30.3.1）的线程在构造对象时的浮点环境状态。[注意：也就是说，子线程在创建时获得父线程的浮点状态。— 结束注意]

应为每个线程维护一个单独的浮点环境。每个函数访问其调用线程对应的环境。

### 26.4 复数 [complex.numbers]

头文件<complex>定义了一个类模板，以及许多用于表示和操作复数的函数。

对于float、double或long double以外的任何类型实例化模板complex的效果未指定。特化complex<float>、complex<double>和complex<long double>是字面类型（3.9）。

如果函数的结果在数学上未定义或不在其类型的可表示值范围内，则行为未定义。

如果z是类型cv std::complex<T>的左值表达式，则：
— 表达式reinterpret_cast<cv T(&)>(z)应格式正确，
— reinterpret_cast<cv T(&)>(z)[0]应指定z的实部，且
— reinterpret_cast<cv T(&)>(z)[1]应指定z的虚部。
此外，如果a是类型cv std::complex<T>*的表达式，且表达式a[i]对于整数表达式i是明确定义的，则：
— reinterpret_cast<cv T*>(a)[2*i]应指定a[i]的实部，且
— reinterpret_cast<cv T*>(a)[2*i + 1]应指定a[i]的虚部。

#### 26.4.1 头文件<complex>概要 [complex.syn]

```
namespace std {
template<class T> class complex;
template<> class complex<float>;
template<> class complex<double>;
template<> class complex<long double>;

// 26.4.6, operators:
template<class T>
complex<T> operator+(const complex<T>&, const complex<T>&);
template<class T> complex<T> operator+(const complex<T>&, const T&);
template<class T> complex<T> operator+(const T&, const complex<T>&);

template<class T> complex<T> operator-(
    const complex<T>&, const complex<T>&);
template<class T> complex<T> operator-(const complex<T>&, const T&);
template<class T> complex<T> operator-(const T&, const complex<T>&);

template<class T> complex<T> operator*(
    const complex<T>&, const complex<T>&);
template<class T> complex<T> operator*(const complex<T>&, const T&);
template<class T> complex<T> operator*(const T&, const complex<T>&);

template<class T> complex<T> operator/(
    const complex<T>&, const complex<T>&);
template<class T> complex<T> operator/(const complex<T>&, const T&);
template<class T> complex<T> operator/(const T&, const complex<T>&);

template<class T> complex<T> operator+(const complex<T>&);
template<class T> complex<T> operator-(const complex<T>&);

template<class T> bool operator==(const complex<T>&, const complex<T>&);
template<class T> bool operator!=(const complex<T>&, const complex<T>&);
template<class T> bool operator==(const complex<T>&, const T&);
template<class T> bool operator==(const T&, const complex<T>&);
template<class T> bool operator!=(const complex<T>&, const T&);
template<class T> bool operator!=(const T&, const complex<T>&);

template<class T, class charT, class traits>
    basic_istream<charT, traits>&
    operator>>(basic_istream<charT, traits>&, complex<T>&);

template<class T, class charT, class traits>
    basic_ostream<charT, traits>&
    operator<<(basic_ostream<charT, traits>&, const complex<T>&);

// 26.4.7, values:
template<class T> T real(const complex<T>&);
template<class T> T imag(const complex<T>&);

template<class T> T abs(const complex<T>&);
template<class T> T arg(const complex<T>&);
template<class T> T norm(const complex<T>&);

template<class T> complex<T> conj(const complex<T>&);
template<class T> complex<T> proj(const complex<T>&);
template<class T> complex<T> polar(const T&, const T& = 0);

// 26.4.8, transcendentals:
template<class T> complex<T> acos(const complex<T>&);
template<class T> complex<T> asin(const complex<T>&);
template<class T> complex<T> atan(const complex<T>&);
```

