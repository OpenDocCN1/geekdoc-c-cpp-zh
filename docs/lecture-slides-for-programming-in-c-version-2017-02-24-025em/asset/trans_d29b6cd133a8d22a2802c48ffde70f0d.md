

## SDD 的优势

- 鼓励更好的规划，迫使设计理念得到更仔细的考虑和组织
- 允许对设计进行更严格的审查
- 捕获重要的设计决策，例如特定设计选择的理由
- 让开发团队的新成员更容易熟悉软件
- 在整个项目中提供参考点
- 促进代码重用（因为文档完善的代码更有可能被重用）
- 促进更好的软件测试（因为某些类型的测试受益于对软件设计的理解）

- 表示排序键的类型的键别名（`std::string` 的别名）
- 用于比较 `Key` 对象的比较仿函数类
- Dataset 类表示所有记录的集合
- 指定所有类接口（即，公共成员）
- Dataset 类提供：
  - 通过从输入流读取所有记录来创建数据集的构造函数
  - 以排序顺序向输出流输出所有记录的函数
- Dataset 类使用 `std::multimap<Key, std::string, Compare>`
- 允许在 O(n log n) 时间内对 n 条记录进行排序 [n 次插入，每次需要 O(log n) 时间]
- 处理 n 条记录需要 O(n) 内存
- 仅使用 C++ 标准库

- 文档是 SRS 和 SDD 的组合，并附加了一些关于测试策略的信息
- 简要介绍软件要解决的问题
- 描述要开发的每个程序和库
- 识别将要使用的任何外部软件（例如，程序或库）的部分
- 描述每个程序的用户界面（例如，CLI、GUI）
- 完全指定所使用的所有数据格式
- 描述每个程序和库的总体结构
- 识别将要使用的所有关键数据结构和算法
- 为软件的关键部分提供伪代码
- 说明软件做出的任何可能具有限制性的假设
- 指示程序和库代码将如何进行测试
- 提供任何其他可能有帮助的信息（因为上述列表并不详尽）
- 提供足够的细节，让其他人了解软件将如何结构化以及如何实现和测试

## 参考文献

- IEEE Std. 1016-2009 — 信息技术 — 系统设计 — 软件设计描述的 IEEE 标准，2009 年 7 月。
- IEEE Std. 830-1998 — 软件需求规格说明的 IEEE 推荐做法，1998 年 10 月。

## 第 7 部分

### 调试工具

### 第 7.1 节

### 调试工具

- 遗憾的是，由于代码中的错误（即 bug），软件并不总是按预期工作
- 如何以时间高效的方式修复 bug？
- 源代码级调试器是必不可少的工具
- 单步执行：一次一行源代码地逐行执行代码
- 断点：在代码的特定点暂停执行
- 监视点：当变量的值发生变化时暂停执行
- 打印变量的值

- GNU 调试器 (GDB) 是强大的源代码级调试器
- 主页：http://www.gnu.org/software/gdb
- 在大多数平台上可用（例如，Unix、Microsoft Windows）
- Unix 系统上最流行的源代码级调试器
- 允许查看程序执行时内部发生的情况，或程序在崩溃时正在做什么
- 具有源代码级调试器的所有标准功能（例如，断点、监视点、单步执行）
- gdb 命令
- 命令行用法：

```
gdb [options] executable
```

### gdb 命令

- **帮助**
- 打印帮助信息。

- **退出**
- 退出调试器。

- **运行 [arglist]**
- 启动程序（如果指定了 arglist）。

- **打印 expr**
- 显示表达式 expr 的值。

- **bt**
- 显示堆栈回溯。

- **列表**
- 输出程序当前停止位置附近的源代码行。

- break function
  在函数 *函数* 处设置断点。

- watch expr
  为表达式 *表达式* 设置监视点。

- c
  继续运行程序（例如，在断点处停止后）。

- next
  执行下一行程序代码，跳过该行中的任何函数调用。

- step
  执行下一行程序代码，进入该行中的任何函数调用。

- 命令行调试器（如 GDB）的图形前端
- 具有一些花哨的图形数据显示功能
- 所有 gdb 命令在文本窗口中可用，但也可以使用图形界面输入命令
- 主页：http://www.gnu.org/software/ddd
- ddd 命令

- 可以检测许多内存管理和线程错误
- 可以详细分析程序性能
- 主页：http://www.valgrind.org
- valgrind 命令
- valkyrie 命令（Valgrind 中 Memcheck 和 Helgrind 工具的 GUI）

### 第 7.1.1 节

### 参考文献

- 1. P. Floyd. Valgrind part 1 — introduction. Overload, 108:14–15, Apr. 2012.
- 2. P. Floyd. Valgrind part 2 — basic memcheck. Overload, 109:24–28, June 2012.
- 3. P. Floyd. Valgrind part 3 — advanced memcheck. Overload, 110:4–7, Aug. 2012.
- 4. P. Floyd. Valgrind part 4 — cachegrind and callgrind. Overload, 111:4–7, Oct. 2012.
- 5. P. Floyd. Valgrind part 5 — massif. Overload, 112:20–24, Dec. 2012.

- Kostya Serebryany. Sanitize Your C++ Code, CppCon, 2014. https://youtu.be/V2_80g0e0Mc.

## 第 8 部分

### 构建工具

### 第 8.1 节

### 构建工具

- 构建工具是用于从源代码自动创建可执行程序、库和其他构件的程序。
- 构建工具通常还提供一些基本设施，用于测试和打包构建过程生成的构件。
- 构建软件需要仔细跟踪：
  - 需要构建哪些项目，以及
  - 这些项目之间的依赖关系。
- 依赖跟踪是必要的，以便：
  - 确定必须构建项目的顺序，以及
  - 在对代码进行更改时，尽量减少需要重新构建的项目数量。
- 对于非常小的项目，手动执行构建过程可能是可行的。
- 但是，对于较大的项目，构建过程过于复杂，无法手动管理，因此需要构建工具。

### 构建工具示例

- 构建工具的一些示例包括：
  - CMake（跨平台工具）
  - GNU 构建系统（也称为 Autotools）（用于 Unix）
  - Make（用于 Unix）
  - MSBuild（用于 Microsoft Windows 下的 Microsoft Visual Studio）
  - Xcodebuild（用于 Apple Xcode）

### 第 8.2 节

### Make

- `make` 命令
- 控制从程序源文件生成可执行文件和/或其他非源文件
- 自动化构建过程的极受欢迎的工具
- 在许多平台上可用（例如，Unix、Microsoft Windows、Mac OS X）；在 Unix 系统上广泛使用
- 非常灵活
- 可以处理由数百个源文件组成的多个程序的构建，或仅由一个源文件组成的单个程序的构建
- 可用于构建几乎任何东西（即，不一定是程序）
- 例如，本课程的所有材料都使用 LaTeX 进行排版（例如，课件、幻灯片、讲义、考试），并使用 make 实用程序将 LaTeX 源代码编译为 PDF 文档
- make 最流行的实现之一是 GNU Make
- GNU Make 网站：http://www.gnu.org/software/make

- 目标是可以构建的东西，通常（但不一定）是可执行文件或目标文件等文件
- make 命令由名为 makefile 的数据文件驱动
- makefile 通常命名为 Makefile 或 makefile

- 命令行用法：
  make [options] [targets]

- targets：要构建的零个或多个目标
- options：零个或多个选项

- 默认情况下，先查找名为 makefile 的 makefile，然后查找 Makefile
- 如果未指定目标，将构建 makefile 中指定的第一个目标
- 仅构建过期的文件

- 最常见的命令行选项包括：
  -n 显示将要执行的命令，但不实际执行它们
  -f makefile 使用 makefile <makefile>

