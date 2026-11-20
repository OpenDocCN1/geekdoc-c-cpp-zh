

## 内存消毒器 (MSan)

- 内存消毒器 (MSan) 检测从未初始化内存的读取
- 相比之下，ASan 无法检测未初始化的读取
- 目前，MSan 仅由 Clang 支持（不支持 GCC）
- 编译器对所有加载/存储进行插桩
- 使用位对位的影子映射
- 如果并非所有代码都经过插桩（因此并非所有存储都被观察到），可能会产生误报
- 约 3 到 6 倍的减速
- 约 2 到 3 倍的内存开销

- 需要在编译和链接时为 Clang 使用 -fsanitize=memory 选项启用消毒器
- 环境变量 MSAN_OPTIONS 可以设置为空格分隔的选项列表，以在运行时控制某些消毒器行为
- 某些消毒器选项包括：
  - strip_path_prefix
  - verbosity
- 例如，要将详细级别设置为 2，请使用 MSAN_OPTIONS="verbosity=2"

uninitialized_1.cpp

```
int main(int argc, char** argv) {
   int x[2];
   x[0] = 1;
   if (x[argc % 2]) {
      return 1;
   }
}
```

程序输出（截断）：

```
==22595==WARNING: MemorySanitizer: use-of-uninitialized-value
    #0 0x4a46c3 in main uninitialized_1.cpp:4:6
    #1 0x7f5d3908ffdf in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #2 0x41a77e in _start (uninitialized_1+0x41a77e)
SUMMARY: MemorySanitizer: use-of-uninitialized-value uninitialized_1.cpp:4:6 in main
Exiting
```

## 未定义行为消毒器 (UBSan)

- 未定义行为消毒器 (UBSan) 检测会导致各种未定义行为的代码
- 检测到的一些问题类型包括：
  - 使用未对齐或空指针
  - 有符号整数溢出
  - 转换到、从或在浮点类型之间转换，会导致目标溢出
  - 到达带返回值函数的末尾并带有返回值
  - 可以静态确定数组边界的越界数组索引
- 编译器使用额外检查对代码进行插桩
- 由 Clang 和 GCC 支持
- 减速在 0% 到 50% 之间变化

- 需要在编译和链接时为 Clang 和 GCC 使用 `-fsanitize=undefined` 选项启用消毒器
- 环境变量 `UBSAN_OPTIONS` 可以设置为空格分隔的选项列表，以在运行时控制某些消毒器行为
- 某些消毒器选项包括：
  - suppressions
  - strip_path_prefix
  - verbosity

### 有符号整数溢出

```
signed_integer_overflow.cpp

#include <iostream>
#include <limits>
int main() {
    int x = std::numeric_limits<int>::max();
    int y = x + 1;
    std::cout << y << '\n';
}
```

程序输出：

```
signed_integer_overflow.cpp:5:14: runtime error: signed integer
overflow: 2147483647 + 1 cannot be represented in type 'int'
-2147483648
```

invalid_shift.cpp

```
#include <iostream>
int main() {
    int x = 32678;
    int y = 1 << x;
    std::cout << y << '\n';
}
```

程序输出：

```
invalid_shift.cpp:4:12: runtime error: shift exponent 32678 is too
large for 32-bit type 'int'
0
```

## 内存泄漏消毒器 (LSan)

- 内存泄漏消毒器 (LSan) 检测内存泄漏
- 由 Clang 和 GCC 支持
- 在程序结束前几乎不增加性能开销，在程序结束时执行额外的泄漏检测检查
- 需要在编译和链接时为 Clang 和 GCC 使用 -fsanitize=leak 选项启用消毒器（或通过使用 ASan，ASan 包含 LSan 功能）
- 环境变量 LSAN_OPTIONS 可以设置为空格分隔的选项列表，以在运行时控制某些消毒器行为
- 某些消毒器选项包括：
  - strip_path_prefix
  - verbosity

### 内存泄漏

heap_buffer_overflow.cpp

```
#include <iostream>
#include <cstring>
int main() {
    char* p = new char[1024];
    std::strcpy(p, "Hello, World!\n");
    std::cout << p;
}
```

程序输出：

```
Hello, World!
===================================================================
==10786==ERROR: LeakSanitizer: detected memory leaks
Direct leak of 1024 byte(s) in 1 object(s) allocated from:
    #0 0x7faa5e0a7436 in operator new[](unsigned long) ....../.../src/libsanitizer/lsan/lsan_interceptors.cc:164
    #1 0x400894 in main memory_leak.cpp:4
SUMMARY: LeakSanitizer: 1024 byte(s) leaked in 1 allocation(s).
```

## 第 7.2.1 节

## 参考文献

- 1 Kostya Serebryany. 对您的 C++ 代码进行消毒, CppCon, 2014. 可在线访问 https://youtu.be/V2_80g0e0Mc.
- 2 Kostya Serebryany, 超越消毒器, CppCon, 2015. 可在线访问 https://youtu.be/qTkYDA0En6U.

## 第 7.3 节

## Clang-Tidy

- Clang-Tidy 是 C/C++ 的静态分析工具，是 Clang 的一部分
- 支持许多检查，这些检查考虑诸如：
  - 正确性
  - 效率
  - 可读性
  - 现代风格
- 在许多情况下可以自动修复代码
- 默认情况下，仅启用一小部分检查
- 可能不建议启用所有检查，因为许多无害的警告可能会掩盖指示严重问题的警告
- 网站：https://clang.llvm.org/extra/clang-tidy

### clang-tidy 命令

- 要生成编译命令文件（即 compile_commands.json），请向 cmake 命令添加以下选项：-DCMAKE_EXPORT_COMPILE_COMMANDS=ON
- 命令行形式如下：clang-tidy [options] [$source_file]...
- 某些选项包括：

| 选项 | 描述 |
|---|---|
| -checks=string | 指定要包含/排除的检查 |
| -p build_path | 将构建路径设置为 build_path |
| -version | 打印版本信息并退出 |
| -help | 打印帮助信息并退出 |
| -list-checks | 列出所有启用的检查并退出 |
| -fix | 应用建议的修复 |
| -fix-errors | 即使发现编译错误也应用建议的修复 |
| -warnings-as-errors=string | 将指定的警告视为错误 |

### 某些受支持的检查

- 未初始化的参数
- 解引用空指针
- 除以零
- 逃逸函数的栈内存地址
- 二元运算符的未定义结果
- 未初始化的数组下标
- 赋予未初始化的值
- 未初始化的分支条件
- 捕获未初始化值的块
- 从函数返回的未初始化值
- 不返回值的带返回值函数
- new-delete 不匹配
- 死代码（例如，死存储）
- 使用不安全的函数（例如，getpw, gets, mktemp, strcpy, strcat）
- 使用劣质随机数生成函数（例如，drand48）
- 后续幻灯片中有一些具体示例

### divide_by_zero.cpp

```
int func(int x) {
  if (!x) {
    return 1024 / x;
  } else {
    return x;
  }
}
```

### clang-tidy 输出：

```
divide_by_zero.cpp:3:15: warning: Division by zero [clang-analyzer-core.DivideZero]
            return 1024 / x;
                     ^
divide_by_zero.cpp:2:6: note: Assuming 'x' is 0
    if (!x) {
        ^
divide_by_zero.cpp:2:2: note: Taking true branch
    if (!x) {
        ^
divide_by_zero.cpp:3:15: note: Division by zero
    return 1024 / x;
                 ^
```

### new_delete_mismatch.cpp

```
int main() {
   char* p = new char[1024];
   delete p;
}
```

### clang-tidy 输出：

```
new_delete_mismatch.cpp:3:2: warning: 'delete' applied to a pointer that was allocated with 'new[]'; did you mean 'delete[]'? [clang-diagnostic-mismatched-new-delete]
 delete p;
 ^
new_delete_mismatch.cpp:2:12: note: allocated with 'new[]' here
 char* p = new char[1024];
          ^
new_delete_mismatch.cpp:3:2: warning: Memory allocated by 'new[]' should be deallocated by 'delete[]', not 'delete' [clang-analyzer-unix.MismatchedDeallocator]
 delete p;
 ^
new_delete_mismatch.cpp:2:12: note: Memory is allocated
 char* p = new char[1024];
          ^
new_delete_mismatch.cpp:3:2: note: Memory allocated by 'new[]' should be deallocated by 'delete[]', not 'delete'
 delete p;
 ^
```

### no_return.cpp

```
int func(int x) {
    if (x >= 0) {
        return 1;
    }
}
```

### clang-tidy 输出：

```
no_return.cpp:5:1: warning: control may reach end of non-void function
    [clang-diagnostic-return-type]
}
^
```

