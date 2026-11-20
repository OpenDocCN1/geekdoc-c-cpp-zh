

## 打印机管理

C++ 编程语言允许我们使用计算机编程来管理打印机设备并对其执行不同的操作。以下两种方法用于使用编程来管理打印机设备：

- 使用 BIOS 函数的打印机管理
- 使用库函数的打印机管理

### 使用 BIOS 函数的打印机管理

中断号 17h 或 0x17 用于管理打印机设备并对其执行不同的操作。此中断用于调用 BIOS 中的打印机服务。中断 17h 或 0x17 提供三种服务。这些服务的详细信息如下：

| 服务号 | 描述和输入值 | 输出 |
|---|---|---|
| 00 | 此服务用于打印字符。输入值：AH = 0x00 AL = 字符的 ASCII 代码 DX = 端口接口号（LPT 编号）。0 = LPT1，1 = LPT2，2 = LPT3，3 = LPT4 | AH = 状态 |
| 01 | 此服务用于初始化打印机端口。输入值：AH = 0x01 DX = 端口接口号（0 到 3）。 | AH = 状态 |
| 02 | 此服务用于读取打印机状态。输入值：AH = 0x02 DX = 端口接口号（0 到 3）。 | AH = 它返回六个输出值，例如打印机超时、I/O 错误、打印机已选中、打印机缺纸、确认和打印机未忙。 |

### 使用库函数的打印机管理

C++ 编程语言提供两个库函数，用于管理打印机设备并对其执行不同的操作。这些函数在头文件 BIOS.H 中声明。这些函数的详细信息如下：

- biosprint() 函数
- _bios_printer() 函数

这些函数使用 BIOS 中断 17h 并对由端口标识的打印机执行各种操作。这些函数的一般声明如下：

```
int biosprint(int cmd, int abyte, int port);
unsigned _bios_printer(int cmd, int port, int abyte);
```

上述两个函数都有三个参数。第一个参数 cmd 指定要执行的打印机功能。头文件 BIOS.H 中声明了三个打印机功能。这些功能的详细信息如下：

| 值 | 功能 | 描述 |
|---|---|---|
| 0 | PRINTER_WRITE | 它打印字节中的字符 |
| 1 | PRINTER_INIT | 它初始化打印机端口 |
| 2 | _PRINTER_STATUS | 它读取打印机状态 |

biosprint() 函数的 cmd 参数使用 0 到 2 的数值，而 _bios_printer() 函数的 cmd 参数使用常量值。第二个参数 abyte 指定要打印的字符。其值范围为 0 到 255。第三个参数 port 指定打印机端口，例如 0 = LPT1，1 = LPT2，2 = LPT3，3 = LPT4。

### 返回值：

biosprint() 和 _bios_printer() 函数将打印机端口状态编码到返回值的低序字节中并返回。返回值的详细信息如下：

| 位 | 服务号 | 描述 |
|---|---|---|
| 0 | 0x01 | 它检查打印机超时。BIOS 尝试完成一个过程。如果该过程在指定时间内未完成，则 BIOS 生成超时错误。 |
| 3 | 0x08 | 打印机 I/O 错误。 |
| 4 | 0x10 | 它检查打印机是联机还是脱机。如果其位为 1，则打印机联机；如果其位为 0，则打印机脱机。 |
| 5 | 0x20 | 它检查打印机是否缺纸。 |
| 6 | 0x40 | 它是确认位，用于检查最后一个字节是否已成功接收。如果其位为 1，则表示最后一个字节已成功接收；如果其位为 0，则表示最后一个字节未成功接收。 |
| 7 | 0x80 | 它检查打印机是否忙。如果其位为 0，则打印机忙；如果其位为 1，则打印机不忙。 |

### 程序 # 26

编写一个程序，检查打印机是否缺纸。

### 程序

```
#include<iostream.h>
#include<conio.h>
#include<dos.h>
void main()
{
union REGS in, out;
in.h.ah = 1;    //initialize the printer
in.x.dx = 0;            //printer port i.e. LPT1
int86(0x17, &in, &out);
in.h.ah = 2;            //check the printer status
in.x.dx = 0;            //printer port i.e. LPT1
int86(0x17, &in, &out);
//Check the printer either it is out of papers or not
if((out.h.ah & 0x20) != 0x20)
    cout<<"The printer is out of papers";
else
    cout<<"The printer is not out of papers";
getch();
}
```

### 程序 # 27

编写一个程序，检查打印机是否忙。

### 程序

```
#include<iostream.h>
#include<conio.h>
#include<dos.h>
void main()
{
    union REGS in, out;
    in.h.ah = 1;            //initialize the printer
    in.x.dx = 0;            //printer port LPT1
    int86(0x17, &in, &out);
    in.h.ah = 2;            //check the printer status
    in.x.dx = 0;            //printer port LPT1
    int86(0x17, &in, &out);
    //Check the printer either it is busy or not
    if((out.h.ah & 0x80) != 0x80)
        cout<<"The printer is busy";
    else
        cout<<"The printer is not busy";
    getch();
}
```

### 程序 # 28

编写一个程序，在纸上打印一个字符。

### 程序

```
#include<iostream.h>
#include<conio.h>
#include<dos.h>
void main()
{
union REGS in, out;
in.h.ah = 1; //initialize the printer
in.x.dx = 0; //printer port LPT1
int86(0x17, &in, &out);
in.h.ah = 2; //check the printer status
in.x.dx = 0; //printer port LPT1
int86(0x17, &in, &out);
if(((out.h.ah & 0x20) != 0x20) || ((out.h.ah & 0x80) != 0x80))
cout<<"The printer is busy or out of papers";
else
{
cout<<"The printing is progress";
in.h.ah = 0; //print a character
in.h.al = '*'; //print an asterisk
int86(0x17, &in, &out);
}
getch();
}
```

## 键盘管理

可以使用以下两种方法来处理键盘：

- 使用 BIOS 函数的键盘管理
- 使用库函数的键盘管理

### 使用 BIOS 函数的键盘管理

中断 16h (0x16) 用于管理键盘。它调用 BIOS 中的标准键盘服务。此中断提供三种服务用于不同的操作。这些服务的详细信息如下：

| 服务号 | 描述和输入值 | 输出 |
| :--- | :--- | :--- |
| 0x00 | 此服务等待直到键盘上按下下一个键。**输入值：** AH = 0x00 | |
| 0x01 | 此服务用于检查键盘按键的可用性。当从键盘按下任何键时，它返回 true。**输入值：** AH = 0x01 | 如果没有从键盘按下任何键，则它将 0 返回到低序字节寄存器 AL，即 AL = 0。 |
| 0x02 | 此服务用于返回当前移位键状态（无论是否可用）。移位键包括右 Shift 键、左 Shift 键、Ctrl 键、Alt 键、Scroll Lock 键、Num Lock 键、Caps Lock 键和 Insert 键。 | 当任何移位键为 ON 时，此服务将该键的十六进制值返回到低序字节寄存器 AL。例如：当右 Shift 键为 ON 时，它返回 AL = 0x01；当左 Shift 键为 ON 时，它返回 AL = 0x02；当 Ctrl 键为 ON 时，它返回 AL = 0x04；当 Alt 键为 ON 时，它返回 AL = 0x08；当 Scroll Lock 键为 ON 时，它返回 AL = 0x10；当 Num Lock 键为 ON 时，它返回 AL = 0x20；当 Caps Lock 键为 ON 时，它返回 AL = 0x40；当 Insert 键为 ON 时，它返回 AL = 0x80。 |

### 程序 # 29

使用 BIOS 函数编写一个程序，在屏幕上连续显示一条消息，直到我们从键盘按下任意键。

### 程序

```
#include<iostream.h>
#include<dos.h>
void main()
{
union REGS inreg, outreg;
inreg.h.ah = 0x01;
int86(0x16, &inreg, &outreg); //execute interrupt 16h
//Check the keys status if no key is pressed then continue
while(outreg.h.al == 0)
{
cout<<"Welcome to System Programming\n";
//Display each iteration of the loop after one second
delay(1000);
//If any key is pressed then it will stop the loop
inreg.h.ah = 0x01;
int86(0x16, &inreg, &outreg);
}
//end of while loop
}
```

