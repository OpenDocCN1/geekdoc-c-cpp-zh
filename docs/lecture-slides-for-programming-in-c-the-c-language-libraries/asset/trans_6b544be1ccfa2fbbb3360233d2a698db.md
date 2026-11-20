
```
#include <iostream>
#include <algorithm>

constexpr int M = 2048;
constexpr int N = 2048;

double naive_sum(const double a[][N]) {
    double sum = 0.0;
    for (int j = 0; j < N; ++j) {
        for (int i = 0; i < M; ++i)
            {sum += a[i][j];}
    }
    return sum;
}

double improved_sum(const double a[][N]) {
    double sum = 0.0;
    for (int i = 0; i < M; ++i) {
        for (int j = 0; j < N; ++j)
            {sum += a[i][j];}
    }
    return sum;
}

int main() {
    static double a[M][N];
    std::fill_n(&a[0][0], M * N, 1.0 / (M * N));
    std::cout << naive_sum(a) << '\n';
    static double b[M][N];
    std::fill_n(&b[0][0], M * N, 1.0 / (M * N));
    std::cout << improved_sum(b) << '\n';
}
```

```
$ valgrind --tool=callgrind --cache-sim=yes --branch-sim=yes --log-file=callgrind.log --callgrind-out-file=callgrind.out ./array_sum
$ cat callgrind.log
==23469== Callgrind, a call-graph generating cache profiler
==23469== Copyright (C) 2002-2013, and GNU GPL'd, by Josef Weidendorfer et al.
==23469== Using Valgrind-3.10.1 and LibVEX; rerun with -h for copyright info
==23469== Command: ./array_sum
==23469== Parent PID: 23449
==23469==
--23469-- warning: L3 cache found, using its data for the LL simulation.
==23469== For interactive control, run 'callgrind_control -h'.
==23469==
==23469== Events : Ir Dr Dw I1mr D1mr D1mw ILmr DLmr DLmw Bc Bcm Bi Bim
==23469== Collected : 70339139 9142838 8663373 1601 4738282 1051026 1585 4728422 1050172 17247597 30398 4923 423
==23469==
==23469== I refs: 70,339,139
==23469== I1 misses: 1,601
==23469== LLi misses: 1,585
==23469== I1 miss rate: 0.0%
==23469== LLi miss rate: 0.0%
==23469==
==23469== D refs: 17,806,211 ( 9,142,838 rd + 8,663,373 wr)
==23469== D1 misses: 5,789,308 ( 4,738,282 rd + 1,051,026 wr)
==23469== LLd misses: 5,778,594 ( 4,728,422 rd + 1,050,172 wr)
==23469== D1 miss rate: 32.5% ( 51.8% + 12.1% )
==23469== LLd miss rate: 32.4% ( 51.7% + 12.1% )
==23469==
==23469== LL refs: 5,790,909 ( 4,739,883 rd + 1,051,026 wr)
==23469== LL misses: 5,780,179 ( 4,730,007 rd + 1,050,172 wr)
==23469== LL miss rate: 6.5% ( 5.9% + 12.1% )
==23469==
==23469== Branches: 17,252,520 (17,247,597 cond + 4,923 ind)
==23469== Mispredicts: 30,821 ( 30,398 cond + 423 ind)
==23469== Mispred rate: 0.1% ( 0.1% + 8.5% )
```

## 示例：callgrind_annotate

```
$ callgrind_annotate callgrind_out array_sum.cpp

[text deleted]

-- User-annotated source: array_sum.cpp
--------------------------------------------------------------------------------
   Ir   Dr   Dw   D1mr   D1mw   D1mr   D1mr   D1mw    Bc   Bcm   Bi   Bim
   .    .    .    .      .      .      .      .       .    .    .    .
   .    .    .    .      .      .      .      .       .    .    .    .
   .    .    .    .      .      .      .      .       .    .    .    .
   .    .    .    .      .      .      .      .       .    .    .    .
4,097   .    0    0      1      0      0      1       .    .    .    .   #include <iostream>
4,096   .    0    0      0      0      0      0       .    .    .    .   #include <algorithm>
8,390,656   .    0    0      0      0      0      0       .    .    .    .   constexpr int M = 2048;
8,388,608   .    0    0      0      0      0      0       .    .    .    .   constexpr int N = 2048;
   .    .    .    .      .      .      .      .       .    .    .    .   double naive_sum(const double a[][N]) {
   .    .    .    .      .      .      .      .       .    .    .    .     for (int j = 0; j < N; ++j) {
   .    .    .    .      .      .      .      .       .    .    .    .       for (int i = 0; i < M; ++i) {
   .    .    .    .      .      .      .      .       .    .    .    .         sum += a[i][j];
   .    .    .    .      .      .      .      .       .    .    .    .     }
   .    .    .    .      .      .      .      .       .    .    .    .     return sum;
   .    .    .    .      .      .      .      .       .    .    .    .   }
   .    .    .    .      .      .      .      .       .    .    .    .   double improved_sum(const double a[][N]) {
2,049   .    0    0      .      .      .      .       .    .    .    .     double sum = 0.0;
4,096   .    0    0      .      .      .      .       .    .    .    .     for (int i = 0; i < M; ++i) {
8,388,608   .    0    0      0      0      0      0       .    .    .    .       for (int j = 0; j < N; ++j) {
8,388,608 4,194,304   .    0      0   524,288   .    0   524,288   .   2,058   .         sum += a[i][j];
   .    .    .    .      .      .      .      .       .    .    .    .     }
   .    .    .    .      .      .      .      .       .    .    .    .     return sum;
   .    .    .    .      .      .      .      .       .    .    .    .   }
   .    .    .    .      .      .      .      .       .    .    .    .   int main() {
   .    .    .    .      .      .      .      .       .    .    .    .     static double a[M][N];
16,787,459 4,194,305   .    0      1   4,194,305   .    0   1   4,194,305   .   0   4,196,352 2,066   std::fill_n(&a[0][0], M * N, 1.0 / (M * N));
   .    .    .    .      .      .      .      .       .    .    .    .     std::cout << "naive_sum(a) = " << 'n';
   .    .    .    .      .      .      .      .       .    .    .    .     > array_sum.cpp:naive_sum(double const (*) [2048]) (1x)
   .    .    .    .      .      .      .      .       .    .    .    .     static double b[M][N];
   .    .    .    .      .      .      .      .       .    .    .    .     std::fill_n(&b[0][0], M * N, 1.0 / (M * N));
16,783,363   .    4,194,305   .    0      0   524,289   .    0   0   524,289   .   0   4,196,352 2,061   std::cout << "improved_sum(b) = " << 'n';
   .    .    .    .      .      .      .      .       .    .    .    .     > array_sum.cpp:improved_sum(double const (*) [2048]) (1x)
   .    .    .    .      .      .      .      .       .    .    .    .   }
--------------------------------------------------------------------------------
   Ir   Dr   Dw   D1mr   D1mw   D1mr   D1mr   D1mw   Bc   Bcm   Bi   Bim
48 92 0 0 100 0 0 100 0 49 14 0 0 percentage of events annotated
```

## KCachegrind

- 开源的调用图分析数据可视化工具
- K 桌面环境（KDE）的一部分
- 支持 Callgrind 数据
- 允许图形化可视化：
  - 函数之间的调用图关系（例如，调用者和被调用者）
  - 函数开销/计数
  - 带有开销/计数的带注释源代码/汇编
- 相较于 callgrind_annotate，能够更轻松地解读 Callgrind 数据
- 要允许汇编注释，请为 Callgrind 向 valgrind 命令添加 `--dump-instr=yes` 选项
- 使用形式如下的命令：
  `kcachegrind $callgrind_out_file`
- 网站：https://kcachegrind.github.io

## KCachegrind 示例：源代码/汇编注释

### callgrind.out (/array_sum)

| 包含 | 自身 | 调用次数 | 函数 |
| :--- | :--- | :--- | :--- |
| 100.00 | 0.00 | (0) | 0x000000000000... |
| 99.35 | 0.00 | 1 | 0x000000000040... |
| 99.35 | 0.00 | 1 | <below main> |
| 99.31 | 21.07 | 1 | ^ main |
| 67.68 | 67.68 | 1 | ^ naive_sum(double |
| 10.54 | 10.54 | 1 | ^ improved_sum(d |
| 0.62 | 0.00 | 1 | ^ _d1_start |
| 0.62 | 0.00 | 1 | ^ _d1_sysexp_start |
| 0.62 | 0.00 | 1 | ^ _d1_main |
| 0.59 | 0.11 | 7 | ^ _d1_relocate_objec |
| 0.50 | 0.13 | 1808 | ^ _d1_lookup_symb |
| 0.37 | 0.23 | 1808 | ^ do_lookup_x |
| 0.14 | 0.07 | 107324 | ^ check_match_isra |
| 0.07 | 0.03 | 6221 | ^ strcmp |
| 0.04 | 0.04 | 32594 | ^ std::string::_M_rep |
| 0.04 | 0.00 | 92 | ^ _d1_runtime_resc |
| 0.04 | 0.00 | 92 | ^ _d1_fixup |
| 0.03 | 0.00 | 1 | ^ _libc_csu_init |
| 0.03 | 0.00 | 1 | ^ _GLOBAL_sub_I_... |
| 0.03 | 0.00 | 1 | ^ std::ios_base::Init |
| 0.03 | 0.00 | 1 | ^ _d1_init |
| 0.03 | 0.00 | 7 | ^ call_init.part.0 |
| 0.03 | 0.00 | 1 | ^ _GLOBAL_sub_I_... |
| 0.03 | 0.00 | 1 | ^ malloc |
| 0.03 | 0.00 | 1 | ^ malloc_hook_init |
| 0.03 | 0.00 | 1 | ^ ptmalloc_init.par |
| 0.02 | 0.02 | 1 | ^ _d1_addr |
| 0.02 | 0.00 | 22 | ^ std::locale::locale |
| 0.02 | 0.00 | 22 | ^ std::locale::_S_in |
| 0.02 | 0.00 | 1 | ^ std::locale::_S_init |
| 0.02 | 0.00 | 1 | ^ std::locale::imp |
| 0.01 | 0.00 | 2 | ^ std::ostream& std:: |
| 0.01 | 0.00 | 12 | ^ _d1_catch_error |
| 0.01 | 0.00 | 12 | ^ _d1_map_object |

```
```cpp
// return sum;
}
0.00 int main() {
    static double a[M][N];
    std::fill(&a[0][0], M * N, 1.0 / (M * N));
    std::cout << "naive_sum(a) = " << naive_sum(a) << '\n';
}
67.68 1 calls(s) to 'naive_sum(double const (*) [2048])' {array_sum: array_sum.cpp
static double b[M][N];
std::fill(&b[0][0], M * N, 1.0 / (M * N));
std::cout << "improved_sum(b) = " << improved_sum(b) << '\n';
10.54 1 calls(s) to 'improved_sum(double const (*) [2048])' {array_sum: array_sum.cpp
0.00 }
```
```

| # | CEst | Hex | 汇编指令 | 源位置 |
| :--- | :--- | :--- | :--- | :--- |
| 400853 | | 75 f3 | jne | 400848 <improved_sum(dou... |
| 400855 | | 48 39 d7 | cmp | %rdi,%rdx |
| 400858 | | 75 f7 | jne | 400841 <improved_sum(d... |
| 40085A | | f3 c3 | repz | ret |
| 40085C | 0.00 | 48 83 ec 18 | sub | $0x18,%rsp | array_sum.cpp:25 |
| 400860 | 0.00 | b8 80 11 60 02 | mov | $0x2601180,%eax | array_sum.cpp:25 |
| 400865 | 0.00 | f2 0f 10 05 4b 01 00 | movsd | 0x14b(%rip),%xmm0 | ... stl_algobase.h:754 |
| 40086C | | 00 | | |
| 40086D | | 48 8d 90 00 00 00 02 | lea | 0x200000(%rax),%rdx | stl_algobase.h:753 |
| 400874 | 0.77 | 42 8d 04 00 | movsd | %xmm0,(%rax) | stl_algobase.h:754 |
| 400879 | 0.59 | f2 0f 10 08 | add | %xmm0,%rax | stl_algobase.h:753 |
| 40087C | 0.59 | 48 83 c0 08 | add | $0x8,%rax | stl_algobase.h:753 |
| 40087F | 0.59 | 75 f3 | jne | 400874 <main+0x18> | stl_algobase.h:753 |
| 400881 | 0.00 | bf 80 11 60 02 | mov | $0x2601180,%edi | array_sum.cpp:28 |
| 400886 | 0.00 | e8 8d 90 00 00 00 02 | callq | 400807 <naive_sum(dou... | array_sum.cpp:28 |
| | 67.68 | 75 f3 | jne | 400874 <naive_sum(dou... | |
| 40088B | 0.00 | bf 60 10 60 00 | mov | $0x601060,%edi | ostream:221 |

callgrind.out [1] - 总周期估计开销：706574339

