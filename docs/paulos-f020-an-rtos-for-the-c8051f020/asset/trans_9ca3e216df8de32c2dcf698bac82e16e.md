

它执行以下操作：

- 为预期的任务切换保存任务环境。
- 如果周期间隔尚未过去（如通常情况），则设置周期间隔标志以指示正在等待周期间隔，并发出自愿任务切换。
- 但如果周期间隔已经过去（这通常是由于编程不佳，即任务本身的代码执行时间超过所需的周期间隔），则清除周期间隔标志并退出。

此类命令在任务中与 OS_PERIODIC() 或 OS_PERIODIC_A(min, sec, ms) 命令配合使用，其用法示例如下图 2-2 所示：

![](img/916e12cdc2251a7cd262f5f07fa7bd16_54_0.png)

```
OS_PERIODIC(50);
// declare task as wishing to execute every 50 ticks
// or OS_PERIODIC_A(0,0,300);;
// declare task with a periodicity of 300ms
while(1)
// repeat forever
{
....
// code to be executed every 50 ticks
....
// which should not take longer than 50 ticks
....
// 50 ticks to execute.
OS_WAITP();
// wait for the periodic interval to pass
}
```

### 图 2-2 周期性任务的部分清单

## 2.3.9 OS_WAITI(中断号：)

此系统命令由任务调用，以进入睡眠并等待中断发生。随后，就绪队列中的下一个任务将接管。如果中断永远不发生，则该任务将实际上永久睡眠。这是在 PaulOS RTOS 控制下编写中断服务例程的一种方法。中断服务例程也可以编写为独立运行，如第 2.3.15 节所述。

如有需要，此命令可以修改为允许传递另一个超时参数，以便如果中断在指定超时内未到达，任务仍可恢复执行。另一方面，超时为 0 仍会使任务永远等待中断。对 RTOS 源代码清单所需的修改将类似于 OS_WAITS 命令，操作将如下文小节 2.3.10 中所述。

此系统命令执行以下操作：

- 它设置与作为参数传递的中断号对应的位。
- 然后它调用 QSHFT 例程以启动下一个任务。

此命令使用的语法示例如下：

```
OS_WAITI(0);
// wait for an interrupt from external int 0
```

随后任务将进入睡眠或等待模式，新任务将接管。

## 2.3.10 OS_WAITS(超时) 或 OS_WAITS_A(min, sec, msec)

此系统命令由任务调用，以进入睡眠并等待来自其他任务的信号。如果信号已经存在（之前由其他任务设置或发出），则仅清除信号，任务继续运行。如果信号在指定超时期间内未到达，任务照常恢复。但是，超时数为 0 将强制任务无限期地继续等待信号。如果信号不到达，则任务永远不会恢复运行，实际上任务被终止。

此系统命令执行以下操作：

- 它首先检查信号是否已经存在。
- 如果信号存在，则清除信号标志，退出并继续运行。
- 如果信号不存在，则：
  - 它设置自身的等待信号 (SIGW) 标志。
  - 它还根据提供的参数设置等待超时变量。
  - 然后它跳转到 QSHFT 例程以启动下一个任务。

此命令使用的语法示例如下：

```
OS_WAITS(50);
// wait for a signal within 50 units or ticks, the value of the unit depends on
// the TICKTIME parameter used.
// or OS_WAITS_A(0,0,250);
// wait for a signal within 250ms
```

例如，如果在头文件中将 TICKTIME 设置为 10 毫秒，则 OS_WAITS(50) 将意味着等待信号在 500 毫秒内到达。

或者您可以使用：

```
OS_WAITS(0); // this would wait for a signal for ever
```

在两个示例中，如果信号不存在，任务将进入睡眠或等待模式，新任务将接管。

OS_WAITS_A(min, sec, msec) 是一个宏，使命令 OS_WAITS(ticks) 更加用户友好。它在 2.3.14 节中解释。

## 2.3.11 OS_WAITT(超时) 或 OS_WAITT_A(min, sec, msec)

此系统命令由任务调用，以进入睡眠并等待指定的超时周期。对于 OS_WAITT(timeout)，超时周期以单位表示，其值取决于所使用的 TICKTIME 参数。超时周期的有效值范围为 1 到 65535。值 0 保留给 OS_KILL_IT 命令，表示永久睡眠，因此不允许用于此命令。因此，OS_WAITT 系统命令在接受值之前会对参数进行所需检查。如果错误地将 0 作为超时参数给出，则它会自动更改为 1。一旦超时周期过去，发出此命令的任务将从等待队列移动到就绪队列。

此系统命令执行以下操作：

- 如果参数为 0，则将其设置为 1，以避免永久睡眠。
- 将正确的参数保存在 TTS 表中的正确位置。
- 跳转到 QSHFT 例程以启动下一个任务。

![](img/916e12cdc2251a7cd262f5f07fa7bd16_57_0.png)

此命令使用的语法示例如下：

```
OS_WAITT(60);
// Wait for a timeout for 60 units, the value of the unit depends on
// the TICKTIME parameter used.
// or OS_WAITT_A(0,1,0);
// Wait for 1 second
```

例如，如果命令 TICKTIME 设置为 10，则参考单位将是 10 毫秒，OS_WAITT(60) 将意味着等待或睡眠 600 毫秒。随后任务将进入睡眠或等待模式 600ms，新任务将接管。600ms 后，它将移动到就绪队列。

OS_WAITT_A(min, sec, msec) 是一个宏，通过以分钟、秒和毫秒（而非 tick）指定超时，使命令 OS_WAITT(ticks) 更加用户友好。它在 2.3.14 节中进一步解释。

## 2.3.12 OS_KILL_IT()

此系统命令由任务用于停止或终止任务。如前文在 OS_WAITT 中所述，这只是 OS_WAITT 命令，带有一个特殊允许的超时值 0。随后任务将被永久置于等待状态，永不恢复执行。

此系统命令执行以下操作：

- 首先，它清除任何等待信号或等待中断标志，以确保该任务绝不会重新启动。
- 然后，它将 TTS 表中的超时周期设置为 0，这是 RTOS 用于定义任何非定时任务的魔术数字。
- 然后，它将 INTVLRLD 和 INTVLCNT 设置为 0，同样意味着它不是周期性任务。
- 最后，它跳转到 QSHFT 例程以启动下一个任务。

此命令使用的语法示例如下：

```
OS_KILL_IT();
/* The task simply stops to execute (waits forever) and a new task (or main() ) would take over.*/
```

## 2.3.13 OS_DEFER()

此系统命令由任务用于将处理器时间交给另一个任务。该任务仅被放置在等待队列中，等待两个 tick，而新任务（如果就绪）恢复执行。

此系统命令执行以下操作：

- 它将 TTS 表中的超时周期设置为 2，这是 RTOS 用于描述任何非定时任务的魔术数字。
- 它将任务放置在等待队列中。
- 然后它继续进入 QSHFT 例程以启动下一个任务。

此命令使用的语法示例如下：

```
OS_DEFER();
/* The task simply stops execution and is placed in the Waiting Queue.*/
/* A new task would then take over. */
```

## 2.3.14 增强型事件等待及其他附加宏

OS_WAITT、OS_WAITS 和 OS_PERIODIC 函数可以轻松修改，使其接受以分钟、秒和毫秒（而非 tick）表示的绝对时间作为参数。这些宏（#define 语句）执行与 OS_WAITT、OS_WAITS 和 OS_PERIODIC 调用相同的功能，但它们不接受 tick 参数，而是以分钟、秒和毫秒的形式接受绝对时间值作为另外三个参数，从而使命令更加用户友好。这种差异由 _A 后缀表示（A 代表 Absolute）——例如，OS_WAITT_A(0, 0, 300) 会导致任务等待 300ms，是 OS_WAITT(x) 的绝对时间版本，其中 x 必须根据所选的 TICKTIME 值计算，以获得相当于 300ms 延迟所需的 tick 数。这些宏命令执行从绝对时间到 tick 的转换。

下表列出了可接受的可能值范围（65535 个 TICKTIMES），显示了以分钟:秒.毫秒表示的最大时间：

| TICKTIME | 范围 |
|----------|------|
| 最小 1ms | 0:00.001 到 1:05.535，步长 1ms |
| 10ms | 0:00.010 到 10:55.350，步长 10ms |
| 最大 50 ms | 0:00.050 到 54:36.750，步长 50ms |

