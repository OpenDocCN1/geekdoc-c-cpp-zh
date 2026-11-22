

## 其他活动

如果你希望：

- 9. 纠正所有报告的错误。
- 10. 重新运行分析。

## 活动 5-2 总结

你使用注入方法创建了一个构建规范文件。注入方法相当自动，只需要对构建环境进行很少或无需更改。但是，每次项目更改时（例如，添加新源文件时），你都需要重新生成构建规范文件。

偶尔，注入方法可能会捕获执行分析不需要的命令。在首次运行静态安全分析会话时，明智的做法是检查规范文件的内容，以确保其包含预期内容。你可以使用文本编辑器删除文件中不需要的命令。

## 在 QA 环境中使用静态安全分析

一些开发人员和经理使用静态安全分析进行回归测试和指标跟踪，通常在自动化或脚本化环境中。

## 回归测试

回归测试的主要目标是跟踪项目状态，以确保在向应用程序添加代码更改时不会引入新问题。步骤可能如下：

- 1. 分析应用程序（基线）。
- 2. 进行一些源代码更改/更新。
- 3. 重新分析应用程序。这可能是每日构建的一部分。
- 4. 查找出现的新问题。

步骤 1 和 2 由开发人员作为其常规日程的一部分执行；步骤 3 和 4 用于使用 Inspector XE 的命令行版本进行回归测试，可由开发人员或质量保证工程师执行。当发现新错误时，步骤 3（重新分析等）的输出将类似于以下内容：

```
inspxe-cl -user-data-dir -dir "QA1/My Inspector XE Results - main" -report problems \
-filter-include state=New
```

示例输出：

```
Problem PI: New Error: Double free
main.cpp(14): error #12294: memory pointed by "pGlobal" was already deallocated at
(file:main.cpp line:13)
X1: Deallocation site: main.cpp(13): Function main
X2: Deallocation site: main.cpp(14): Function main: Variable Name pGlobal
```

该命令假设来自先前分析的一组结果已经可用。结果的位置会随每次分析而更改，并采用 `rxxxse` 形式，其中 `xxx` 是每次运行分析时递增的数字。`-user-data-dir` 开关将最高编号（最新）结果作为输入选择。

你可以通过过滤报告来检测新问题，以便仅报告状态为“新”的问题。然后可以轻松地将结果发送给最近更改的作者。

## 指标跟踪

项目经理可以使用指标来跟踪团队在调查分析结果方面的进度。例如，你可以跟踪一段时间内已调查或修复的问题百分比。

- 1. 开发人员使用 GUI 分析代码，在调查过程中更改检测到的问题的状态（类似于活动 5-1）。
- 2. 开发人员进行源代码更改。
- 3. 开发人员重复步骤 1 和 2。
- 4. 项目经理以比开发人员低的频率运行 Inspector XE 的命令行版本以捕获状态。
- 5. 一段时间后，经理重复步骤 4 并记录状态。他可能会使用已调查问题与未调查问题的比率作为“已调查百分比”指标。

你可以使用以下命令查找每个问题的状态：

```
inspxe-cl -r "*DEV/My Inspector XE Results - main/r001se" -report status
```

结果可能如下所示：

```
196 problem(s) found
2 Investigated
194 Not investigated
Breakdown by state:
1 Confirmed
1 Fixed
194 New
```

你可以使用 Perl 脚本或 Shell 脚本来解析结果。

活动 5-3 介绍了如何在回归测试和指标跟踪中使用静态安全分析的示例。

## 活动 5-3：回归测试

在此活动中，你将从命令行运行静态安全分析会话并跟踪结果。此活动对那些希望将静态安全分析纳入其 QA 或回归测试的人特别有用，在这些测试中，半自动化、批量驱动的测试是常态。

## 构建程序并运行分析

如果你尚未执行：

- 1. 执行活动 5-2。

- 2. 运行 Inspector 的命令行版本，请求错误报告：

```
> Linux
inspxe-cl -r "test1/My Inspector XE Results - main/r000sc"
-report problems -filter-include state=New
```

```
> Windows
inspxe-cl -r "test1/My Inspector XE Results - main\r000sc"
-report problems -filter-include state=New
```

## 隐式更改状态

- 3. 重新运行规范文件：

```
inspxe-runsc -spec-file myspec03.spec -r test3
```

这应导致所有新文件变为“未修复”。

- 4. 再次查看结果：

```
> Linux
inspxe-cl -r "test1/My Inspector XE Results - main/r001sc"
-report problems -filter-include state=New
```

```
> Windows
inspxe-cl -r "test1/My Inspector XE Results - main\r001sc"
-report problems -filter-include state=New
```

不应报告新问题。

## 添加新错误

- 5. 编辑 test.c 文件以引入新错误：

```
void test (int num)
{
    int i;
    pBuff[0] = num/i;
}
```

- 6. 清理应用程序，然后运行规范文件（Windows 用户使用 nmake）：
  make clean
  inspxe-runsc -spec-file myspec03.spec -r test3

- 7. 运行 Inspector 的命令行版本，请求检测到的问题报告：
  inspxe-cl -r 'test1/My Inspector XE Results - main/r002sc' \
  -report problems -filter-include state=New

你现在将看到“新”问题和“未修复”问题的混合。

## 活动 5-3 总结

所进行的分析是从命令行运行的，结果经过过滤，因此仅报告新问题。每次将一组结果加载到 Inspector XE 时，问题都会被分配一个状态。在第一次分析中，所有问题都被报告为新问题。当分析重新运行并重新加载到 Inspector XE 时，先前发现的问题的状态已更改为“未修复”。在回归测试中，感兴趣的是“新”问题。

## 源代码

在动手活动中使用了两个文件，main.c 和 test.c。每个源文件都有一些愚蠢且明显的错误。清单 5-4 中的 Makefile 用于活动 5-2 和活动 5-3。

## 清单 5-2：main.c

```
#include <stdio.h>
#include <stdlib.h>
extern test();
char *pBuff;
int main()
{
    int not_used;
    printf("Start of application\n");
    pBuff = malloc(100);
    test();
    free (pBuff);
    free (pBuff);
    return (int)pBuff;
}
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_185_0.png)

代码片段 Chapter5\main.c

## 清单 5-3：test.c

```
#include <stdlib.h>
void test(int num);
extern int *pBuff;
void test(int num)
{
    pBuff[0] = num;
}
```

代码片段 Chapter5\test.c

## 清单 5-4：Makefile

```
## TODO: EDIT next set of lines according to OS
## WINDOWS OS specific vars.
CC=icl
DEL=del
OBJ=.obj
# LINUX SPECIFIC, uncomment these for LINUX
# CC=icc
# DEL=rm -Rf
# OBJ=.o
## ------- DO NOT EDIT BELOW THIS LINE -------
CPFLAGS =
LFLAGS =
OBJS = main.$(OBJ) test.$(OBJ)
TARGET = main
.c.$(OBJ) :
    .c.$(CC) -c $(CPFLAGS) $<
$(TARGET).exe:$(OBJS) Makefile
    $(LD) $(LFLAGS) $(OBJS) $(LIBS) -o $@
clean:
    $(DEL) $(OBJS)
    $(DEL) $(TARGET).exe
```

代码片段 Chapter5\Makefile

## 总结

编写安全且不易受到攻击的代码非常重要。通过对源代码执行静态安全分析，你可以识别并修复许多潜在问题。许多漏洞是由常见的编程错误或标准库的误用引起的。将 Intel 编译器与 Inspector XE 结合使用是识别这些漏洞的有效方法。

第 6 章，“Where to Parallelize”，介绍了使代码并行的四步流程中的第一步。本章展示了如何识别适合并行化的代码区域。

