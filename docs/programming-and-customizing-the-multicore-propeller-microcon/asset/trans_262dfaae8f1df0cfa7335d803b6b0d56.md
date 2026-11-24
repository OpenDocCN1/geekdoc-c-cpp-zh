

![](img/f49ac5502ff0e4268887508723e34748_104_0.png)

图 3-16 PASD 环境。

## 多处理问题的调试工具

本节记录了一个对象的开发过程，该对象在单独的 cog 中管理计时进程，并利用前一节介绍的软件包在各个阶段进行测试和调试。为了保持示例程序简短，计时对象将只跟踪分钟、秒和毫秒。可从 http://obex.parallax.com 获取提供完整日历信息的该对象的扩展版本。

## 使用 Parallax Serial Terminal 进行开发

前一章和本章中较早的示例利用了 Parallax Serial Terminal 对象，使 Propeller 芯片能够与运行在 PC 上的 Parallax Serial Terminal 软件进行通信。因此，Parallax Serial Terminal 对象和软件在对象开发的各个阶段进行快速测试方面的实用性已经得到证明。本节将扩展这些示例，并使用 PST Debug LITE 对象，该对象具有用于设置断点和显示变量值列表的方法调用。

## 步骤 1：在同一 Cog 中测试

假设你的 Propeller 应用程序需要一个对象，在一系列事件发生时生成分钟、秒和毫秒的定期时间戳，而对 http://obex.parallax.com 的快速扫描未找到任何合适的候选对象。何不尝试从头编写一个时间戳对象呢？入门的一种方法是测试并确保计数代码能够获得分钟、秒和毫秒的正确序列。

Test Time Counting.spin 使用 PST Debug LITE 对象的功能来验证代码是否按正确顺序计数时间增量。该对象尚未具有毫秒计数功能；它只是在 Spin 中尽可能快地运行。该对象在 OBJ 块中声明 PST Debug LITE 并为其赋予昵称 debug。在 TimerMs 方法开头，debug.Style(debug#COMMA_DELIMITED) 配置 PST Debug LITE 以显示逗号分隔样式。由于 PST Debug LITE 实际上只是带有一些附加功能的 Parallax Serial Terminal 对象，因此其 Start 方法的调用方式与 Parallax Serial Terminal 对象的 Start 方法相同。Test Time Counting.spin 使用 debug.Start(115200)。在 TimerMs 方法的 repeat 循环末尾附近，debug.KeyCheck 检查 PST Debug LITE 对象的串行接收缓冲区，以查明 Parallax Serial Terminal 是否发送了在其 Transmit 窗格中输入的字符。如果 Propeller 芯片从 Parallax Serial Terminal 接收到字符，则 debug.Vars(@m, String("long m, s, ms")) 方法调用会传递 m 变量的地址，以及以 m 变量开头的变量声明的字符串副本。

```
" Test Time Counting.spin
" First test of timestamp code verifies proper counting sequence.

CON
  _clkmode = xtal + pll16x    ' Crystal and PLL settings
  _xinfreq = 5_000_000         ' 5 MHz crystal x 16 = 80 MHz

OBJ
  debug : "PST Debug LITE"     ' Debug object

VAR
  long m, s, ms                ' Timekeeping variables

PUB TimerMs
  debug.Style(debug#COMMA_DELIMITED) ' Configure debug display
  debug.Start(115200)          ' Start debug cog

repeat                         ' Infinite loop
  ms++ ' Add 1 to millisecond count
  if ms == 1000 ' If milliseconds = 1000
    ms := 0 ' Set milliseconds to 0
    s++ ' Increment seconds
  if s == 60 ' If seconds = 60
    s := 0 ' Set seconds to 0
    m++ ' Increment minutes
  if m == 60 ' If minutes = 60
    m := 0 ' Set minutes to 0
  ' If key pressed, display variable list
  if debug.KeyCheck
    debug.Vars(@m, String("long m, s, ms"))
```

由于 PST Debug LITE 对象已配置为显示逗号分隔列表，因此对 debug.Vars 的调用会产生图 3-17a 所示的变量列表。加载代码并将光标放在 Parallax Serial Terminal 的 Transmit 窗格中后，快速按几个键来检查时间戳结果，效果令人鼓舞。图 3-17b 中的显示是通过对代码进行一些修改获得的，以验证变量值是否按正确顺序回绕和递增。

![](img/f49ac5502ff0e4268887508723e34748_106_0.png)

图 3-17a 使用 Parallax Serial Terminal 显示变量。

![](img/f49ac5502ff0e4268887508723e34748_107_0.png)

图 3-17b（续）

- 在尝试本节中的示例程序之前，请取消选中 Parallax Serial Terminal 的 Echo On 复选框。

修改后的 Test Time Counting 2.spin 代码将 m、s 和 ms 变量初始化为 995、59 和 10，并将 repeat 循环从无条件循环更改为 8 次重复。if Debug.KeyCheck 条件已被注释掉，Debug.Vars 方法调用被减少缩进，使其成为 repeat 循环块的一部分，但不属于其前面的任何 if 条件。通过这些修改，它显示序列中的八个步骤，从 10 分钟 59 秒 996 毫秒到 11 分钟 0 秒 3 毫秒。

```
' Test Time Counting 2.spin
...
debug.Start(115200)     ' Start debug cog
ms := 995               ' **Add
s := 59                 ' **Add
m := 10                 ' **Add
repeat 8                ' ** Modify to 8 reps
  ms++                  ' Add 1 to millisecond count
' ...
if m == 60              ' If minutes = 60
  m := 0                ' Set minutes to 0
'if debug.KeyCheck      '**Comment
debug.Vars(@m, String("long m, s, ms")) '**Outdent
```

## 步骤 2：在另一个 Cog 中建立精确时间基准

既然我们知道计数序列是正确的，开发过程中的下一步可能涉及建立和测试 1 毫秒时间基准。“错误循环间隔代码”部分解释了 waitcnt(clkfreq/1000 + cnt) 对于计时应用程序来说不够精确，因为它没有考虑循环中其他指令可能需要多长时间。该部分还介绍了用于精确计时的同步延迟代码。以下是同步计时循环的一个变体：

```
t := cnt                ' Current clock counter
dt := clkfreq/1000      ' Ticks in 1 ms
repeat                  ' Infinite loop
  waitcnt(t+=dt)        ' Wait for the next ms
' ...
```

在进入 repeat 循环之前，计时代码使用 t := cnt 将 cnt 寄存器的当前值复制到 t 变量。请记住，cnt 寄存器随每个时钟滴答递增，因此 t := cnt 将该时刻的时间复制到 t 变量中。接下来，代码将时间增量 clkfreq/1000 复制到名为 dt 的时间间隔变量。在循环内部，waitcnt(t+=dt) 将 dt（即 1 ms 中的滴答数）添加到先前记录的 t 值，然后 waitcnt 等待直到 cnt 寄存器达到该时间。下次循环重复时，它再次将 1 ms 中的时钟滴答数添加到 t 的先前值，然后等待 cnt 寄存器达到这个下一个值。只要循环中的其他命令执行时间不超过 1 ms，此技术就能确保 1 毫秒时间基准得到维持，即使循环中的其他命令可能需要不同的时间来执行。

## 步骤 3：在另一个 Cog 中测试计时代码

“错过 waitcnt 船的代码”部分演示了，如果循环内的命令超过时间间隔（本例中为 1 ms），waitcnt(t+=dt) 方法可能会非常不宽容。如果循环中的调试命令显示值花费的时间太长，可能会导致下一个 waitcnt 命令错过它正在等待的 cnt 寄存器值。在这种情况下，cnt 寄存器最终会在回绕后回到该目标值。防止调试代码干扰时间基准的一种方法是将带有精确延迟的计时代码启动到另一个 cog。然后，单独的 cog 可以监控计数值。Test Timestamp from Another Cog.spin 将修改为精确计时的 TimerMs 方法的一个版本启动到另一个 cog。同时，执行 Go 方法的 cog 允许您通过将光标放在 Parallax Serial Terminal 的 Transmit 窗格中，然后定期按下计算机键盘上的键，定期通过 Parallax Serial Terminal 采样时间戳。

```
" Test Timestamp from Another Cog.spin
" This example program demonstrates an initial test of some
" timestamp prototype code that fails to expose a memory bug.

" IMPORTANT: This code has a hidden bug!!!

CON
  _clkmode = xtal + pll16x      ' Crystal and PLL settings
  _xinfreq = 5_000_000           ' 5 MHz crystal x 16 = 80 MHz

OBJ
  debug : "PST Debug LITE"       ' Serial communication object

VAR
  long stack[40]                 ' Ample stack for prototyping
  long m, s, ms, t, dt           ' Timekeeping variables

PUB Go | minutes, seconds, milliseconds
  debug.Style(debug#COMMA_DELIMITED) ' Configure debug display
  debug.Start(115200)            ' Start debug cog

  cognew(TimerMs, @stack)        ' Launch timekeeping cog

repeat
  longmove(@minutes, @m, 3)      ' Copy TimerMs vars
  debug.ListHome                 ' Display values
  debug.Var(@m, String("| minutes, seconds, milliseconds"))
  debug.break
```
