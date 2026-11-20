

- 读取 Perf 数据（由 Perf record 创建）并显示带注释的代码
- 命令行界面的形式如下：

```
perf annotate [options]
```

- 一些常见选项包括：

| 选项 | 描述 |
| :--- | :--- |
| `-i file` | 将输入文件设置为 `file` |
| `-s sym` | 注释符号 `sym` |
| `-d dsos` | 仅考虑 DSO/对象文件 `dsos` 中的符号 |
| `-v` | 提高详细程度级别 |
| `-l` | 打印匹配的源代码行 |
| `-P` | 不缩短显示的路径名 |
| `-k file` | 将 vmlinux 路径名设置为 `file` |
| `--stdio` | 使用 stdio 接口 |
| `--no-source` | 禁用显示源代码 |

- 输入文件默认为 `perf.data`

## Perf Annotate 示例

```
$ perf record -g -e cycles:u -F 13000 -o perf.data ./array_sum
[text deleted]
$ perf annotate -i perf.data -s naive_sum -l --stdio
[text deleted]
```

```
double naive_sum(const double a[][N]) {
    ...
0.00 : 400807: push %rbp
0.00 : 400808: mov %rsp,%rbp
0.00 : 40080b: lea 0x4000(%rdi),%rcx
double sum = 0.0;
0.00 : 400812: pxor %xmm0,%xmm0
0.00 : 400816: lea 0x2000000(%rdi),%rdx
0.00 : 40081d: mov %rdi,%rax
    for (int j = 0; j < N; ++j) {
    for (int i = 0; i < M; ++i) {
sum += a[i][j];
0.00 : 400820: addsd (%rax),%xmm0
array_sum.cpp:11 100.00 : 400824: add $0x4000,%rax
[text deleted]
double naive_sum(const double a[][N]) {
    ...
    double sum = 0.0;
    for (int j = 0; j < N; ++j) {
    for (int i = 0; i < M; ++i) {
0.00 : 40082a: cmp %rdx,%rax
0.00 : 40082d: jne 400820 <naive_sum(double const (*) [2048])+0x19>
0.00 : 40082f: add $0x8,%rdi
[text deleted]
0.00 : 400833: cmp %rcx,%rdi
0.00 : 400836: jne 400816 <naive_sum(double const (*) [2048])+0xf>
[text deleted]
    ...
    return sum;
    ...
0.00 : 400838: pop %rbp
0.00 : 400839: retq
```

## 示例：源代码

```
#include <iostream>
#include <algorithm>

constexpr int M = 4096;
constexpr int N = 4096;

[[gnu::noinline]]
double naive_sum(const double a[][N]) {
    double sum = 0.0;
    for (int j = 0; j < N; ++j) {
        for (int i = 0; i < M; ++i) {
            sum += a[i][j];
        }
    }
    return sum;
}

[[gnu::noinline]]
double improved_sum(const double a[][N]) {
    double sum = 0.0;
    for (int i = 0; i < M; ++i) {
        for (int j = 0; j < N; ++j) {
            sum += a[i][j];
        }
    }
    return sum;
}

29 int main() {
30     for (int i = 0; i < 16; ++i) {
31         static double a[M][N];
32         static double b[M][N];
33         std::fill_n(&a[0][0], M * N, 1.0 / (M * N));
34         std::fill_n(&b[0][0], M * N, 1.0 / (M * N));
35
36         std::cout << naive_sum(a) << ' ';
37         std::cout << improved_sum(b) << '\n';
38     }
```

```
# To display the perf.data header info, please use --header/--header-only options.
#
# dso: array_sum
# Samples: 16K of event 'cycles:u'
# Event count (approx.): 140495339983
#
# Children Self Command Symbol
# ........ ........ ........ ........ ........
#
99.97% 0.00% array_sum [.] __libc_start_main
|
|---__libc_start_main
0x46e258d4c544155
99.97% 10.92% array_sum [.] main
|
|---main
__libc_start_main
0x46e258d4c544155
82.97% 82.97% array_sum [.] naive_sum
|
|---naive_sum
main
__libc_start_main
0x46e258d4c544155
5.90% 5.90% array_sum [.] improved_sum
|
|---improved_sum
main
__libc_start_main
0x46e258d4c544155
[text deleted]
```

## naive_sum 的周期数

```
: 0000000000400807 <naive_sum(double const (*) [4096])>:
    _Z9naive_sumPA4096_Kd():
[text deleted]
    [gnu::noinline]
double naive_sum(const double a[][N]) {
0.00 : 400807: push %rbp
0.00 : 400808: mov %rsp,%rbp
0.00 : 40080b: lea 0x8000(%rdi),%rcx
    double sum = 0.0;
0.00 : 400812: pxor %xmm0,%xmm0
0.00 : 400816: lea 0x8000000(%rdi),%rdx
0.00 : 40081d: mov %rdi,%rax
    for (int j = 0; j < N; ++j) {
    for (int i = 0; i < M; ++i) {
        sum += a[i][j];
0.00 : 400820: addsd (%rax),%xmm0
    400824: add $0x8000,%rax
array_sum.cpp:12 99.93 : 400824:
[text deleted]
    for (int j = 0; j < N; ++j) {
    for (int i = 0; i < M; ++i) {
0.07 : 40082a: cmp %rdx,%rax
0.00 : 40082d: jne 400820 <naive_sum(double const (*) [4096])+0x19>
0.00 : 40082f: add $0x8,%rdi
[text deleted]
    [gnu::noinline]
double naive_sum(const double a[][N]) {
    double sum = 0.0;
    for (int j = 0; j < N; ++j) {
0.00 : 400833: cmp %rcx,%rdi
0.00 : 400836: jne 400816 <naive_sum(double const (*) [4096])+0xf>
    for (int i = 0; i < M; ++i) {
        sum += a[i][j];
    }
    }
    return sum;
}
0.00 : 400838: pop %rbp
0.00 : 400839: retq
```

```
: 000000000040083a <improved_sum(double const (*) [4096])>:
: _Z12improved_sumPA4096_Kd():
[text deleted]
: [gnu::noinline]
: double improved_sum(const double a[][N]) {
0.00 : 40083a: push %rbp
0.00 : 40083b: mov %rsp,%rbp
0.00 : 40083e: lea 0x8000000(%rdi),%rdx
: double sum = 0.0;
0.00 : 400845: pxor %xmm0,%xmm0
0.00 : 400849: lea 0x8000(%rdi),%rax
: for (int i = 0; i < M; ++i) {
: for (int j = 0; j < N; ++j) {
: sum += a[i][j];
0.00 : 400850: addsd (%rdi),%xmm0
array_sum.cpp:23 99.70 : 400854: add $0x8,%rdi
[text deleted]
: for (int i = 0; i < M; ++i) {
: for (int j = 0; j < N; ++j) {
0.30 : 400858: cmp %rax,%rdi
0.00 : 40085b: jne 400850 <improved_sum(double const (*) [4096])+0x16>
: }
: [gnu::noinline]
: double improved_sum(const double a[][N]) {
: double sum = 0.0;
: for (int i = 0; i < M; ++i) {
0.00 : 40085d: cmp %rdx,%rdi
0.00 : 400860: jne 400849 <improved_sum(double const (*) [4096])+0xf>
: for (int j = 0; j < N; ++j) {
: sum += a[i][j];
: }
: }
: return sum;
: }
0.00 : 400862: pop %rbp
0.00 : 400863: retq
```

## 缓存未命中分析

```
# To display the perf.data header info, please use --header/--header-only options.
#
# dso: array_sum
# Samples: 25K of event 'cache-misses:u'
# Event count (approx.): 256620000
#
# Children            Self            Command           Symbol
# ........ ........ ........ ........ ........ ........ ........ ........ ........ ........
#
99.99% | 0.00% array_sum [.] __libc_start_main
|
|---__libc_start_main
0x46e258d4c544155
99.99% | 3.67% array_sum [.] main
|
|---main
__libc_start_main
0x46e258d4c544155
93.74% | 93.73% array_sum [.] naive_sum
|
|---naive_sum
main
__libc_start_main
0x46e258d4c544155
2.58% | 2.58% array_sum [.] improved_sum
|
|---improved_sum
main
__libc_start_main
0x46e258d4c544155
[text deleted]
```

```
: 0000000000400807 <naive_sum(double const (*) [4096])>:
:_Z9naive_sumPA4096_Kd():
[text deleted]
:[gnu::noinline]
double naive_sum(const double a[][N]) {
0.00 : 400807: push %rbp
0.00 : 400808: mov %rsp,%rbp
0.00 : 40080b: lea 0x8000(%rdi),%rcx
double sum = 0.0;
0.00 : 400812: pxor %xmm0,%xmm0
0.00 : 400816: lea 0x8000000(%rdi),%rdx
0.00 : 40081d: mov %rdi,%rax
for (int j = 0; j < N; ++j) {
for (int i = 0; i < M; ++i) {
sum += a[i][j];
0.00 : 400820: addsd (%rax),%xmm0
array_sum.cpp:12 99.93 : 400824: add $0x8000,%rax
[text deleted]
for (int j = 0; j < N; ++j) {
for (int i = 0; i < M; ++i) {
0.07 : 40082a: cmp %rdx,%rax
0.00 : 40082d: jne 400820 <naive_sum(double const (*) [4096])+0x19>
0.00 : 40082f: add $0x8,%rdi
[text deleted]
:[gnu::noinline]
double naive_sum(const double a[][N]) {
double sum = 0.0;
for (int j = 0; j < N; ++j) {
0.00 : 400833: cmp %rcx,%rdi
0.00 : 400836: jne 400816 <naive_sum(double const (*) [4096])+0xf>
for (int i = 0; i < M; ++i) {
sum += a[i][j];
}
}
return sum;
0.00 : 400838: pop %rbp
0.00 : 400839: retq
```

```
: 000000000040083a <improved_sum(double const (*) [4096])>:
:_Z12improved_sumPA4096_Kd():
[text deleted]
:[gnu::noinline]
double improved_sum(const double a[][N]) {
0.00 : 40083a: push %rbp
0.00 : 40083b: mov %rsp,%rbp
0.00 : 40083e: lea 0x8000000(%rdi),%rdx
double sum = 0.0;
0.00 : 400845: pxor %xmm0,%xmm0
0.00 : 400849: lea 0x8000(%rdi),%rax
for (int i = 0; i < M; ++i) {
for (int j = 0; j < N; ++j) {
sum += a[i][j];
0.00 : 400850: addsd (%rdi),%xmm0
array_sum.cpp:23 99.70 : 400854: add $0x8,%rdi
[text deleted]
for (int i = 0; i < M; ++i) {
for (int j = 0; j < N; ++j) {
0.30 : 400858: cmp %rax,%rdi
0.00 : 40085b: jne 400850 <improved_sum(double const (*) [4096])+0x16>
}
:[gnu::noinline]
double improved_sum(const double a[][N]) {
double sum = 0.0;
for (int i = 0; i < M; ++i) {
0.00 : 40085d: cmp %rdx,%rdi
0.00 : 400860: jne 400849 <improved_sum(double const (*) [4096])+0xf>
for (int j = 0; j < N; ++j) {
sum += a[i][j];
}
}
return sum;
0.00 : 400862: pop %rbp
0.00 : 400863: retq
```

