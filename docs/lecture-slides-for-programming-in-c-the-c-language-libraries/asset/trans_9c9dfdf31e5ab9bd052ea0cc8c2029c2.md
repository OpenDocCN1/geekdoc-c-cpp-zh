
使用 add 函数时，必须小心确保不违反关于数据对齐的假设

```cpp
#include <cstddef>
#include <iostream>
#include <algorithm>
#include <numeric>
#include "example4_util.hpp"

int main() {
    constexpr std::size_t n = 65536;
    constexpr std::size_t align = 16 * alignof(float);
    alignas(align) static float a[n];
    alignas(align) static float b[n];
    std::iota(&a[0], &a[n], 1);
    std::fill(&b[0], &b[n], -1);
    add<n, align>(a, b);
    for (auto i : b) {std::cout << i << '\n';}
}
```

如果代码未能确保数据的正确对齐，代码将无法正确工作（并且可能导致崩溃）

- 可计数：循环进入时在运行时已知循环迭代次数（例如，意味着没有条件终止循环）
- 直线代码（即，无控制流）；无 switch 语句；仅当 if 语句可以实现为掩码赋值时才允许
- 如果嵌套，必须是最内层循环
- 无函数调用，除某些基本数学函数（例如 `std::pow`、`std::sqrt` 和 `std::sin`）和某些内联函数外

## OpenMP SIMD 构造

- OpenMP 是并行计算的行业标准 API
- 支持 C++、C 和 Fortran
- OpenMP 4.0 添加了用于表达 SIMD 数据级并行性的构造
- 尽管 OpenMP 提供了大量功能，但我们在此仅关注 SIMD 相关功能
- 使用 pragma 控制向量化
- simd pragma 允许显式控制 for 循环的向量化
- declare simd pragma 指示编译器生成函数的向量化版本（可用于向量化包含函数调用的循环）

可以使用 OpenMP simd pragma 实现向量化循环

语法：
#pragma omp simd [clause...]
/* for statement in canonical form */

simd pragma 后必须紧跟规范形式的 for 循环

可以指定可选子句以影响 pragma 的行为（即 safelen、linear、aligned、private、lastprivate、reduction 和 collapse）

除此之外，for 循环的规范形式意味着：
- 归纳变量具有整数、指针或随机访问迭代器类型
- 归纳变量的有限测试和递增/递减
- 循环执行前已知迭代次数

可以针对内层或外层循环

循环必须适合向量化（例如，没有数据依赖问题）

示例：
#pragma omp simd
for (int i = 0; i < n; ++i) {c[i] = a[i] + b[i];}

- 可以使用 declare simd pragma 生成函数的向量化版本

语法：

```cpp
#pragma omp declare simd [clause...]
/* function declaration/definition */
```

可以指定可选子句以影响 pragma 的行为（即 simdlen、linear、aligned、uniform、inbranch 和 notinbranch）

示例：

```cpp
#pragma omp declare simd
float foo(float a, float b, float c) {
    return a * b + c;
}
```

- **safelen(length)**
  - 将 length 指定为可以安全并发运行的最大迭代次数（即，没有数据依赖问题）

- **collapse(n)**
  - 指定与循环构造关联的（嵌套）循环数量（即，要合并的嵌套循环数量）

- **simdlen(length)**
  - 将 length 指定为使用的向量寄存器的首选长度

- **aligned(argument-list[:alignment])**
  - 将 argument-list 中的项目指定为具有给定对齐（例如，alignment）

- **uniform(argument-list)**
  - 指示 argument-list 中的每个参数在给定循环的迭代之间具有常量值（即，所有 SIMD 通道上的常量值）

- **inbranch**
  - 指定函数始终从 SIMD 循环的条件语句内部调用

- **notinbranch**
  - 指定函数永远不会从 SIMD 循环的条件语句内部调用

- linear(list[:linear-step])
  - 指定对于原始标量循环的每次迭代，list 中的每个变量都按特定步长递增（即，对于向量化循环，变量按步长乘以向量长度递增）

- **private(list)**
  - 声明 list 中的变量为每次迭代私有

- **lastprivate(list)**
  - 声明 list 中的变量为每次迭代私有，并从最后一次迭代实例中复制出最后一个值

- **reduction(operator:list)**
  - 指定 list 中的变量是 operator 运算符的归约变量

```cpp
#include <cstddef>
#include <iostream>
#include <numeric>

template <std::size_t align, std::size_t n, class T>
[[gnu::noinline]]
void multiply(const T (&a)[n], const T (&b)[n], T (&c)[n]) {
#pragma omp simd aligned(a, b, c : align)
for (int i = 0; i < n; ++i) {
    c[i] = a[i] * b[i];
}
}

int main() {
constexpr std::size_t n = 65536;
constexpr std::size_t align = 16 * alignof(float);
alignas(align) static float a[n];
alignas(align) static float b[n];
alignas(align) static float c[n];
std::iota(a, &a[n], 0);
std::iota(b, &b[n], 0);
multiply<align>(a, b, c);
for (auto x : c) {
    std::cout << x << '\n';
}
}
```

## 示例：向量化循环和函数

```cpp
#include <cstddef>
#include <iostream>
#include <numeric>

#pragma omp declare simd notinbranch
float func(float a, float b) {
    return a * a + b * b;
}

int main() {
    constexpr std::size_t n = 65536;
    constexpr std::size_t align = 16 * alignof(float);
    alignas(align) static float a[n];
    alignas(align) static float b[n];
    alignas(align) static float c[n];
    std::iota(a, &a[n], 0);
    std::iota(b, &b[n], 0);
    #pragma omp simd aligned(a, b, c : align)
    for (int i = 0; i < n; ++i) {
        c[i] = func(a[i], b[i]);
    }
    for (auto x : c) {
        std::cout << x << '\n';
    }
}
```

## 第 6.7.3 节

## 参考文献

- 1 Pablo Halpern, 向量并行简介, CppCon, 美国华盛顿州贝尔维尤, 2016 年 9 月 21 日. 在线可用 https://youtu.be/h6Q-5Q2N5ck.
- 2 Georg Zitzlsberger, 使用 Intel Cilk Plus 和 OpenMP 4.0 进行 C++ SIMD 并行, Meeting C++, 德国柏林, 2014 年 12 月 5–6 日. 在线可用 https://youtu.be/6oKRL7jz2LY.

- 1. OpenMP 网站, http://www.openmp.org.
- 2. Clang OpenMP 页面, http://openmp.llvm.org.
- 3. Cilk Plus 网站, http://www.cilkplus.org.
- 4. A. Peleg, S. Wilkie, 和 U. Weiser. 面向多媒体 PC 的 Intel MMX. Communications of the ACM, 40(1):25–38, 1997 年 1 月.

## 第 6.8 节

## 软件开发文档

- 文档在软件开发过程中起着至关重要的作用
- 在开发过程的不同阶段以书面形式正式化软件的各个方面有许多好处
- 考虑两种类型的文档：
- 1 软件需求规格说明
- 2 软件设计描述
- 软件需求规格说明 (SRS)：描述软件应该做什么（从外部视角）
- 软件设计描述 (SDD)：描述软件内部如何工作

## 软件需求规格说明 (SRS)

- 建立消费者和承包商之间关于软件预期做什么以及不预期做什么的协议
- 可以被视为客户和承包商之间的合同
- 功能：软件做什么？（它解决什么问题？）
- 外部接口：软件如何与外部代理（如人类、硬件和软件）交互（例如，命令行界面、图形用户界面、应用程序编程接口）
- 性能：各种功能的速度、可用性、响应时间、恢复时间
- 属性：关于可靠性、可用性、可维护性、可移植性、安全性的考虑
- 施加于实现的设计约束：实现语言、资源限制、操作环境
- 需求所基于的假设

- 区分需求类别：
  - 必需：除非满足需求，否则软件将不可接受
  - 条件性：满足需求将增强软件，但未满足也不至于不可接受
  - 可选：可能或可能不值得的功能类别

- 不应将软件需求的细节留待确定

- 只关注软件需要做什么，而不是如何做（即，不应描述任何设计或实现细节）

- 典型用例

- 施加于软件的约束：
  - 时间约束
  - 内存约束

- 软件限制：
  - 输入数据的限制
  - 方法参数的允许范围
  - 对其他软件的依赖（例如，运行所需的其他程序）
