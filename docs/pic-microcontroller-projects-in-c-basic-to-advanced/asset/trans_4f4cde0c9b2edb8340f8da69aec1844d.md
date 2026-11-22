

![](img/1211a917271e756b4192a7e17be95088_514_0.png)

图 7.112: 项目电路图。

应将外部滤波电容从 Vcap 连接至地。以太网芯片的发送输出引脚（TPOUT+ 和 TPOUT–）和接收输入引脚（TPIN+ 和 TPIN–）连接到带有集成以太网变压器（T58P8C-PCB-TRAF）的 RJ45 网络插座。串行以太网板上的两个 LED 提供线路上 Link 和 Activity 的可视指示（RJ45 插座内置一对内部 LED，但本项目未使用）。使用 5 至 3.3 V 电源稳压器芯片（例如 MC33269DT-3.3）为以太网芯片供电。如果 PC 和以太网控制器位于同一网络且彼此靠近，则可使用交叉网线将两者连接在一起；否则，可能需要集线器或交换机。如果 PC 和以太网控制器位于不同网络且彼此不靠近，则可能需要路由器来建立两者之间的连接。

两个 LED（LED A 和 LED B）分别连接到微控制器的 RD0 和 RD1 引脚。这些 LED 在 PC 发出的 Web 浏览器命令控制下切换。

![](img/1211a917271e756b4192a7e17be95088_515_0.png)

图 7.113: 串行以太网板。

## 构建

本项目使用 EasyPIC V7 开发板和 mikroElektronika 串行以太网板（图 7.113）构建。这是一块小型板卡，通过 10 路 IDC 插头直接插入 EasyPIC V7 开发板的 PORTC（图 7.114），简化了嵌入式以太网项目的开发。该板配备 EC28I60 以太网控制器芯片、74HCT245 电平转换芯片、三个 LED、5 至 3.3 V 电压稳压器以及带集成变压器的 RJ45 插座。

![](img/1211a917271e756b4192a7e17be95088_515_1.png)

图 7.114: 将串行以太网板连接到 EasyPIC V7。

如果您在本项目中使用 EasyPIC V7 开发板，请使用 10 路扁平电缆，并确保将电缆一侧插入开发板的 PORTC，另一侧插入串行以太网板底部的连接器（图 7.114）。

## 项目 PDL

图 7.115 显示了项目 PDL。

## 项目软件

## mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.116 所示（MIKROC-ETHER.C）。在主程序开始时，PORTC 和 PORTD 配置为数字模式，并通过调用内置库函数 SPI_Init 初始化 SPI 总线。然后，通过调用内置函数 SPI_Ethernet_Init 并指定以太网板的 MAC 地址、要使用的 IP 地址以及全双工工作模式来初始化串行以太网模块。

```
MAIN program
BEGIN
   Configure I/O ports
   Initialise SPI bus
   Initialise Serial Ethernet Library
   DO FOREVER
      Check for packets
   ENDDO
END

BEGIN/SPI_Ethernet_UserTCP
   IF a GET packet is received THEN
      If Two characters starting at index 6 are "TA"
         Toggle LED A
      ELSE IF Two characters starting at index 6 are "TB"
         Toggle LED B
      ENDIF
   ENDIF
   ENDIF
   Send HTML response page to the Client
END/SPI_Ethernet_UserTCP

BEGIN/SPI_Ethernet_UserUDP
END/SPI_Ethernet_UserUDP
```

图 7.115: 项目 PDL。

## 基于 Web 浏览器的以太网控制项目

本项目展示了如何在基于微控制器的项目中使用以太网。在本项目中，串行以太网板（www.mikroe.com）连接到 EasyPIC V7 开发板。

本项目使用 Web 浏览器方法在 PC 和微控制器系统之间建立基于以太网的通信。

PC 是客户端，微控制器系统是服务器。

两个 LED（LED A 和 LED B）连接到微控制器系统。这些 LED 可通过在 PC 上输入命令远程切换。本项目使用 HTTP 协议。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC-ETHER.C

```
/* *********************************************************************** */
const char HttpHeader[] = "HTTP/1.1 200 OK\nContent-type: ";
const char HTTPMimeTypeHTML[] = "text/html\n";
const char HTTPMimeTypeScript[] = "text/plain\n";
//
// Define the HTML page to be sent to the PC
//
char StrPage[] =
"<html><body>"
"<title>Easy PIC Web Server</title><table align=center width=500 \"
"<tr><td><input type="text" name="get" value="GET / HTTP/1.1\r\n\"
"<tr><td><input type="submit" value="Submit"></td></tr>"
"</table></form></body></html>";
//
// Ethernet NIC interface definitions
//
sfr sbit SPI_Ethernet_Rst at RC0_bit;
sfr sbit SPI_Ethernet_CS at RC1_bit;
sfr sbit SPI_Ethernet_Rst_Direction at TRISC0_bit;
sfr sbit SPI_Ethernet_CS_Direction at TRISC1_bit;
//
// Define Serial Ethernet Board MAC Address, and IP address to be used for the communication
//
unsigned char MACAddr[] = {0x00, 0x14, 0xA5, 0x76, 0x19, 0x3F};
unsigned char IPAddr[] = {192, 168, 1, 15};
typedef struct
{
    unsigned canCloseTCP=1;
    unsigned isBroadcast=1;
}TethPktFlags;

// TCP routine. This is where the user request to toggle LED A or LED B is processed
//
//
unsigned int SPI_Ethernet_UserTCP(unsigned char *remoteHost,
                                  unsigned int remotePort, unsigned int localPort,
                                  unsigned int reqLength, TethPktFlags *flags)
{
    unsigned int len;
    for(len=0; len < 10; len++)getRequest[len]=SPI_Ethernet_getByte();
    getRequest[len]=0;
    if(memcmp(getRequest,"GET /",5))return(0);
    if(!memcmp(getRequest+6,"TA",2))RD0_bit = ~ RD0_bit;
    else if(!memcmp(getRequest+6,"TB",2))RD1_bit = ~ RD1_bit;
    if(localPort == 80)return(0);
    len = SPI_Ethernet_putConstString(HttpHeader);
    len += SPI_Ethernet_putConstString(HTTPMimeTypeHTML);
    len += SPI_Ethernet_putString(StrPage);
    return len;
}

// UDP routine. Must be declared even though it is not used
//

unsigned int SPI_Ethernet_UserUDP(unsigned char *remoteHost,
                                  unsigned int remotePort, unsigned int destPort,
                                  unsigned int reqLength, TethPktFlags *flags)
{
    return(0);
}

// Start of MAIN program
//

void main()
{
    ANSELC = 0;        // Configure PORTC as digital
    ANSELD = 0;        // Configure PORTD as digital
    TRISD = 0;         // Configure PORTD as output
    PORTD = 0;
    SPI1_Init();
    SPI_Ethernet_Init(MACAddr, IPAddr, 0x01); // Initialize SPI module
                                             // Initialize Ethernet module
    while(1)         // Do forever
    {
        SPI_Ethernet_doPacket(); // Process next received packet
    }
}
```

## 图 7.116 续

```
<html>
<body>
<form name="input" method="get">
<table align=center width=500 bgcolor=Red border=4>
<tr>
<td align=center colspan=2><font size=7 color=white face="veranda"><b>LED CONTROL</b></font></td>
</tr>
<tr>
<td>
<td align=center bgcolor=Blue><input name="TA" type="submit" value="TOGGLE LED A"></td>
<td align=center bgcolor=Green><input name="TB" type="submit" value="TOGGLE LED B"></td>
</tr>
</table>
</form>
</body>
</html>
```

图 7.117: 发送到 Web 浏览器的 HTML 代码。

本项目使用的串行以太网板的 MAC 地址出厂设置为“0x00, 0x14, 0xA5, 0x76, 0x19, 0x3F”。程序将板子的 IP 地址设置为“192.168.1.15”。主程序随后进入无限循环，在其中调用内置库函数 SPI_Ethernet_doPacket 以检查数据包的到达，并将任何未发送的数据包发送到其目标。以太网库要求程序中同时存在 UDP 和 TCP 函数，即使它们可能未被使用。本示例中仅使用 TCP，因为 Web 浏览器通信基于 TCP。在 TCP 函数内部，会检查任何接收到的数据包，如果数据包类型为“GET”，则函数继续执行。然后检查命令尾部，并按需要切换 LED。发送缓冲区加载 HTML 响应，函数返回缓冲区长度，然后将缓冲区发送到客户端。

程序开头的数组 StrPage 定义了要发送到 PC 的 HTML 页面，以便 PC 可以显示它。该页面由以下命令组成。此 HTML 脚本基本上在 PC 屏幕上显示一个带有两个按钮的表单（图 7.118）。单击 TOGGLE LED A 切换 LED A 的状态（如果 LED 亮起则熄灭，反之亦然），同样，单击 TOGGLE LED B 按钮切换 LED B 的状态：

![](img/1211a917271e756b4192a7e17be95088_519_0.png)

图 7.118: Web 浏览器在 PC 上显示的表单。

