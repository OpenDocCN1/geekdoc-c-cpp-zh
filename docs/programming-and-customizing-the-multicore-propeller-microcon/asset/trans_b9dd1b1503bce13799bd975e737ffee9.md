

![](img/f49ac5502ff0e4268887508723e34748_235_0.png)

图 5-17 使用 16 位地址接收字符串的 API 数据包。（经 Digi International 许可转载。）

标识符，XBee 对象可以决定如何处理帧数据，而顶层代码可以确定如何处理该类型的帧数据。

我们不深入细节，但同样，特定字节有特定含义。在 API 模式下，所有这些数据都会发送到 Propeller。XBee 对象接受数据并相应地使用 RxPacketNow 方法进行处理。该方法实际上是私有的（`PRI`）。被调用的方法是 API_RX 或 API_RxTime (ms)，它会查找起始分隔符（$7E）。找到后，执行权会传递给 RxDataNow 以接受剩余数据。接受后，会检查标识符以确定数据包类型，在我们接收到的字符串的情况下，该类型为 $81。接下来解析数据包，提取数据并将其放入可从顶层代码访问的变量中，例如 XB.RxSSID 用于查找数据包的 RSSI 值，或 XB.srcIDaddr 用于获取源地址。请注意，数据实际上是通过 XB.rxData 访问的——它不是实际数据，而是指向数据字符串在内存中所在位置的指针。

其他方法可以帮助我们提取十进制数据。接收数据后，调用 XB.ParseDEC(XB.rxData, 2) 将传递字符串的位置并提取字符串中的第二个十进制值（值可以由 ASCII 13—回车符—或逗号分隔）。

在发送十进制值时，不存在 API_DEC。除非以原始字节值发送，否则数字必须转换为字符串并以这种方式发送。Numbers.spin 对象可以帮助进行转换，例如在 API 模式下发送范围：

```
XB.RPI_str(num.toStr(range,num#DEC))
```

但这是唯一可以发送的内容，因为一旦调用，字符串就会在一个帧中传输。为了保持数据在一起，在发送前会使用另一种方法手动组装字符串（数据包）。这将在即将出现的示例中演示。在 API 模式下，一次传输中要发送的所有数据必须先行组装。

**注意：** 发送器和接收器都不需要处于 API 模式。一方可以使用透明传输，而接收器使用 API 接收，反之亦然。这使我们的工作变得容易一些。

## 使用 API 模式进行数据采集和控制

在此示例中，我们将继续使用协调器和终端设备的硬件，但在协调器上改用 API 模式进行数据接收和传输。终端设备可以随时发送数据；虽然我们设置了延迟，但另一种选择可能是使用睡眠模式以降低功耗并唤醒以发送数据，或者仅在发生某些事件时发送数据，例如范围过近（有人靠近！）。

终端设备将在未被提示的情况下发送 `range` 和 `theta` 值的字符串。接收器将在 API 模式下接受该字符串，并提取源地址、RSSI 电平和数据。然后它将发送回字符串以闪烁终端设备上的 LED。

- 为每个终端设备打开并修改 API_Mode_End.spin 中的 DL 值。该值无关紧要，只要不超过 255（$FF）即可。在我们的示例中，我们只发送一个字节来保存地址。请注意，X-CTU 软件在配置时使用十六进制值，而不是十进制值。
- 将 API_Mode_End.spin 下载到您的终端设备。
- 将 API_Mode_Coor.spin 下载到您的协调器。
- 打开并监控协调器的终端窗口。

生成的数据应与图 5-18 所示类似。

![](img/f49ac5502ff0e4268887508723e34748_236_0.png)

图 5-18 协调器处 API 数据的终端数据示例。

在终端设备的代码中，方法 SendUpdates 在单独的 cog 中运行，以允许 GetData 连续监控传入数据。这使得数据可以独立于时序进行发送或接收。XBee 不处于 API 模式，SendUpdates 每两秒以十进制字符串形式发送 range 和 theta 的字符串值，例如值为 105 时的字符 "1"、"0" 和 "5"——一个值需要三个字节的数据。该单元会无休止地执行此操作。

```
PUB SendUpdates | range, theta
  HMS55B.start(Enable, Clock, Data)
  XB.Delay(1000)
  repeat
    range := Ping.Millimeters(PING_Pin) ' Read range
    theta := HMS55B.theta ' Read Compass
    XB.dec(range) ' Send range as decimal value
    XB.tx(",") ' Send a comma to separate
    XB.dec(theta) ' Send bearing
    XB.Delay(2000) ' Wait 2 seconds and send again
```

**注意：** XBee 在组装传输数据包时只会等待一段时间。如果发送数据之间的延迟过长（发送一些数据，读取传感器并处理新数据，然后发送新数据），它可能会将其作为两个不同的帧发送。要增加等待更多数据的时间，可以增加 RO（数据包超时）值。

在 GetData 方法中，Propeller 在一个 cog 中无休止地等待数据。一旦接收到数据，如果该字节是 "i"，它将接受接下来的两个字节，并将其用于 IO 编号和状态以控制输出引脚。这与之前收集十进制值的示例不同。

```
dataIn := XB.rx ' Wait for incoming byte
if dataIn == "i" ' i = I/O control
  IO := XB.rx ' Accept IO number as byte value
  value := XB.rx ' Accept state (1/0) as byte value
  dira[IO]~~ ' Set direction of pin
  outa[IO] := value ' Set state of pin
```

改用字节后，数据包始终为三个字节长。要控制 P20 打开，结构将为

```
|| byte value 20 || byte value 1 ||
```

而不是

```
|| string "20" (2 bytes or characters) || string "1" ||
```

通过使用字节作为值而不是十进制字符串，可以压缩数据包大小。对于大于 255（最大字节值）的值，可以使用两个字节并将其组合：

```
Value = byte1 << 8 + byte2
```

……其中 byte1（最高位字节）左移八位，然后加上 byte2（最低位字节）。我们在 XBee 对象的 RxPacketNow 方法中使用了类似的技术，从两个接收到的字节组装 16 位地址。

在协调器的代码中，XB.AT_Config(string("ATAP 1")) 将 XBee 切换到 API 模式，Propeller 在 ProcessFrame 中等待接收 API 数据包。如果标识符（RxIdent）是 $81，则该数据包是消息类型，而不是状态或其他类型。将访问并显示源地址。

```
XB.API_Rx       ' Wait for API data
if XB.RxIdent = $81   ' If data identifier is a msg string
    PC.Str(string(13,"Data Received from address: "))
    PC.DEC (XB.srcAddr)
```

由于实际消息包含由逗号分隔的值，因此使用 ParseDEC 方法提取并显示范围和方位角。将访问并显示信号强度 RSSI。

```
PC.Str(string(13,"Ping Distance : "))
Range := XB.ParseDEC(XB.RxData,1)
PC.DEC(Range)
PC.Str(string(13,"Compass bearing : "))
theta := XB.ParseDEC(XB.RxData,2)
PC.DEC(theta)
PC.Str(string(13,"RF Signal strength: "))
PC.DEC(-XB.rxRSSI)   ' Display RSSI level
```

ControlPin 方法用于将数据发送回终端设备。它接收要发送数据包的地址（传入数据包的源地址）、IO 引脚编号和状态（0 或 1）。为了对数据进行封包，会构建一个新数据包，然后将其传递以进行传输。

```
PUB ControlPin(destAddr, pin, state)
XB.API_NewPacket   ' Clean out packet of old data
XB.API_AddStr(string("i"))   ' Add an i to packet
XB.API_AddByte(pin)   ' Add a byte of pin number
XB.API_AddByte(state)   ' Add a byte of pin state
XB.API_txPacket (destAddr, XB.API_Packet, 3)
```

在 ControlPin 中，将要发送数据的数据包被清除（API_NewPacket）。清除时，数据包中的所有字节都设置为 0。将 i、引脚编号和状态的字符串和字节值添加到数据包中（API_AddStr 或 AddByte）。API_txPacket 用于将数据发送到正确地址，提供数据包的指针，并给出要发送的字节数。

