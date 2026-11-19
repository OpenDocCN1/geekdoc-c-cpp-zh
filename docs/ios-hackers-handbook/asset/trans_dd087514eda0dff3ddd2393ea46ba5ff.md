

```python
def eight_bit_encoder(string):
    ret = ''
    strlen = len(string)
    for i in range(0,strlen):
        temp = "%02X" % ord(string[i])
        ret += temp.upper()
    return ret
```

此函数接受任意字符串并以所需形式写入它们。您可能注意到的唯一其他元素是 max_len 选项。Sulley 的模糊测试库包含一些极长的字符串，有时长达数千字节。因为被模糊测试的对象最多只能为 160 字节长，生成极长的测试用例没有意义。max_len 指示模糊测试期间可使用的最大长度字符串。

```python
def eight_bit_encoder(string):
    ret = ''
    strlen = len(string)
    for i in range(0,strlen):
        temp = "%02X" % ord(string[i])
        ret += temp.upper()
    return ret
```

```
s_initialize(*query*)
s_size("SMSC_number", format="oct", length=1, math=lambda x: x/2)
if s_block_start("SMSC_number"):
    s_byte(0x91, format="oct", name="typeOfAddress")
    if s_block_start("SMSC_data", encoder=eight_bit_encoder):
        s_string("*\\x94\\x71\\x06\\x06\\x00\\x40\\x34", max_len =
        256)
    s_block_end()
s_block_end()
s_byte(0x04, format="oct", name="octetofsmsdeliver")
s_size("*from_number", format="oct", length=1, math=lambda x: x-3)
if s_block_start("*from_number"):
    s_byte(0x91, format="oct", name="typeOfAddress_from")
    if s_block_start("*byte2", encoder=eight_bit_encoder):
        s_string("*\\x94\\x71\\x06\\x06\\x06\\x66\\x56\\x6f8", max_len =
        256)
    s_block_end()
```

```
s_block_end();

s_byte(0x00, format="oct", name="tp_pid")
s_byte(0x04, format="oct", name="tp_dcs")

if s_block_start("date"):
    s_byte(0x90, format="oct")
    s_byte(0x10, format="oct")
    s_byte(0x82, format="oct")
    s_byte(0x11, format="oct")
    s_byte(0x42, format="oct")
    s_byte(0x15, format="oct")
    s_byte(0x40, format="oct")
s_block_end()

if s_block_start("*eight_bit*"):
    s_size("message_eight", format="oct", length=1, math=lambda x: x / 2,
fuzzable=True)
    if s_block_start("message_eight"):
        if s_block_start("*text_eight*",
encoder=eight_bit_encoder):
        s_string("hellohello", max_len = 256)
        s_block_end()
    s_block_end()
s_block_end()
```

```
fuzz_file = session_file()
fuzz_file.connect(s_get("query"))
fuzz_file.fuzz()
```

这将在标准输出上生成超过 2000 条模糊测试的 SMS 消息：

```
$ python pdu_simple.py
[11:08:37] current fuzz path: -> query
[11:08:37] fuzzed 0 of 2128 total cases
[11:08:37] fuzzing 1 of 2128
0791685600000300400D01914719646656F80040901082114215400A68656C6C6F
68656C6C6F
[11:08:37] fuzzing 2 of 2128
0709147106000340400D0194719646656F80040901082114215400A68656C6C6F
68656C6C6F
[11:08:37] fuzzing 3 of 2128
0702947106000340400D0194719646656F80040901082114215400A68656C6C6F
68656C6C6F
...
```

最后一步是将此输出转换为尚未编写的模糊测试器可以轻松解析的格式。为了使事情稍微通用一些，允许测试用例包含多条 SMS 消息是有意义的。这样，测试用例不仅可以包含随机故障，还可以测试诸如串联 SMS 消息乱序到达等情况。考虑到这一点，您可以将此工具的输出通过以下脚本处理，使其采用这种格式：

```
import sys
for line in sys.stdin:
    print line+"[end case]"
```

在这种情况下，您将每个 PDU 视为单独的测试用例，但这为更复杂的用例留下了可能性。

然后，您可以通过运行以下命令轻松生成包含大量模糊测试用例的易于解析的文件：

```
$ python pdu_simple.py | grep -v '\[|\]' | python convert.py
07009471006040030400D1947196466656F80004901082114215400A68656C6C6F
68656C6C6F
[end case]
07019471006040030400D1947196466656F80004901082114215400A68656C6C6F
68656C6C6F
[end case]
07029471006040030400D1947196466656F80004901082114215400A68656C6C6F
68656C6C6F
[end case]
```

请注意，这些由 Sulley 生成的 PDU 中有些可能无法通过真实蜂窝网络发送。例如，SMSC 可能会设置 SMSC 地址，而攻击者无法控制此值。或者，运营商可能对其传递的数据进行一些合理性检查，并仅允许特定字段的某些值。无论如何，您生成的并非所有测试用例都可能有效，可通过运营商网络发送。任何崩溃都必须通过真实运营商网络上的实时 SMS 消息来确认。

## SMS iOS 注入

在拥有大量模糊测试的 SMS 消息后，您需要一种方法将它们发送到 iPhone 进行测试。使用实际运营商网络从一台设备发送到另一台设备可以实现这一点。这种过程涉及将测试用例从一台设备通过 SMSC 发送到测试设备。然而，这有几个主要缺点。其一是每条 SMS 消息五美分，成本可能会迅速增加。另一个是运营商可以观察测试，特别是测试用例。此外，运营商可能会采取阻碍测试的行动，例如限制消息传递速度。此外，模糊测试的消息可能会导致运营商的电信设备崩溃，从而引发法律问题。相反，下面是 Mulliner 和 Miller 首次描述的一种方法（www.blackhat.com/presentations/bh-usa-09/MULLINER/BHUSA09-Muller-FuzzingPhone-PAPER.pdf），最初用于 iOS 3，此处已更新为适用于 iOS 5。该方法假设您将自己定位在调制解调器和应用处理器之间，并在设备上将 SMS 消息注入它们之间的串行连接。这种方法有许多优点。这些优点包括：运营商（大多）不知道测试正在进行，消息可以以非常快的速度发送，不需要任何费用，并且消息对应用处理器来说，看起来就像通过运营商网络到达的真实 SMS 消息一样。

在设备上，CommCenter 或 CommCenterClassic 进程（取决于硬件）处理 SMS 消息。这些 CommCenter 进程与调制解调器之间的连接由多个虚拟串行线组成。在 iOS 2 和 iOS 3 中，它们分别由 /dev/dcli.h5-baseband.[0-15] 和 /dev/dcli.spi-baseband.[0-15] 表示。在 iOS 5 中，它们采用 /dev/dcli.spi-baseband.* 的形式。SMS 消息所需的两个虚拟设备是 /dev/dcli.spi-baseband.sms 和 /dev/dcli.spi-baseband.low。

要注入创建的 SMS 消息，您需要进入 CommCenterClassic 进程。您可以通过使用库预加载将库注入该进程来实现这一点。该库将提供 open(2)、read(2) 和 write(2) 函数的新版本。open 的新版本会检查前面提到的处理 SMS 消息的两个串行线是否正在被打开。如果是，它会打开 UNIX 套接字 /tmp/fuzz3.sock 或 /tmp/fuzz4.sock，连接到它，并返回此文件描述符，而不是返回所请求设备的文件描述符。如果打开的是其他文件，则会调用 open 的真实版本（通过 dlsym 查找）。结果是，对于您不关心的文件/设备，将进行标准的 open 调用。对于您想要模拟的两个串行线，而不是打开实际设备，将返回一个指向 UNIX 套接字的文件描述符，您可以随时读取和写入。read 和 write 函数被拦截用于日志记录和调试目的，但不用于 SMS 注入。

然后，您创建一个名为 injectord 的守护进程，它打开到所需的两个串行设备的连接，同时也打开到 UNIX 套接字（虚拟串行端口）的连接。守护进程会忠实地将从一个文件描述符读取的数据复制到另一个文件描述符，充当中间人。此外，它在端口 4223 上打开一个网络套接字。当它在此端口上接收到数据时，会将其中继到 UNIX 套接字。总体效果是，当 CommCenterClassic 打开这些串行连接时，它实际上打开的是一个 UNIX 套接字，大多数时候该套接字会表现得像与调制解调器的连接。但是，通过向端口 4223 发送数据，您可以注入数据，并且看起来数据也来自调制解调器。

一旦此注入器就位，给定一个 PDU 格式的 SMS 消息，以下 Python 函数会以正确的格式将数据发送到将其注入串行线的守护进程。CommCenterClassic 的表现就好像消息是通过运营商网络到达的一样。

```python
def send_pdu(ip_address, line):
    leng = (len(line) / 2) - 8
    buffer = "^n^CMT: $\d\n\r\n$" * leng, line)
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect((ip_address, 4223))
    s.send(buffer)
    s.close()
```

