

- 硬件不同。并行机器拥有更多处理器，因此也有更多缓存内存，这一点尤为明显。更好的局部性和流水线也能发挥作用。

- 算法不同。例如，顺序机器上的深度优先搜索可能被转换为并行计算机节点上的一组深度优先搜索，但并行深度优先搜索会包含广度优先搜索的元素。单次深度优先搜索可能在一个无结果的分支上花费大量时间，而使用多个搜索时，另一条路径可能更快找到解决方案。

效率定义为

$$E = \frac{S}{n} = \frac{T_1}{nT_n} = \frac{T_1/n}{T_n}$$

该公式展示了思考效率的两种方式。假设你要在串行机器上运行并行程序。串行机器将不得不执行所有并行进程。如果有 n 个进程，那么串行执行不应超过大约 nTn（假设处理器在进程之间切换的时间可忽略不计）。因此，效率将衡量实际串行时间与按顺序执行 n 个进程的最坏预期时间的比率。

另一方面，假设你计算在 n 个处理器上运行顺序算法预计需要多长时间，假设线性加速。这将给你 T1/n。效率将是线性加速执行时间与观察到的执行时间的比率。如果加速度不大于线性，效率将小于或等于 1。

### 22.6.2 理解阿姆达尔定律

阿姆达尔定律其实不配被称为定律，因为它在科学意义上并不是定律。它只不过是一次粗略的尝试（或推测），试图证明并行程序所能实现的加速度存在严格限制。阿姆达尔定律断言，任何并行程序都有一个必须按顺序执行的串行部分，而该部分所需的时间将成为程序执行时间的下限。考虑一个执行时间为 T 的串行程序。让我们计算一下，如果执行时间中有 f 的比例用于串行执行，我们能实现的最佳加速度是多少。如果将并行执行时间划分为串行部分和并行部分，你将得到上限为

$$S = \frac{T}{fT + \frac{(1-f)T}{n}}$$

我们通过取加速度的定义，并将 Tn 分解为串行分数 fT 所花费的时间和并行分数 (1 - f)T 所花费的时间来得到这个方程。我们将并行分数除以 n，以计算从线性加速中所能期望的最佳结果。

T 作为因子同时出现在分子和分母中。因此，它可以被消除，从而得到一个不涉及 T 的方程，即

$$S = \frac{1}{f + \frac{(1-f)}{n}}$$

当 n 趋于无穷大（即处理器数量增加）时，我们得到以下极限：

$$\lim_{n \to \infty} S = \lim_{n \to \infty} \frac{1}{f + \frac{(1-f)}{n}} = \frac{1}{f}$$

### 22.6.3 阿姆达尔定律的局限性

阿姆达尔定律推理中的一个缺陷（最初由 Gustafson 和 Barsis 在 https://dl.acm.org/doi/10.1145/42411.42415 中描述）在于，它处理的是固定大小的问题，并询问它们可以运行得多快。然而，这并非大规模并行处理器的使用方式。以天气预报为例。计算是通过在大气上叠加一个网格，并在每个网格点计算压力、温度、湿度等，反复使用小时间隔内周围点的值来完成的。网格点越多，时间间隔越小，预报就越好。但所需的计算越多，程序运行就越慢。对于天气预报，如果计算耗时太长，就失去了所有价值。当面对更快的机器时，气象预报员会使用更多的网格点和更小的步长。他们将问题规模增大到在相同时间内能得出答案的最大可能值。

让我们重新表述计算，从一个在 n 个处理器上运行时间为 R、串行分数为 g 的并行程序开始。如果我们在单个处理器上运行该计算，需要多长时间？答案是

$T = gR + n(1 - g)R$

这个方程成立是因为串行分数仍然需要相同的时间 $gR$，而并行分数 $(1 - g)R$ 的 $n$ 个部分需要交错执行。

这导致了加速度计算

$S = \frac{gR + n(1 - g)R}{R} = g + n(1 - g)$

这是斜率为 $(1 - g)$ 的线性加速度。效率是

$E = 1 - g \frac{n - 1}{n}$

随着处理器数量的增加，它趋近于并行分数。在这种表述中，加速度没有理论限制。只要我们将问题规模与机器规模相匹配，就不会遇到限制。

反对阿姆达尔定律的论证的另一个方面是，随着问题规模的增大，串行分数可能会减少。考虑一个读取两个 N×N 矩阵、将它们相乘并写出结果的程序。串行 I/O 时间随 $N^2$ 增长，而高度可并行的乘法则随 $N^3$ 增长。

### 22.7 习题

### 22.7.1 线程交错

第 22.4 节中的程序有可能打印 2 吗？绘制一个类似表 22.2 的表格来解释。

### 22.7.2 线程交错

解释为什么第 22.4 节中的程序可能打印 -1。绘制一个类似表 22.2 的表格来解释。

## 第 23 章

## 单元测试

测试是软件开发的重要组成部分。测试可分为单元测试和集成测试。单元测试可以测试一个函数、一个结构或一个文件。顾名思义，集成测试是在多个单元组合在一起时进行测试。本章解释了如何使用 GoogleTest 框架开发单元测试。示例使用有理数。

### 23.1 Google Test Framework

在使用 Google Test 框架之前，请确保在 Linux 上使用以下命令安装了工具：

```
sudo apt-get install libgtest-dev
```

Google Test 是为 C++ 设计的，而不是 C。C++ 的程序扩展名是 .cpp，而不是 C 的 .c。本章通过使用生成单元测试 C++ 代码的宏，在 GoogleTest 中编写单元测试。编写测试不需要了解 C++。TEST() 宏创建一个类（C++ 版本的 struct，具有数据保护和继承等附加功能）。这是一个计算数字平方的非常简单的函数：

```
// CH23:square.cpp
double square (const double val)
{
return (val * val);
}
```

这是一个测试 square 函数的程序。第 3.4 节解释了需要将要测试的代码（生产代码）与测试代码分开。

```
// CH23:testsquare.cpp
#include <gtest/gtest.h>
double square (const double val);
TEST(SquareTest, PositiveNumbers)
{
EXPECT_EQ (324, square (18.0));
EXPECT_EQ (625, square (25));
EXPECT_EQ (49, square (7.0));
// EXPECT_EQ (52, square (6.3)); // fail
}
TEST(SquareTest, NegativeNumbers)
{
13	EXPECT_EQ (64, square (-8.0));
14	EXPECT_EQ (841, square (-29));
15	EXPECT_EQ (49, square (-7.0));
16	// EXPECT_EQ (133, square (-9.4)); // fail
17	}
18
19	int main(int argc, char **argv)
20	{
21	testing::InitGoogleTest(& argc, argv);
22	return RUN_ALL_TESTS();
23	}
```

在程序顶部，我们需要包含 <gtest/gtest.h>。这个头文件定义了测试所需的一些宏。主函数以 testing::InitGoogleTest(& argc, argv); 开头以初始化测试框架。主函数可以简单地返回 RUN_ALL_TESTS();，测试框架将完成所有剩余测试。测试在两个 TEST 宏中进行。每个宏有两个输入。第一个是测试套件的名称，第二个是测试的名称。通常，一个测试套件包含多个测试。在这个示例中，测试套件 SquareTest 有两个名为 PositiveNumbers 和 NegativeNumbers 的测试。每个测试有三个 EXPECT_EQ 语句。每个语句有两个参数，测试检查第一个参数是否等于第二个参数。

我们需要使用 g++ 而不是 gcc 来构建可执行文件。以下是构建和测试程序的 Makefile。

```
1	# CH23:Makefile1
2	# Makefile for testsquare
3	GPP = g++ -g
4	LIBS = -lgtest -pthread
5	test: testsquare.cpp
6		$(GPP) square.cpp testsquare.cpp -o testsquare $(LIBS)
7		./testsquare
8	clean:
9		/bin/rm -f *.o a.out testsquare
```

添加 -lgtest -pthread 很重要，因为 Google Test 需要这两个库。第 22 章已经解释了 pthread 库。这是程序的输出：

```
[[==========] Running 2 tests from 1 test suite.
[----------] Global test environment set-up.
[----------] 2 tests from SquareTest
[ RUN ] SquareTest.PositiveNumbers
[ OK ] SquareTest.PositiveNumbers (0 ms)
[ RUN ] SquareTest.NegativeNumbers
[ OK ] SquareTest.NegativeNumbers (0 ms)
[----------] 2 tests from SquareTest (0 ms total)

[[==========] Global test environment tear-down
[----------] 2 tests from 1 test suite ran. (0 ms total)
[ PASSED ] 2 tests.
```

