

![](img/6cf231bd95f5ddb5207149d4a602ff55_395_0.png)

图 12-19: 使用 Intel 编译器的结果

Amplifier XE 已识别出仍有更多优化工作可以探索。由于本章主要关于使用 Amplifier XE，此处将不再继续优化工作。如果您想考虑一些更多优化技术，请参阅第 4 章，“生成优化代码。”

## 活动 12-4：优化应用程序

在此活动中，您将修复活动 12-3 中识别的硬件问题。在前两部分中，通过修改代码实现优化。在最后一部分，通过使用 Intel 编译器自动实现优化。您可以在 Linux 或 Windows 上运行此活动。

### 实现循环交换

- 1. 将清单 12-3 的内容复制到名为 swapped.cpp 的文件中。
- 2. 交换三个嵌套循环，使顺序如下：

```
// do the matrix calculation c = a * b
for (i = 0; i < N; i++) {
    for (k=0; k<N; k++) {
        for (j=0; j<N; j++) {
            c[N*i+j] += a[N*i+k] * b[N*k+j];
        }
    }
}
```

- 3. 生成 swapped.cpp:

### LINUX

```
g++ swapped.cpp -g -O2 -o swapped.exe
```

### WINDOWS

```
cl swapped.cpp /Zi /O2 -o swapped.exe
```

- 4. 确保“项目属性”页面指向 swapped.exe。
- 5. 启动新的 Amplifier XE 分析并选择“常规勘探”（遵循与活动 12-3 第 4 步相同的说明）。
- 6. 按“开始”按钮启动分析。
- 7. 分析完成后，查看摘要窗口。应有粉色高亮的字段。（结果可能会有所不同，具体取决于您运行的 PC。您甚至可能发现结果中没有高亮字段。）
- 8. 浏览到“自底向上”视图并找到最大热点。
- 9. 通过双击热点导航到源代码，并确认摘要页面中的硬件问题与该行相关联。

### 使用 SSE 指令加速代码

- 10. 将清单 12-3 的内容复制到名为 sse.cpp 的文件中。
- 11. 使用清单 12-4 中的代码替换 main 函数。
- 12. 生成 sse.cpp:

### LINUX

```
g++ sse.cpp -msse3 -g -O2 -o sse.exe
```

### WINDOWS

```
cl sse.cpp /Zi /O2 -o sse.exe
```

- 13. 重复步骤 4 至 9，查看 sse.exe。

### 使用 Intel 编译器

- 14. 使用 Intel 编译器重新生成原始 matrix.cpp（您在此活动第 1 步中创建的文件）:

### LINUX

```
icc matrix.cpp -g -O2 -o intel.exe
```

### WINDOWS

```
icl matrix.cpp /Zi /O2 -o intel.exe
```

- 15. 重复步骤 4 至 9，查看 intel.exe。

## 使用 Amplifier XE 的其他工具

像所有优秀的医生一样，您会希望使用一系列仪器来帮助诊断不健康的应用程序。Amplifier XE 的仪器包包括：

- 预定义分析类型
- 视图点
- APIs
- 命令行界面
- 上下文相关的帮助和基于 Internet 的资源

### 使用预定义分析类型

您已经看到，可以从轻量级热点分析中收集时钟滴答、已退休指令数和 CPI。您还使用常规勘探分析来发现代码中的问题。要对程序进行更详细的检查，可以使用其他预定义分析类型之一。

CPU 可以生成数百种不同类型的事件。使用 Amplifier XE 的预定义分析类型可以免去选择正确事件的麻烦。表 12-6 显示了可用的分析类型。

表 12-6：用于 CPU 架构级分析的预定义分析类型

| 分析 | 描述 |
|---|---|
| 常规勘探 | 作为高级分析的起点，识别并定位影响性能的最重要的硬件问题 |
| 内存访问 | 识别内存访问问题影响性能的位置 |
| 周期和微操作 | 识别微操作流问题影响性能的位置 |
| 带宽 | 识别内存带宽问题影响性能的位置 |
| 带宽细分 | 识别内存带宽问题影响性能的位置；事务被细分为读取和写回 |
| 前端调查 | 识别前端问题影响性能的位置 |
| 自定义设计 | 使您能够基于任何预定义类型创建自己的分析类型 |

### 使用视图点

Amplifier XE 有多种不同的视图点，表示分析结果。当前视图点的名称显示在结果选项卡中，紧跟在分析类型名称之后。图 12-20 显示了视图点菜单，您可以通过单击扳手图标来访问。

![](img/6cf231bd95f5ddb5207149d4a602ff55_398_0.png)

### 图 12-20：更改视图点

有时在不同视图点之间切换是有价值的。例如，在常规勘探视图点中，您可能希望通过切换到硬件事件计数视图点来查看实际事件计数。图 12-21 显示了此类视图点的摘要页面。在不同视图点中，Amplifier XE 使用现有数据但以不同布局呈现。在切换视图点时，不会丢失数据也不需要重新采样。

![](img/6cf231bd95f5ddb5207149d4a602ff55_398_1.png)

### 图 12-21：硬件事件计数视图点

### 使用 APIs

Amplifier XE 有多个 API，您可以将其插入程序以控制分析。表 12-7 列出了在进行基于事件的分析时常用的一些 API。还有一些其他用户模式 API 可用，它们已在前面的章节中描述过。

表 12-7：支持的 APIs

| 暂停/恢复 API | 描述 |
|---|---|
| __itt_pause | 插入暂停命令，使应用程序继续运行但不收集分析信息。 |
| __itt_resume | 插入恢复命令，使应用程序继续运行并收集分析信息。 |
| 帧 API | |
| __itt_domain_create | 创建一个域以保存帧数据。您可以创建多个域，以帮助在 GUI 中将数据分离到不同的分组中。 |
| __itt_frame_begin_v3 | 标记帧的开始。 |
| __itt_frame_end_v3 | 标记帧的结束。 |

> 撰写本文时，某些 API 名称正在更名。如果在使用 API 示例时出现未解析的外部符号，请查看头文件 <Amplifier XE install dir>/include/ittnotify.h 或查看在线文档。

您可以使用暂停和恢复 API 分别从被测试应用程序内部打开和关闭数据收集。帧 API 用于测量两个标记（或帧）之间的时间。当您想要获取源代码中两个位置之间的准确计时信息时，请使用帧 API。

### 暂停和恢复 API

清单 12-1 使用 __itt_pause() 和 __itt_resume() 函数分别暂停和恢复数据收集。代码由两个函数 LoopOne() 和 LoopTwo() 组成。这些函数的内容不重要；它们只是添加以使示例在分析时运行足够长。__ITT_PAUSE 和 __ITT_RESUME 用户定义宏用于根据是否定义 USE_API 宏来包含和排除代码中的 API。

### 清单 12-1：使用暂停和恢复 API 的示例

```
#include <stdio.h>
#define USE_API
#ifdef USE_API
#include "ittnotify.h"
#define ITT_PAUSE __itt_pause()
#define ITT_RESUME __itt_resume()
#else
#define ITT_PAUSE
#define ITT_RESUME
#endif
int LoopTwo()
{
    int i;
    for (i = 0; i < 10000000; i++);
    return i;
}
int LoopOne(int i)
{
    i++;
    if (i > 50)
        return i;
    for (int j = 0; j < 10000000; j++);
    return LoopOne(i);
}
int main(int argc, char * argv[])
{
    int a,b;
    ITT_PAUSE; // start paused
    a = LoopOne(0);
    printf("LoopOne Returns %d\n",a);
    ITT_RESUME; // collect data
    b = LoopTwo();
    printf("LoopTwo Returns %d\n",b);
    ITT_PAUSE; // pause data collection
    return a + b;
}
```

如果您尝试生成此代码，必须添加 libittnotify.lib，您可以在 Amplifier\lib32 或 Amplifier\lib64 文件夹中找到它。如果您正在生成 64 位应用程序，请使用 lib64 版本；否则，请使用 lib32 版本。

您可以使用暂停和恢复 API 来减少收集的数据量。表 12-8 显示了使用和不使用暂停/恢复时收集的数据总大小。

