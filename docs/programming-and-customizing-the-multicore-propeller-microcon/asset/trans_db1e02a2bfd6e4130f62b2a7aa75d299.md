

![](img/f49ac5502ff0e4268887508723e34748_345_0.png)

## 图 9-6 GPS 三边测量。

对我们而言，大多数 GPS 接收机都支持双模传输，能够传输标准的人类可读 ASCII 文本。这被称为 *国家海洋电子协会 0183*（简称 NMEA）。NMEA 协议描述了一系列串行数据“句子”，用于描述 GPS 的当前状态。请查看一组 NMEA 句子示例：

```
$GPGGA,123519,4807.038,N,01131.324,E,1,08,0.9,545.4,M,46.9,M,,*47<CR><LF>
$GPGSA,A,3,04,05,,09,12,,,24,,,,,2.5,1.3,2.1*39<CR><LF>
$GPRMC,123519,A,4807.038,N,01131.324,E,022.4,084.4,230394,003.1,W*6D<CR><LF>
```

首先需要注意的是，每个句子都以“$”开头，以回车符 <CR> 和换行符 <LF> ASCII 字符结尾。此外，消息中的每个字段都由逗号分隔。在每个 NMEA 句子的末尾附近有一个星号“*”，它表示星号后面的两个字节是错误检查代码。若要自行计算错误检查代码，需要对“$”和“*”之间的所有字节进行异或（XOR）运算，然后在接受消息之前将其与传输的错误检查代码进行比对。

每种句子类型都可以通过其第一个字段来识别：GPGGA、GPGSA、GPRMC 等。句子类型有很多，但它们都以 GP 开头。识别句子类型后，即可解析出由逗号分隔的各个元素。例如，如果我们查看 GPGGA 句子，可以将其分隔如下：

```
$GPGGA,123519,4807.038,N,01131.324,E,1,08,0.9,545.4,M,46.9,M,,*47<CR><LF>
```

| GGA | 全球定位系统修正数据 |
| :--- | :--- |
| 123519 | 修正时间为 12:35:19 UTC |
| 4807.038,N | 纬度 48 度 07.038' N |
| 01131.000,E | 经度 11 度 31.000' E |
| 1 | 修正质量：0 = 无效<br>1 = GPS 修正 (SPS)<br>2 = DGPS 修正<br>3 = PPS 修正<br>4 = 实时动态 (RTK)<br>5 = 浮点 RTK<br>6 = 估算（推算定位）（2.3 功能）<br>7 = 手动输入模式<br>8 = 仿真模式 |
| 08 | 正在跟踪的卫星数量 |
| 0.9 | 位置水平精度降低因子 |
| 545.4,M | 高度，米，相对于平均海平面 |
| 46.9,M | 大地水准面（平均海平面）高于 WGS84 椭球体的高度 |
| 10 | 上次 DGPS 更新以来的秒数 |
| 3 | DGPS 站 ID 编号 |
| *47 | 校验和数据；始终以 * 开头 |

有关 GPS 操作和 NMEA 标准的更多信息，请参见以下内容：

- http://en.wikipedia.org/wiki/Global_Positioning_System
- http://electronics.howstuffworks.com/gadgets/travel/gps.htm
- http://aprs.gids.nl/nmea/

## 读取 GPS 传感器

在本实验中，我们将使用 Parallax GPS 接收机模块。该接收机模块有四个引脚：

- GND：地基准电源
- VCC：5 V 输入供电电压
- SIO：串行数据输入/输出（在本例中，我们将仅将其用作输出）
- /RAW：确定使用哪种通信模式的输入引脚

/RAW 输入引脚允许用户选择在连接到 VCC 时是否使用基于二进制命令的通信系统，或者在连接到 GND 时连续流式传输原始 NMEA 句子。由于本实验我们只关注 NMEA 句子，因此将把 /RAW 引脚连接到 GND。这意味着我们将以 4800 bps 的波特率接收串行 GPS 数据，使用 8 位 ASCII、无奇偶校验和一位停止位。

要读取串行 NMEA 句子，我们将使用 Parallax 的对象交换（OBEX）网站门户：

http://obex.parallax.com

对象交换网站包含数百个（甚至可能已有数千个）由用户提交的 Spin、汇编或 C 语言代码对象，供公众在 MIT 许可证下使用。在搜索关键字“GPS”时，网站上已列出多个 NMEA 解析器。我们选择使用一个简单的 Spin 语言 GPS 解析器，它最初会在 VGA 终端上显示 GPS 信息。该文件最初由 Perry James Mole 创建。对我们实验有用的两个文件是：

- GPS_IO_Mini.spin
- FullDuplexSerial_Mini.spin

FullDuplexSerial_Mini.spin 是 Parallax 全双工串行驱动程序的略作修改的版本，唯一的修改是移除了一些发送器组件以节省主内存空间。

NMEA 字符串的解析在 GPS_IO_Mini.spin 对象中进行，具体在下面列出的 readNMEA 例程中：

```
PUB readNMEA
  Null[0] := 0
  repeat
    longfill(gps_buf,20,0)
    repeat while Rx <> "$"   ' Wait for the $ to ensure
      ' we are starting with
    Rx := uart.rx             ' a complete NMEA sentence
    cptr := 0
  repeat while Rx <> CR      ' Continue to collect data
    ' until the end of the NMEA
    ' sentence
    Rx := uart.rx             ' Get character from Rx Buffer
if Rx == ","
    gps_buf[cptr++] := 0  ' If "," replace the
                        ' character with 0
else
    gps_buf[cptr++] := Rx ' Else save the character

if gps_buf[2] == "G"
    if gps_buf[3] == "G"
    if gps_buf[4] == "A"
        copy_buffer(#@GPGGAb, #@GPGGa)

if gps_buf[2] == "M"
    if gps_buf[3] == "M"
    if gps_buf[4] == "C"
        copy_buffer(#@GPRMCb, #@GPRMCa)

if gps_buf[0] == "P"
    if gps_buf[1] == "G"
    if gps_buf[2] == "R"
    if gps_buf[3] == "M"
    if gps_buf[4] == "Z"
        copy_buffer(#@GPRMZb, #@GPRMZa)
```

> '摘自 GPS_IO_MINI.spin 版权所有 2007 Perry James Mole

当新 cog 作为主入口点启动时，会调用 readNMEA 方法。它首先创建一个空字符串，然后进入一个无限重复循环。在循环内部，它通过调用 longfill(...) 清除 gps_buffer 字节字符串。接下来，它会循环，直到从串行端口的 RX 引脚接收到 "$" ASCII 字符，使用以下代码：

```
repeat while Rx <> "$"    ' Wait for the $ to ensure
                          ' we are starting with
Rx := uart.rx             ' a complete NMEA sentence
```

一旦找到 $，我们就知道 NMEA 句子的开头已找到，之后读取的任何字符都属于该句子，直到遇到 <CR><LF> 字符。下一部分代码将从串行端口读取并存储字符到 gps_buf，并将任何逗号替换为 0 值。稍后将说明为何要将逗号替换为零。一旦遇到 <CR>，重复循环结束，gps_buf 应该包含一个完整的 NMEA 句子。

读取句子后，可以通过比较前几个字符来检查消息类型。此 Spin 代码目前支持 GPGGA、GPRMC 和 GPRMZ 句子。敏锐的读者可能已经注意到，GPRMZ 不以 GP 开头，尽管我们提到所有 NMEA 句子都以它开头。这是因为 GPS 接收机制造商可以添加自己的专有 NMEA 句子，在此例中，GPRMZ 是 Garmin GPS 接收机的专有高度句子。

无论接收到什么消息，接下来都会调用 copy_buffer (...) 方法，其参数取决于句子。copy_buffer (...) 方法如下所示：

```
pub copy_buffer (buffer,args)
    ' Copy received data to buffer
    bytemove (buffer,gps_buf,cptr)
    ptr := Buffer
    arg := 0
    repeat j from 0 to 78          ' Build array of pointers
      if byte[ptr] == 0            ' to each record
        if byte[ptr-1] == 0        ' in the data buffer
          long[args][arg] := Null
        else
          long[args][arg] := ptr+1
        arg++
      ptr++
```

> **NULL 终止？**
> 
> 你可能会问自己一个问题：“既然我们同样可以在 copy_buffer (...) 方法中轻松搜索逗号，为什么还要将逗号替换为零呢？”原因在于，存储可变长度字符串的标准惯例是 NULL 终止，即以 0 值结尾。字符串 NULL 终止有助于其他方法确定何时停止从内存中读取字符，而无需事先知道字符串的长度。

现在我们有了 NMEA 句子字符串各个字段的指针，可以使用类似于以下方法的方法将它们返回给创建 GPS_IO_Mini.spin 对象的父 Spin 对象：

```
pub GPSlatitude
    return GPGGa[8]
```

