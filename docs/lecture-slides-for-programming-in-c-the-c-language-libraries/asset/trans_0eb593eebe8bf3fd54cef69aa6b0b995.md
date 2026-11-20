

### stack_address_escape.cpp

```cpp
int* p;

void test() {
    int x = 42;
    p = &x;
}
```

> stack_address_escape.cpp:6:1: 警告：与局部变量 'x' 关联的栈内存地址在返回给调用者时仍被全局变量 'p' 引用。这将是一个悬空引用 [clang-analyzer-core.StackAddressEscape]
>
> stack_address_escape.cpp:6:1: 注释：与局部变量 'x' 关联的栈内存地址在返回给调用者时仍被全局变量 'p' 引用。这将是一个悬空引用

### undefined_operand.cpp

```cpp
int test() {
    int x;
    return x + 1;
}
```

```
undefined_operand.cpp:3:11: warning: The left operand of '+' is a
        garbage value [clang-analyzer-core.UndefinedBinaryOperatorResult]
    return x + 1;
         ^
undefined_operand.cpp:2:2: note: 'x' declared without an initial value
    int x;
    ^
undefined_operand.cpp:3:11: note: The left operand of '+' is a garbage
        value
    return x + 1;
         ^
```

## Section 7.3.1

### References

Daniel Jasper, 使用 Clang Tidy 保持代码健壮, Meeting C++, 柏林, 德国, 2015年12月4–5日。可在线查阅 https://youtu.be/nzCLcfH3pb0.

## Section 7.4

### Valgrind

- 可以检测许多内存管理和线程错误
- 可以详细分析程序
- 主页：http://www.valgrind.org
- valgrind 命令
- valkyrie 命令（Valgrind 中 Memcheck 和 Helgrind 工具的 GUI）

## Section 7.4.1

### References

- 1. P. Floyd. Valgrind 第1部分 — 简介。Overload, 108:14–15, 2012年4月。
- 2. P. Floyd. Valgrind 第2部分 — 基本 memcheck。Overload, 109:24–28, 2012年6月。
- 3. P. Floyd. Valgrind 第3部分 — 高级 memcheck。Overload, 110:4–7, 2012年8月。
- 4. P. Floyd. Valgrind 第4部分 — cachegrind 和 callgrind。Overload, 111:4–7, 2012年10月。
- 5. P. Floyd. Valgrind 第5部分 — massif。Overload, 112:20–24, 2012年12月。

## Section 7.5

### Gcov and LLVM Cov

### Gcov

- Gcov 是代码覆盖率分析工具
- 可以获取每行代码执行次数的基本统计信息
- 可用作提高代码效率的指南或发现程序中未经测试的部分
- GCov 是 GCC 的一部分
- 可与 GCC 或 Clang 编译器配合使用
- 为了为 GCov 生成数据，运行的程序必须经过适当插桩
- 编译器对代码进行插桩以：统计每行代码执行的次数，并在程序终止时将此信息写入数据文件
- 运行程序时，生成覆盖率数据文件
- 然后可以使用 Gcov 处理和显示覆盖率数据文件
- 网站：https://gcc.gnu.org/onlinedocs/gcc/Gcov.html

- LLVM 提供名为 llvm-cov 的程序，功能与 GCov 类似
- llvm-cov 的 gcov 子命令与 gcov 具有非常相似的接口
- 因此，此处仅详细考虑 Gcov 的情况
- 网站：http://llvm.org/docs/CommandGuide/llvm-cov.html

- 为每个需要代码覆盖率信息的程序构建
- 必须使用 GCC 或 Clang 的 --coverage 选项进行编译和链接
- 编译期间生成的每个目标文件都会生成一个块图描述（.gcno 扩展名）文件，并放置在与相应目标文件相同的目录中
- 为每个需要覆盖率信息的程序运行一次或多次
- 程序退出时，与程序关联的每个目标文件都会生成一个计数（.gcda 扩展名）文件
- 如果输出文件不存在，则创建文件
- 如果输出文件已存在，则将统计信息添加到现有统计信息中
- 即，数据文件中维护的统计信息是累积的

- 运行 gcov 程序以格式化数据以供显示
- gcov 为 sourcefile.cpp 生成 sourcefile.gcov（或此名称的转换版本）
- 优化和内联函数可能导致覆盖率统计中出现奇怪的行为
- 例如，优化可能导致多行代码合并在一起，这将导致受影响行出现异常结果

### example_main.cpp

```cpp
#include <iostream>
#include <cstdlib>
double signum(double x);
int main(int argc, char** argv) {
  if (argc < 2) {
    return 1;
  }
  double x = std::atof(argv[1]);
  std::cout << signum(x) << '\n';
}
```

### example_signum.cpp

```cpp
double signum(double x) {
  if (x > 0) {
    return 1.0;
  } else if (x < 0) {
    return -1.0;
  } else {
    return 0.0;
  }
}
```

### 示例：构建并运行程序并运行 Gcov

使用 GCC 构建示例程序 example，确保编译和链接时都使用 --coverage 选项；例如，使用如下命令序列：

```
g++ -c --coverage example_main.cpp
g++ -c --coverage example_signum.cpp
g++ -o example example_main.o example_signum.o --coverage
```

按如下方式两次运行示例程序 example：

```
example
example 1.0
```

由于示例程序运行了两次，统计信息累积自两次程序运行

运行 Gcov；例如，使用如下命令：

```
gcov example_main.o example_signum.o
```

查看生成的 .gcov 文件

### example_main.cpp.gcov

```
--  0:Source:example_main.cpp
--  0:Programs:2
--  1:#include <iostream>
--  2:#include <cstdlib>
--  3:double signum(double x);
--  2: 4:int main(int argc, char** argv) {
--  2: 5:   if (argc < 2) {
--  1: 6:     return 1;
--  --  7:   }
--  1: 8:   double x = std::atof(argv[1]);
--  1: 9:   std::cout << signum(x) << '\n';
--  7: 10:}
```

### example_signum.cpp.gcov

```
--  0:Source:example_signum.cpp
--  0:Programs:2
--  1:double signum(double x) {
--  1: 2:   if (x > 0) {
--  1: 3:     return 1.0;
#####: 4:   } else if (x < 0) {
#####: 5:     return -1.0;
--  6:   } else {
#####: 7:     return 0.0;
--  8:   }
--  9:}
```

- Lcov 是 Gcov 的图形化前端
- 从多个源文件收集 Gcov 数据并创建包含带有覆盖率信息注释的源代码的 HTML 页面
- 还提供便于导航的概览页面
- Lcov 支持语句、函数和分支覆盖率测量
- 网站：http://ltp.sourceforge.net/coverage/lcov.php

- 使用 GCC 或 Clang 构建项目，并确保编译和链接时使用 `--coverage` 选项，如之前的 Gcov 示例所示
- 运行程序以收集覆盖率数据，如之前的 Gcov 示例所示
- 使用 Lcov 处理覆盖率数据；例如，使用如下命令：
  `lcov --capture --directory . --output-file coverage.info`
- 使用 genhtml 生成 HTML 输出；例如，使用如下命令：
  `genhtml coverage.info --output-directory output`
- 在浏览器中查看；例如，使用如下命令：
  `firefox output/index.html`

### LCOV - 代码覆盖率报告

当前视图：顶级 - gcov - example_main.cpp（源代码 / 函数）
测试：coverage.info
日期：2017-07-30

| | 命中 | 总计 | 覆盖率 |
|---|---|---|---|
| 行: | 6 | 6 | 100.0 % |
| 函数: | 3 | 3 | 100.0 % |

```
: #include <iostream>
: #include <cstdlib>
: double signum(double x);
2 : int main(int argc, char** argv) {
2 :   if (argc < 2) {
1 :     return 1;
:   }
1 :   double x = std::atof(argv[1]);
1 :   std::cout << signum(x) << '\n';
7 : }
```

生成者：LCOV 版本 1.10

### LCOV - 代码覆盖率报告

当前视图：顶级 - gcov - example_signum.cpp（源代码 / 函数）
测试：coverage.info
日期：2017-07-30

| | 命中 | 总计 | 覆盖率 |
|---|---|---|---|
| 行: | 3 | 6 | 50.0 % |
| 函数: | 1 | 1 | 100.0 % |

```
1 : double signum(double x) {
2 :     if (x > 0) {
3 :         return 1.0;
4 :     } else if (x < 0) {
5 :         return -1.0;
6 :     } else {
7 :         return 0.0;
8 :     }
9 : }
```

生成者：LCOV 版本 1.10

