

## Scan-Build

Scan-build 悄悄地用它自己的 Clang 代用编译器替换了你的编译器，该编译器会查找代码中的各种问题。

- 是 LLVM 项目的一部分
  (https://clang-analyzer.llvm.org/scan-build.html)
- 它是一个 Perl 脚本，因此在 Windows 上你需要先安装 Perl。
- scan-build 将你的常规构建命令作为参数。

如果我用 GCC 构建以下程序，它不会报错。

```
int main() {
    int array[3] = { 10, 11, 12 };
    printf( "array[4] = %i\n", array[4] );
    return 0;
}
```

我们可以让 scan-build 仔细检查它，以帮助找到错误。

```
$ scan-build gcc main.c
scan-build: Using '/usr/lib/llvm-8/bin/clang' for static analysis
main.c:5:2: warning: 2nd function call argument is an uninitialized value
    printf( "array[4] = %i\n", array[4] );
    ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
1 warning generated.
scan-build: 1 bug found.
scan-build: Run 'scan-view /tmp/scan-build-2019-09-12-154652-2274-1' to examine bug reports.
```

### 错误摘要

文件：main.c
警告：第 5 行，第 2 列
第 2 个函数调用参数是未初始化的值

### 带注释的源代码

按“2”查看键盘快捷键

显示分析器调用

```
#include <stdio.h>

int main() {
  int array[3] = { 10, 11, 12 };
  printf("array[4] = %i\n", array[4]);

  return 0;
}
```

图 8.1. Scan-view 可以输出报告以供交互式 Web 浏览器查看。

对于 Xcode 用户，你不需要使用命令行 - Clang 静态分析器已直接集成到 IDE 中，并对代码中的问题提供非常丰富的内联面包屑路径可视化。参见 https://clang-analyzer.llvm.org/。

## Cppcheck

Cppcheck https://github.com/danmar/cppcheck 是 Daniel Marjamäki 开发的免费软件，提供了一个非常快速的 GUI 工具来分析你的代码。

- 对 C 和 C++ 进行静态分析，包括一些模板支持。
- 既有 GUI 也有命令行工具。
- 也在大多数仓库中（apt-get、Homebrew 等）。
- 在源代码文件或目录上运行 cppcheck。

```
$ cppcheck main.c
Checking main.c ...
[main.c:5]: (error) Array 'array[3]' accessed at index 4, which
is out of bounds.
$
```

![](img/e8c4aeb22c450579dda99eec88c7a48b_85_0.png)

数组 'array[3]' 在索引 4 处被访问，该索引超出范围。

```
#include <stdio.h>

int main() {
    int array[3] = {10, 11, 12};
    printf("array[4] = %d\n", array[4]);
    return 0;
}
```

图 8.2. Cppcheck 还提供一个交互式 GUI 程序，帮助突出显示代码中的问题。

## Clang-Tidy

Clang-tidy (https://clang.llvm.org/extra/clang-tidy/) 是 LLVM 项目的另一个非常好的 linter。它还可以用于检查代码风格是否符合特定指南。它集成到一些 IDE 中，以在其发现违反其规则集的行上提供源代码内的警告和错误。

```
$ clang-tidy my_src/* -- -Imy_include/ -DMY_DEFINES > tidy_output.txt
```

![](img/e8c4aeb22c450579dda99eec88c7a48b_86_0.png)

Clang-tidy 会发现典型的 linter 问题。

- 你可以删除的死代码和未使用的变量。
- 可能发生除以零的代码。
- 可以用大小受限的等价物替换的不安全字符串复制。
- 向函数传递未初始化的参数。
- 带有错误假设的逻辑分支和循环 - "错误路径"。
- 使用未知的类型名（我经常写 export 而不是正确的 C 关键字 extern）。
- 使用容易出错的代码结构。
- Clang-tidy 经常发现其他 linter 未发现的问题。

Clang-tidy 还可以使用 `-checks=` 参数指定的一组符合性标准来检查代码。在检查选项前可选的短横线会移除一组检查。你的团队可能决定使用 Google 编码规范。以下命令移除所有默认检查，并添加所有 Google 检查：

```
clang-tidy -checks=-*,google-* my_src/* -- -Imy_include/
```

## 9 使用 AFL 进行模糊测试

![](img/e8c4aeb22c450579dda99eec88c7a48b_88_0.png)

```
american fuzzy lop 2.52b (test_ppm_fuzz)
process timing
    run time : 0 days, 0 hrs, 10 min, 53 sec
    last new path : 0 days, 0 hrs, 10 min, 48 sec
    last unique crash : none seen yet
    last unique hang : none seen yet
cycle progress
    now processing : 5* (29.41%)
    speed : 0 (0.00%)
stage progress
    now trying : bitflip 1/1
    stage execs : 391k/3.8M (10.16%)
    total execs : 453K
    exec speed : 621.1/sec
fuzzing strategy yields
    bit flip : 1/348, 0/2380, 0/2810
    byte flip : 3/350, 0/102, 0/146
    arithmetics : 3/9542, 0/5525, 0/1899
    known ints : 0/726, 0/3522, 0/5599
    dictionary : 0/0, 0/0, 0/287
    havoc : 5/23.6k, 0/832
    trim : 0.04%/2025, 46.94%
overall results
    cycles done : 0
    total paths : 17
    uniq crashes : 0
    uniq hangs : 0
map coverage : 0.04% / 0.05%
count coverage : 1.24 bits/tuple
findings in depth
    favored paths : 7 (41.18%)
    new edges on : 7 (41.18%)
    total crashes : 0 (0 unique)
    total tmouts : 0 (0 unique)
path geometry
    levels : 4
    pending : 7
    pend fav : 8
    own finds : 11
    imported : n/a
    stability : 100.00%
[cpu000: 20%]
```

图 9.1. American Fuzzy Lop 基于一组示例输入图像对我的 PPM 读取器/写入器代码进行模糊测试。它构建了一个崩溃重现案例文件夹。

## 模糊测试及为何应使用它

模糊测试是一种自动化测试过程，用于强化或防弹化你的代码，以优雅地验证和处理无效输入。它对于不内存安全的语言（如 C 和 C++）最有用，这些语言容易出现程序员错误。

模糊测试使用一个称为 **模糊测试工具** 的程序，它生成输入数据的随机变体并将其抛给你的代码，并报告它能导致的每个唯一崩溃。请注意，它还会将断言触发报告为崩溃 - 因此如果你使用断言向用户报告错误输入，那么你需要优雅地处理这些情况。

我们使用模糊测试来捕获任何未处理或意外的 **边缘情况**。使用真实测试人员这样做既费力又容易出错。一些模糊测试工具使用遗传算法创建看起来有效的输入代际，以更深入地探索程序的路径。这也使模糊测试在 **安全强化** 你的代码以应对故意恶意输入方面具有价值。

### 如何使用模糊测试工具

一般过程如下：

- 1. 将你想要测试的函数构建成一个小程序，其中输入可以由文件表示。

```
int main( int argc, char** argv ) {
    const char* file_in = "in.ppm";
    const char* file_out = "out.ppm";
    if (argc > 1) { file_in = argv[1]; }
    if (argc > 2) { file_out = argv[2]; }

// I want to test this function that reads an image
struct image_t my_image = ppm_read( file_in );
if ( !my_image.ptr ) {
    fprintf( stderr, "ERROR: could not read image '%s'\n", file_in );
    return 1;
}

// ...and I'll secondarily make sure the writer works afterwards
bool success = ppm_write( file_out, my_image );
if ( !success ) {
    fprintf( stderr, "ERROR: could not write image '%s'\n", file_out );
    return 1;
}

free( my_image.ptr );

return 0;
}
```

- 2. 给模糊测试工具一个包含 *小型* 有效示例输入文件的文件夹。
  例如，我们可以创建一些小测试图像，它们仍然足够大，可以生成多个随机变体。我制作了一组 8x8 像素的外星人入侵者，以及一些不同大小和颜色的图像。

![](img/e8c4aeb22c450579dda99eec88c7a48b_90_0.png)

  - fuzzer_inputs/8x8invader0.ppm
  - fuzzer_inputs/8x8invader1.ppm
  - fuzzer_inputs/8x8invader2.ppm
  - ...
  - fuzzer_inputs/16x16letter_a.ppm
  - ...

- 3. 安装 American Fuzzy Lop (AFL) 模糊测试工具。网站：http://lcamtuf.coredump.cx/afl/ 或在 Google 的 GitHub 上 https://github.com/google/AFL。在 Ubuntu 上，你可以从仓库安装：

```
sudo apt-get install afl
```

- 4. 使用 afl-gcc 或 afl-clang 替代 gcc 或 clang 对你的程序进行干净编译（例如 make clean && make all）。最好给模糊测试构建一个不同于常规构建的文件名：

```
afl-gcc -g -o test_ppm_fuzz main.c my_ppm_stuff.c -I ./
```

- 5. 使用 afl-fuzz 运行你的程序：

```
afl-fuzz -i fuzzer_inputs/ -o fuzzer_outputs/ -- ./test_ppm_fuzz @@
```

模糊测试工具将在我们创建的目录中查找示例输入文件，并创建一个名为 fuzzer_outputs/ 的新目录，用于存放它生成的导致程序崩溃的任何输入文件。-- 分隔符将模糊测试工具及其参数与你的程序及其参数分开。

如果你通常以文件名作为参数运行程序（如我们在示例代码中所做），例如 ./test_ppm the_test_file.ppm，那么 afl-fuzz 将在上面命令中 @@ 出现的位置提供正确的文件名。你需要发送给程序的任何其他命令行参数放在末尾。

AFL 可能会警告一些系统设置。如果你不想按照说明处理，则可以抑制这些警告。将以下内容放在同一行上。

```
AFL_EXIT_WHEN_DONE=1 AFL_I_DONT_CARE_ABOUT_MISSING_CRASHES=1 AFL_SKIP_CPUFREQ=1 afl-fuzz -i fuzzer_inputs/ -o fuzzer_outputs/ -- ./test_ppm_fuzz @@
```

