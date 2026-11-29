

原因在于，对于初始化列表，你需要一个内部临时对象，因此返回引用会返回一个悬空引用。

这两个函数还提供了比较准则作为额外参数：

```
namespace std {
  template <typename T, typename Compare>
  const T& min (const T& a, const T& b, Compare cmp);
  template <typename T, typename Compare>
  T min (initializer_list<T> initlist, Compare cmp);

} ...
```

比较参数可能是一个函数或函数对象（参见第 6.10 节，第 223 页），它比较两个参数并返回第一个是否在某种特定顺序下小于第二个。

以下示例展示了如何通过传递特殊比较函数作为参数来使用最大值函数：

```
// util/minmax1.cpp

#include <algorithm>

// function that compares two pointers by comparing the values to which they point
bool int_ptr_less (int* a, int* b)
{
  return *a < *b;
}

int main()
{
  int x = 17;
  int y = 42;
  int z = 33;

  int* px = &x;
  int* py = &y;
  int* pz = &z;

  // call max() with special comparison function
  int* pmax = std::max (px, py, int_ptr_less);

  // call minmax() for initializer list with special comparison function
  std::pair<int*,int*> extremes = std::minmax ({px, py, pz},
                                               int_ptr_less);

} ...
```

或者，你可以使用新的语言特性，例如 lambda，来指定比较准则，并使用 auto 来避免显式声明返回值：

```
auto extremes = std::minmax({px, py, pz}, [](int* a, int* b) {
    return *a < *b;
});
```

请注意，min() 和 max() 的定义要求两种类型匹配。因此，你不能针对不同类型的对象调用它们：

```
int i;
long l;
...
std::max(i, l); //ERROR: argument types don't match
std::max({i, l}); //ERROR: argument types don't match
```

但是，你可以显式指定模板参数的类型（从而也指定返回类型）：

```
std::max<long>(i, l); // OK
std::max<long>({i, l}); // OK
```

## 5.5.2 交换两个值

提供 swap() 函数用于交换两个对象的值。swap() 的一般实现定义在 <utility> 中，如下所示：24

```
namespace std {
  template <typename T>
  inline void swap(T& a, T& b) ... {
    T tmp(std::move(a));
    a = std::move(b);
    b = std::move(tmp);
  }
}
```

因此，在内部，值被移动或移动赋值（有关移动语义的详细信息，参见第 3.1.5 节，第 19 页）。在 C++11 之前，值被赋值或复制。

使用此函数，你可以通过调用来让两个任意变量 x 和 y 交换它们的值：

```
std::swap(x, y);
```

当然，只有当参数类型提供移动或复制语义时，此调用才可能。

请注意，swap() 提供异常规范（这就是为什么在前面的声明中使用 ...）。一般 swap() 的异常规范为：25

```
noexcept(is_nothrow_move_constructible<T>::value &&
         is_nothrow_move_assignable<T>::value)
```

自 C++11 起，C++ 标准库还为数组提供了一个重载：

```
namespace std {
    template <typename T, size_t N>
    void swap (T (&a)[N], T (&b)[N])
        noexcept(noexcept(swap(*a,*b)));
}
```

使用 swap() 的最大优势在于，它使你能够通过模板特化或函数重载为更复杂的类型提供特殊实现。这些特殊实现可能通过交换内部成员而不是赋值对象来节省时间。例如，所有标准容器（参见第 7.1.2 节，第 258 页）和字符串（参见第 13.2.8 节，第 674 页）都是这种情况。例如，一个仅具有数组和元素数量作为成员的简单容器的 swap() 实现可能如下所示：

```
class MyContainer {
  private:
    int* elems;        // dynamic array of elements
    int numElems;      // number of elements
  public:
    ...
    // implementation of swap()
    void swap(MyContainer x) {
        std::swap(elems,x.elems);
        std::swap(numElems,x.numElems);
    }
    ...
};

// overloaded global swap() for this type
inline void swap (MyContainer& c1, MyContainer& c2)
    noexcept(noexcept(c1.swap(c2)))
{
    c1.swap(c2);       // calls implementation of swap()
}
```

因此，调用 swap() 而不是直接交换值可能会带来显著的性能提升。如果这样做有性能优势，你应该始终为自己的类型提供 swap() 的特化。

请注意，两种类型必须匹配：

```
int i;
long l;
std::swap(i,l);        // ERROR: argument types don't match
```

```
int a1[10];
int a2[11];
std::swap(a1, a2); // ERROR: arrays have different types (different sizes)
```

## 5.5.3 补充比较运算符

四个函数模板通过调用运算符 == 和 < 来定义比较运算符 !=、<、<= 和 >=。这些函数在 <utility> 中声明，通常定义如下：

```
namespace std {
 namespace rel_ops {
 template <typename T>
 inline bool operator!=(const T& x, const T& y) {
 return !(x == y);
 }
 template <typename T>
 inline bool operator> (const T& x, const T& y) {
 return y < x;
 }
 template <typename T>
 inline bool operator<=(const T& x, const T& y) {
 return !(y < x);
 }
 template <typename T>
 inline bool operator>=(const T& x, const T& y) {
 return !(x < y);
 }
 }
}
```

要使用这些函数，你只需定义运算符 < 和 ==。使用 namespace std::rel_ops 会自动定义其他比较运算符。例如：

```
#include <utility>

class X {
public:
 bool operator== (const X& x) const;
 bool operator< (const X& x) const;
};
...
```

```
void foo()
{
    using namespace std::rel_ops; // make !=, >, etc., available
    X x1, x2;
    ...
    if (x1 == x2) { // OK
        ...
    }
    if (x1 > x2) { // OK
        ...
    }
}
```

这些运算符定义在 std 的一个子命名空间中，称为 rel_ops。它们位于单独的命名空间中，以便即使通过一般 using 指令使 namespace std 的所有标识符都变为全局，全局命名空间中的用户定义关系运算符也不会冲突：

```
using namespace std; // operators are not in global scope
```

另一方面，希望显式获取它们的用户可以实现以下内容，而无需依赖查找规则来隐式查找它们：

```
using namespace std::rel_ops; // operators are in global scope
```

某些实现使用两种不同的参数类型来定义运算符：

```
namespace std {
    namespace rel_ops {
        template <typename T1, typename T2>
        inline bool operator!=(const T1& x, const T2& y) {
            return !(x == y);
        }
        ...
    }
}
```

这种实现的优势在于，操作数的类型可以不同，前提是这些类型可比较。但请注意，这种实现并未由 C++ 标准库提供。因此，利用它会使代码不可移植。

## 5.6 使用类 `ratio<>` 进行编译时分数运算

自 C++11 起，C++ 标准库提供了一个接口，用于指定编译时分数并对其进行编译时运算。引用 [N2661:Chrono]（略作修改）：<sup>26</sup>

> `ratio` 实用程序是一个受 Walter E. Brown 启发的通用实用程序，允许人轻松安全地在编译时计算有理数值。`ratio` 类在编译时捕获所有错误（例如除以零和溢出）。它在 duration 和 time_point 库中使用[参见第 5.7 节，第 143 页]以高效地创建时间单位。它也可以用于其他“数量”库（标准定义和用户定义），或任何存在已知编译时有理常量的地方。使用此实用程序可以大大减少运行时溢出的可能性，因为 `ratio` 及其任何 `ratio` 运算结果始终被约分为最简形式。

ratio 实用程序在 `<ratio>` 中提供，类 `ratio<>` 定义如下：

```
namespace std {
    template <intmax_t N, intmax_t D = 1>
    class ratio {
        public:
            typedef ratio<N, D> type;
            static constexpr intmax_t num;
            static constexpr intmax_t den;
    };
}
```

`intmax_t` 指定一种有符号整数类型，能够表示任何有符号整数类型的任何值。它在 `<cstdint>` 或 `<stdint.h>` 中定义，至少为 64 位。分子和分母均为公共成员，并自动约分为最简形式。例如：

```
// util/ratio1.cpp
#include <ratio>
#include <iostream>
using namespace std;

int main()
{
    typedef ratio<5,3> FiveThirds;
    cout << FiveThirds::num << "/" << FiveThirds::den << endl;

