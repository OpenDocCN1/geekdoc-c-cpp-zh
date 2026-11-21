

## 列表 1.20 静态任务钩子，OSTaskStatHook()。（续）

```
if (total > 0) {
    for (i = 0; i < 7; i++) {
        pct = 100 * TaskUserData[i].TaskTotExecTime / total;  (3)
        sprintf(s, "%3d %%", pct);
        PC_DispStr(62,  (4)
                   i + 11,
                   s,
                   DISP_FGND_BLACK + DISP_BGND_LIGHT_GRAY);
    }
}
if (total > 100000000L) {
    for (i = 0; i < 7; i++) {
        TaskUserData[i].TaskTotExecTime = 0L;
    }
}
}
```

- L1.20(1) 计算了所有任务（统计任务除外）的总执行时间。
- L1.20(2) DispTaskStat() 在屏幕的适当位置显示各个任务的统计信息，并负责将数值转换为 ASCII。此外，DispTaskStat() 还显示每个任务的名称。
- L1.20(3)
- L1.20(4) 计算并显示每个任务的百分比执行时间。

如果您已在 C:\BC45 目录中安装 Borland C/C++ v4.5x 编译器，可以使用 TEST.C 进行实验。修改 TEST.C 后，可以在 TEST 目录的命令提示符下输入 MAKETEST 来构建新的 TEST.EXE。如果您没有安装 Borland C/C++ v4.5x 编译器，或将其安装在不同的目录中，可以相应地修改 TEST.MAK、INCLUDES.H 和 TEST.LNK。

SOURCE 目录包含四个文件：INCLUDES.H、OS_CFG.H、TEST.C 和 TEST.LNK。OS_CFG.H 用于确定 µC/OS-II 配置选项。TEST.LNK 是 Borland 链接器 TLINK 的链接命令文件。

## 1.04 示例 #4

µC/OS-II 完全用 C 语言编写，并需要一些特定于处理器的代码来适应不同的处理器。这种特定于处理器的代码称为 *移植*。本书为 Intel 80x86 处理器系列提供了两个移植：Ix86L（参见第 14 章）和 Ix86L-FP（参见第 15 章）。Ix86L 用于不幸没有 FPU 的 80x86 处理器，并且到目前为止所有示例中都使用了 Ix86L。您应该注意，Ix86L 仍然可以在带有 FPU 的 80x86 处理器上运行。Ix86L-FP 允许您的应用程序使用高端 80x86 兼容处理器的浮点硬件功能。示例 #4 使用 Ix86L-FP。

在本示例中，我创建了 10 个相同的任务，每个任务每秒运行 200 次。每个任务计算一个角度（以度为单位）的正弦和余弦。每个任务计算的角度相互偏移 36 度（360 度除以 10 个任务）。每次任务执行时，它将要计算的角度递增 0.01 度。

示例 #4 的代码位于 \SOFTWARE\uCOS-II\EX4_x86L.FP\BC45 目录中。您可以打开一个 DOS 窗口并输入

```
CD \SOFTWARE\uCOS-II\Ex4_x86L.FP\BC45\TEST
```

与往常一样，要执行示例 #4，只需在命令行提示符下输入 TEST。DOS 窗口运行 TEST.EXE 程序。

大约两秒后，您应该会看到图 1.6 所示的屏幕。我在捕获屏幕截图之前让 TEST.EXE 运行了几秒钟。

示例 #4 包含 13 个任务，如图 1.6 左下角所示。在这 13 个任务中，µC/OS-II 创建了两个内部任务：空闲任务和一个确定 CPU 使用率的任务。示例 #4 创建了其余 11 个任务。

## 图 1.6 在 DOS 窗口中运行的示例 #4。

![](img/48effe1f78ef38c2e815fdb3029fd137_60_0.png)

到现在，您应该能够熟悉 TEST.C 了。示例 #4 没有引入太多新概念。然而，幕后有一些微妙之处，我将在讨论 TEST.C 中的几个项目后加以描述。列表 1.21 显示了创建 10 个相同应用程序任务的代码。

## 列表 1.21 示例 #4，TEST.C，TaskStartCreateTasks()。

```
static void TaskStartCreateTasks (void)
{
    INT8U i;
    INT8U prio;

    for (i = 0; i < N_TASKS; i++) {
        prio      = i + 1;                                    (1)
        TaskData[i] = prio;                                   (2)
        OSTaskCreateExt(Task,
                        (void *)&TaskData[i],                 (3)
                        &TaskStk[i][TASK_STK_SIZE - 1],
                        prio,
                        0,
                        &TaskStk[i][0],
                        TASK_STK_SIZE,
                        (void *)0,
                        OS_TASK_OPT_SAVE_FP);                 (4)
    }
}
```

- L1.21(1) 由于 µC/OS-II 不允许同一优先级存在多个任务，我将相同任务的优先级偏移了 1，因为任务优先级 #0 已分配给 TaskStart()。
- L1.21(2) 每个任务的任务优先级存放在一个数组中。
- L1.21(3) µC/OS-II 允许您在任务首次启动时向任务传递一个参数。该参数是一个指针，我通常将其称为 pdata（指向数据的指针）。数组中保存的任务优先级实际上是作为任务参数 pdata 传递的。
- L1.21(4) 每个任务都在执行浮点计算，我们希望告诉移植（参见第 15 章）在上下文切换期间保存浮点寄存器。

## 列表 1.22 示例 #4，TEST.C，Task()。

```
void Task (void *pdata)
{
    FP32  x;
    FP32  y;
    FP32  angle;
    FP32  radians;
    char  s[81];
    INT8U ypos;

    ypos  = *(INT8U *)pdata + 7;
    angle = (FP32)(*(INT8U *)pdata) * (FP32)36.0;
    for (;;) {
        radians = (FP32)2.0 * (FP32)3.141592 * angle / (FP32)360.0;
        x       = cos(radians);
        y       = sin(radians);
        sprintf(s, " %2d   %8.3f %8.3f   %8.3f",
                *(INT8U *)pdata, angle, x, y);
        PC_DispStr(0, ypos, s, DISP_FGND_BLACK + DISP_BGND_LIGHT_GRAY);
        if (angle >= (FP32)360.0) {
            angle = (FP32)0.0;
        } else {
            angle += (FP32)0.01;
        }
        OSTimeDly(1);
    }
}
```

- L1.22(1) 参数 pdata 指向一个包含任务优先级的 8 位整数。为了让每个任务计算不同的角度（其实这并不重要），我决定将每个任务偏移 36 度。
- L1.22(2) sin() 和 cos() 使用弧度而不是角度，因此需要进行转换。
- L1.22(3) 每个任务延迟一个时钟节拍（即 50ms），因此每个任务每秒执行 200 次。

除了在 TaskStartCreateTasks() 中指定 OS_TASK_OPT_SAVE_FP 之外，您无法从 TEST.C 中看出我们正在使用与其他示例不同的移植。事实上，在创建任务时始终指定选项 OS_TASK_OPT_SAVE_FP 可能是个好主意 [使用 OSTaskCreateExt()]，如果移植支持浮点硬件，µC/OS-II 可以在上下文切换期间采取必要措施来保存和检索浮点寄存器。这实际上是 µC/OS-II 的优点之一：您的应用程序可以在不同处理器之间移植。

要使用不同的移植（至少对于 80x86 而言），您只需更改以下文件：

## INCLUDES.H（在 SOURCE 目录中）：

而不是包含：

```
\software\uCOS-II\i8x86\bc45\os_cpu.h
```

您只需指向不同的目录：

```
\software\uCOS-II\i8x86-fp\bc45\os_cpu.h
```

## TEST.LNK（在 SOURCE 目录中）：

链接命令文件在非浮点版本中包含浮点仿真库：

```
C:\BC45\LIB\EMU.LIB
```

对于使用 FPU 的代码，需要引用硬件浮点库：

```
C:\BC45\LIB\FP87.LIB
```

## TEST.MAK（在 TEST 目录中）：

移植的目录从以下内容更改：

```
PORT=\SOFTWARE\uCOS-II\Ix86L\BC45
```

到：

```
PORT=\SOFTWARE\uCOS-II\Ix86L-FP\BC45
```

宏 C_FLAGS 中的编译器标志为浮点版本的代码包含 -f287，而在非浮点版本中则省略它。

## 实时系统概念

实时系统的特点是，如果系统的逻辑正确性和时序正确性属性未得到满足，将导致严重后果。实时系统分为两种类型：软实时和硬实时。在软实时系统中，系统会尽快执行任务，但任务不必在特定时间完成。在硬实时系统中，任务不仅必须正确执行，而且必须按时执行。大多数实时系统兼具软性和硬性要求。实时应用涵盖广泛领域，但大多数实时系统都是嵌入式系统。嵌入式系统是内置于系统中的计算机，用户不将其视为计算机。以下列表显示了几个嵌入式系统示例。

- 过程控制
  - 食品加工
  - 化工厂
- 汽车
  - 发动机控制
  - 防抱死制动系统
- 办公自动化
  - 传真机
  - 复印机
- 计算机外设
  - 打印机
  - 终端
  - 扫描仪
  - 调制解调器
- 通信
  - 交换机
  - 路由器
- 机器人
- 航空航天
  - 飞行管理系统
  - 武器系统
  - 喷气发动机控制
- 家用
  - 微波炉
  - 洗碗机
  - 洗衣机
  - 恒温器

实时软件应用程序通常比非实时应用程序更难设计。本章描述了实时概念。

