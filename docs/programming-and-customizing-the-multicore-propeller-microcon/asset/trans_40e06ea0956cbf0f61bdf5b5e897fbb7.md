

![](img/f49ac5502ff0e4268887508723e34748_188_0.png)

图 4-38 旋转速度。

Gyroscope Demo.spin 是该陀螺仪的演示代码，它对随时间变化的旋转速度测量进行积分，以计算旋转位置。当你旋转电路板时，它会使用 Parallax Serial Terminal 显示旋转位置，如图 4-39 所示。第一次运行代码时，角度可能会漂移。调整程序开头的 TRM 常量，直到电路板不旋转时角度保持静止。然后，旋转电路板，显示中的角度和指针仪表将忠实跟随电路板的旋转位置。

> **信息：** 撰写本文时，Parallax 陀螺仪尚未发布，此处的照片和示例代码均处于原型阶段。如需获取最新的测试、演示和目标代码，请查看 www.parallax.com 上的 LISY300 陀螺仪模块产品页面。

陀螺仪模块上的 LISY300AL 偏航率传感器将模块的旋转速率作为模拟电压传输，该电压由模块上的 ADC101 10 位 ADC 测量。该 ADC 为微控制器数字化电压值。请回顾“外设 ADC”部分，ADC 的数字化电压值为

digitized voltage = 2^bits * input voltage/input voltage range

表示无旋转的模拟电压应为 1.65 V。在 3.3 V 电源和参考电压下，10 位 ADC 测量值应为

digitized voltage = 1024 * 1.65/3.3 = 512 (4.3)

1.65 V +/- 1.65 V 的输出范围对应 +/- 300 度/秒的旋转速度。另一种看法是，ADC 测量值 512 +/- 512 对应 +/- 300 度/秒。因此，微控制器可以使用以下公式计算偏航率：

Yaw rate = (adcVal - 512) * 300 degrees/second / 512 (4.4)

图 4-40 显示了陀螺仪模块 ADC101S021 A/D 转换器的同步串行通信时序图。该时序图摘录自 ADC101S021 数据手册。此通信的步骤如下

- 1. 将 nCS 和 SCLK 初始化为高电平。
- 2. 将连接到 nCS 引脚的 I/O 引脚设置为低电平。
- 3. 施加 16 个时钟脉冲，并在每个上升沿后记录 SDATA。
- 4. 将 nCS 设置为高电平。

图 1. 时序测试电路

![](img/f49ac5502ff0e4268887508723e34748_189_0.png)

图 4-40 ADC101S021 串行时序图

图 4-40 ADC101S021 时序图（经国家半导体公司许可转载）。

在 Test Gyro.spin 中，调用 Init 后接着调用 Measure 方法，即可实现图中的时序。Init 调用涵盖步骤 1，将 nCS 和 SCLK 设置为输出高电平。Measure 处理其余步骤。它将 nCS 引脚设置为低电平，然后将 SCLK 引脚先拉低再拉高。每次从低到高的转换后，命令 `adcVal := adcVal << 1 | ina[SDATA]` 执行两个操作。首先，它将 `adcVal` 变量中的内容左移一位，在最右侧二进制位留下 0。然后，它将 ADC1001 的 SDATA 引脚发送到 Propeller 芯片 I/O 引脚（在此例中 SDATA = 17）的值（1 或 0）复制到变量中空出的最右侧位。重复此操作 16 次后，由于时序图末尾的两个零和一个三态，整个测量值已额外向右移动了三位。因此，命令 `adcVal >>= 3` 在返回 ADC 测量值之前，将整个值向右移动三个二进制位以纠正此问题。

```
" Test Gyro.spin
...
SCLK = 16       ' I/O pin Assignments
SDATA = 17      ' "DOUT" in the schematic
nCS = 18        ' "/CS" in the schematic
...
PUB Init
outa[SCLK]~~    ' SCLK & /CS -> output-high
outa[nCS]~~
dira[SCLK]~~
dira[nCS]~~
PUB Measure : adcVal   ' Get gyro ADC value
outa[nCS]~      ' /CS -> low
repeat 16       ' 16 clock pulses
outa[SCLK]~     ' Clock pulse falling edge
outa[SCLK]~~    ' Clock pulse rising edge
adcVal := adcVal << 1 | ina[SDATA]   ' Get data bit from DOUT
outa[nCS]~~     ' /CS -> high
adcVal >>= 3    ' Shift right to get rid of last three digits
```

ViewPort 的 Lsb 标签使可以检查同步串行信号以验证其正确性。图 4-41 显示了第 16 至 18 线上的通信信号。第 18 线是 nCS，在整个交互过程中确实会拉低。第 16 线是 SCLK，Propeller 向其发送 16 个脉冲；第 17 线是 SDATA，即 ADC 响应每个时钟脉冲传输的二进制值。请记住，伴随最后三个上升沿的最后三个 SDATA 会被丢弃。考虑到这一点，二进制值为 %0111111101 = 十进制 509。

ViewPort 包的 QuickSample 对象使用另一个 cog 以最高 20 MHz 的速度监控 I/O 引脚。向代码中添加 LSA ViewPort 功能的最小步骤如下：

![](img/f49ac5502ff0e4268887508723e34748_191_0.png)

图 4-41 ViewPort 同步串行通信。

- 添加一个 400 元素的帧数组。
- 与 Conduit 对象一起声明 QuickSample 对象。
- 在 `vp.share` 调用之前添加以下 `vp.register` 调用。

```
' Test Gyro with ViewPort.spin
.
.
.
VAR
long frame[400]     ' Stores measurements of INA port
```

### 对象

```
vp : "Conduit" ; Transfers data to/from PC
qs : "QuickSample" ; Samples INA continuously in 1
; Cog up to 20Msps
PUB Go | yawAdc
vp.register(qs.sampleINA(@frame,1)) ' Sample INA into <frame> array
vp.share(@yawAdc,@yawADC) ' Share the <freq> variable
...
```

要显示如图 4-41 所示的数据

- 将 Test Gyro with ViewPort.spin 加载到 Propeller 芯片中。
- 单击 ViewPort 的 Connect 按钮。
- 单击 lsa 选项卡。
- 在 ViewPort 概览表中单击 io 旁边的 Plot 按钮。

## 异步串行

使用异步串行协议通信的传感器通常配备微控制器协处理器。此类异步串行传感器的示例包括图 4-42 所示的 Parallax GPS 模块和 RFID 读卡器。

Propeller 芯片使用异步串行信号与 Parallax Serial Terminal 通信。串行通信活动在图 4-41 的 I/O 引脚 P30 上可见。这是 Propeller 芯片传输包含 ViewPort 数据的串行消息，经 USB 适配器传送到 PC。对于大多数 Propeller 开发板，Propeller 编程工具中包含一个 USB 转串行转换器，它将传入的 USB 信号转换为串行消息，并将传出的串行消息转换为 USB 信号。在 PC 端，支持 Propeller 编程工具上 USB/串行芯片的驱动程序将传入的 USB 消息转换回串行消息，并将传出的串行消息转换为 USB 信号。

![](img/f49ac5502ff0e4268887508723e34748_192_0.png)

图 4-42 GPS 和 RFID 模块。

**提示：** Propeller 芯片也可以直接通过 COM 端口使用 RS232 串行通信（而非 USB）进行编程；请参阅 Propeller Tool Help。

## 检查串行通信信号

要更仔细地查看串行通信，可以将 Parallax Serial Terminal 对象配置为向 I/O 引脚传输 4800 bps 串行消息，并可将 QuickSample 对象配置为监控并将 I/O 引脚活动流式传输到 ViewPort 软件，以在其逻辑状态分析仪中显示。图 4-43 显示了字符“A”

![](img/f49ac5502ff0e4268887508723e34748_193_0.png)

图 4-43 4800 bps 8N1 下的字母“A”

由 P24 I/O 引脚以 4800 bps、8 位数据位、无校验、1 位停止位传输。这些串行端口设置通常以缩写形式列出：4800 bps 8N1。

表示“A”的 ASCII 数值代码为 65，或二进制 %01000001。图中所示的异步串行消息以高电平（即空闲状态）开始。由于波特率为 4800 bps，每个二进制位都分配了 1/4800 秒的时间窗口。第一个（最左侧）低电平信号称为起始位，持续 1/4800 秒。起始位表示后面还有八个数据位即将到来。第一个数据位为高电平，即二进制 1。由于异步串行消息先传输最低有效位，此 1 即为 bit-0 的值。在串行“A”字节中，最低有效位（即 bit-0）是值 %01000001 中最右侧的 1。接下来的五个 1/4800 秒时间窗口全部为低电平，为位 1 到 5 传输五个二进制 0，然后为 bit-6 发送高电平信号，为 bit-7 发送低电平信号。在最后一个数据位之后，I/O 引脚将至少保持 1/4800 秒的空闲状态，假设协议要求一个停止位。

View Serial Character with ViewPort.spin 使用 4800 bps 8N1 串行通信设置，通过 P24 反复发送“A”字符。示例程序还使用 ViewPort 的 QuickSample 对象从另一个 cog 监控 I/O 引脚活动。示例程序中的 repeat 循环使用 P24 大约每 1/200 秒发送一次“A”字符。P24 随每个后续“A”字符交替发送高/低电平信号，这使得可以方便地设置 ViewPort 逻辑状态分析仪的触发，以使串行消息在显示中保持静止。该应用程序使用 P24 而非 Parallax Serial Terminal 对象的默认 P30 I/O 引脚传输串行消息的原因是，Conduit 对象需要 P30 将 I/O 引脚数据流式传输到运行在 PC 上的 ViewPort 软件。P30 与 P31 一起连接到 Propeller 编程工具的 USB 转串行转换器，用于编程及与 PC 的双向串行通信。这两个引脚还用于与前一章介绍的调试软件包进行通信。

```
" View Serial Character with ViewPort.spin

CON
  _clkmode = xtal1 + pll16x       ' Crystal and PLL settings.
  _xinfreq = 5_000_000            ' 5 MHz crystal x 16 = 80 MHz

VAR
  long frame[400]                 ' Stores measurements of INA port

OBJ
  vp     : "Conduit"              ' Transfers data to/from PC
  qs     : "QuickSample"          ' Samples INA continuously in 1
                                  ' cog-up to 20 Msps
  pst    : "Parallax Serial Terminal" ' Serial communication object
```

