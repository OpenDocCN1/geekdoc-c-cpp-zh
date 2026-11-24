

```spin
cosine := fp.Tan(radians)
' Display result.
pst.Str( String("Tangent = "))
pst.Str(fs.FloatToString(cosine))
```

Test Float32.spin 之所以能正常工作，是因为 Parallax Serial Terminal 和 Float32 对象的 Start 方法都已调用，浮点正切计算的交互式测试如图 3-6 所示。要在 Parallax Serial Terminal 中输入数字，请在输入前先单击 Transmit 窗格。Transmit 窗格位于 Receive 窗格上方，如图 3-6 所示，其中已输入数字 30，位于 Receive 窗格中第一行“计算正切...”的上方。如果这是您第一次运行 Parallax Serial Terminal，请按照以下说明操作：

- 确保 Propeller 芯片的电源和编程电缆已连接。
- 在 Propeller Tool 软件中，确保 Test Float32 是活动选项卡。换句话说，Test Float32.spin 代码应显示在 Propeller Tool 软件的 Editor 窗格中。
- 在 Propeller Tool 软件中，单击 Run → Identify Hardware... F7，并记下 Propeller 连接到哪个 COM 端口。然后，在 Parallax Serial Terminal 软件中，将 Com Port 下拉菜单设置为从 Propeller Tool 软件获得的 COM 端口号。
- 将 Baud Rate 下拉菜单设置为 115200，使其与传递给 Parallax Serial Terminal 对象的 Start 方法的波特率相匹配（即 Test Float32.spin 对象的 pst.Start (115200) 方法调用）。

使用 Propeller Tool 将与 Parallax Serial Terminal 交换消息的程序加载到 Propeller 芯片中时，请确保在 Propeller Tool 软件的 Communication 窗口报告 Loading... 后立即单击 Parallax Serial Terminal 的 Enable 按钮。如果单击 Parallax Serial Terminal 的 Enable 按钮等待时间过长，可能已错过 Propeller 芯片的用户提示消息。如果是这种情况，并且您使用了 Propeller Tool 的 Run → Compile Current → Load RAM F10 加载了程序，则需要重新加载它。如果您改用 Run → Compile Current → Load EEPROM F11，可以通过按下并释放 Propeller 板的 Reset 按钮，或双击 Parallax Serial Terminal 的 DTR 复选框来重新启动程序。

- 确保 Parallax Serial Terminal 的 Echo On 复选框中有复选标记。这会将您在 Parallax Serial Terminal 的 Transmit 窗格中输入的文本显示在其 Receive 窗格中。
- 在 Propeller Tool 软件中，使用 Run → 编译当前 → 加载 RAM F10 或 Run → 编译当前 → 加载 EEPROM F11 将程序加载到 Propeller 芯片中。
- 只要 Propeller Tool 软件的 Communication 窗口报告 Loading...，就立即单击 Parallax Serial Terminal 的 Enable 按钮。不要等待，否则可能会错过用户提示。

图 3-6 显示了 Parallax Serial Terminal 的 Transmit 窗格，其中输入了数字 30。它位于 Receive 窗格显示中“计算正切...”标题的上方。

- 将整数角度输入到 Parallax Serial Terminal 的 Transmit 窗格中，每次输入后按 Enter 键。先尝试 30，并验证您的结果是否与图 3-6 匹配。

Propeller 将通过向 Parallax Serial Terminal 发送浮点结果的字符串表示形式来回复。

创建“忘记调用构建块对象的 Start 方法”错误很容易。只需在 Test Float32.spin 中将一个或两个 Start 方法调用左侧加上撇号来注释掉。然后，将修改后的应用程序加载到 Propeller 芯片中。由于该应用程序依赖于两个对象在其他 cog 中运行的进程，任意一个都会导致相当严重的错误症状。注释掉 pst.Start (115200) 将阻止 Propeller 芯片与 Parallax Serial Terminal 之间交换任何串行消息。注释掉 fp.Start 会导致所有浮点结果均为 0。

## 作者备忘

在应用程序对象中忘记包含 Start 方法调用是我最常见的编码错误。事实上，在 Propeller 研讨会和培训中现场演示浮点示例时，我有好几次忘记了 `fp.start` 方法调用。每次都要花上几分钟才能找出原因，而且在大群人面前查找和修复错误时，时间似乎会减慢到几乎停滞，这真是令人惊叹。即便如此，我还是差点忘记在最常见的多处理器编码错误列表中加入“缺少对构建块对象的 Start 方法的调用”。

## 新 cog 中缺少 I/O 分配

如“防止错误的架构”部分所述，每个 cog 都有自己的 I/O 方向和输出错误寄存器。虽然这解决了许多潜在问题，但人们仍倾向于犯一种编码错误：从错误的 cog 配置 I/O。此错误的典型形式是：在一个 cog 中进行 I/O 引脚配置，然后启动一个新 cog 来控制 I/O 引脚。如果新 cog 也未配置为与这些 I/O 引脚一起工作，则它将无法控制其输出状态。此外，如果启动新 cog 的 cog 从未需要控制 I/O 引脚，则其代码根本没有理由进行任何 I/O 引脚配置。在这种情况下，新 cog 执行的代码是唯一需要配置其 I/O 寄存器的代码。例如，IO Declaration Bug.spin 启动一个本应让灯闪烁的进程，但图 3-7 中的发光二极管 (LED) 不会闪烁，因为 I/O 引脚是由执行 `cog` 方法的 cog 设置为输出的。执行 `blinker` 方法的 cog 从未将其 I/O 引脚设置为输出，因此它无法控制 I/O 引脚的输出状态。

## 灯和按钮电路

本节中的灯和按钮电路在“Propeller Education Kit Labs: Fundamentals” - 4: I/O 和时序基础实验中有更详细的说明。对这些电路的更基本介绍以及从原理图构建它们的示例也包含在早期的“什么是微控制器？”章节中。两者均可从 www.parallax.com 免费下载。

![](img/f49ac5502ff0e4268887508723e34748_80_0.png)

图 3-7 闪烁灯测试电路。

```spin
' IO Declaration Bug.spin

VAR

long stack[10]                 ' Array cog executing Blinker

PUB Go

dira[5] := 1                   ' **BUG P5->output in the wrong cog
cognew(Blinker, @stack)        ' Launch a new cog to control P5
repeat                         ' Optionally keep cog running

PUB Blinker

repeat                         ' Infinite loop
!outa[5]                       ' Invert P5 output register bit
waitcnt(clkfreq/4 + cnt)       ' Delay for 1/4 s
```

可以通过将 I/O 引脚方向设置移动到启动到新 cog 的方法中来纠正此问题。

```spin
' IO Declaration Bug (Fixed).spin

VAR

long stack[10]                 ' Array cog executing Blinker

PUB Go

cognew(Blinker, @stack)        ' Launch a new cog to control P5
repeat                         ' Optionally keep cog running

PUB Blinker

dira[5] := 1                   ' P5->output in the right cog
repeat                         ' Infinite loop
!outa[5]                       ' Invert P5 output register bit
waitcnt(clkfreq/4 + cnt)       ' Delay for 1/4 s
```

顺便说一句，向 Blinker 方法添加引脚和延迟参数，为 Go 方法设置 I/O 引脚和延迟提供了一些灵活性。

```spin
' Other Cog Blinks Light.spin

VAR

long stack[10]                 ' Array cog executing Blinker

PUB Go
cognew(Blinker (5, clkfreq/4), @stack) ' Launch new cog
repeat ' Optionally keep this cog running

PUB Blinker(pin, delay) ' Blink light method

dira[pin] := 1 ' Set I/O pin to output
repeat ' Repeat loop
waitcnt(delay + cnt) ' Delay 1/4 s
!outa[pin] ' Invert I/O pin output state
```

## 时间间隔错误

虽然最后三个闪烁灯代码示例不需要精确定时，但有许多其他情况需要精确的时间间隔。示例包括 Parallax Serial Terminal 用于与 PC 进行串行通信的信号，以及建立传感器和信号测量的采样间隔，这些将在下一章的 Sigma-Delta A/D 转换示例中使用。闪烁灯示例程序有两个潜在的“错误”来源，会导致时间间隔不精确。首先，它们不使用精确的外部时钟；其次，它们的 waitcnt 命令中的代码没有补偿重复循环中其他命令执行所需的时间。这两个错误都易于发现且易于修复。

## 错误的时钟频率设置

当 Spin 顶层文件未指定时钟设置时，Propeller 默认使用其内部 RCFAST 设置。虽然该振荡器标称频率为 12 MHz，但实际频率可能在 8 到 20 MHz 之间变化。相比之下，晶体振荡器精确得多，其变化以百万分之一（ppm）为单位进行测量，这表示振荡器每百万个周期可能变化的次数。许多 Propeller 套件和开发板附带的 5-MHz 晶体的典型值为 +/- 30 ppm。由于该振荡器每百万个信号周期最多偏差 30 个，因此 Propeller 每百万个时钟周期最多偏差 30 个。在 80 MHz 时，最多偏差 2400 个时钟周期，这比 +800 万或 -400 万要好得多！
当大多数 Propeller 套件和演示板上包含的外部晶体的时钟设置被省略时，需要精确定时的应用程序往往无法正常工作。此编码错误可能导致的一个症状示例是 Parallax Serial Terminal 显示乱码消息。如果没有外部振荡器提供的更精确定时，Propeller 最终可能会以与代码中指定的略有不同的波特率进行通信。图 3-8 显示了使用正确系统时钟设置（上方）和未使用（下方）的结果。错误的时钟设置错误易于创建、观察和修复。请尝试以下操作：

- 在 Propeller Library Examples 文件夹中复制 Parallax Serial Terminal QuickStart 对象，并将其重命名为 Test Missing Clock Settings.spin。
- 使用 Propeller Tool 打开 Test Missing Clock Settings.spin，并将其 pst.Start (115200) 方法调用更改为 pst.Start (9600)。

