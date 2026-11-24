

![](img/f49ac5502ff0e4268887508723e34748_83_0.png)

![](img/f49ac5502ff0e4268887508723e34748_83_1.png)

**图 3-8** 带有和不带有外部晶体设置的串行通信。

这将把 Parallax Serial Terminal 使用的波特率从 115200 bps 改为 9600 bps。

- 将 Parallax Serial Terminal 的 Baud Rate 下拉菜单更改为 9600 bps。
- 将程序加载到 Propeller 芯片中，并记住在 Propeller Tool 的 Communication 窗口显示 Loading... 消息后立即单击 Parallax Serial Terminal 的 Enable 按钮。
- ✓ 验证 Parallax Serial Terminal 是否显示“Convert decimal to hexadecimal...”消息。
- ✓ 通过在每个指令左侧放置一个撇号来注释 _clkmode 和 _xinfreq 系统时钟指令。

这将使 Propeller Tool 软件的 Spin 编译器忽略这些指令，而改用默认的内部 RCFAST 时钟设置。

- ✓ 使用 Propeller Tool 软件加载修改后的程序（带有一个时钟配置错误，该错误会影响串行通信信号时序）到 Propeller 中。

运行修改后的程序时，Parallax Serial Terminal 可能会显示类似于图 3-8 右侧的乱码消息。要修复此错误，请取消注释 _clkmode 和 _xinfreq 系统时钟指令，并将更正后的程序重新加载到 Propeller 芯片中。

```
' Test Missing Clock Settings.spin

CON
  ' *** Comment these two declarations to create the timing bug.
  _clkmode = xtal1 + pll16x   ' Crystal and PLL settings
  _xinfreq = 5_000_000        ' 5 MHz crystal x 16 = 80 MHz

OBJ
  pst : "Parallax Serial Terminal"  ' Serial communication object

PUB go | value
  pst.Start(9600)                   ' Start Parallax Serial Terminal cog

  '-------------------------------- Replace the code below with your test code ------------------------------------

  pst.Str(String("Convert Decimal to Hexadecimal...")) ' Heading
  repeat
    pst.Chars(pst.NL, 2)             ' Carriage returns
    ' Prompt user to enter value
    pst.Str(String("Enter decimal value: "))
    value := pst.DecIn               ' Get value
    ' Announce output
    pst.Str(String(pst#NL,"Your value in hexadecimal is: "))
    ' Display hexadecimal value
    pst.Hex(value, 8)
```

## 错误的循环间隔代码

Incorrect Loop Interval.spin 具有正确的时钟设置，但其时序尚不精确，因为 repeat 循环的编写方式中仍存在一个错误。该 repeat 循环目前延迟四分之一秒，反转 I/O 引脚的状态，然后再次重复循环。该循环运行速度低于 4 Hz，因为 repeat 和 !outa[5] 命令都需要执行时间，且循环中没有任何内容来补偿这一点。此外，向循环中添加更多命令会导致其重复所需时间更长。

```
' Incorrect Loop Interval.spin

CON
  _clkmode = xtal1 + pll16x       ' Crystal and PLL settings
  _xinfreq = 5_000_000            ' 5 MHz crystal x 16 = 80 MHz

VAR
  long stack[10]                  ' Stack for cog executing Blinker

PUB Go
  cognew(Blinker (5, clkfreq/4), @stack) ' Blinker method to new cog

PUB Blinker(pin, delay)           ' Blink light method
  dira[pin] := 1                  ' Set I/O pin to output
  repeat
    waitcnt(delay + cnt)          ' Delay 1/4 s
    !outa[pin]                    ' Invert I/O pin output state
```

Correct Loop Interval.spin 展示了一种简单的修改，可保持循环时序精确。在 Blinker 方法的 repeat 循环之前，命令 t := cnt 将 cnt 寄存器中存储的当前时钟滴答数复制到变量 t。然后，每次循环时，命令 waitcnt (t += delay) 将 delay 中的时钟滴答数加到 t 上，然后等待直到 cnt 寄存器赶上。这些同步延迟最初在第 2 章中介绍。

```
' Correct Loop Interval.spin

CON
  _clkmode = xtal1 + pll16x       ' Crystal and PLL settings
  _xinfreq = 5_000_000            ' 5 MHz crystal x 16 = 80 MHz

VAR
  long stack[10]                  ' Stack for cog executing Blinker

PUB Go
  cognew(Blinker (5, clkfreq/4), @stack) ' Blinker method -> new cog

PUB Blinker (pin, delay) | t ' Blink light method
  t := cnt ' Get current cnt register value
  dira[pin] := 1 ' Set I/O pin to output
  repeat ' Repeat loop
    waitcnt(t += delay) ' Synchronized delay
    !outa[pin] ' Invert I/O pin output state
```

clkfreq 寄存器存储 1 秒内的时钟滴答数，在 Correct Loop Interval.spin 的情况下，该值为 80,000,000，因为系统时钟被配置为以 80 MHz 运行。当 cognew 命令将 Blinker 方法启动到新 cog 中时，Blinker 方法调用将 5 传递给 Blinker 方法的 pin 参数，并将 clkfreq/4 传递给其 delay 参数。在此示例中，delay 参数接收 clkfreq/4 的结果，即 80,000,000/4 = 20,000,000。接下来，命令 t := cnt 将 cnt 寄存器存储的当前时钟滴答计数复制到 Blinker 方法的局部变量 t 中。

假设当代码执行到 t := cnt 时，cnt 寄存器保存的值为 600,000,025。在 I/O 引脚赋值之后，代码进入 repeat 循环，然后 waitcnt(t += delay) 等待 cnt 寄存器（每个时钟滴答递增一次）累积到 620,000,025。waitcnt 命令等待的值是 t += delay，这等同于 t := t + delay。由于 t 存储 600,000,025，delay 存储 20,000,000，因此 t += delay 的结果存储在 t 中为 620,000,025。然后 waitcnt 命令等待 cnt 寄存器累积到该值，然后才允许 cog 继续执行代码。下次循环时，t += delay 向 t 再添加 20,000,000，因此 waitcnt 命令等待 cnt 寄存器达到 640,000,025。第三次循环时，waitcnt 命令等待 660,000,025，第四次循环时等待 680,000,025，依此类推。每次循环时，waitcnt 命令等待 20,000,000 个滴答，即四分之一秒的时钟滴答数。只要循环中其余命令的执行时间少于四分之一秒，执行时间长短就无关紧要，因为 waitcnt 命令使用 t 变量，该变量每次循环累积四分之一秒的时钟滴答数。

### 错过 waitcnt 时机的代码

承接上一示例，现在执行 Blinker 方法的 cog 以每 20,000,000 个时钟滴答的精确时间间隔重复循环。如果循环中的命令执行时间超过 20,000,000 个时钟滴答，waitcnt 命令将继续等待，直到 cnt 寄存器最终溢出并回绕到目标值。由于 cnt 寄存器是 32 位的，它每 2^32 个时钟滴答溢出一次。即 4,294,967,296 个时钟滴答，当 Propeller 的系统时钟以 80 MHz 运行时，这大约需要 53.7 秒。

此错误的症状似乎很严重，因为 cog 看起来停止响应，但几乎 54 秒后又会从中断处继续！

Delay Beyond Interval.spin 存在一个错误，很容易错过 waitcnt 时机。假设图 3-9 中的推按钮用于控制连接到 P6 的第二个指示灯。嵌套的 repeat while (ina[21]==1) 循环会阻止外层循环重复，直到连接到 P21 的推按钮被释放。在 LED 状态改变后立即轻触推按钮不会导致 cog 错过 waitcnt 时机，但如果四分之一秒后仍在按住按钮，P5 LED 将停止闪烁，cog 看起来将停止响应，因为其 waitcnt 命令正在等待一个已经过去的时间。虽然 P5 LED 将在 54 秒内重新开始闪烁，这证明 cog 仍在工作，但这绝对是一个需要修复的编码错误。

```
' Delay Beyond Interval.spin

' This code has a bug that causes the cog to stop executing
' code for almost 54 seconds when the button connected to
' P21 is still pressed when the LED changes state.

CON
  _clkmode = xtal1 + pll16x        ' Crystal and PLL settings
  _xinfreq = 5_000_000             ' 5 MHz crystal x 16 = 80 MHz

VAR
  long stack[10]                   ' Stack for cog executing Blinker
```

![](img/f49ac5502ff0e4268887508723e34748_87_0.png)

图 3-9 测试电路。

