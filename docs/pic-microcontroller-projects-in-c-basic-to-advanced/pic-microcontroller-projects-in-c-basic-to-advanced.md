# C 语言 PIC 单片机项目：从基础到高级








![](img/1211a917271e756b4192a7e17be95088_0_0.png)


![](img/1211a917271e756b4192a7e17be95088_0_1.png)




![](img/1211a917271e756b4192a7e17be95088_1_0.png)

## 前言

微控制器是一种单片微处理器系统，包含数据和程序存储器、串行和并行输入–输出、定时器、外部和内部中断，所有这些都集成在一颗芯片上，售价低至 2.00 美元。约 40% 的微控制器应用在办公自动化领域，例如个人计算机、激光打印机、传真机、智能电话等。约三分之一的微控制器用于消费电子产品。CD 播放器、高保真设备、视频游戏、洗衣机、烹饪设备等产品均属于此类。通信市场、汽车市场和军事市场共享其余的应用领域。

市面上有多种不同类型的微控制器，由众多制造商提供。本书介绍的是由 Microchip Inc. 开发和制造的高端 8 位 PIC18F 系列微控制器。本书中的项目使用了非常流行的 PIC18F45K22 微控制器。书中提供了许多简单、中级和高级项目。大多数项目使用非常流行的 mikroC Pro for PIC 编译器以及 MPLAB XC8 编译器开发。所有项目均有完整文档，每个项目包括：项目描述、项目硬件（如适用，附项目框图）、项目 PDL、项目程序，并且对于某些项目，还提供了可能的修改和改进建议。所有项目均经过测试并可正常工作。

了解 C 语言编程将会有所帮助。此外，熟悉 PIC16F 系列微控制器的至少一款型号将是一个优势。不需要汇编语言编程知识，因为本书中的所有项目均基于 C 语言。

本书面向学生、在职工程师以及有兴趣使用 PIC 系列微控制器开发基于微控制器的项目的爱好者。作者力求在书中收录尽可能多的项目，仅受限于书籍篇幅。

第 1 章介绍微控制器的基本特性。

第 2 章简要介绍 C 语言，然后探讨本书项目中使用的非常流行的 mikroC Pro for PIC 编程语言和编译器的特性。

第 3 章介绍 MPLAB X IDE 和 XC8 编程语言及编译器。本书中大多数项目均提供了 mikroC Pro 和 XC8 的程序清单。读者应该能够轻松地在两种语言之间转换。

第 4 章介绍常用的程序开发工具，例如 PDL 和流程图。两种工具均给出了示例。

第 5 章介绍使用 PIC18F45K22 微控制器的简单项目。本章项目范围从简单的 LED、7 段 LED 显示器、LCD 显示器、声音项目等。

第 6 章介绍中级项目。本章项目范围从使用中断、使用键盘、实时生成波形、串行通信、GPS 数据解码、各种总线系统等。

第 7 章介绍更高级的项目。本章涵盖的部分项目包括蓝牙通信、RFid、实时时钟、图形 LCD、SD 卡、基于以太网的项目、CAN 总线、微控制器系统中的多任务、步进电机和直流电机。虽然电机项目并不高级，但为了完整性，它们也列于本章。

Dogan Ibrahim
伦敦，2014

## 致谢

下列材料已获得相应版权持有人的许可，在本书中复制。未经其事先同意，不得以任何方式重印或复制。

图 3.1 和 3.12 摘自 Microchip Technology Inc. 数据手册 PIC18(L)F2X/4XK22 (DS41412F) 和 Microchip 技术网站 www.microchip.com。

图 6.48 摘自 Parallax Inc. 网站。

图 6.8、7.13、7.28、7.30、7.63 和 7.113 摘自 mikroElektronica 网站。

PIC®、PICSTART® 和 MPLAB® 均为 Microchip Technology Inc. 的商标。

# 微型计算机系统

### 章节大纲

- 1.1 简介 1
- 1.2 微控制器系统 1
- 1.3 小结 6
- 1.4 习题 6

## 1.1 简介

微型计算机一词用于描述包含微处理器、程序存储器、数据存储器和输入–输出（I/O）模块的最小系统。某些微型计算机系统还包括定时器、计数器、中断处理模块、模数转换器、串行通信模块、USB 模块等附加组件。因此，微型计算机系统可以是从拥有硬盘、键盘、显示器、软盘和打印机的大型系统，到单片嵌入式控制器的任何东西。

在本书中，我们将只考虑由单片硅芯片组成的微型计算机。此类微型计算机系统也称为微控制器，广泛应用于许多日常家居用品中，例如个人计算机、数字手表、微波炉、数字电视、电视遥控器（CU）、烹饪设备、高保真设备、CD 播放器、个人计算机、冰箱等。

市面上有大量不同类型的微控制器，由众多公司开发和制造。在本书中，我们将探讨使用由 Microchip Technology Inc (www.microchip.com) 制造的非常流行的 8 位可编程接口控制器（PIC）系列微控制器进行编程和系统设计。

## 1.2 微控制器系统

微控制器是一种单片计算机。“Micro”暗示设备体积小，“controller”暗示设备可用于控制应用。微控制器的另一个术语是嵌入式控制器，因为工业、商业和家庭应用中的大多数微控制器都内置于（或嵌入）它们控制的设备中。




微处理器与微控制器在许多方面有所不同。主要区别在于，微处理器作为计算机运行需要多个其他外部组件，例如程序存储器和数据存储器、I/O 模块以及外部时钟模块。而微控制器则将所有这些支持芯片都集成在同一芯片内。此外，由于多芯片概念，基于微处理器的系统比基于微控制器的系统消耗的电力多得多。基于微控制器的系统的另一个优势是其总成本远低于基于微处理器的系统。

所有微控制器（和微处理器）都在存储于其程序存储器中的一组指令（或用户程序）的控制下运行。微控制器从其程序存储器中逐条获取这些指令，对这些指令进行解码，然后执行所需操作。

微控制器传统上使用目标设备的汇编语言进行编程。虽然汇编语言速度快，但它有几个缺点。汇编程序由助记符组成，一般来说，使用汇编语言编写的程序难以学习和维护。此外，不同公司生产的微控制器有不同的汇编语言，每次使用新微控制器时，用户都需要学习一种新语言。

微控制器也可以使用高级语言进行编程，例如 BASIC、PASCAL 和 C。高级语言的优势在于，学习高级语言比学习汇编语言容易得多。此外，使用高级语言可以轻松开发非常大且复杂的程序。在本书中，我们将使用两种流行的 C 编程语言来学习高端 8 位 PIC 微控制器的编程：由 mikroElektronika 开发的 mikroC Pro for PIC（www.mikroe.com），以及由 Microchip 开发的 MPLAB X IDE（www.microchip.com）。

一般来说，只需一颗芯片即可构建一个运行的基于微控制器的计算机系统。在实际应用中，可能需要额外的组件来允许微控制器与其环境进行接口。随着 PIC 系列微控制器的出现，电子项目的开发时间已缩短至数月、数周甚至数小时。

基本上，微处理器（或微控制器）执行加载到其程序存储器中的用户程序。在该程序的控制下，数据从外部设备（输入）接收，进行处理，然后发送到外部设备（输出）。

例如，在基于微控制器的流体液位控制系统中，目标是控制给定点处的流体液位。在此，微控制器通过液位传感器设备读取流体液位。微控制器内部运行的程序随后驱动泵和阀门，并尝试将流体液位控制在所需值。如果流体液位较低，微控制器操作泵从水箱中抽取更多流体。在实际中，泵会持续受到控制，以保持流体处于所需液位。图 1.1 显示了我们简单流体液位控制系统的框图。

图 1.1 所示的系统是一个非常简化的流体液位控制系统。在更复杂的系统中，我们可能有一个键盘来设置所需流体液位，以及一个 LCD 来显示水箱中的当前流体液位。图 1.2 显示了这个更复杂的流体液位控制系统的框图。

我们可以通过添加可听报警器来使我们的设计更加复杂（参见图 1.3），以便在流体液位超出所需点时通知我们。此外，任何时候的实际液位都可以每秒发送到 PC 进行存档和进一步处理。例如，可以在 PC 上绘制每日流体液位变化图。可以向系统添加无线接口（例如蓝牙或 RF）或互联网连接，以便远程监控或控制流体液位。图 1.4 显示了连接蓝牙模块到微控制器的框图。

如您所见，由于微控制器是可编程的，因此很容易将最终系统做得像我们喜欢的那样简单或复杂。

基于微控制器系统的另一个示例是直流（DC）电机的速度控制。图 1.5 显示了此类系统的框图。在此，速度传感器设备读取电机的当前速度，并将其与所需速度进行比较

![](img/1211a917271e756b4192a7e17be95088_7_0.png)

图 1.1：基于微控制器的流体液位控制系统。

![](img/1211a917271e756b4192a7e17be95088_8_0.png)

图 1.2：带有键盘和 LCD 的流体液位控制系统。

（假设为模拟信号）。所需速度与实际速度之间的误差信号被转换为数字信号并输入到微控制器。在微控制器上运行的控制算法生成控制信号，这些信号被转换为模拟形式并输入到功率放大器。功率放大器的输出驱动电机以达到所需速度。

根据信号的性质，图 1.5 给出的框图可以采用不同的形式。例如，如果速度传感器的输出是数字信号（例如光学编码器）且设定速度也是数字信号，则不需要在微控制器的输入端使用 A/D 转换器。此外，如果功率放大器可以由数字信号驱动，则可以省略 D/A 转换器。

微控制器是一种非常强大的工具，允许设计师在程序控制下创建复杂的 I/O 数据处理。微控制器按其处理的位数分类。8 位器件是最流行的，目前用于大多数低成本低速基于微控制器的应用。16 位和 32 位微控制器功能强得多，但通常更昂贵，在许多中小型通用应用中可能无法证明其使用合理。在本书中，我们将使用 8 位 PIC18F 系列微控制器。

![](img/1211a917271e756b4192a7e17be95088_9_0.png)

图 1.3：更复杂的流体液位控制器。

![](img/1211a917271e756b4192a7e17be95088_9_1.png)

图 1.4：使用蓝牙进行远程监控和控制。

![](img/1211a917271e756b4192a7e17be95088_10_0.png)

最简单的微控制器架构由微处理器、存储器和 I/O 组成。微处理器由中央处理器（CPU）和控制单元（CU）组成。CPU 是微控制器的大脑，所有算术和逻辑操作都在此执行。CU 是指令被解码的地方，该单元控制微控制器的内部操作，并向微控制器的其他部分发送控制信号以执行所需操作。

存储器是微控制器系统的重要组成部分。根据其用途，我们通常可以将存储器分为两类：程序存储器和数据存储器。程序存储器存储用户程序，这种存储器通常是非易失性的，即数据是永久的，断电后不会丢失。另一方面，数据存储器存储程序中使用的临时数据，这种存储器通常是易失性的，即断电后数据会丢失。

## 1.3 总结

第 1 章介绍了微处理器和微控制器系统。简要描述了微控制器的基本构建块。解释了微处理器和微控制器之间的差异。

给出了基于微控制器的流体液位控制系统和直流电机控制系统的示例框图。

## 1.4 练习

- 1. 什么是微控制器？什么是微处理器？解释微处理器和微控制器之间的主要区别。
- 2. 列举你周围的一些微控制器应用示例。
- 3. 在什么情况下会使用 EPROM 存储器？




- 4. 在什么情况下会使用RAM内存？
- 5. 解释微控制器中通常使用哪种类型的存储器。
- 6. 什么是I/O端口？
- 7. 什么是模数转换器？举一个该转换器的应用示例。
- 8. 解释为什么看门狗定时器在实时系统中可能很有用。
- 9. 为什么电流下拉/源出在输出端口引脚规格中很重要？
- 10. 需要使用微控制器控制烤箱的温度。假设我们有模拟温度传感器、模拟加热器和风扇可用，绘制框图以显示系统如何配置。
- 11. 假设温度传感器输出数字信号，重复练习10。
- 12. 假设加热器可以数字控制，重复练习10。
- 13. 需要远程监控烤箱温度并在PC屏幕上显示温度。假设我们有数字温度传感器和蓝牙收发模块可用，绘制框图以显示系统如何配置。

# mikroC Pro for PIC 编程语言

### 章节大纲

- 2.1 mikroC Pro for PIC 程序的结构 10
- 2.2 数组 12
- 2.3 指针 13
- 2.4 结构体 14
- 2.5 C 语言中的运算符 15
- 2.6 修改控制流 15
  - If 语句 15
  - For 语句 17
  - while 语句 18
  - do 语句 19
  - goto 语句 19
- 2.7 mikroC Pro for PIC 函数 20
- 2.8 mikroC Pro for PIC 库函数 20
- 2.9 小结 20
- 2.10 习题 22

商业、工业和教育领域可编程接口控制器（PIC）18微控制器应用开发中使用的一些流行C编译器包括

- mikroC Pro for PIC C 编译器
- PICC18 C 编译器
- MPLAB C18 C 编译器
- MPLAB XC8 C 编译器
- CCS C 编译器

mikroC Pro for PIC C 编译器由 MikroElektronika 开发（网站：www.mikroe.com），是一种易于学习的编译器，拥有丰富的资源，例如大量的库函数以及带有内置模拟器的集成开发环境和片内调试器（例如 mikroICD）。MikroElektronika 提供带有 2 K 程序限制的编译器演示版本。

PICC18 C 编译器是另一种流行的 C 编译器，由 Hi-Tech Software 开发（网站：www.htsoft.com）。该编译器有两个版本：标准编译器和专业版。该公司提供功能强大的模拟器和集成开发环境（Hi-Tide），PICC18 受 PROTEUS 模拟器（www.labcenter.co.uk）支持，可用于模拟基于 PIC 微控制器的系统。

MPLAB C18 C 编译器是 Microchip Inc. 的产品（网站：www.microchip.com）。C18 的限时演示版和无时间限制的功能受限版可从 Microchip 网站获取。C18 包含模拟器并支持硬件和软件开发工具。

MPLAB XC8 C 编译器是 Microchip Inc. 的最新 C 编译器，支持其所有 8 位微控制器系列。该编译器可免费下载。

CCS C 编译器由 Custom Computer Systems Inc. 开发（网站：www.ccsinfo.com）。该公司提供其编译器的限时演示版。CCS 编译器提供大量内置函数并支持片内调试器。

在本书中，我们将使用两种流行的 C 语言：mikroC Pro for PIC 和 MPLAB XC8。mikroC Pro for PIC 的详细内容在本章中介绍。MPLAB XC8 在下一章中详细介绍。

## 2.1 mikroC Pro for PIC 程序的结构

图 2.1 显示了 mikroC Pro for PIC 程序的最简单结构。该程序以 1 秒间隔闪烁连接到 PIC 微控制器端口 RB0（PORTB 的第 0 位）的发光二极管（LED）。如果此时您不理解程序的操作，请不要担心，随着本章的深入，一切都会变得清晰。图 2.1 中使用的一些编程语句将在下面详细说明。

程序员使用注释来澄清程序或编程语句的操作。mikroC Pro for PIC 程序中可以使用两种类型的注释：跨越多行的长注释和仅占一行的短注释。如图 2.1 所示，长注释以字符“/*”开始，以字符“*/”结束。同样，短注释以字符“//”开始，短注释无需结束。

一般来说，C 语言区分大小写，小写名称的变量与大写名称的变量不同。目前，mikroC Pro for PIC 变量不区分大小写。唯一的例外是，在 mikroC Pro for PIC 中，标识符 main 和 interrupt 必须用小写编写。在本书中，我们将假设变量区分大小写，以便与其他 C 编译器兼容，并且不会使用名称相同但大小写不同的变量。

在 C 语言中，变量名可以以字母字符或下划线字符开头。本质上，变量名可以是字符 a–z 和 A–Z、数字 0–9 以及下划线字符“_”中的任何字符。变量名在其名称的前 31 个字符内应是唯一的。变量名可以包含大写和小写字符，数字字符可以用于变量名内部。某些名称保留给编译器本身，不能在我们的程序中用作变量名。

mikroC Pro for PIC 语言支持表 2.1 所示的变量类型。

### 表 2.1：mikroC Pro for PIC 变量类型

| 类型 | 大小（位） | 范围 |
| :--- | :--- | :--- |
| unsigned char | 8 | 0 到 255 |
| unsigned short int | 8 | 0 到 255 |
| unsigned int | 16 | 0 到 65535 |
| unsigned long int | 32 | 0 到 4294967295 |
| signed char | 8 | -128 到 127 |
| signed short int | 8 | -128 到 127 |
| signed int | 16 | -32768 到 32767 |
| signed long int | 32 | -2147483648 到 2147483647 |
| float | 32 | ±1.17549435082E-38 到 ±6.80564774407E38 |
| double | 32 | ±1.17549435082E-38 到 ±6.80564774407E38 |
| long double | 32 | ±1.17549435082E-38 到 ±6.80564774407E38 |

常量表示程序中不可更改的固定值（数值或字符）。常量存储在 PIC 微控制器的闪存程序存储器中；因此，宝贵且有限的随机存取存储器（RAM）不会被浪费。

## 2.2 数组

数组通过指定其类型、名称和将存储的元素数量来声明。例如，

```c
unsigned int Total[5];
```

这将创建一个类型为 unsigned int、名为 Total 且包含五个元素的数组。数组的第一个元素使用索引 0。因此，在上述示例中，Total[0] 指的是该数组的第一个元素。数组 Total 存储在五个连续位置中，如下所示：

| |
|---|
| Total[0] |
| Total[1] |
| Total[2] |
| Total[3] |
| Total[4] |

可以通过指定数组名和索引在数组中存储数据。例如，要将 25 存储在数组的第二个元素中，我们需要写：

```c
Total[1] = 25;
```

同样，可以通过指定数组名及其索引来读取数组的内容。例如，要将第三个数组元素复制到名为 temp 的变量，我们需要写：

```c
Temp = Total[2];
```

数组的内容可以在声明期间初始化。下面给出了一个示例，其中数组 months 有 12 个元素，months[0] = 31，months[1] = 28，依此类推。

```c
unsigned char months[12] = {31,28,31,30,31,30,31,31,30,31,30,31};
```

上述数组也可以在不指定数组大小的情况下声明：

```c
unsigned char months[] = {31,28,31,30,31,30,31,31,30,31,30,31};
```

字符数组可以类似地声明。在以下示例中，声明了一个名为 Hex_Letters 的字符数组，包含六个元素：

```c
unsigned char Hex_Letters[] = {'A', 'B', 'C', 'D', 'E', 'F'};
```




字符串是带有空终止符的字符数组。字符串可以通过将字符串用双引号括起来来声明，也可以在单引号中指定数组的每个字符，然后用空字符终止：

```
unsigned char Mystring[] = "COMP";
```

以及

```
unsigned char Mystring[] = {'C', 'O', 'M', 'P', '\0'};
```

在 C 语言中，我们也可以声明多维数组。在以下示例中，创建了一个名为 P 的二维数组，包含三行四列。该数组总共有 12 个元素。数组的第一个元素是 P[0][0]，最后一个元素是 P[2][3]。该数组的结构如下所示：

| P[0][0] | P[0][1] | P[0][2] | P[0][3] |
|---|---|---|---|
| P[1][0] | P[1][1] | P[1][2] | P[1][3] |
| P[2][0] | P[2][1] | P[2][2] | P[2][3] |

## 2.3 指针

指针是 C 语言的重要组成部分，用于保存变量的内存地址。指针的声明与其他变量相同，只是在变量名前加上字符 ("*")。通常，指针可以指向（或保存）字符变量、整型变量、长整型变量、浮点型变量或函数的地址。

在以下示例中，声明了一个名为 pnt 的无符号字符指针：

```
unsigned char *pnt;
```

创建新指针时，其内容最初未指定，且不保存任何变量的地址。我们可以使用字符 ("&") 将变量的地址赋给指针：

```
pnt = &Count;
```

现在 pnt 保存了变量 Count 的地址。可以通过在指针前使用字符 ("*") 来设置变量 Count 的值。例如，可以使用其指针将 Count 设置为 10：

```
*pnt = 10; //Count = 10
```

这与以下相同

```
Count = 10; //Count = 10
```

或者，可以使用其指针将 Count 的值复制到变量 Cnt：

```
Cnt = *pnt; //Cnt = Count
```

## 2.4 结构体

结构体是通过使用关键字 **struct**，后跟结构体名称和成员声明列表来创建的。可选地，可以在结构体末尾声明与结构体相同类型的变量。

以下示例声明了一个名为 Person 的结构体：

```
struct Person
{
    unsigned char name[20];
    unsigned char surname[20];
    unsigned char nationality[20];
    unsigned char age;
}
```

声明结构体不会占用任何内存空间，但编译器会创建一个模板，描述最终将存储在该结构体变量中的数据对象或成员元素的名称和类型。只有在创建与结构体相同类型的变量时，这些变量才会占用内存空间。例如，可以通过以下语句创建两个 Person 类型的变量 **Me** 和 **You**：

```
struct Person Me, You;
```

Person 类型的变量也可以在声明结构体时创建，如下所示：

```
struct Person
{
    unsigned char name[20];
    unsigned char surname[20];
    unsigned char nationality[20];
    unsigned char age;
} Me, You;
```

我们可以通过指定结构体名称，后跟点 (".") 和成员名称，来为结构体成员赋值。在以下示例中，结构体变量 **Me** 的 **age** 被设置为 25，变量 **M** 被赋予结构体变量 **You** 中 **age** 的值：

```
Me.age = 25;
M = You.age;
```

结构体成员可以在声明结构体时初始化。在以下示例中，结构体 Cylinder 的半径和高度分别初始化为 1.2 和 2.5：

```
struct Cylinder
{
 float radius;
 float height;
} MyCylinder = { 1.2, 2.5 };
```

## 2.5 C 语言中的运算符

运算符应用于表达式中的变量和其他对象，从而导致某些条件或计算发生。

mikroC Pro for PIC 语言支持以下运算符：

- 算术运算符
- 逻辑运算符
- 位运算符
- 条件运算符
- 赋值运算符
- 关系运算符
- 预处理器运算符

## 2.6 修改控制流

语句通常按从程序开头到结尾的顺序依次执行。我们可以使用控制语句来修改 C 程序中正常的顺序控制流。mikroC Pro for PIC 程序中提供以下控制语句：

- 选择语句
- 无条件修改流程
- 迭代语句

有两个选择语句：If 和 switch。

### If 语句

if 语句的一般格式为

```
if(expression)
 Statement1;
else
 Statement2;
```

或，

```
if(expression)Statement1; else Statement2;
```

在以下示例中，如果 x 的值大于 MAX，则变量 P 加 1，否则减 1：

```
if(x > MAX)
P++;
else
P--;
```

可以通过将语句括在花括号中来包含多个语句。例如，

```
if(x > MAX)
{
P++;
Cnt = P;
Sum = Sum + Cnt;
}
else
P--;
```

在上面的示例中，如果 x 大于 MAX，则执行花括号内的三条语句，否则执行语句 P--。

下面是使用 if 语句的另一个示例：

```
if(x > 0 && x < 10)
{
Total = Sum;
Sum++;
}
else
{
Total = 0;
Sum = 0;
}
```

当存在多个条件且在条件为真时执行不同操作时，使用 switch 语句。switch 语句的语法为

```
switch (condition)
{
case condition1:
Statements;
break;
case condition2:
Statements;
break;
.........
case condition:
Statements;
break;
default:
Statements;
}
```

在 mikroC Pro for PIC 中，有四种方法可以执行迭代，我们将通过示例逐一介绍：

- 使用 **for** 语句
- 使用 **while** 语句
- 使用 **do while** 语句
- 使用 **goto** 语句

### for 语句

**for** 语句的语法为

```
for(initial expression; condition expression; increment expression)
{
Statements;
}
```

以下示例展示了如何设置一个循环以执行 10 次。在此示例中，变量 `i` 从 0 开始，并在每次迭代结束时加 1。当 `i` = 10 时循环终止，此时条件 `i` < 10 变为假。退出循环时，`i` 的值为 10：

```
for(i = 0; i < 10; i++)
{
statements;
}
```

**for** 循环的所有参数均为可选项，可以省略。如果省略 **条件表达式**，则假定其为真。在以下示例中，形成了一个无限循环，其中 **条件表达式** 始终为真，`i` 的值从 0 开始，并在每次迭代后递增：

```
/* Endless loop with incrementing i */
for(i = 0 ; i++)
{
Statements;
}
```

下面是另一个无限循环示例，其中所有参数均被省略：

```
/* Example of endless loop */
for( ; ; )
{
 Statements;
}
```

### while 语句

这是另一种可用于在程序中创建迭代的语句。while 语句的语法为

```
while (condition)
{
 Statements;
}
```

以下代码展示了如何使用 while 语句设置一个执行 10 次的循环：

```
/* A loop that executes 10 times */
k = 0;
while (k < 10)
{
 Statements;
 k++;
}
```

代码开始时，变量 k 为 0。由于 k 小于 10，while 循环开始。在循环内部，k 的值在每次迭代后加 1。只要 k < 10，循环就会重复，并在 k = 10 时终止。循环结束时，k 的值为 10。

注意，如果在循环内部不递增 k，将形成一个无限循环：

```
/* An endless loop */
k = 0;
while (k < 10)
{
 Statements;
}
```

也可以通过将条件设置为始终为真来形成无限循环：

```
/* An endless loop */
while (k == k)
{
 Statements;
}
```



### do 语句

do 语句与 while 语句类似，但这里循环会一直执行直到条件变为假，或者只要条件为真循环就继续执行。条件在循环末尾进行测试。do 语句的语法是

```
do
{
Statements;
} while (condition);
```

以下代码展示了如何使用 do 语句设置一个执行 10 次的循环：

```
/* Execute 10 times */
k = 0;
do
{
Statements;
k++;
} while (k < 10);
```

如果循环内部未修改条件，如以下示例所示，将形成一个无限循环。这里 k 始终小于 10：

```
/* An endless loop */
k = 0;
do
{
Statements;
} while (k < 10);
```

如果条件始终设置为真，也会创建一个无限循环。

### goto 语句

虽然不推荐，但 goto 语句可以与 if 语句一起用于在程序中创建迭代。以下示例展示了如何使用 goto 和 if 语句设置一个执行 10 次的循环：

```
/* Execute 10 times */
k = 0;
Loop:
Statements;
k++;
if(k < 10) goto Loop;
```

## 2.7 mikroC Pro for PIC 函数

以下显示了一个示例函数定义。这个名为 Mult 的函数接收两个整数参数 a 和 b 并返回它们的乘积。请注意，return 语句中使用括号是可选的。

```
int Mult(int a, int b)
{
    return (a*b);
}
```

当调用函数时，它通常期望接收函数参数列表中表达的参数数量。例如，上述函数可以这样调用：

```
z = Mult(x,y);
```

其中变量 z 的数据类型为 int。在上述示例中，当调用函数时，变量 x 在进入函数 Mult 时被复制给 a，变量 y 被复制给 b。

有些函数不返回任何数据，这类函数的数据类型必须声明为 void。示例如下：

```
void LED(unsigned char D)
{
    PORTB = D;
}
```

void 函数可以在没有任何赋值语句的情况下调用，但必须使用括号来告诉编译器正在进行函数调用。

## 2.8 mikroC Pro for PIC 库函数

mikroC Pro for PIC 提供了一大套可用于我们程序的库函数。mikroC Pro for PIC 用户手册为每个库函数提供了带示例的详细描述。表 2.2 按功能顺序列出了 mikroC Pro for PIC 库函数。

## 表 2.2：mikroC Pro for PIC 库函数

| Library | Description |
| :--- | :--- |
| ADC | 模数转换函数 |
| CAN | CAN 总线函数 |
| CANSPI | 基于 SPI 的 CAN 总线函数 |
| Compact flash | Compact flash 存储器函数 |
| EEPROM | EEPROM 存储器读写函数 |
| Ethernet | 以太网函数 |
| SPI ethernet | 基于 SPI 的以太网函数 |
| Flash memory | Flash 存储器函数 |
| Graphics LCD | 标准图形 LCD 函数 |
| T6963C graphics LCD | 基于 T6963C 的图形 LCD 函数 |
| °C | °C 函数 |
| Keypad | 键盘函数 |
| LCD | 标准 LCD 函数 |
| Manchester code | Manchester 码函数 |
| Multimedia | 多媒体函数 |
| One Wire | 单总线函数 |
| PS/2 | PS/2 函数 |
| PWM | PWM 函数 |
| RS-485 | RS-485 通信函数 |
| Sound | 声音函数 |
| SPI | SPI 总线函数 |
| USART | USART 串行通信函数 |
| Util | 实用工具函数 |
| SPI graphics LCD | 基于 SPI 的图形 LCD 函数 |
| Port expander | 端口扩展器函数 |
| SPI LCD | 基于 SPI 的 LCD 函数 |
| ANSI C Ctype | C Ctype 函数 |
| ANSI C Math | C Math 函数 |
| ANSI C Stdlib | C Stdlib 函数 |
| ANSI C String | C String 函数 |
| Conversion | 转换函数 |
| Trigonometry | 三角函数 |
| Time | 时间函数 |

## 2.9 小结

本章介绍了 mikroC Pro for PIC 语言。C 程序可能包含若干函数、变量和主程序。主程序的开始由语句 void main() 指示。

变量存储计算过程中使用的值。C 中的所有变量必须在使用前声明。变量可以是 8 位字符、16 位整数、32 位长整型或浮点数。常量存储在 PIC 微控制器的闪存程序存储器中，因此使用它们可以节省宝贵且有限的 RAM。

本章通过示例描述了各种流程控制和迭代语句，如 if、switch、while、do、break 等等。

指针用于存储变量的地址。如下一章将看到，指针可用于在函数及其调用点之间来回传递信息。例如，指针可用于在主程序和函数之间传递变量。

库函数通过提供可在我们的程序中调用和使用的现成且经过测试的例程，简化了程序员的任务。还给出了如何在主程序中使用各种库函数的示例。

## 2.10 练习

- 1. 编写一个 C 程序，将 PORTC 的位 0 和位 7 设置为逻辑 1。
- 2. 编写一个 C 程序，连续倒计时并将计数发送到 PORTB。
- 3. 编写一个 C 程序，将 10 元素数组的每个元素乘以数字 2。
- 4. 需要编写一个 C 程序来添加两个矩阵 P 和 Q。假设每个矩阵的维度为 3 x 3，并将结果存储在另一个名为 W 的矩阵中。
- 5. 什么是程序重复？描述 C 中 while、do-while 和 for 循环的操作。
- 6. 什么是数组？编写示例语句来定义以下数组：
  - a. 一个包含 10 个整数的数组。
  - b. 一个包含 30 个浮点数的数组。
  - c. 一个具有 6 行和 10 列的二维数组。
- 7. 以下每个循环迭代多少次，变量 j 在每种情况下的最终值是多少？
  - a. `for(j = 0; j < 5; j++)`
  - b. `for(j = 1; j < 10; j++)`
  - c. `for(j = 0; j < 10; j++)`
  - d. `for(j = 0; j <= 10; j += 2)`
  - e. `for(j = 10; j > 0; j -= 2)`
- 8. 编写一个程序来计算存储在数组中的数字的平均值。假设数组名为 M 且包含 20 个元素。
- 9. 为以下测试推导等效的 if-else 语句：
  - a. `(a > b) ? 0 : 1`
  - b. `(x < y) ? (a > b) : (c > d)`
- 10. 你对以下 for 循环有什么看法：
  ```
  Cnt = 0;
  for(;;)
  {
  Cnt++;
  }
  ```

- 11. 编写一个函数来计算矩形的周长。该函数应接收矩形的两个边作为浮点数，然后返回周长作为浮点数。

- 12. 编写一个函数将英寸转换为厘米。该函数应接收英寸作为浮点数，然后计算等效的厘米数。

- 13. 一个 LED 连接到 PIC18F45K22 微控制器的端口引脚 RB7。编写一个程序来闪烁 LED，使得开启时间为 5 秒，关闭时间为 3 秒。

- 14. 编写一个函数来对二维矩阵执行以下操作：
  - a. 矩阵加法
  - b. 矩阵减法
  - c. 矩阵乘法

# MPLAB X IDE 和 MPLAB XC8 C 编程语言

## 章节大纲

- 3.1 PICDEM PIC18 Explorer 开发板 26
  - 3.1.1 Explorer 开发板上的模块连接 28
  - 3.1.2 使用 PICkit 3 进行编程/调试 29
- 3.2 MPLAB X IDE 29
- 3.3 MPLAB XC8 编译器 29
  - 3.3.1 使用 MPLAB X 对其他开发板进行编程 39
  - 3.3.2 XC8 语言的特性 42
    - 程序模板 43
    - 变量类型 44
    - 常量 44
    - 持久性限定符 45
    - 访问单个 I/O 引脚 45
    - 访问变量的单个位 45
    - 指定配置位 45
    - C 程序中的汇编语言指令 45
    - 中断服务例程 46
    - 程序启动 46
    - MPLAB XC8 软件库函数 46
    - MPLAB XC8 外设库 49
- 3.4 小结 50
- 3.5 练习 50

本章将详细介绍另一种流行的 PIC C 编程语言/编译器 MPLAB XC8 以及由 Microchip Inc. 开发的 MPLAB X IDE（集成开发环境）。

本章以教程形式组织，以便用户能够快速熟悉并开始使用编译器和 IDE。本章给出的示例中使用了流行的 PICDEM PIC18 Explorer 开发板。

在深入了解 MPLAB XC8 编程语言和 MPLAB X IDE 的细节之前，值得先了解 PICDEM Explorer 开发板的特性。

建议：如果您不熟悉使用 C 语言进行编程，则在继续本章之前应先阅读第 2 章。





## 3.1 PICDEM PIC18 Explorer 开发板

PICDEM PIC18 Explorer 开发板（以下简称 Explorer 开发板）是一款面向 PIC18 系列微控制器的低成本开发板。该板载有一个 PIC18F8722 型微控制器。

图 3.1 展示了 Explorer 开发板，每个功能都用数字标注。该板提供以下功能：

- 1. PIC18F8722 微控制器，
- 2. PIM 头部，用于连接备用 PIC18 微控制器，
- 3. 片内调试器连接器，
- 4. PICkit 3 程序员/调试器连接器，

![](img/1211a917271e756b4192a7e17be95088_28_0.png)

图 3.1：PICDEM PIC18 Explorer 开发板。

- 5. 用于模拟输入的电位器，
- 6. 复位开关，
- 7. RS232-通用串行总线（USB）连接器，
- 8. PIC18LF2450 微控制器（用于将 RS232 转换为 USB），
- 9. PIC18LF2450 的晶振（12 MHz），
- 10. 九针 RS232 连接器，
- 11. 跳线 J13，用于将 RS232 串行通信路由到 USB 端口或 RS232 插座，
- 12. 跳线 J4，用于对主微控制器或 PIC18LF2450 进行编程，
- 13. 开关 S4，用于将主微控制器选择为板载 PIC18F8722 或 PIM 模块，
- 14. 电源指示发光二极管（LED），
- 15. JP1，用于断开八个 LED，
- 16. LED，
- 17. 一个 32,768-kHz 晶振（用于定时器 1），
- 18. 按钮开关 S1 和 S2，
- 19. MCP9701A 模拟温度传感器，
- 20. 25LC256 电可擦除可编程只读存储器（EEPROM），
- 21. 跳线 JP2，用于启用/禁用 EEPROM，
- 22. 跳线 JP3，用于启用/禁用 LCD，
- 23. 主微控制器的晶振（10 MHz），
- 24. PICtail 子板连接器，
- 25. LCD 的 I/O 扩展器，
- 26. 用户原型区，
- 27. LCD，
- 28. 跳线 J2，用于在 3.3 V 和 5 V 之间选择（默认情况下 Vdd 电压为 +5 V），
- 29. 跳线 J14，用于与 PIM 配合使用。

要使用板载 PIC18F8722 微控制器的 Explorer 开发板，应配置以下开关和跳线：

-   * 将开关 S4 设置为 PIC 以选择板载微控制器，
-   * 通过在 JP1 处连接跳线来启用 LED，
-   * 通过在 JP3 处连接跳线来启用 LCD，
-   * 将跳线 J4 连接到 MAIN 以对主微控制器（PIC18F8722）进行编程。

Explorer 可使用多种硬件工具进行编程，例如 PICkit 2/3、ICD 2/3 和实时片内模拟器（ICE）。在本章中，我们将学习如何使用 PICkit 3 和 ICD 3 程序员/调试器工具对程序进行编程和调试。

### 3.1.1 Explorer 开发板上的模块连接

Explorer 开发板上的各个模块连接如下：

- 八个 LED 连接到微控制器的 PORTD（通过移除跳线 JP1 可以断开 LED）。
- LCD 由端口引脚 RC3、RC4 和 RC5 控制。
- 开关 S1 连接到端口引脚 RB0（低电平有效）。
- 开关 S2 连接到端口引脚 RA5（低电平有效）。
- 开关 S3 连接到主清除（MCLR）复位输入。
- 开关 S4 是 MCLR 选择开关。
- 电位器通过电阻连接到 AN0 输入，可从 0 V 调节到 Vpp。
- 模拟温度传感器 MCP9701A 连接到端口引脚 RA1。
- RS232-USB 端口连接到引脚 RC6 和 RC7。

![](img/1211a917271e756b4192a7e17be95088_30_0.png)

图 3.2：Explorer 开发板的简化框图。

图 3.2 显示了 Explorer 开发板上模块连接的简化框图。请注意，板上的各种芯片由可调电压源 V_VAR 供电，默认设置为 +5 V。该板由外部 9 V 直流电源适配器供电，该适配器可提供高达 1.3 A 的电流。

### 3.1.2 使用 PICkit 3 进行编程/调试

PICkit 3 程序员/调试器可以连接到 Explorer 开发板左上角的 6 针连接器，用于对用户程序进行编程和调试。

## 3.2 MPLAB X IDE

MPLAB X IDE 是集成开发环境（类似于 mikroC Pro for PIC IDE），使用户能够创建源文件、编辑、编译、模拟、调试，并借助兼容的程序员/调试器设备将生成的代码发送到目标微控制器。Microchip Inc. 网站（http://www.microchip.com/pagehandler/en-us/family/mplabx/）包含有关 MPLAB X IDE 功能和用法的详细信息。在本章中，我们将学习使用此 IDE 进行程序开发的步骤。

MPLAB X IDE 可在 Microchip Inc. 网站（http://www.microchip.com/pagehandler/en-us/family/mplabx/#downloads）上获取，在使用前必须安装到您的 PC 上。撰写本书时，MPLAB X IDE 的最新版本为 v1.85。

## 3.3 MPLAB XC8 编译器

MPLAB XC8 编译器是专为 PIC10/12/16/18 系列微控制器开发的强大 C 编译器（也有适用于 24 位和 32 位 PIC 微控制器的版本）。MPLAB XC8 编译器有三个版本：Pro、Standard 和 Free。在本书中，我们将使用 Free 版本。不同版本之间的主要区别在于编译过程中应用的优化级别。

XC8 编译器必须在安装 MPLAB X IDE 后安装。编译器可以在 MPLAB X IDE 安装的最后阶段安装。或者，也可以从 Microchip Inc. 网站（http://www.microchip.com/pagehandler/en-us/devtools/mplabxc/）安装。撰写本书时，编译器的最新版本为 v1.20。

XC8 语言与 mikroC Pro for PIC 语言有许多相似之处。在本章中，我们将学习开发基于 XC8 的简单项目的步骤。还将解释两种语言之间的相似之处和差异。

## 示例 3.1—简单项目

本节给出了一个简单项目，以展示使用 MPLAB X IDE 创建源文件、编译文件，并使用 PICkit 3 将生成的 hex 文件下载到 Explorer 开发板上的 PIC18F8722 微控制器的步骤。

在本项目中，我们将使用按钮开关 S1 和连接到端口引脚 RD0 的 LED。每当按下按钮时，程序都会点亮 LED。

## 解决方案 3.1

步骤如下。

- 步骤 1. 双击图标启动 MPLAB X IDE。您应该会看到如图 3.3 所示的启动窗口。
- 步骤 2. 将右侧光标向下移动并单击图标 Create New Project。选择默认值（类别：Microchip Embedded，项目：Standalone Project），如图 3.4 所示，因为我们正在创建一个新的独立项目。
- 步骤 3. 单击 Next。选择目标微控制器。系列：Advanced 8-bit MCUs (PIC18)，器件：PIC18F8722，如图 3.5 所示。
- 步骤 4. 单击 Next 并选择硬件工具：PICkit 3，如图 3.6 所示。
- 步骤 5. 单击 Next。选择编译器 XC8，如图 3.7 所示。
- 步骤 6. 单击 Next。为您的项目命名。在本示例中，项目命名为 BUTTON-LED，并存储在文件夹 C:\Users\Dogan\MPLABXProjects 中。单击 Set as main project 选项，如图 3.8 所示。
- 步骤 7. 单击 Finish 以创建所需的项目文件。

![](img/1211a917271e756b4192a7e17be95088_32_0.png)

图 3.3：MPLAB X IDE 的启动窗口。

![](img/1211a917271e756b4192a7e17be95088_33_0.png)

图 3.4：创建独立项目。

![](img/1211a917271e756b4192a7e17be95088_33_1.png)

图 3.5：选择目标微控制器。

步骤 8. 在左侧窗口中右键单击 Source Files，然后选择 New -> C Main File。将新源文件命名为 NEWMAIN（扩展名 .C），如图 3.9 所示。
步骤 9. 单击 Finish，您应该会得到一个空模板 C 文件，如图 3.10 所示。

- 硬件工具
  - ICD 3
  - PICkit2
  - PICkit3
  - PM3
  - Real ICE
  - 模拟器
- Microchip 入门套件
  - MCHV
  - MICROSTICK
  - SKDE 33 AUDIO
  - SKDE Memory
  - SKDE PIC18FJ
  - SKDE PIC24F 1
  - SKDE PIC24H SENSOR
  - SKDE PIC32

图 3.6：选择 PICkit 3。

- 编译器工具链
  - C18
    - C18 (v3.40) [C:\Program Files (x86)\Microchip\mplabc18\v3.40\bin]
  - HI-TECH C PIC18-PRO (未找到)
  - HI-TECH C PIC18-STD (未找到)
  - mpasm
    - mpasm (v5.42) [C:\Program Files (x86)\Microchip\mplabc18\v3.40\bin]
    - mpasm (v5.51) [C:\Program Files (x86)\Microchip\MPLABX\mpasmx]
  - XC8
    - XC8 [C:\Program Files (x86)\Microchip\xc8\v1.12\bin]
    - XC8 (v1.20) [C:\Program Files (x86)\Microchip\xc8\v1.20\bin]

图 3.7：选择 XC8 编译器。




## 选择项目名称和文件夹

项目名称: BUTTON-LED
项目位置: C:\Users\Dogan\MPLABXProjects
项目文件夹: C:\Users\Dogan\MPLABXProjects\BUTTON-LED.X
[ ] 覆盖现有项目。
[ ] 同时删除源文件。
[x] 设为主项目
[ ] 使用项目位置作为项目文件夹
编码: ISO-8859-1

图 3.8: 为项目命名。

## 名称和位置

文件名: NEWMAIN
扩展名: c
[ ] 将此扩展名设为默认
项目: BUTTON-LED
文件夹:
创建的文件: C:\Users\Dogan\MPLABXProjects\BUTTON-LED.X\NEWMAIN.c

图 3.9: 创建新源文件。

```
/*
 * File:   NEWMAIN.c
 * Author: Dogan
 *
 * Created on 03 August 2013, 13:54
 */
#include <stdio.h>
#include <stdlib.h>
/*
 *
 */
int main(int argc, char** argv) {
    return (EXIT_SUCCESS);
}
```

图 3.10: 模板 C 文件。

步骤 10. 通过插入以下行来修改文件，用于我们的程序。当连接到端口引脚 RB0 的推按开关 S1 被按下时，该程序将打开连接到端口引脚 RD0 的 LED。有关 MPLAB X IDE 中程序清单的部分内容，请参见图 3.11：

```
/********************************************************************
 *  File:   NEWMAIN.c
 *  Author: Dogan
 *  Date:   August, 2013
 *
 *  This program uses the PICDEM PIC18 EXPLORER DEVELOPMENT BOARD.
 *  The program turns on an LED when a push-button switch is pressed.
 *
 *  The LED is connected to port pin RD0, and the switch is connected to
 *  port pin RB0 of the microcontroller.
 *
 ********************************************************************/
#include <xc.h>
// Configuration: Ext reset, Watchdog OFF, HS oscillator
// #pragma config MCLRE = ON, WDT = OFF, OSC = HS
// Define switch and LED connections
#define S1 PORTBbits.RB0
#define LED PORTDbits.RD0
// Define clock frequency
#define _XTAL_FREQ 10000000
//
```

```
// Start of main program
//
int main()
{
    TRISBbits.TRISB0 = 1;    // Configure RB0 as input
    TRISBbits.TRISB0 = 0;    // Configure PORTD as outputs
    MEMCONbits.EBDIS = 1;    // Enable PORTD I/O functions
    for(;;)
    { // DO FOREVER
        if(S1 == 0)LED = 1; else LED = 0;
    }
}
```

程序描述如下：

- 程序开头的 #include <xc.h> 语句标识正在使用的微控制器，并调用相应的头文件以在程序开头包含处理器特定的定义（请注意，mikroC Pro for PIC 编译器不需要头文件）。
- 配置语句 #pragma config MCLRE = ON, WDT = OFF, OSC = HS 定义处理器配置。在此，主清除（复位）已启用，看门狗定时器已关闭，外部高速晶振被选为时钟源。XC8 编译器安装目录的 docs 目录中的文件 pic18_chipinfo.html（通常为文件夹：C:/Program Files (x86)/Microchip/xc8/v1.20/docs/pic18_chipinfo.html）包含所有处理器列表以及每个处理器的所有可能配置选项列表。
- 语句 #define S1 PORTBbits.RB0 将符号 S1 定义为端口引脚 RB0。同样，语句 #define LED PORTDbits.RD0 将符号 LED 定义为微控制器的端口引脚 RD0。
- 然后将微控制器时钟频率定义为 10 MHz。
- 在主程序开始时，端口引脚 RB0 被配置为输入端口。同样，RD0 被配置为输出端口。

![](img/1211a917271e756b4192a7e17be95088_37_0.png)

图 3.11: 程序清单。

![](img/1211a917271e756b4192a7e17be95088_38_0.png)

- 通过设置 MEMCON 位 EBDIS 启用 PORTD I/O 功能（请参见 PIC18F8722 数据手册）。
- 程序随后进入无限循环，其中检查开关 S1。每当按下开关时（即当 S1 变为 0 时），LED 将被点亮。

步骤 11. 单击“生成主项目”按钮（显示为锤子图标）编译程序。程序应成功编译，并应显示“加载完成”消息。

步骤 12. 将 PICkit 3 编程器/调试器连接到 Explorer 开发板。单击“制作并编程器件主项目”按钮，将程序加载到 Explorer 开发板上的目标微控制器。当目标微控制器被编程时，您应看到“编程”然后“编程/验证完成”的消息。

步骤 13. 现在，当按下推按开关 S1 时，连接到 RD0 的 LED 应该亮起（图 3.12）。

## 示例 3.2 闪烁 LED

在此简单示例中，我们将编写一个程序，以 1 秒间隔闪烁 Explorer 开发板上的所有 LED。

## 解决方案 3.2

所需程序名为 FLASH.C，其清单如图 3.13 所示。请注意，在此程序中，1 秒延迟是使用内置函数 Delay10KTCYx(n) 创建的。该函数创建 10,000*n 个指令周期。使用 10-MHz 时钟时，指令周期为 10/4 = 2.5 MHz，其周期为 0.4 µs。因此，Delay10KTCYx 的每个单位

```
/*********************************************************************/
* File:   FLASH.c
* Author: Dogan
* Date:   August, 2013
*
* This program uses the PICDEM PIC18 EXPLORER DEVELOPMENT BOARD.
* The program flashes all the LEDs on the board with 1 s interval
*
* The LEDs are connected to PORTD of the microcontroller
*
*********************************************************************/
#include <xc.h>

// Configuration: Ext reset, Watchdog OFF, HS oscillator
// #pragma config MCLRE = ON, WDT = OFF, OSC = HS
//

// Define LED connections
#define LEDS PORTD

// Define clock frequency
#define _XTAL_FREQ 10000000

//

// Start of main program
//

void main()
{
    TRISD = 0;          // Configure PORTD as outputs
    MEMCONbits.EBDIS = 1; // Enable PORTD I/O functions

    for(;;)             // Do FOREVER
    {
        LEDS = 0;       // LEDs OFF
        Delay10KTCYx(250); // 1 s delay
        LEDS = 0xFF;    // LEDs ON
        Delay10KTCYx(250); // 1 s delay
    }
}
```

图 3.13: 闪烁所有 LED。

对应 0.4 µs × 10,000 = 4 ms。要生成 1 秒延迟，参数应为 1000/4 = 250。

## 示例 3.3—以调试模式运行

在本节中，我们将了解如何调试示例 3.2 中开发的程序。调试程序的步骤如下：

- 单击“为调试生成主项目”（图 3.14）以调试模式编译程序。

![](img/1211a917271e756b4192a7e17be95088_40_0.png)

![](img/1211a917271e756b4192a7e17be95088_40_1.png)

![](img/1211a917271e756b4192a7e17be95088_40_2.png)

- 单击“为调试编程器件主项目”（图 3.15）加载目标微控制器。
- 单击“调试” → “离散调试器操作” → “启动调试器主项目”（图 3.16）启动调试器。您应看到消息“目标复位已调试”。
- 按 F7 单步执行程序。按 F8 逐过程执行延迟函数。在单步执行程序时，您应看到 LED 亮起和熄灭。

您可以通过单击程序左侧列中的数字来在程序中设置断点。或者，可以通过单击“调试” → “新建断点”来设置断点。

可以通过单击“窗口” → “PIC 内存视图”然后选择所需显示来观察程序内存、特殊功能寄存器 (SFR)、配置位和 EE 数据。图 3.17 显示 SFR 列表。

![](img/1211a917271e756b4192a7e17be95088_41_0.png)

图 3.17: 显示 SFR。

可以通过单击“窗口” -> “调试”并选择所需功能来监视程序变量、断点、调用堆栈等。

### 3.3.1 使用 MPLAB X 对其他开发板进行编程

在某些应用中，程序可能使用 MPLAB XC8 编译器开发，但我们使用的开发板可能不是 Microchip 开发板。在这种情况下，我们可以使用 MPLAB XC8 编译程序并生成十六进制代码。然后可以使用外部编程器或带有板载编程器的开发板将程序（十六进制代码）加载到目标微控制器。

此处给出了一个示例，其中示例 3.2 中开发的程序被加载到流行的 EasyPIC V7 开发板（www.mikroe.com）上的微控制器。该板包括一个 ICD 3 兼容插座，用于使用 Microchip 编程/调试硬件工具进行编程/调试。在此示例中，使用 ICD 3 调试器/编程器设备对 EasyPIC V7 进行编程。在本书的项目部分中，我们将使用 EasyPIC V7 开发板，配合 mikroC Pro for PIC 和 MPLAB XC8 编译器。

## 示例 3.4

在此示例中，我们将修改示例 3.2 中的程序，以闪烁 EasyPIC V7 开发板上的 PORTD LED。该板配备了使用 8-MHz 晶振运行的 PIC18F45K22 微控制器。

## 解决方案 3.4

如示例 3.1 所述创建项目。将微控制器器件选择为 PIC18F45K22，硬件工具选择为 ICD 3。所需程序清单如图 3.18 所示。请注意，由于此处使用了不同的微控制器，代码存在一些差异。




/********************************************************************
 * File:   FLASH.c
 * Author: Dogan
 * Date:   August, 2013
 *
 * This program uses the EasyPIC V7 development board.
 * The program flashes all the LEDs on the board with 1 s interval
 *
 * The LEDs are connected to PORTD of the microcontroller
 *
 ********************************************************************/
#include <xc.h>
// Configuration: Ext reset, Watchdog Off, HS oscillator
// pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
//
// Define LED connections
#define LEDS PORTD
//
// Define clock frequency
#define _XTAL_FREQ 8000000
//
// Start of main program
//
void main()
{
   TRISD = 0;      // Configure PORTD as outputs
   for(;;)         // Do FOREVER
   {
      LEDS = 0;    // LEDs OFF
      Delay10KTCYx(250); // 1 s delay
      LEDS = 0xFF; // LEDs ON
      Delay10KTCYx(250); // 1 s delay
   }
}

图 3.18: 程序清单。

按前面所述编译程序。现在，我们将程序传输到 EasyPIC V7 开发板上的微控制器。步骤如下：

- 将 ICD 3 的 USB 端口连接到 PC。
- 将 ICD 3 插头插入 EasyPIC V7 板上的 ICD 插座。
- 打开开发板电源。
- 在 MPLAB X IDE 中单击 *生成并编程设备主项目* 将程序加载到目标微控制器。
- 通过将开关 SW3 PORTD 设置为 ON 来启用 EasyPIC V7 板上的 PORTD LED。您应该看到 LED 闪烁。

如果您的计算机上已安装旧版 MPLAB IDE，则在加载目标微控制器之前可能需要选择正确的 ICD 3 驱动程序。步骤如下：

- 选择“所有程序” → Microchip → MPLAB X IDE → MPLAB 驱动程序切换器。您应该会看到如图 3.19 所示的窗口。
- 选择 ICD3 和 MPLAB X，然后单击“应用更改”，如图 3.20 所示。

![](img/1211a917271e756b4192a7e17be95088_43_0.png)

图 3.19: 驱动程序切换器窗口。

![](img/1211a917271e756b4192a7e17be95088_43_1.png)

图 3.20: 选择 ICD 3 驱动程序。

![](img/1211a917271e756b4192a7e17be95088_44_0.png)

图 3.21: 将 ICD 3 连接到 EasyPIC V7 板。

图 3.21 显示将 ICD 3 调试器/编程器连接到 EasyPIC V7 板的 ICD 插座。

也可以使用任何类型的 PIC 编程设备将生成的十六进制代码加载到 PIC 微控制器中，只要该设备支持所使用的微控制器即可。

## 3.3.2 XC8 语言的特性

在本节中，我们将探讨 XC8 C 语言的一些特性。不熟悉 C 语言的读者在继续本章之前应先阅读第 4 章。mikroC Pro for PIC 与 XC8 之间的差异将在适当的地方给出。

有关 XC8 语言的详细信息可从 Microchip Inc. 网站提供的 MPLAB XC8 编译器用户指南中获得。

## 程序模板

创建新的 XC8 程序时，编译器会生成图 3.22 所示的模板。在我们的程序中，我们将修改此模板，并改用图 3.23 给出的模板。

```
/*
 * File:  newmain.c
 * Author: Dogan Ibrahim
 *
 * Created on November 6, 2013, 4:21 PM
 *
 * #include <stdlib.h>
 * #include <stdlib.h>
 *
 * /
 *
 * int main(int argc, char** argv) {
 *     return (EXIT_SUCCESS);
 * }
```

图 3.22: 编译器创建的 XC8 程序模板。

```
/* File: Filename.c
 * Author: Author name
 * Date: Date program created
 *
 * Write a brief description of the program here, including the type of
 * microcontroller used, I/O connections etc.
 *
 * ************************************************************************/
 #include <xc.h>

 // Define Configuration fuse settings
 #pragma config -------

 // Define clock frequency
 #define _XTAL_FREQ ------

 //
 // Start of main program
 //
 int main()
 {
     Program body......
 }
```

图 3.23: 修改后的程序模板。

XC8 程序具有以下结构：

```
Program description
#include <xc.h>
Configuration bits
Oscillator frequency
Global variables
Functions
Main program
```

程序开头必须声明单个头文件 <xc.h>，以声明所有编译器和设备特定的类型及 SFR。

## 变量类型

XC8 支持表 3.1 所示的变量类型。请注意，单独的变量类型 char 与 unsigned char 相同。

此外，XC8 编译器支持使用关键字 double 和 float 声明的 24 位或 32 位浮点变量。

## 常量

常量对象是只读的，并存储在微控制器的程序存储器中。程序中值不变的对象应存储为常量，以节省有限的随机存取存储器空间。

| 类型 | 大小 (位) |
| :--- | :--- |
| 位 | 1 |
| 无符号 char | 8 |
| 有符号 char | 8 |
| 无符号 short | 16 |
| 有符号 short | 16 |
| 无符号 int | 16 |
| 有符号 int | 16 |
| 无符号 short long | 24 |
| 有符号 short long | 24 |
| 无符号 long | 32 |
| 有符号 long | 32 |
| 无符号 long long | 32 |
| 有符号 long long | 32 |

常量声明示例如下：

```
const int Max = 10;        // constant integer
const int Tbl[] = {0, 2, 4, 6, 8}; // constant table
const Tbl[] @0x100 = {2, 4, 6, 8}; // constant table
```

在最后一个示例中，表常量从程序存储器位置 0x100 开始存储。

## 持久性限定符

持久性限定符可用于指示变量不应被运行时启动代码清除。示例如下：

```
static persistent int x;
```

## 访问单个 I/O 引脚

可以通过指定端口名，后跟单词 bits，然后是点符号和端口引脚名来访问单个 I/O 引脚。示例如下：

```
PORTBbits.RB0 = 1; // Set RB0 of PORTB to 1
```

## 访问变量的单个位

可以使用以下宏定义设置或重置变量的单个位：

```
#define setbit(var, bit) ((var))=(1 << (bit)))
#define clrbit(var, bit) ((var)) = (~(1 << (bit)))
```

以下示例设置变量 Count 的第 2 位：

```
setbit(Count, 2);
```

## 指定配置位

应使用 #pragma config 指令为微控制器编程配置位。示例如下：

```
#pragma config MCLR = ON, WDT = OFF
```

## C 程序中的汇编语言指令

可以使用 asm 语句将汇编语言指令插入 C 程序。示例如下：

```
asm("MOVLW 12");
```

## 中断服务例程

中断服务例程由关键字 interrupt 识别，后跟例程名。示例如下：

```
void interrupt Myint(void)
{
    Body of the interrupt service routine
}
```

中断优先级可在关键字 interrupt 之后指定。例如，

```
void interrupt low_priority Myint(void)
{
    Body of the interrupt service routine
}
```

如果需要在主程序和中断服务例程之间访问变量，则建议将此类变量声明为 volatile。

语句 ei() 和 di() 分别启用和禁用全局中断。

## 程序启动

函数 main() 是复位后执行的第一个函数。但是，复位后，编译器提供的称为启动代码的附加代码会先执行。启动代码将控制权转移给函数 main()。在启动代码期间，已赋值的全局变量会加载这些值，未赋值的全局变量会清零。函数 main() 末尾包含跳转到地址 0 (复位) 的指令。因此，如果在 main() 的最后一条指令后包含 return 语句，或者代码执行到达 main() 末尾的最终终止括号，则程序将执行软件复位。建议在程序末尾添加一个循环，以便程序在末尾永远不会执行软复位。

## MPLAB XC8 软件库函数

MPLAB XC8 编译器包含大量在程序开发期间非常有用的软件库。在本节中，我们将探讨一些常用的库函数。

### __delay_ms, __delay_us _delay, _delay3

函数 __delay_ms 和 __delay_us 可用于在程序中创建小的毫秒和微秒延迟。在使用这些函数之前，应使用定义 _XTAL_FREQ 声明时钟频率。假设时钟频率为 8 MHz，以下代码生成 20-ms 延迟：

```
#define _XTAL_FREQ 8000000
__delay_ms(20);
```



函数 __delay 用于根据参数中指定的指令周期创建延迟。在以下示例中，延迟为 20 个指令周期：

```
__delay(20);
```

函数 __delay3 用于基于指令周期的 3 倍创建延迟。在以下示例中，延迟为 60 个指令周期：

```
__delay3(20);
```

### __EEPROM_DATA

此函数将数据存储在 EEPROM 内存中。数据必须以 8 字节为块指定。示例如下：

```
__EEPROM_DATA(0x01,0x03,0x20,0x3A,0x00,0x78,0xAA,0x02);
```

### ab, labs

返回整数（abs）或长整型（labs）的绝对值。程序开头必须声明头文件 <stdlib.h>。示例如下：

```
#include <xc.h>
#include <stdlib.h>
signed int x, y;
x = -3;        // x = -3
y = abs(x);    // y = 3
```

### cos, sin, tan

这些函数返回三角函数的结果。参数必须以弧度为单位。程序开头必须包含头文件 <math.h>。以下示例用于计算 30° 的正弦值并将结果存储在变量 s 中：

```
#include <xc.h>
#include <math.h>
#define conv 3.14159/180.0
float s;
s = sin(30 * conv);
```

### cosh, sinh, tanh

这些函数实现双曲函数 cosh、sinh 和 tanh。程序开头必须包含头文件 <math.h>。以下示例用于计算 3.2 的双曲正弦值：

```
#include <xc.h>
#include <math.h>
float s;
s = sinh(3.2);
```

### acos, asin, atan, atan2

这些函数返回以弧度为单位的三角函数反函数。程序开头必须包含头文件 <math.h>。

### itoa

此函数将数字转换为指定进制的字符串。程序开头必须包含头文件 <math.h>。在以下示例中，数字 25 被转换为十六进制基数的字符串并存储在变量 bufr 中：

```c
#include <xc.h>
#include <math.h>

char bufr[5];
itoa(bufr, 25, 16);
```

### log, log10

函数 log 返回浮点数的自然对数。函数 log10 返回以 10 为底的对数。程序开头必须包含头文件 <math.h>。

### memset

此函数用指定字节填充 n 字节的内存。程序开头必须包含头文件 <string.h>。在以下示例中，bufr 被填充 10 个字符 'x'：

```c
#include <xc.h>
#include <string.h>

char bufr[10];
memset(bufr, 'x', 10);
```

### rand

这是一个随机数生成器函数。它返回一个介于 0 和 32,767 之间的整数，每次调用函数时都会改变。程序开头必须包含头文件 <stdlib.h>。起始点使用函数 srand 设置。示例如下：

```c
#include <xc.h>
#include <stdlib.h>

srand(5);
j = rand();
```

### round

此函数将参数四舍五入到浮点格式的最接近整数值。程序开头必须包含头文件 <math.h>。示例如下：

```c
#include <xc.h>
#include <math.h>
double rnd;
rnd = round(23.456);
```

### SLEEP

用于将微控制器置于睡眠模式。

### sqrt

此函数计算浮点数的平方根。程序开头必须包含头文件 <math.h>。

### 字符串函数

提供的部分字符串函数如下：

- Strcat, strncat: 字符串连接
- Strchr, strrchr: 字符串查找
- Strcmp, strncmp: 字符串比较
- Strcpy, strncpy: 字符串复制
- Strlen: 字符串长度
- Strstr, Strprk: 字符串中字符的出现

### tolower, toupper, toascii

将小写字符转换为大写字符，大写字符转换为小写字符，以及转换为 ASCII。

### trunc

此函数将参数四舍五入到最接近的整数。程序开头必须包含头文件 <math.h>。

### MPLAB XC8 外设库

除了 XC8 编译器提供的有用函数外，还提供了一些外设库，可在使用外设设备开发复杂项目时派上用场。这些库中的一些用于 LCD、SD 卡、USB 端口、CAN 总线、I²C 总线、SPI 总线等。

## 3.4 总结

本章介绍了 MPLAB XC8 C 编译器的基本特性。通过逐步示例展示了如何使用 MPLAB X IDE 创建项目以及如何将可执行代码加载到目标微控制器中。

示例展示了如何在两个流行的开发板上加载目标微控制器：PICDEM 18 Explorer 开发板和 EasyPIC V7 开发板。

最后，列出了一些常用的 MPLAB XC8 函数。有兴趣的读者可以从 _MPLAB XC8 编译器用户指南_ 中获取更多详细信息。

## 3.5 练习

- 1. 编写一个 XC8 C 程序，将 PORTC 的位 0 和位 7 设置为逻辑 1。
- 2. 编写一个 XC8 C 程序，连续递减计数并将计数发送到 PORTB。
- 3. 编写一个 C 程序，将 10 元素数组的每个元素乘以数字 2。
- 4. 解释如何访问端口的各个位。编写代码以清除 PORTB 的位 3。
- 5. 编写一个 XC8 C 程序，计算数组中存储数字的平均值。假设数组名为 **M**，且包含 20 个元素。
- 6. 编写一个函数将英寸转换为厘米。该函数应以浮点数接收英寸，然后计算等效厘米数。
- 7. 一个 LED 连接到 PIC18F8722 微控制器的端口引脚 RB7。编写一个程序闪烁 LED，使开启时间为 5 秒，关闭时间为 3 秒。
- 8. 编写一个程序，计算 0° 到 90°（每步 10°）的角度的三角正弦值。将结果存储在浮点数组中。
- 9. 解释如何将编译后的 XC8 C 程序下载到 PICDEM 18 Explorer 开发板上的目标微控制器。
- 10. 解释如何使用 PICkit 3 程序员/调试器和 PICDEM 18 Explorer 开发板调试程序。
- 11. 解释如何将编译后的 XC8 程序下载到 EasyPIC V7 开发板上的目标微控制器。

# 微控制器程序开发

## 章节大纲

- 4.1 使用 PDL 和流程图 52
- 4.1.1 BEGIN—END 52
- 4.1.2 顺序 52
- 4.1.3 IF—THEN—ELSE—ENDIF 52
- 4.1.4 DO—ENDDO 54
- 4.1.5 REPEAT—UNTIL 55
- 4.1.6 调用子程序 55
- 4.1.7 子程序结构 56
- 4.2 示例 57
- 4.3 在流程图中表示 for 循环 63
- 4.3.1 方法 1 63
- 4.3.2 方法 2 64
- 4.3.3 方法 3 64
- 4.4 总结 64
- 4.5 练习 65

在编写程序之前，首先思考和规划程序结构总是有帮助的。虽然简单程序可以直接编写代码而无需任何准备就轻松开发，但如果先推导出算法，复杂程序的开发几乎总是会变得更容易。一旦算法准备就绪，编写实际程序就不是一项困难的任务。

程序的算法可以用多种图形和文本方法描述，例如流程图、结构图、数据流图和程序描述语言（PDL）。图形技术的问题是，绘制带有内部文本的形状可能非常耗时。此外，修改使用图形技术描述的算法也是一项繁琐的任务。

流程图对于描述小型程序中的控制流和数据流非常有用，此类程序通常只有少数几个图表，一般不超过一两页。PDL 可用于描述小型到中型程序中的控制流和数据流。PDL 描述的主要优点是，由于它仅由文本组成，因此修改给定的 PDL 非常容易。

在本书中，我们将主要使用 PDL，但也会在认为有用的地方提供流程图。接下来的几个部分简要描述了基本构建块的



PDL 及其等效流程图。读者可自行决定在程序开发过程中使用哪种方法。

## 4.1 使用 PDL 和流程图

PDL 是一种自由格式的类英文文本，用于描述程序中的控制流和数据流。PDL 不是一种编程语言。它是一些关键字的集合，使程序员能够以逐步且逻辑的方式描述程序的操作。在本节中，我们将学习基本的 PDL 语句及其等效流程图。当需要开发中型到大型程序时，PDL 相对于流程图的优势将变得显而易见。

### 4.1.1 BEGIN–END

每个 PDL 程序描述应以 BEGIN 开始，以 END 语句结束。PDL 描述中的关键字应加以突出显示，以便于阅读。程序语句应缩进，并在 PDL 关键字之间进行描述。示例如图 4.1 所示，并附带等效流程图。

![](img/1211a917271e756b4192a7e17be95088_54_0.png)

图 4.1：BEGIN–END 语句及其等效流程图。

### 4.1.2 顺序结构

对于正常的顺序结构，程序语句应使用英文文本编写，以描述要执行的操作。示例如图 4.2 所示，并附带等效流程图。

- 启动电机
- 打开 L
- 打开 M
- 等待 2 s

![](img/1211a917271e756b4192a7e17be95088_55_0.png)

图 4.2：顺序结构及其等效流程图。

```
IF L = 1 THEN
Check valve
Turn ON Y
ENDIF
```

![](img/1211a917271e756b4192a7e17be95088_55_1.png)

图 4.3：使用 IF–THEN–ENDIF 语句。

```
IF L = 1 THEN
Check valve
Turn ON Y
ELSE
Turn OFF X
Turn ON motor
ENDIF
```

![](img/1211a917271e756b4192a7e17be95088_55_2.png)

图 4.4：使用 IF–THEN–ELSE–ENDIF 语句。

### 4.1.4 DO—ENDDO

当需要在程序中创建迭代，或条件或无条件循环时，应使用 DO—ENDDO 语句。每个 DO 语句应以 ENDDO 结束。其他关键字，如 FOREVER 或 WHILE，可在 DO 语句之后使用，分别表示无限循环或条件循环。图 4.5 显示了一个执行 10 次的 DO—ENDDO 循环示例。图 4.6 显示了使用 FOREVER 语句创建的无限循环。图中还显示了等效流程图。

```
...... times
DO 10 times
    Turn ON L
    Wait 2 s
    Turn OFF L
    Wait 2 s
ENDDO
......
```

![](img/1211a917271e756b4192a7e17be95088_56_0.png)

图 4.5：使用 DO—ENDDO 语句。

```
DO FOREVER
    Turn ON L
    Wait 2 s
    Turn OFF L
    Wait 2 s
ENDDO
......
```

![](img/1211a917271e756b4192a7e17be95088_56_1.png)

图 4.6：使用 DO—FOREVER 语句。

### 4.1.5 REPEAT–UNTIL

REPEAT–UNTIL 类似于 DO–WHILE，但在此情况下，REPEAT–UNTIL 块内的语句至少执行一次，而 DO–WHILE 内的语句可能根本不会执行，如果在进入 DO 语句之前条件不满足。示例如图 4.7 所示，并附带等效流程图。

```
REPEAT
Turn ON L
Wait 2 s
Turn OFF L
Wait 2 s
UNTIL button pressed
.......
```

![](img/1211a917271e756b4192a7e17be95088_57_0.png)

图 4.7：使用 REPEAT–UNTIL 语句。

### 4.1.6 调用子程序

在某些应用中，程序由主程序和若干子程序（或函数）组成。PDL 中的子程序激活应通过在子程序名称前添加 CALL 语句来表示。在流程图中，应使用两侧带有垂直线的矩形来表示子程序的调用。图 4.8 显示了子程序调用的示例，包括 PDL 描述和流程图。如果需要，可选地列出函数的输入–输出数据。以下示例显示如何将温度作为输入传递给函数 DISPLAY：

```
CALL DISPLAY(i: temperature)
```

在以下函数调用中，温度被传递给名为 CONV 的函数。该函数将温度格式化为显示格式，并将其返回给调用程序：

```
CALL CONV(i: temperature, o: formatted temperature)
```

......
打开 L
等待 2 s
关闭 L
等待 2 s
CALL DISPLAY
......

![](img/1211a917271e756b4192a7e17be95088_58_0.png)

图 4.8：调用子程序。

### 4.1.7 子程序结构

子程序应分别以关键字 BEGIN/name 和 END/name 开始和结束，其中 name 是子程序的名称。在流程图表示中，应在 BEGIN 框内绘制一条水平线，并将子程序名称写在框的下半部分。图 4.9 显示了子程序结构的示例，包括 PDL 描述和流程图。

中断服务例程可以使用相同的方法表示，但可以在函数名前插入关键字 ISR 以标识该函数实际上是一个中断服务例程。例如，在图 4.9 中，假设函数 DISPLAY 是一个中断服务例程，则函数体可以写为

```
BEGIN/DISPLAY
Turn ON L
Wait 2 s
Turn OFF L
Wait 2 s
END/DISPLAY
```

![](img/1211a917271e756b4192a7e17be95088_58_1.png)

图 4.9：子程序结构。

## 4.2 示例

本节给出了一些示例，以展示如何在程序开发中使用 PDL 和流程图。

### 示例 4.1

需要编写一个程序，将十六进制数 "A" 到 "F" 转换为十进制格式。使用 PDL 显示算法，并绘制流程图。假设要转换的数称为 HEX_NUM，输出数称为 DEC_NUM。

### 解答 4.1

所需的 PDL 为

```
BEGIN
    IF HEX_NUM = "A" THEN
        DEC_NUM = 10
    ELSE IF HEX_NUM = "B" THEN
        DEC_NUM = 11
    ELSE IF HEX_NUM = "C" THEN
        DEC_NUM = 12
    ELSE IF HEX_NUM = "D" THEN
        DEC_NUM = 13
    ELSE IF HEX_NUM = "E" THEN
        DEC_NUM = 14
    ELSE IF HEX_NUM = "F" THEN
        DEC_NUM = 15
    ENDIF
END
```

所需的流程图如图 4.10 所示。请注意，编写 PDL 语句比绘制流程图形状并在其中写文本要容易得多。

![](img/1211a917271e756b4192a7e17be95088_60_0.png)

图 4.10：流程图解答。

### 示例 4.2

程序部分的 PDL 如下：

```
J = 0
M = 0
DO WHILE J < 10
  DO WHILE M < 20
    Flash the LED
    Increment M
  ENDDO
  Increment J
ENDDO
```

展示如何用流程图实现此 PDL。

### 解答 4.2

所需的流程图如图 4.11 所示。同样请注意，即使是简单的嵌套 DO WHILE 循环，流程图也可能非常复杂。

![](img/1211a917271e756b4192a7e17be95088_61_0.png)

图 4.11：流程图解答。

### 示例 4.3

需要编写一个程序来计算 1 到 100 之间整数的和。使用 PDL 显示算法，并绘制流程图。假设和将存储在名为 SUM 的变量中。

### 解答 4.3

所需的 PDL 为

```
BEGIN
SUM = 0
I = 1
DO 100 TIMES
SUM = SUM + I
Increment I
ENDDO
END
```

所需的流程图如图 4.12 所示。

![](img/1211a917271e756b4192a7e17be95088_62_0.png)

图 4.12：流程图解答。

### 示例 4.4

需要编写一个程序来计算 1 到 10 之间（包含 1 和 10）所有偶数的和。使用 PDL 显示算法，并绘制流程图。假设和将存储在名为 SUM 的变量中。

### 解答 4.4

所需的 PDL 为

```
BEGIN
SUM = 0 ;
CNT = 1
REPEAT
IF CNT is even number THEN
SUM = SUM + CNT
ENDIF
INCREMENT CNT
UNTIL CNT > 10
END
```

所需的流程图如图 4.13 所示。请注意，即使是如此简单的问题，流程图也可能非常复杂。

![](img/1211a917271e756b4192a7e17be95088_63_0.png)

图 4.13：流程图解答。





## 示例 4.5

需要编写一个程序，当按钮被按下时打开发光二极管（LED），当按钮释放时将其关闭。假设初始时 LED 应为关闭状态，为本示例编写 PDL 语句。

## Solution 4.5

所需的 PDL 语句如下：

```
BEGIN
    Turn OFF LED
    DO FOREVER
        IF Button is pressed THEN
            Turn ON LED
        ELSE
            Turn OFF LED
        ENDIF
    ENDDO
END
```

## 示例 4.6

一个温度传感器连接到微控制器的 A/D 输入。需要编写一个程序，每秒读取一次温度并在液晶显示器（LCD）上显示。使用函数 DISPLAY 来格式化并显示温度。为本示例展示 PDL 语句。

## Solution 4.6

所需的 PDL 语句为

```
BEGIN
    Configure the A/D port
    DO FOREVER
        Read Temperature from A/D port
        CALL DISPLAY
        Wait 1 s
    ENDDO
END
BEGIN/DISPLAY
    Format temperature for LCD display
    Display temperature on LCD
END/DISPLAY
```

## 4.3 在流程图中表示 for 循环

大多数程序都包含某种形式的迭代或循环。在 C 程序中创建循环的最简单方法之一是使用 for 语句。本节展示了如何在流程图中表示 for 循环。如下所示，有几种在流程图中表示 for 循环的方法。

假设我们有如下所示的 for 循环，并希望绘制一个等效的流程图。

```
for(m = 0; m < 10; m++)
{
    Cnt = Cnt + 2* m;
}
```

### 4.3.1 方法 1

图 4.14 展示了将上述 for 循环表示为流程图的方法之一。在此，流程图使用基本原始组件绘制。

![](img/1211a917271e756b4192a7e17be95088_65_0.png)

图 4.14：表示 for 循环的方法 1。

![](img/1211a917271e756b4192a7e17be95088_66_0.png)

### 4.3.2 方法 2

图 4.15 展示了使用流程图表示 for 循环的第二种方法。在此，使用六边形流程图符号来表示 for 循环，并将完整的 for 循环语句写在该符号内部。

### 4.3.3 方法 3

图 4.16 展示了使用流程图表示 for 循环的第三种方法。在此，再次使用六边形流程图符号来表示 for 循环，并将该符号分为三部分，分别表示初始条件、增量和终止条件。

## 4.4 总结

本章使用 PDL 和流程图作为工具，描述了程序开发过程。PDL 常被使用，因为它是描述程序操作的一种简单且方便的方法。PDL 由几个类似英语的关键字组成。虽然流程图也是一种有用的工具，但在大型程序中绘制图形并在其中编写文本可能非常繁琐。

![](img/1211a917271e756b4192a7e17be95088_67_0.png)

图 4.16：表示 for 循环的方法 3。

## 4.5 练习

- 1. 描述绘制流程图所使用的各种形状。

- 2. 描述 PDL 中使用的各种关键字如何用于描述程序的操作。

- 3. 流程图的优点和缺点是什么？

- 4. 需要编写一个程序来计算 1 到 10 的数字之和。绘制一个流程图来显示该程序的算法。

- 5. 为上述第 (4) 题编写 PDL 语句。

- 6. 需要编写一个程序，给定系数来计算二次方程的根。绘制一个流程图来显示该程序的算法。

- 7. 为上述第 (6) 题编写 PDL 语句。

- 8. 为以下 PDL 语句绘制等效流程图：

```
DO WHILE count < 10
    Increment J
    Increment count
ENDDO
```

- 9. 需要编写一个函数来计算 1 到 10 的数字之和。绘制一个流程图来显示函数子程序和主程序如何实现。

- 10. 为上述第 (9) 题编写 PDL 语句。

- 11. 需要编写一个函数来计算给定整数的立方，然后从主程序中调用此函数。绘制一个流程图来显示函数子程序和主程序如何实现。

- 12. 为上述第 (8) 题编写 PDL 语句。

- 13. 为以下 PDL 语句绘制等效流程图：

```
BEGIN
J = 0
K = 0
REPEAT
Flash LED A
Increment J
REPEAT
Flash LED B
Increment K
UNTIL K = 10
UNTIL J > 15
END
```

- 14. 需要编写一个函数将米转换为英寸，然后从主程序中调用此函数。绘制一个流程图来显示函数子程序和主程序如何实现。

- 15. 为上述第 (14) 题编写 PDL 语句。

- 16. 为以下 PDL 语句绘制等效流程图：

```
BEGIN
Configure I/O ports
Turn OFF motor
Turn OFF buzzer
DO FOREVER
IF button 1 is pressed THEN
Turn ON motor
IF button 2 is pressed THEN
Turn ON buzzer
Wait 3 s
Turn OFF buzzer
ENDIF
ELSE
Wait for 10 s
Turn OFF motor
ENDIF
ENDDO
END
```

# 简单 PIC18 项目

### 章节大纲

- 项目 5.1—追逐 LED 70
  - 项目描述 70
  - 电流灌入 70
  - 电流源出 71
  - 项目硬件 72
  - 项目 PDL 73
  - 项目程序 73
    - mikroC Pro for PIC 73
    - MPLAB XC8 74
  - 进一步开发 76
- 项目 5.2—复杂闪烁 LED 76
  - 项目描述 76
  - 项目硬件 76
  - 项目 PDL 76
  - 项目程序 76
    - mikroC Pro for PIC 76
    - MPLAB XC8 76
- 项目 5.3—随机闪烁 LED 78
  - 项目描述 78
  - 项目硬件 80
  - 项目 PDL 80
  - 项目程序 80
    - mikroC Pro for PIC 80
    - MPLAB XC8 80
- 项目 5.4—逻辑探针 81
  - 项目描述 81
  - 项目硬件 81
  - 项目 PDL 83
  - 项目程序 84
    - mikroC Pro for PIC 84
    - MPLAB XC8 85
  - 进一步开发 85
- 项目 5.5—LED 骰子 85
  - 项目描述 85
  - 项目硬件 87
  - 项目 PDL 91
  - 项目程序 92
    - mikroC Pro for PIC 92
    - MPLAB XC8 94
  - 使用随机数生成器 94
- 项目 5.6—双骰子项目 94
  - 项目描述 94
  - 项目硬件 96
  - 项目 PDL 96
  - 项目程序 98
    - mikroC Pro for PIC 98
    - MPLAB XC8 98
- 项目 5.7—使用更少 I/O 引脚的双骰子项目 98
  - 项目描述 98
  - 项目硬件 101
  - 项目 PDL 103
  - 项目程序 105
    - mikroC Pro for PIC 105
    - MPLAB XC8 107
  - 修改程序 107
- 项目 5.8—7 段 LED 计数器 109
  - 项目描述 109
  - 项目硬件 114
  - 项目 PDL 115
  - 项目程序 116
    - mikroC Pro for PIC 116
    - MPLAB XC8 118
  - 修改后的程序 118
- 项目 5.9—两位数复用 7 段 LED 120
  - 项目描述 120
  - 项目硬件 121
  - 项目 PDL 123
  - 项目程序 123
    - mikroC Pro for PIC 123
    - MPLAB XC8 125
- 项目 5.10—四位数复用 7 段 LED 125
  - 项目描述 125
  - 项目硬件 125
  - 项目 PDL 125
  - 项目程序 127
    - mikroC Pro for PIC 127
    - MPLAB XC8 128
- 项目 5.11—LED 电压表 129
  - 项目描述 129
  - 项目硬件 129
  - 项目 PDL 131
  - 项目程序 131
    - mikroC Pro for PIC 131
    - MPLAB XC8 136
- 项目 5.12—LCD 电压表 140
  - 项目描述 140
  - HD44780 LCD 模块 141
  - 将 LCD 连接到微控制器 142
  - 项目硬件 143
  - 项目 PDL 143
  - 项目程序 143
    - mikroC Pro for PIC 143
    - MPLAB XC8 147
  - BusyXLCD 149
  - OpenXLCD 149
  - putcXLCD 150
  - putsXLCD 150
  - putrsXLCD 150
  - SetDDRamAddr 151
  - WriteCmndXLCD 151
- 项目 5.13—生成声音 156
  - 项目描述 156
  - 项目硬件 156
  - 项目 PDL 156
    - mikroC Pro for PIC 158
    - MPLAB XC8 158
- 项目 5.14—生成自定义 LCD 字体 160
  - 项目描述 160
  - 电路图 163
  - 项目 PDL 163
  - 项目程序 164
    - mikroC Pro for PIC 164
- 项目 5.15—数字温度计 168
  - 项目描述 168
  - 电路图 168
  - 项目 PDL 168
  - 项目程序 169
    - mikroC Pro for PIC 169

在本章中，我们将探讨基于 PIC18 微控制器的简单项目设计，旨在熟悉基本接口技术并学习如何使用各种微控制器外设寄存器。我们将探讨使用发光二极管（LED）、按钮开关、键盘、LED 阵列、液晶显示器（LCD）、声音设备等的项目设计。我们将使用 C 语言开发程序，同时使用 mikroC Pro for PIC 和



MPLAB XC8 编译器。两种编译器都会提供经过充分测试且可正常工作的代码。本章中给出的所有项目都可以在简单的面包板上轻松搭建，但我们将使用低成本且非常流行的开发板 EasyPIC V7。必要时会给出所需的开发板跳线设置。我们将从非常简单的项目开始，然后逐步进行更复杂的项目。建议读者按给定顺序进行项目，以获益最大。

The following are provided for each project:

每个项目提供以下内容：

- Project name,
- Description of the project,
- Block diagram of the project (where necessary),
- Circuit diagram of the project,
- Description of the hardware,
- Algorithm description (in PDL),
- Program listing (mikroC pro for PIC and MPLAB XC8),
- Suggestions for further development.

- 项目名称，
- 项目描述，
- 项目框图（如有必要），
- 项目电路图，
- 硬件描述，
- 算法描述（PDL），
- 程序清单（mikroC pro for PIC 和 MPLAB XC8），
- 进一步开发的建议。

## Project 5.1—Chasing LEDs

### 项目 5.1——追逐 LED

### Project Description

### 项目描述

In this project, eight LEDs are connected to PORTC of a PIC18F45K22-type microcontroller, and the microcontroller is operated from an 8-MHz crystal. When the power is applied to the microcontroller (or when the microcontroller is reset), the LEDs turn ON alternately in an anticlockwise manner where only one LED is ON at any time. A 1-s delay is used between each output so that the LEDs can be seen turning ON and OFF.

在本项目中，八个 LED 连接到 PIC18F45K22 型微控制器的 PORTC，微控制器由 8-MHz 晶振驱动。当向微控制器供电（或微控制器复位）时，LED 会以逆时针方式交替点亮，且任一时刻只有一个 LED 亮起。每次输出之间使用 1 秒延迟，以便可以看到 LED 亮起和熄灭。

An LED can be connected to a microcontroller output port in two different modes: the current-sinking mode and the current-sourcing mode.

LED 可以以两种不同的模式连接到微控制器输出端口：电流灌入模式和电流源出模式。

### Current Sinking

### 电流灌入模式

As shown in Figure 5.1, in the current-sinking mode, the anode leg of the LED is connected to the +5-V supply, and the cathode leg is connected to the microcontroller output port through a current limiting resistor.

如图 5.1 所示，在电流灌入模式下，LED 的阳极连接到 +5-V 电源，阴极通过限流电阻连接到微控制器输出端口。

The voltage drop across an LED varies between 1.4 and 2.5 V, with a typical value of 2 V. The brightness of the LED depends on the current through the LED, and this current can vary between 8 and 16 mA, with a typical value of 10 mA.

LED 两端的压降在 1.4 至 2.5 V 之间变化，典型值为 2 V。LED 的亮度取决于流过 LED 的电流，该电流可在 8 至 16 mA 之间变化，典型值为 10 mA。

![](img/1211a917271e756b4192a7e17be95088_73_0.png)

Figure 5.1: LED Connected in the Current-Sinking Mode.

图 5.1：电流灌入模式下的 LED 连接。

The LED is turned ON when the output of the microcontroller is at logic 0 so that current flows through the LED. Assuming that the microcontroller output voltage is about 0.4 V when the output is low, we can calculate the value of the required resistor as follows:

当微控制器输出为逻辑 0 时，LED 点亮，电流流过 LED。假设输出低电平时微控制器输出电压约为 0.4 V，则所需电阻值可按以下公式计算：

\( R = \frac{V_S - V_{LED} - V_L}{I_{LED}}, \) (5.1)

- where
  - V_S is the supply voltage (5 V),
  - V_LED is the voltage drop across the LED (2 V),
  - V_L is the maximum output voltage when the output port is low (0.4 V),
  - I_LED is the current through the LED (10 mA).

- 其中
  - V_S 为供电电压（5 V），
  - V_LED 为 LED 两端的压降（2 V），
  - V_L 为输出端口低电平时的最大输出电压（0.4 V），
  - I_LED 为流过 LED 的电流（10 mA）。

By substituting the values into Eqn (5.1), we get \( R = \frac{5 - 2 - 0.4}{10} = 260 \, \Omega \). The nearest physical resistor is 270 \(\Omega\).

将数值代入公式 (5.1)，得到 \( R = \frac{5 - 2 - 0.4}{10} = 260 \, \Omega \)。最接近的标准电阻为 270 \(\Omega\)。

### Current Sourcing

### 电流源出模式

As shown in Figure 5.2, in the current-sourcing mode, the anode leg of the LED is connected to the microcontroller output port, and the cathode leg is connected to the ground through a current limiting resistor.

如图 5.2 所示，在电流源出模式下，LED 的阳极连接到微控制器输出端口，阴极通过限流电阻连接到地。

![](img/1211a917271e756b4192a7e17be95088_73_1.png)

Figure 5.2: LED Connected in the Current-Sourcing Mode.

图 5.2：电流源出模式下的 LED 连接。

In this mode, the LED is turned ON when the microcontroller output port is at logic 1, that is, +5 V. In practice, the output voltage is about 4.85 V, and the value of the resistor can be determined as follows:

在此模式下，当微控制器输出端口为逻辑 1（即 +5 V）时，LED 点亮。实际上，输出电压约为 4.85 V，电阻值可按以下公式确定：

$$R = \frac{V_O - V_{LED}}{I_{LED}},$$ (5.2)

where

$V_O$ is the output voltage of the microcontroller port when at logic 1 (+4.85 V).

其中

$V_O$ 为微控制器端口逻辑 1 时的输出电压（+4.85 V）。

Thus, the value of the required resistor is $R = \frac{4.85 - 2}{10} = 285 \Omega$. The nearest physical resistor is 290 $\Omega$.

因此，所需电阻值为 $R = \frac{4.85 - 2}{10} = 285 \Omega$。最接近的标准电阻为 290 $\Omega$。

### Project Hardware

### 项目硬件

The circuit diagram of the project is shown in Figure 5.3. LEDs are connected to PORTC in the current-sourcing mode with eight 290-$\Omega$ resistors. An 8-MHz crystal is connected between the OSC1 and OSC2 pins of the microcontroller. Also, an external reset push button is connected to the Master Clear (MCLR) input to reset the microcontroller when required.

项目电路图如图 5.3 所示。LED 以电流源出模式连接到 PORTC，使用八个 290-\(\Omega\) 电阻。8-MHz 晶振连接到微控制器的 OSC1 和 OSC2 引脚之间。此外，外部复位按钮连接到主清零（MCLR）输入，以便在需要时复位微控制器。

![](img/1211a917271e756b4192a7e17be95088_74_0.png)

Figure 5.3: Circuit Diagram of the Project.

图 5.3：项目电路图。

If you are using the EasyPIC V7 development board, then make sure that the following jumper is configured:

如果使用 EasyPIC V7 开发板，请确保配置以下跳线：

- DIP switch SW3: PORTC ON

- DIP 开关 SW3：PORTC 开启

### Project PDL

### 项目 PDL

The PDL of this project is very simple and is given in Figure 5.4.

本项目的 PDL 非常简单，如图 5.4 所示。

```
BEGIN
  Configure PORTC pins as digital output
  Initialize J = 1
DO FOREVER
  Set PORTC = J
  Shift left J by 1 digit
  IF J = 0 THEN
    J = 1
  ENDIF
  Wait 1 s
ENDDO
END
```

Figure 5.4: PDL of the Project.

图 5.4：项目 PDL。

### Project Program

### 项目程序

#### mikroC Pro for PIC

#### mikroC Pro for PIC

The mikroC Pro for PIC program is named MIKROC-LED1.C, and the program listing is given in Figure 5.5. At the beginning of the program, PORTC pins are configured as outputs by setting TRISC = 0. Then, an endless for loop is formed, and the LEDs are turned ON alternately in an anticlockwise manner to give the chasing effect. The program checks continuously so that when LED 7 is turned ON the next LED to be turned ON is LED 0.

mikroC Pro for PIC 程序名为 MIKROC-LED1.C，程序清单如图 5.5 所示。程序开始时，通过设置 TRISC = 0 将 PORTC 引脚配置为输出。然后形成一个无限 for 循环，LED 以逆时针方式交替点亮，产生追逐效果。程序会持续检查，以便当 LED 7 点亮时，下一个点亮的 LED 是 LED 0。

The program is compiled using the mikroC compiler. Project settings should be configured to an 8-MHz clock, XT crystal mode, and WDT OFF. The HEX file (MIKROC-LED1.HEX) should be loaded to the PIC18F45K22 microcontroller using an in-circuit debugger, a programming device, or the EasyPIC V7 development board.

该程序使用 mikroC 编译器编译。项目设置应配置为 8-MHz 时钟、XT 晶振模式和 WDT 关闭。HEX 文件（MIKROC-LED1.HEX）应使用片内调试器、编程器或 EasyPIC V7 开发板加载到 PIC18F45K22 微控制器中。

When using the mikroC Pro for PIC compiler, the configuration fuses can be modified from the Edit Project window that is entered by clicking Project → Edit Project.

使用 mikroC Pro for PIC 编译器时，可以通过单击 Project → Edit Project 进入的 Edit Project 窗口修改配置熔丝。

### CHASING LEDS

### 追逐 LED

In this project 8 LEDs are connected to PORTC of a PIC18F45K22 microcontroller and the microcontroller is operated from an 8 MHz crystal.

在本项目中，8 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。

The program turns ON the LEDs in an anticlockwise manner with 1 s delay between each output. The net result is that LEDs seem to be chasing each other.

程序以逆时针方式点亮 LED，每次输出之间延迟 1 秒。最终效果是 LED 看起来在互相追逐。

```
Author:      Dogan Ibrahim
Date:        August 2013
File:        MIKROC-LED1.C
******************************************************************/
void main()
{
  unsigned char j = 1;
  ANSELC = 0;       // Configure PORTC as digital
  TRISC = 0;        // Configure PORTC as output
  for(;;)           // Endless loop
  {
    PORTC = j;      // Send j to PORTC
    Delay_ms(1000); // Delay 1 s
    j = j << 1;     // Shift left j
    if(j == 0) j = 1; // If last LED, move to first one
  }
}
```

Figure 5.5: mikroC Pro for PIC Program Listing.

图 5.5：mikroC Pro for PIC 程序清单。

#### MPLAB XC8

#### MPLAB XC8

The MPLAB XC8 program is named XC8-LED1.C, and the program listing is given in Figure 5.6. The program is basically the same as in Figure 5.5, except that here a 1-s delay is created using the basic XC8 __delay_ms function in a loop as it is not possible to create large delays using the __delay_ms function. Function Delay_Seconds creates delay in seconds where the amount of delay is specified by the argument of the function. Note also that the header file <xc.h> must be included at the beginning of the program. Also, the MPLAB IDE must be configured for the PIC18F45K22 type microcontroller and In-Circuit Debugger (ICD) 3 device (hardware tool). The ICD 3 device should be connected to the ICD socket on the EasyPIC V7 development board (top middle part, labeled as EXT ICD). The generated code can then be loaded to the target microcontroller using the MPLAB IDE (see Chapter 5 for more details).

MPLAB XC8 程序名为 XC8-LED1.C，程序清单如图 5.6 所示。该程序基本与图 5.5 相同，区别在于此处使用基本的 XC8 __delay_ms 函数在循环中创建 1 秒延迟，因为无法使用 __delay_ms 函数创建较大延迟。函数 Delay_Seconds 创建以秒为单位的延迟，延迟量由函数参数指定。还要注意，头文件 <xc.h> 必须包含在程序开头。此外，MPLAB IDE 必须配置为 PIC18F45K22 型微控制器和片内调试器（ICD）3 设备（硬件工具）。ICD 3 设备应连接到 EasyPIC V7 开发板上的 ICD 插座（顶部中间部分，标记为 EXT ICD）。然后可以使用 MPLAB IDE 将生成的代码加载到目标微控制器中（有关更多详细信息，请参见第 5 章）。

When using the MPLAB XC8 compiler, the configuration fuses can be modified by specifying the "#pragma config" statements at the beginning of the program. It is important to note that different PIC microcontrollers have different sets of configuration fuses. Appendix A gives a list of the valid configuration fuses for the PIC18F45K22 microcontroller.

使用 MPLAB XC8 编译器时，可以通过在程序开头指定 "#pragma config" 语句来修改配置熔丝。需要注意的是，不同的 PIC 微控制器具有不同的配置熔丝集。附录 A 列出了 PIC18F45K22 微控制器的有效配置熔丝。

### CHASING LEDS

### 追逐 LED

In this project 8 LEDs are connected to PORTC of a PIC18F45K22 microcontroller and the microcontroller is operated from an 8 MHz crystal.

在本项目中，8 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。

The program turns ON the LEDs in an anticlockwise manner with 2 s delay between each output. The net result is that LEDs seem to be chasing each other.

程序以逆时针方式点亮 LED，每次输出之间延迟 2 秒。最终效果是 LED 看起来在互相追逐。

Author: Dogan Ibrahim
Date: August 2013
File: XC8-LED1.C

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-LED1.C

```c
#include <xc.h>

/* *********************************************************** */
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}

void main()
{
    unsigned char J = 1;

    ANSELC = 0;       // Configure PORTC as digital
    TRISC = 0;        // Configure PORTC as output

    for(;;)           // Endless loop
    {
        PORTC = J;    // Send J to PORTC
        Delay_Seconds(1); // Delay 1 s
        J = J << 1;   // Shift left J
        if(J == 0) J = 1; // If last LED, move to first one
    }
}
```

Figure 5.6: MPLAB XC8 Program Listing.

图 5.6：MPLAB XC8 程序清单。





## 后续开发

本项目可进行修改，使得 LED 可以双向相互追逐。例如，在逆时针方向移动时，当 LED RB7 亮起时，可以改变方向，使得下一个亮起的 LED 为 RB6、RB5，以此类推。

## 项目 5.2—复杂闪烁 LED

### 项目描述

在本项目中，一个 LED 连接到 PIC18F45K22 型微控制器的端口引脚 RC0（PORTC 位 0），微控制器由 8-MHz 晶振驱动。LED 按以下模式连续闪烁：

- 每次闪烁之间延迟 200 ms，闪烁 3 次
- 延迟 2 秒

### 项目硬件

本项目的电路图如图 5.7 所示。一个 LED 通过 290-Ω 电阻以电流源模式连接到端口引脚 RC0。一个 8-MHz 晶振连接在微控制器的 OSC1 和 OSC2 引脚之间。此外，一个外部复位按钮连接到 MCLR 输入，以便在需要时复位微控制器。

如果您使用的是 EasyPIC V7 开发板，请确保以下跳线已配置：

- DIP 开关 SW3：PORTC 开启

### 项目 PDL

本项目的 PDL 非常简单，如图 5.8 所示。

### 项目程序

#### mikroC Pro for PIC

mikroC Pro for PIC 程序命名为 MIKROC-LED2.C，程序清单如图 5.9 所示。使用 for 循环，LED 闪烁三次，每次闪烁之间延迟 200 ms。然后，在延迟 2 秒后重复此过程。

#### MPLAB XC8

MPLAB XC8 程序命名为 XC8-LED2.C，程序清单如图 5.10 所示。该程序使用一个名为 DelayMs 的函数来创建 1 到 65535 ms（无符号整数的最大值）之间的毫秒延迟，所需延迟通过函数参数传递。

![](img/1211a917271e756b4192a7e17be95088_79_0.png)

图 5.7：本项目电路图。

```
BEGIN
  Configure PORTC pins as digital output
  DO FOREVER
    DO 3 times
      Turn ON LED
      Wait 200 ms
      Turn OFF LED
      Wait 200 ms
    ENDDO
    Wait 2 s
  ENDDO
END
```

图 5.8：本项目的 PDL。

```
/********************************************************************
COMPLEX FLASHING LED
********************************************************************/
```

在本项目中，一个 LED 连接到 PIC18F45K22 微控制器的端口引脚 RC0，微控制器由 8-MHz 晶振驱动。

该程序按以下模式连续闪烁 LED：

- 每次闪烁之间延迟 200 ms，闪烁 3 次
- 延迟 2 秒

作者：Dogan Ibrahim  
日期：2013 年 8 月  
文件：MikroC_LED2.C

```
void main()
{
    unsigned char i;

    ANSELC = 0;        // Configure PORTC as digital
    TRISC = 0;         // Configure PORTC as output
    for(;;)            // Endless loop
    {
        for(i = 0; i < 3; i++)
        {
            PORTC_RC0 = 1;   // LED ON
            Delay_ms(200);   // 200 ms delay
            PORTC_RC0 = 0;   // LED OFF
            Delay_ms(200);   // 200 ms delay
        }
        Delay_ms(2000);      // 2 s delay
    }
}
```

图 5.9：mikroC Pro for PIC 程序清单。

### 复杂闪烁 LED

在本项目中，一个 LED 连接到 PIC18F45K22 微控制器的端口引脚 RC0，微控制器由 8-MHz 晶振驱动。

该程序按以下模式连续闪烁 LED：

- 每次闪烁之间延迟 200 ms，闪烁 3 次
- 延迟 2 秒

作者：Dogan Ibrahim  
日期：2013 年 8 月  
文件：XC8_LED2.C

```
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000

//
// This function creates milliseconds delay. The argument specifies the delay time.
// The delay can be 1 to 65535 ms
//
void DelayMs(unsigned int ms)
{
    unsigned int j;
    for(j = 0; j < ms; j++) _delay_ms(1);
}

void main()
{
    unsigned char i;
    ANSELC = 0;       // Configure PORTC as digital
    TRISC = 0;        // Configure PORTC as output
    for(;;)           // Endless loop
    {
        for(i = 0; i < 3; i++)    // Do 3 times
        {
            PORTCbits.RC0 = 1;    // LED ON
            DelayMs(200);         // 200 ms delay
            PORTCbits.RC0 = 0;    // LED OFF
            DelayMs(200);         // 200 ms delay
        }
        DelayMs(2000);
    }
}
```

图 5.10：MPLAB XC8 程序清单。

## 项目 5.3—随机闪烁 LED

### 项目描述

在本项目中，八个 LED 连接到 PIC18F45K22 型微控制器的 PORTC，微控制器由 8-MHz 晶振驱动。每秒生成一个 1 到 255 之间的整数随机数，LED 按二进制表示该数字而亮起。其净结果是 LED 以随机方式闪烁，观看它们闪烁很有趣。

### 项目硬件

本项目的电路图如图 5.3 所示。

如果您使用的是 EasyPIC V7 开发板，请确保以下跳线已配置：

- DIP 开关 SW3：PORTC 开启

### 项目 PDL

本项目的 PDL 非常简单，如图 5.11 所示。

### 项目程序

#### mikroC Pro for PIC

mikroC Pro for PIC 程序命名为 MIKROC-LED3.C，程序清单如图 5.12 所示。随机数使用内置库函数 rand 生成。在使用前，应通过调用带整数参数的函数 srand 对该函数进行一次初始化（可以使用任何整数）。然后，每次调用 rand 时，它都会生成 0 到 32,767 之间的伪随机数。要生成 1 到 255 之间的数字，可以将生成的数字除以 128。虽然生成的数字不是真正的随机数，但对于我们的应用来说已经足够。

通过调用带整数 10 的函数 srand 来初始化随机数种子。然后，建立一个无限 for 循环，在变量 p 中生成一个随机数，将其除以 128，并发送到 PORTC。每次输出之间延迟 1 秒，重复此过程。

#### MPLAB XC8

MPLAB XC8 程序命名为 XC8-LED3.C，程序清单如图 5.13 所示。如图 5.6 所示，所需的 1 秒延迟是使用名为 Delay_Seconds 的函数创建的。随机数的生成方式与 mikroC Pro for PIC 版本的程序相同。请注意，程序开头必须包含头文件 <stdlib.h>。

```
BEGIN
Configure PORTC pins as digital output
Initialize random number seed
DO FOREVER
Get a random number between 1 and 255
Send the random number to PORTC
Wait 1 s
ENDDO
END
```

图 5.11：本项目的 PDL。

### 随机闪烁 LED

在本项目中，8 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8-MHz 晶振驱动。

该程序使用伪随机数生成器生成 0 到 32767 之间的数字。然后将该数字除以 128，将其限制在 1 到 255 之间。所得数字发送到微控制器的 PORTC。此过程每秒重复一次。

- 作者：Dogan Ibrahim
- 日期：2013 年 8 月
- 文件：MIKROC-LED3.C

```
void main()
{
    unsigned int p;

    ANSELC = 0;       // Configure PORTC as digital
    TRISC = 0;        // Configure PORTC as output
    srand(10);        // Initialize random number seed

    for(;;)           // Endless loop
    {
        p = rand();   // Generate a random number
        p = p / 128;  // Number between 1 and 255
        PORTC = p;    // Send to PORTC
        Delay_ms(1000); // 1 s delay
    }
}
```

图 5.12：mikroC Pro for PIC 程序清单。

## 项目 5.4—逻辑探针

### 项目描述

本项目是一个简单的逻辑探针。逻辑探针用于指示未知数字信号的逻辑状态。在典型应用中，使用测试导线（探针）来检测未知信号，并使用两种不同颜色的 LED 来指示逻辑状态。例如，如果信号为逻辑 0，则红色 LED 亮起。另一方面，如果信号为逻辑 1，则绿色 LED 亮起。

### 项目硬件

本项目的电路图如图 5.14 所示。端口引脚 RC0 用作探针输入。端口引脚 RB6 和 RB7 分别连接到红色 LED 和绿色 LED。




## 随机闪烁 LED

在本项目中，8 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。

程序使用伪随机数生成器生成 0 到 32767 之间的数字。然后将该数字除以 128，将其限制在 1 到 255 之间。得到的数字发送到微控制器的 PORTC。此过程每秒重复一次。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8_LED1.C

```
#include <xc.h>
#include <stdlib.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(i = 0; i < s; i++)
    {
        for(i = 0; i < 100; i++)_delay_ms(10);
    }
}

void main()
{
    unsigned int p;
    ANSELC = 0; // Configure PORTC as digital
    TRISC = 0; // Configure PORTC as output
    srand(10); // initialise random number seed
    for(;;) // Endless loop
    {
        p = rand(); // Generate a random number
        p = p % 128; // Number between 1 and 255
        PORTC = p; // Send to PORTC
        Delay_Seconds(1); // 1 s delay
    }
}
```

图 5.13：MPLAB XC8 程序清单。

![](img/1211a917271e756b4192a7e17be95088_85_0.png)

图 5.14：项目电路图。

如果您使用 EasyPIC V7 开发板，请确保以下跳线已配置：

DIP 开关 SW3：PORTC 开启

### 项目 PDL

本项目的 PDL 非常简单，如图 5.15 所示。

```
BEGIN
Configure RC0 as digital input
Configure RC6, RC7 as digital outputs
DO FOREVER
IF RC0 = logic 0 THEN
Turn OFF GREEN LED
Turn ON RED LED
ELSE
Turn OFF RED LED
Turn ON GREEN LED
ENDIF
ENDDO
END
```

图 5.15：项目 PDL。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序名为 MIKROC-LED4.C，程序清单如图 5.16 所示。程序的操作非常简单。使用 for 语句建立一个无限循环，并在该循环中检查端口引脚 RC0。如果 RC0 处于逻辑 0，则 RED LED 亮起；否则，GREEN LED 亮起。请注意，在程序中，PORTC 的各个引脚被配置为输入或输出。我们也可以设置 TRISC = 1，将 RC0 配置为输入，其他引脚（RC1:RC7）配置为输出。

```
/********************************************************************
                                LOGIC PROBE
====================================================================

This is a logic probe project. In this project 2 colored LEDs are connected to PORTC pins
RC6 (RED) and RC7 (GREEN). In addition, RC0 is used as the probe input.

If the logic probe is at logic 0 then the RED LED is turned ON. Otherwise, the GREEN LED is
turned ON.

Author:  Dogan Ibrahim
Date:    August 2013
File:    MIKROC-LED4.C
====================================================================*/
#define RED_LED     PORTC.RC6
#define GREEN_LED   PORTC.RC7

void main()
{
  ANSELC = 0;
  TRISC0_bit = 1;       // Configure RC0 as input
  TRISC6_bit = 0;       // Configure RC6 as output
  TRISC7_bit = 0;       // Configure RC7 as output

  for(;;)               // Endless loop
  {
    if(PROBE == 0)      // If the signal is LOW
    {
      GREEN_LED = 0;    // Turn OFF GREEN LED
      RED_LED = 1;      // Turn ON RED LED
    }
    else
    {
      RED_LED = 0;      // Turn OFF RED LED
      GREEN_LED = 1;    // Turn ON GREEN LED
    }
  }
}
```

图 5.16：mikroC Pro for PIC 程序清单。

### MPLAB XC8

MPLAB XC8 程序名为 XC8-LED4.C，程序清单如图 5.17 所示。

### 进一步开发

该逻辑探针的问题在于，即使探针未连接任何数字信号，或信号处于高阻态（即三态），其中一个 LED 也始终亮着。我们可以进一步开发该项目，以便也能检测高阻态，并且不点亮任何 LED。

图 5.18 显示了修改后的电路图。请注意，电路前端使用了一个晶体管（BC108）。电路的工作原理如下。

晶体管配置为发射极跟随器级，其基极通过 100-K 电阻由微控制器的输出引脚 RC4 控制。外部信号也通过 10-K 电阻施加到晶体管的基极。晶体管的发射极通过 100-K 电阻连接到微控制器的输入引脚 RC3。引脚 RC4 向晶体管基极施加逻辑电平，然后引脚 RC3 确定外部信号（探针）的状态，如表 5.1 所示。例如，在设置 RC4 = 1 后，如果检测到 RC3 = 1，并且在设置 RC4 = 0 后再次检测到 RC3 = 1，则探针必须处于逻辑 1。

图 5.19 显示了修改后项目的 mikroC Pro for PIC 程序清单。程序名为 MIKROC-LED4-1.C。在程序开始时，为使用的 I/O 引脚赋予符号。然后，这些 I/O 引脚被配置为输入或输出。程序在无限循环中执行，实现表 5.1 中的逻辑。在晶体管基极信号改变后使用一个小延迟（1 ms，虽然几个微秒应该足够），以便晶体管稳定下来。

图 5.20 显示了等效的 MPLAB XC8 程序，名为 XC8-LED4-1.C。

## 项目 5.5—LED 骰子

### 项目描述

这是一个基于 LED、按钮开关和使用 8 MHz 晶振的 PIC18F45K22 微控制器的简单骰子项目。项目的框图如图 5.21 所示。

## 逻辑探针

这是一个逻辑探针项目。在本项目中，2 个彩色 LED 连接到 PORTC 引脚 RC6（红色）和 RC7（绿色）。此外，RC0 用作探针输入。

如果逻辑探针处于逻辑 0，则 RED LED 亮起。否则，GREEN LED 亮起。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-LED4.C

```
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

#define PROBE PORTCbits.RC0
#define RED_LED PORTCbits.RC6
#define GREEN_LED PORTCbits.RC7

void main()
{
    ANSELC = 0;
    TRISCbits.RC0 = 1;    // Configure PORTC as digital
    TRISCbits.RC6 = 0;    // Configure RC0 as input
    TRISCbits.RC7 = 0;    // Configure RC6 as output
    // Configure RC7 as output

    for(;;)    // Endless loop
    {
        if(PROBE == 0)    // If the signal is LOW
        {
            GREEN_LED = 0;    // Turn OFF GREEN LED
            RED_LED = 1;    // Turn ON RED LED
        }
        else
        {
            RED_LED = 0;    // Turn OFF RED LED
            GREEN_LED = 1;    // Turn ON GREEN LED
        }
    }
}
```

图 5.17：MPLAB XC8 程序清单。

![](img/1211a917271e756b4192a7e17be95088_89_0.png)

图 5.18：修改后的电路图。

如图 5.22 所示，LED 的排列方式使得它们亮起时显示的数字如同真实骰子一样。项目的操作如下：通常，所有 LED 都熄灭，以指示系统已准备好生成新的骰子数字。按下开关会生成 1 到 6 之间的随机骰子数字，并在 LED 上显示 3 s。3 s 后，LED 再次熄灭。

### 项目硬件

项目的电路图如图 5.23 所示。七个代表骰子面的 LED 以电流源方式连接到 PIC18F45K22 微控制器的 PORTC。

表 5.1：图 5.18 的施加和检测逻辑电平

| 探针状态 | 施加到 RC4 | 在 RC3 检测到 |
| :--- | :--- | :--- |
| 探针处于高阻态 | 1 | 1 |
| | 0 | 0 |
| 探针处于逻辑 1 | 1 | 1 |
| | 0 | 0 |
| 探针处于逻辑 0 | 1 | 1 |
| | 0 | 0 |

## 逻辑探针

这是一个逻辑探针项目。在本项目中，2 个彩色 LED 连接到 PORTC 引脚 RC6（红色）和 RC7（绿色）。项目前端使用了一个晶体管。引脚 RC4 连接到晶体管的基极。晶体管的发射极连接到微控制器的引脚 RC3。文中的表 5.1 解释了如何检测探针信号的逻辑状态。

如果逻辑探针处于逻辑 0，则 RED LED 亮起。如果逻辑电平为 1，则 GREEN LED 亮起。如果探针未连接任何逻辑信号或信号处于高阻态，则没有 LED 亮起。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-LED4.C

```
#define RED_LED PORTC.RC6
#define GREEN_LED PORTC.RC7
#define TRIS_RED_LED TRISC.RC6
#define TRIS_GREEN_LED TRISC.RC7
#define TSTOUT PORTC.RC4
#define TSTIN PORTC.RC3

void main()
{
  ANSELC = 0;       // Configure PORTC as digital
  TRISC_bit = 0;    // Configure RC5 as output
  TRISC4_bit = 0;   // Configure RC4 as output
  TRISC5_bit = 0;   // Configure RC4 as output
  TRISC3_bit = 1;   // Configure RC3 as input

  for(;;)           // Endless loop
  {
    TSTOUT = 1;     // Set RC4 = 1
    Delay_ms(1);    // Small delay
    if(TSTIN == 1)  // Check RC3. If RC3 = 1
    {
      TSTOUT = 0;   // Set RC4 = 0
      Delay_ms(1);  // Small delay
      if(TSTIN == 0) // Check RC3. If RC3 = 0
      {
        GREEN_LED = 0;  // High-impedance state
        RED_LED = 0;
      }
      else
      {
        RED_LED = 0;
        GREEN_LED = 1;  // Probe at logic 1
      }
    }
    else
    {
      TSTOUT = 0;
      Delay_ms(1);    // Small delay
      if(TSTIN == 0)
      {
        GREEN_LED = 0;
        RED_LED = 1;   // Probe at logic 0
      }
    }
  }
}
```

图 5.19：mikroC Pro for PIC 程序清单。



## 逻辑探针

这是一个逻辑探针项目。在本项目中，2 个彩色 LED 连接到 PORTC 引脚 RC6（红色）和 RC7（绿色）。项目前端使用了一个晶体管。引脚 RC4 连接到晶体管的基极。晶体管的发射极连接到微控制器的引脚 RC3。文本中的表 7.1 解释了如何检测探测信号的逻辑状态。

如果逻辑探针处于逻辑 0，则红色 LED 亮起。如果逻辑电平为 1，则绿色 LED 亮起。如果探针未连接到任何逻辑信号，或者信号处于高阻态，则没有 LED 亮起。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-LED4-1.C

```c
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000

#define RED_LED PORTCbits.RC6
#define GREEN_LED PORTCbits.RC7
#define TSTOUT PORTCbits.RC4
#define TSTIN PORTCbits.RC3

void main()
{
    ANSELC = 0;
    TRISCbits.RC6 = 0;    // Configure RC6 as output
    TRISCbits.RC7 = 0;    // Configure RC7 as output
    TRISCbits.RC4 = 0;    // Configure RC4 as output
    TRISCbits.RC3 = 1;    // Configure RC3 as input

    for(;;)               // Endless loop
    {
        TSTOUT = 1;       // Set RC4 = 1
        delay_ms(1);      // Small delay
        if(TSTIN == 1)
        {
            TSTOUT = 0;   // Set RC4 = 0
            delay_ms(1);  // Small delay
            if(TSTIN == 0)
            {
                GREEN_LED = 0;
                RED_LED = 0;    // High-impedance state
            }
            else
            {
                RED_LED = 0;
                GREEN_LED = 1;        // Probe at logic 1
            }
        }
        else
        {
            TSTOUT = 0;          // Set RC4 = 0
            delay_ms(1);         // Small delay
            if(TSTIN == 0)
            {
                // Check RC3. If RC3 = 0
                GREEN_LED = 0;
                RED_LED = 1;      // Probe at logic 0
            }
        }
    }
}
```

### 图 5.20：MPLAB XC8 程序清单。

### 图 5.20（续）

![](img/1211a917271e756b4192a7e17be95088_92_0.png)

### 图 5.21：项目框图。

采用 290-Ω 限流电阻的模式。一个按钮开关通过上拉电阻连接到 PORTB 的第 0 位（RB0）。微控制器由连接在引脚 OSC1 和 OSC2 之间的 8-MHz 晶振供电。

如果您使用的是 EasyPIC V7 开发板，请确保配置了以下跳线。开发板上的按钮开关 RB0 可以按下以生成一个骰子数字。

- DIP 开关 SW3：PORTC ON
- 跳线 J17（按钮按下电平）：GND

![](img/1211a917271e756b4192a7e17be95088_92_1.png)

### 图 5.22：LED 骰子。

![](img/1211a917271e756b4192a7e17be95088_93_0.png)

### 图 5.23：项目电路图。

## 项目 PDL

项目的操作在图 5.24 给出的 PDL 中有所描述。程序开始时，PORTC 引脚被配置为输出，PORTB 的第 0 位（RB0）被配置为输入。程序随后在循环中连续执行，并将一个变量在 1 到 6 之间递增。检查按钮开关的状态，当开关被按下（开关输出为逻辑 0）时，将当前数字发送到 LED。使用一个简单的数组来找出与生成的骰子数字对应的应点亮的 LED。

表 5.2 给出了骰子数字与应点亮的相应 LED 之间的关系，以模仿真实骰子的面。例如，要显示数字 1（即只有中间的 LED 亮起），我们需要点亮 D4。同样，要显示数字 4，我们需要点亮 D1、D3、D5 和 D7。

所需数字与发送到 PORTC 以点亮正确 LED 的数据之间的关系在表 5.3 中给出。例如，要显示骰子数字 2，我们需要将十六进制 0x22 发送到 PORTC。同样，要显示数字 5，我们需要将十六进制 0x5D 发送到 PORTC，以此类推。

```text
BEGIN
    Create DICE table
    Configure PORTC as outputs
    Configure RB0 as input
    Set J = 1
    DO FOREVER
        IF button pressed THEN
            Get LED pattern from DICE table
            Turn ON required LEDs
            Wait 3 s
            Set J = 0
            Wait 3 s
        ENDIF
        Increment J
        IF J = 7 THEN
            Set J = 1
        ENDIF
    ENDDO
END
```

### 图 5.24：项目的 PDL。

| 所需数字 | 应点亮的 LED |
|---|---|
| 1 | D4 |
| 2 | D2, D6 |
| 3 | D2, D4, D6 |
| 4 | D1, D3, D5, D7 |
| 5 | D1, D3, D4, D5, D7 |
| 6 | D1, D2, D3, D5, D6, D7 |

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序名为 MIKROC-LED5.C，程序清单如图 5.25 所示。程序开始时，Switch 被定义为 PORTB 的第 0 位，Pressed 被定义为 0。骰子数字与应点亮的 LED 之间的关系存储在名为 DICE 的数组中。变量 J 用作骰子数字。

| 所需数字 | PORTC 数据（十六进制） |
|---|---|
| 1 | 0x08 |
| 2 | 0x22 |
| 3 | 0x2A |
| 4 | 0x55 |
| 5 | 0x5D |
| 6 | 0x77 |

## 简单骰子

在本项目中，7 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振供电。LED 按真实骰子的面排列。当连接到 RB0 的按钮开关被按下时，骰子图案会在 LED 上显示。显示保持此状态 3 秒，此期间结束后，所有 LED 都会熄灭，以指示系统已准备好再次按下按钮。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-LED5.C

```c
#define Switch PORTB.RB0
#define Pressed 0

void main()
{
    unsigned char J = 1;
    unsigned char Pattern;
    unsigned char DICE[] = {0,0x80,0x22,0x2A,0x55,0x5D,0x77};

    ANSELC = 0;    // Configure PORTC as digital
    ANSELB = 0;    // Configure PORTB as digital
    TRISC = 0;     // Configure PORTC as outputs
    TRISB = 1;     // Configure RB0 as input
    PORTC = 0;     // Turn OFF all LEDs

    for(;;)        // Endless loop
    {
        if(Switch == Pressed)    // Is switch pressed ?
        {
            Pattern = DICE[J];    // Get LED pattern
            PORTC = Pattern;     // Turn on LEDs
            Delay_ms(3000);      // Delay 3 s
            PORTC = 0;           // Turn OFF all LEDs
            J = 0;
        }
        J++;
        if(J == 7) J = 1;    // Back to 1 if >6
    }
}
```

### 图 5.25：mikroC Pro for PIC 程序清单。

变量 Pattern 是发送到 LED 的数据。程序随后进入一个无限的 for 循环，其中变量 J 的值在 1 到 6 之间非常快速地递增。当按钮开关被按下时，从数组中读取与 J 当前值对应的 LED 图案并发送到 LED。LED 保持此状态 3 秒（使用参数设置为 3000 ms 的 Delay_ms 函数），此时间过后，它们全部熄灭，以指示系统已准备好生成新的骰子数字。

MPLAB XC8 程序名为 XC8-LED5.C，程序清单如图 5.26 所示。3 秒延迟与之前一样使用函数 Delay_Seconds 创建。

## 使用随机数生成器

在上述项目中，变量 J 的值在 1 到 6 之间变化非常快，当按钮开关被按下时，取该变量的当前值并将其用作骰子数字。由于 J 的值变化非常快，我们可以说生成的数字是随机的，即新数字不依赖于之前的数字。

在本节中，我们将了解如何使用伪随机数生成器函数来生成骰子数字。修改后的程序清单如图 5.27 所示（MIKROC-LED5-1-C）。在本程序中，一个名为 Number 的函数生成骰子数字。在这里，我们本可以像在项目 5.3 中一样使用内置的 rand 函数，但相反地创建了一个伪随机数生成器函数，以展示此类函数的工作原理。该函数接收要生成的数字的上限（本示例中为 6），以及一个定义要生成的数字集的种子值。在本示例中，种子设置为 1。每次调用该函数时，都会生成一个 1 到 6 之间的数字。

程序的操作基本上与图 5.25 相同。当按钮开关被按下时，调用函数 Number 来生成 1 到 6 之间的新骰子数字，该数字用作数组 DICE 中的索引，以找到要发送到 LED 的位模式。

图 5.28 显示了程序的 MPLAB XC8 版本（XC8-LED5-1-C）。在此版本中，使用了随机数生成器函数。该函数除以 6553，然后加 1 以生成 1 到 6 之间的数字。

## 项目 5.6—双骰子项目

### 项目描述

本项目与之前的项目类似，但这里使用一对骰子而不是一个。在许多骰子游戏（例如双陆棋）中，一对骰子一起掷出，然后玩家根据结果采取行动。

图 5.23 给出的电路可以通过为第二个骰子添加另一组七个 LED 来修改。例如，第一组 LED 可以由 PORTC 驱动，第二组由 PORTD 驱动，按钮开关可以像之前一样连接到 RB0。这种设计仅用于 LED 就需要使用 14 个输出端口。稍后，我们将看到如何


## 简单骰子

在本项目中，7个LED连接到PIC18F45K22微控制器的PORTC，微控制器由8 MHz晶振驱动。LED排列成真实骰子的面。当连接到RB0的按钮开关被按下时，骰子图案在LED上显示。显示保持此状态3秒，之后所有LED熄灭，表示系统已准备好再次按下按钮。

Author: Dogan Ibrahim
Date: August 2013
File: XC8-LEDS.C

```
#include <xc.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000

#define Switch PORTBbits.RB0

#define Pressed 0

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++) _delay_ms(10);
    }
}

void main()
{
    unsigned char j = 1;
    unsigned char Pattern;
    unsigned char dice[] = {0x08,0x82,0x22,0x0A,0x55,0x5D,0x77};

    ANSELC = 0;        // Configure PORTC as digital
    ANSELB = 0;        // Configure PORTB as digital
    TRISC = 0;         // Configure PORTC as outputs
    TRISB = 1;         // Configure RB0 as input
    PORTC = 0;         // Turn Off All LEDs

    for(;;)            // Endless loop
    {
        if(Switch == Pressed) // Is switch pressed ?
        {
            Pattern = DICE[J]; // Get LED pattern
            PORTC = Pattern; // Turn on LEDs
            Delay_Seconds(3); // Delay 3 s
            PORTC = 0; // Turn OFF all LEDs
            J = 0; // Initialize J
        }
        ++J; // Increment J
        if(J == 7) J = 1; // Back to 1 if > 6
    }
}
```

图 5.26：MPLAB XC8 程序清单。

图 5.26（续）

LED可以组合以减少I/O需求。图 5.29 显示了项目的框图。

## 项目硬件

项目的电路图如图 5.30 所示。电路基本与图 5.23 相同，增加了一组连接到 PORTD 的 LED。

如果使用 EasyPIC V7 开发板，请确保以下跳线已配置。板载按钮开关 RB0 可以按下以生成骰子数字：

- DIP 开关 SW3：PORTC 开启
- DIP 开关 SW3：PORTD 开启
- 跳线 J17（按钮按下电平）：GND

## 项目 PDL

本项目的操作与前一个项目非常相似。图 5.31 显示了本项目的 PDL。程序开始时，PORTC 和 PORTD 引脚配置为输出，PORTB 的第 0 位（RB0）配置为输入。程序随后在循环中连续运行并检查按钮开关的状态。当开关被按下时，生成 1 到 6 之间的两个伪随机数，并将这些数字发送到 PORTC 和 PORTD。LED 保持此状态 3 秒，之后所有 LED 熄灭，表示可以再次按下按钮以获取下一对数字。

## 简单骰子

在本项目中，7 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。LED 排列成真实骰子的面。当连接到 RB0 的按钮开关被按下时，骰子图案在 LED 上显示。显示保持此状态 3 秒，之后所有 LED 熄灭，表示系统已准备好再次按下按钮。

本程序使用伪随机数生成器函数生成 1 到 6 之间的骰子数字。

```
/*
Author: Dogan Ibrahim
Date: August 2013
File: MIKROC-LEDs-1.C
**************************************************/
#define Switch PORTB.RB0
#define Pressed 0
//
// This function generates a pseudorandom integer number
// between 1 and Lim
//
unsigned char Number(unsigned char Lim, int Y)
{
  unsigned char Result;
  static unsigned int Y;
  Y = (Y * 32719 + 3) ^ 32749;
  Result = ((Y % Lim) + 1);
  return Result;
}
```

```
void main()
{
  unsigned char J, Pattern, Seed = 1;
  unsigned char DICE[] = {0x08,0x0D,0x22,0x0A,0x55,0x5D,0x77};
  ANSELC = 0;       // Configure PORTC as digital
  ANSELB = 0;       // Configure PORTB as digital
  TRISC = 0;        // Configure PORTC as outputs
  TRISB = 1;        // Configure RB0 as input
  PORTC = 0;        // Turn Off all LEDs
  for(;;)           // Endless loop
  {
    if(Switch == Pressed)   // Is switch pressed ?
    {
      J = Number(6, Seed); // Generate a Number 1 to 6
      Pattern = DICE[J]; // Get LED pattern
      PORTC = Pattern; // Turn on LEDs
      Delay_ms(3000); // Delay 3 s
      PORTC = 0; // Turn OFF all LED
    }
  }
}
```

图 5.27：适用于 PIC 的修改版 mikroC Pro 骰子程序。

## 项目程序

### 适用于 PIC 的 mikroC Pro

该程序名为 MIKROC-LED6C，程序清单如图 5.32 所示。程序开始时，Switch 定义为 PORTB 的第 0 位，Pressed 定义为 0。骰子数字与要点亮的 LED 之间的关系存储在名为 DICE 的数组中，与前一项目相同。变量 Pattern 是发送到 LED 的数据。程序进入无限循环，连续检查按钮开关的状态。当开关被按下时，通过调用函数 Numbers 生成两个随机数。然后确定并发送到 PORTC 和 PORTD 的要发送到 LED 的位模式。程序随后在无限循环中重复检查按钮开关的状态。

### MPLAB XC8

图 5.33 显示了 MPLAB XC8 版本的程序。同样，这里使用内置随机数生成器函数 rand 来生成骰子数字。

## 项目 5.7——使用更少 I/O 引脚的双骰子项目

### 项目描述

本项目与项目 5.6 类似，但这里共享 LED，使用更少的输入/输出引脚。

表 5.2 中的 LED 可以按表 5.4 所示分组。根据此表我们可以说：

- D4 可以单独出现，
- D2 和 D6 始终在一起，
- D1 和 D3 始终在一起，
- D5 和 D7 始终在一起。

因此，我们可以单独驱动 D4，然后将 D2、D6 对串联驱动，D1、D3 对串联驱动，以及 D5、D7 对串联驱动（实际上，我们可以共享

## 简单骰子

在本项目中，7 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。LED 排列成真实骰子的面。当连接到 RB0 的按钮开关被按下时，骰子图案在 LED 上显示。显示保持此状态 3 秒，之后所有 LED 熄灭，表示系统已准备好再次按下按钮。

本程序使用随机数生成器函数。
* 作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-DICE-1.C

```
#include <xc.h>
#include <stdlib.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000
#define Switch PORTBbits.RB0
#define Pressed 0
//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}
void main()
{
    unsigned char J, Pattern, Seed = 1;
    unsigned char DICE[] = {0x08,0x02,0x22,0x0A,0x55,0x5D,0x77};
    ANSELC = 0; // Configure PORTC as digital
    ANSELB = 0; // Configure PORTB as digital
    TRISC = 0; // Configure PORTC as outputs
    TRISB = 0; // Configure PORTB as input
    PORTC = 0; // Turn OFF all LEDs
    srand(1); // Initialize rand function

    for(;;)
    {
    if(Switch == Pressed)
    {
    j = rand() / 6553 + 1; // Generate a number 1 to 6
    Pattern = DICE[j]; // Get LED pattern
    PORTC = Pattern; // Turn on LEDs
    Delay_Seconds(3); // Delay 3 s
    PORTC = 0; // Turn OFF all LEDs
    }
    }
}
```

图 5.28：修改版 MPLAB XC8 骰子程序。

图 5.28（续）

![](img/1211a917271e756b4192a7e17be95088_102_0.png)

图 5.29：项目框图。

![](img/1211a917271e756b4192a7e17be95088_102_1.png)

图 5.30：项目电路图。




BEGIN
  创建 DICE 表
  将 PORTC 配置为输出
  将 PORTD 配置为输出
  将 RB0 配置为输入
DO FOREVER
  IF 按钮按下 THEN
    构建 1 到 6 之间的随机数
      获取位模式
      打开 PORTC 上的 LED
    获取第二个 1 到 6 之间的随机数
      构建位模式
      打开 PORTD 上的 LED
      等待 3 秒
    关闭所有 LED
  ENDIF
ENDDO
END

图 5.31: 项目的 PDL。

D1、D3、D5、D7，但如果 LED 串联连接，这将需要 8 V 来驱动。将这些 LED 并联连接将需要过大的电流，并且将需要驱动器 IC）。总共需要四条线来驱动骰子的七个 LED。同样，需要四条线来驱动第二个骰子。因此，一对骰子可以轻松地从 8 位输出端口驱动。

## 项目硬件

项目的电路图如图 5.34 所示。PIC18F45K22 微控制器的 PORTC 用于按以下方式驱动 LED：

- RC0 驱动第一个骰子的 D2、D6，
- RC1 驱动第一个骰子的 D1、D3，
- RC2 驱动第一个骰子的 D5、D7，
- RC3 驱动第一个骰子的 D4，
- RC4 驱动第二个骰子的 D2、D6，
- RC5 驱动第二个骰子的 D1、D3，
- RC6 驱动第二个骰子的 D5、D7，
- RC7 驱动第二个骰子的 D4。

由于某些输出端正在驱动两个 LED，我们可以计算所需的限流电阻值。假设每个 LED 的压降为 2 V，LED 流过的电流为 10 mA，微控制器的输出电压为 4.85 V，则所需电阻为 R = (4.85 - 2 - 2) / 10 = 85 Ω。我们将选择 100 Ω 电阻。

我们现在需要找出每个骰子的骰子数字与要发送到 LED 的位模式之间的关系。表 5.5 显示了第一个骰子的数字与要发送到端口引脚 RC0–RC3 的位模式之间的关系。同样，表 5.6 显示了第二个骰子的数字与要发送到端口引脚 RC4–RC7 的位模式之间的关系。

我们现在可以按以下方式找出要发送到 PORTC 以显示两个骰子数字的 8 位数字：

- 从数字生成器获取第一个数字，将其称为 P。
- 索引 DICE 表以查找低半字节的位模式，即 L = DICE[P]。
- 从数字生成器获取第二个数字，将其称为 P。
- 索引 DICE 表以查找高半字节的位模式，即 U = DICE[P]。
- 将高半字节乘以 16 并加上低半字节，以找出要发送到 PORTC 的数字，即 R = 16 * U + L，其中 R 是要发送到 PORTC 以显示两个骰子值的 8 位数字。

如果您使用的是 EasyPIC V7 开发板，请确保配置了以下跳线。板载推按开关 RB0 可以按下以生成骰子数字：

- DIP 开关 SW3：PORTC 开启
- DIP 开关 SW3：PORTD 开启
- 跳线 J17（按钮按下电平）：GND

## 双骰子

在本项目中，7 个 LED 连接到 PIC18F452 微控制器的 PORTC，7 个 LED 连接到 PORTD。微控制器由 8 MHz 晶体振荡器供电。LED 组织为真实骰子的面。当连接到 RB0 的推按开关被按下时，骰子图案在 LED 上显示。显示保持此状态 3 秒，此期间后所有 LED 都关闭，以指示系统已准备好再次按下按钮。

在本程序中，使用伪随机数生成器函数生成 1 到 6 之间的骰子数字。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-LED6.C

```c
#define Switch PORTB.F0
#define Pressed 0

// This function generates a pseudorandom integer number between 1 and Lim.
// unsigned char Number(int Lim, int Y)
{
    unsigned char Result;
    static unsigned int Y;

    Y = (Y * 32719 + 3) % 32749;
    Result = (Y % Lim) + 1;
    return Result;
}

// Start of MAIN program
// void main()
{
    unsigned char J, Pattern, Seed = 1;
    unsigned char DICE[] = {0, 0x08, 0x22, 0x2A, 0xA5, 0x5D, 0x77};

    ANSELC = 0;     // Configure PORTC as digital
    ANSELD = 0;     // Configure PORTD as digital
    ANSELB = 0;     // Configure PORTB as digital
    TRISC = 0;      // Configure PORTC as outputs
    TRISD = 0;      // Configure PORTD as outputs
    TRISB = 1;      // Configure RB0 as input
    PORTC = 0;      // Turn OFF all LEDs
    PORTD = 0;      // Turn Off all LEDs
}
```

图 5.32：mikroC Pro for PIC 程序清单。

```c
for(;;)
{
if(Switch == Pressed)
{
J = Number(6,seed);
// Generate first dice number
Pattern = DICE[J];
// Get LED pattern
PORTC = Pattern;
// Turn on LEDs for first dice
J = Number(6,seed);
// Generate second dice number
Pattern = DICE[J];
// Get LED pattern for second dice
PORTD = Pattern;
// Turn on LEDs for second dice
Delay_MS(2000);
// Delay 3 seconds
PORTC = 0;
// Turn Off all LEDs
PORTD = 0;
// Turn Off all LEDs
}
}
```

图 5.32 续

## 项目 PDL

图 5.35 显示了本项目的 PDL。在程序开始时，PORTC 引脚配置为输出，PORTB 的位 0 (RB0) 配置为输入。该

```c
PORTC = 0;        // Turn Off all LEDs
PORTD = 0;        // Turn Off all LEDs
srand(1);         // Initialize rand function

for(;;)           // Endless loop
{
  if(Switch == Pressed)    // Is switch pressed ?
  {                       // Yes
    J = rand() / 6553 + 1; // Generate a number 1 to 6
    Pattern = DICE[J];     // Get LED pattern
    PORTC = Pattern;       // Turn on PORTC LEDs
    J = rand() / 6553 + 1; // Generate a number 1 to 6
    Pattern = DICE[J];     // Get LED pattern
    PORTD = Pattern;       // Turn on PORTD LEDs
    Delay_Seconds(3);      // Delay 3 s
    PORTC = 0;             // Turn OFF PORTC LEDs
    PORTD = 0;             // Turn Off PORTD LEDs
  }
}
```

图 5.33 续

程序然后在循环中连续执行并检查推按开关的状态。当开关被按下时，生成两个 1 到 6 之间的伪随机数，并使用上述方法找到要发送到 PORTC 的位模式。然后将此位模式发送到 PORTD 以同时显示两个骰子数字。显示显示骰子数字 3 秒，然后，所有 LED 都关闭，以指示系统正在等待再次按下推按按钮以显示下一组数字。

## 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序称为 MIKROC-LED7.C，程序清单如图 5.36 所示。在程序开始时，Switch 被定义为位 0 的

## 表 5.4：LED 分组

| 所需数字 | 要点亮的 LED |
|---|---|
| 1 | D4 |
| 2 | D2, D6 |
| 3 | D2, D6, D4 |
| 4 | D1, D3, D5, D7 |
| 5 | D1, D3, D5, D7, D4 |
| 6 | D2, D6, D1, D3, D5, D7 |





![](img/1211a917271e756b4192a7e17be95088_108_0.png)

图 5.34: 项目电路图。

PORTB，Pressed 定义为 0。骰子数字与要点亮的 LED 之间的关系存储在名为 DICE 的数组中，与前一个项目相同。变量 Pattern 是发送到 LED 的数据。程序进入一个无限 for 循环，其中持续检查推按开关的状态。当开关被按下时，通过调用函数 Numbers 生成两个随机数。变量 L 和 U 存储要发送到 PORTC 的位模式的低四位和高四位。然后使用项目硬件部分中描述的方法确定要发送到 PORTG 的位模式，并存储在变量 R 中。然后将此位模式发送到 PORTC 以同时显示两个骰子数字。骰子显示 3 秒，此期间过后，LED 关闭以指示系统已准备就绪。

表 5.5: 第一个骰子位模式

| 骰子数字 | RC3 | RC2 | RC1 | RC0 | 十六进制值 |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 0 | 8 |
| 2 | 0 | 0 | 0 | 1 | 1 |
| 3 | 1 | 0 | 0 | 1 | 9 |
| 4 | 0 | 0 | 1 | 0 | 6 |
| 5 | 1 | 1 | 1 | 0 | E |
| 6 | 0 | 1 | 1 | 1 | 7 |

| 骰子数字 | RC7 | RC6 | RC5 | RC4 | 十六进制值 |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 0 | 8 |
| 2 | 0 | 0 | 0 | 1 | 1 |
| 3 | 1 | 0 | 0 | 1 | 9 |
| 4 | 0 | 1 | 1 | 0 | 6 |
| 5 | 1 | 1 | 1 | 0 | E |
| 6 | 0 | 1 | 1 | 1 | 7 |

### MPLAB XC8

程序的 MPLAB XC8 版本如图 5.37 所示（XC8-LED7.C）。这里，再次使用内置随机数生成器函数 rand 来生成骰子数字。

### 修改程序

图 5.36 给出的程序可以通过将两个骰子四位组合成一个表格值来修改并使其更高效。本节将描述新程序。

两个骰子值有 36 种可能的组合。参考表 5.5 和 5.6 以及图 5.34，我们可以创建表 5.7 以显示所有可能的两个骰子值以及要发送到 PORTC 的相应数字。

修改后的程序（程序名 MIKROC-LED7-1.C）如图 5.38 所示。在此程序中，数组 DICE 包含 36 个可能的骰子值。程序进入一个无限 for 循环，并在该循环内检查推按开关的状态。此外，一个变量从 1 递增到 36，当按钮被按下时，该变量的值用作数组 DICE 的索引，以确定要发送到

```
BEGIN
Create DICE table
Configure PORTC as outputs
Configure RB0 as input
DO FOREVER
IF button pressed THEN
Get a random number between 1 and 6
Form dice bit pattern
Get second random number between 1 and 6
High high nibble bit pattern
Calculate data to be sent to PORTC
Wait 3 s
Turn OFF all LEDs
ENDIF
ENDDO
END
```

图 5.35: 项目的 PDL。

/********************************************************************
 TWO DICE - FEWER I/O COUNT
********************************************************************/

在此项目中，LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。LED 组织成真实骰子的面。当连接到 RB0 的推按开关被按下时，骰子图案在 LED 上显示。显示保持此状态 3 秒，此期间过后所有 LED 都关闭，以指示系统已准备好再次按下按钮。

在此程序中，使用伪随机数生成器函数生成 1 到 6 之间的骰子数字。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROLED7.C

```
/* **************************************************************/
#define Switch PORTB.RB0
#define Pressed 0

//
// This function generates a pseudorandom integer Number between 1 and Lim.
//
unsigned char Number(int Lim, int Y)
{
    unsigned char Result;
    static unsigned int Y;

    Y = (Y * 32719 + 3) % 32749;
    Result = ((Y % Lim) + 1);
    return Result;
}

//
// Start of MAIN program
//
void main()
{
    unsigned char J,U,L,R,Seed = 1;
    unsigned char DICE[] = {0,0x08,0x01,0x09,0x06,0x0E,0x07};

    ANSELC = 0;       // Configure PORTC as digital
    ANSELB = 0;       // Configure PORTB as digital
    TRISC = 0;        // Configure PORTC as outputs
    TRISB = 1;       // Configure RB0 as input
    PORTC = 0;        // Turn OFF all LEDs

    for(;;)           // Endless loop
{
if(Switch == Pressed)
{
// is switch pressed ?
J = Number(6,seed); // Generate first dice number
L = DICE[J]; // Get LED pattern
J = Number(6,seed); // Generate second dice number
U = DICE[J]; // Get LED pattern
R = 16 + L; // Bit pattern to send to PORTC
PORTC = R; // Turn ON LEDs for both dice
Delay_ms(3000); // Delay 3 s
PORTC = 0; // Turn OFF all LEDs
}
}
```

图 5.36: mikroC Pro for PIC 程序清单。

PORTC。与之前一样，程序显示骰子数字 3 秒，然后关闭所有 LED 以指示已准备就绪。

修改后程序的 MPLAB XC8 版本如图 5.39 所示（XC8-LED7-1.C）。

## 项目 5.8—7 段 LED 计数器

### 项目描述

本项目描述了一种基于 7 段 LED 的计数器的设计，该计数器从 0 连续计数到 9，每次计数之间有 1 秒的延迟。该项目展示了如何在 PIC 微控制器项目中接口和使用 7 段 LED。

七段显示器在电子电路中经常用于显示数字或字母数字值。如图 5.40 所示，七段显示器基本上由七个 LED 组成，这些 LED 连接起来以便可以显示 0 到 9 的数字和一些字母。段由字母 a 到 g 标识，图 5.41 显示了典型七段显示器的段名称。

图 5.42 显示了如何通过点亮显示器的不同段来获得 0 到 9 的数字。

七段显示器有两种不同的配置：共阴极和共阳极。如图 5.43 所示，在共阴极配置中，所有段 LED 的阴极都连接在一起并接地。通过限流电阻向所需的段 LED 施加逻辑 1 来打开段。在共阴极配置中，7 段 LED 以电流源模式连接到微控制器。

/********************************************************************
 TWO DICE - FEWER I/O COUNT
********************************************************************/

在此项目中，LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。LED 组织成真实骰子的面。当连接到 RB0 的推按开关被按下时，骰子图案在 LED 上显示。显示保持此状态 3 秒，此期间过后所有 LED 都关闭，以指示系统已准备好再次按下按钮。

在此程序中，使用伪随机数生成器函数生成 1 到 6 之间的骰子数字。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-LED7.C

```
#include <xc.h>
#include <stdio.h>
#include <stdlib.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

#define Switch PORTBbits.RB0

#define Pressed 0

///
/// This function creates seconds delay. The argument specifies the delay time in seconds.
///
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++) _delay_ms(10);
    }
}

void main()
{
    unsigned char J,U,R;
    unsigned char DICE[] = {0x0d,0x8d,0x2d,0xA4,0x55,0x5d,0x77};

    ANSELC = 0;    // Configure PORTC as digital
    ANSELB = 0;    // Configure PORTB as digital
    TRISC = 0;     // Configure PORTC as outputs
    TRISB = 1;    // Configure RB0 as input
    PORTC = 0;     // Turn Off all LEDs
    srand(1);      // Initialize rand function
}
```

图 5.37: MPLAB XC8 程序清单。





```
for(;;)
{
  if(Switch == Pressed)
  {
    j = rand() / 6553 + 1;
    L = DICE[j];
    j = rand() / 6553 + 1;
    R = DICE[j];
    PORTC = R;
    PORTC = L;
    Delay_Seconds(3);
    PORTC = 0;
  }
}
}
```

### 图 5.37（续）

在共阳极配置中，所有 LED 的阳极端子连接在一起，如图 5.44 所示。此共同点通常连接到电源电压。通过将段的阴极端子经限流电阻连接到逻辑 0 来点亮一个段。在共阳极配置中，7 段 LED 以电流吸收模式连接到微控制器。

在本项目中，使用了 Kingbright SA52-11 型红色共阳极 7 段显示器。这是一个 13 毫米（0.52 英寸）、带 10 个引脚的显示器，并且还有一个用于小数点的段 LED。表 5.8 显示了该显示器的引脚配置。

## 表 5.7：两个骰子组合及发送到 PORTC 的数值

| 骰子点数 | PORTC 值 | 骰子点数 | PORTC 值 |
|---|---|---|---|
| 1,1 | 0x88 | 4,1 | 0x86 |
| 1,2 | 0x18 | 4,2 | 0x16 |
| 1,3 | 0x98 | 4,3 | 0x96 |
| 1,4 | 0x68 | 4,4 | 0x66 |
| 1,5 | 0xE8 | 4,5 | 0xE6 |
| 1,6 | 0x78 | 4,6 | 0x76 |
| 2,1 | 0x81 | 5,1 | 0x8E |
| 2,2 | 0x11 | 5,2 | 0x1E |
| 2,3 | 0x91 | 5,3 | 0x9E |
| 2,4 | 0x61 | 5,4 | 0x6E |
| 2,5 | 0xE1 | 5,5 | 0xEE |
| 2,6 | 0x71 | 5,6 | 0x7E |
| 3,1 | 0x89 | 6,1 | 0x87 |
| 3,2 | 0x19 | 6,2 | 0x17 |
| 3,3 | 0x99 | 6,3 | 0x97 |
| 3,4 | 0x69 | 6,4 | 0x67 |
| 3,5 | 0xE9 | 6,5 | 0xE7 |
| 3,6 | 0x79 | 6,6 | 0x77 |

## 两个骰子 - 更少的 I/O 引脚数

在本项目中，LED 连接到 PIC18F452 微控制器的 PORTC，微控制器由 8 MHz 晶振供电。LED 排列成真实骰子的面。当连接到 RB0 的推按开关被按下时，骰子图案在 LED 上显示。显示保持此状态 3 秒，之后所有 LED 都关闭，以指示系统已准备好再次按下按钮。

在本程序中，使用伪随机数生成器函数生成 1 到 6 之间的骰子点数。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-LED-7.1.C

```
#define Switch PORTB.F0
#define Pressed 0
//
// Start of MAIN program
//
void main()
{
unsigned char J = 1;
unsigned char DICE[] = {0,0x88,0x18,0x98,0x68,0xE8,0x8,0x78,
0x81,0x10,0x91,0x61,0xE1,0x1,0x71,
0x89,0x19,0x99,0x69,0xE9,0x9,0x79,
0x86,0x16,0x96,0x66,0xE6,0x6,0x76,
0x8E,0x1E,0x9E,0x6E,0xEE,0xE,0x7E,
0x87,0x17,0x97,0x67,0xE7,0x7,0x77};
ANSELC = 0; // Configure PORTC as digital
ANSELB = 0; // Configure PORTB as digital
TRISC = 0; // Configure PORTC as outputs
TRISB = 1; // Configure RB0 as input
PORTC = 0; // Turn OFF all LEDs
for(;;) // Endless loop
{
if(Switch == Pressed) // Is switch pressed ?
{
Pattern = DICE[J]; // Number to send to PORTC
PORTC = Pattern; // Send to PORTC
Delay_ms(3000); // 3 seconds delay
PORTC = 0; // Clear PORTC
}
J++; // Increment J
if(J == 37) J = 1; // If J = 37, reset to 1
}
}
```

### 图 5.38：修改后的 mikroC pro for PIC 程序。

/* ***************************** 两个骰子 - 更少的 I/O 引脚数 ***************************** */

在本项目中，LED 连接到 PIC18F452 微控制器的 PORTC，微控制器由 8 MHz 晶振供电。LED 排列成真实骰子的面。当连接到 RB0 的推按开关被按下时，骰子图案在 LED 上显示。显示保持此状态 3 秒，之后所有 LED 都关闭，以指示系统已准备好再次按下按钮。

在本程序中，使用伪随机数生成器函数生成 1 到 6 之间的骰子点数。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-LED7-1.C

/* ***************************** */

```
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

#define Switch PORTBbits.RB0
#define Pressed 0

// This function creates seconds delay. The argument specifies the delay time
// in seconds.
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}

void main()
{
    unsigned char Pattern, J = 1;
    unsigned char DICE[] = {0x08,0x88,0x98,0x68,0xE8,0x78,
    0x81,0x11,0x91,0x61,0xE1,0x71,
    0x89,0x19,0x99,0x69,0xE9,0x79,
    0x86,0x16,0x96,0x66,0xE6,0x76,
    0x8E,0x1E,0x9E,0x6E,0xEE,0x7E,
    0x87,0x17,0x97,0x67,0xE7,0x77};
}
```

### 图 5.39：修改后的 MPLAB XC8 程序。

```
ANSELC = 0;                    // Configure PORTC as digital
ANSELB = 0;                    // Configure PORTB as digital
TRISC = 0;                     // Configure PORTC as outputs
TRISB = 1;                     // Configure RB0 as input
PORTC = 0;                     // Turn Off all LEDs

for(;;)                        // Endless loop
{
    if(Switch == Pressed)      // Is switch pressed ?
    {
        Pattern = DICE[J];     // Number to send to PORTC
        PORTC = Pattern;       // Send to PORTC
        Delay_Seconds(3);      // 3 s delay
        PORTC = 0;             // Clear PORTC
    }
    J++;
    if(J == 37) J = 1;         // If J = 37, reset to 1
}
```

### 图 5.39（续）

## 项目硬件

本项目的电路图如图 5.44 所示。使用了带 8 MHz 晶振的 PIC18F45K22 型微控制器。显示器的 a–g 段通过 290-Ω 限流电阻连接到微控制器的 PORTC。在驱动显示器之前，我们必须了解要显示的数字与对应要点亮的段之间的关系，如表 5.9 所示。例如，要

![](img/1211a917271e756b4192a7e17be95088_116_0.png)

### 图 5.40：一些 7 段显示器。（本图彩色版本，读者请参阅本书在线版本。）

![](img/1211a917271e756b4192a7e17be95088_117_0.png)

![](img/1211a917271e756b4192a7e17be95088_117_1.png)

显示数字 3 时，我们必须将十六进制数 0x4F 发送到 PORTC，这将点亮段 a、b、c、d 和 g。同样，要显示数字 9，我们必须将十六进制数 0x6F 发送到 PORTC，这将点亮段 a、b、c、d、f 和 g。

## 项目 PDL

本项目的操作如图 5.45 所示，采用 PDL。在程序开始时，声明一个名为 SEGMENT 的数组，并填充

![](img/1211a917271e756b4192a7e17be95088_117_2.png)

![](img/1211a917271e756b4192a7e17be95088_118_0.png)

### 图 5.44：本项目的电路图。

![](img/1211a917271e756b4192a7e17be95088_118_1.png)

### 图 5.44（续）

0–9 数字与要发送到 PORTC 的数据之间的关系。然后将 PORTC 引脚配置为输出，并将一个变量初始化为 0。程序随后进入无限循环，其中变量在 0 到 9 之间递增，并将点亮相应段的位模式连续发送到 PORTC，每次输出之间有 1 秒延迟。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序称为 MIKROC-LED8.C，程序清单如图 5.46 所示。在程序开始时，声明字符变量 Pattern 和 Cnt，并将 Cnt 清除为 0。然后，使用数组 SEGMENT 实现表 5.9。在将 PORTC 引脚配置为输出后，程序使用 for 语句进入无限循环。在循环中，找到与 Cnt 内容对应的位模式并将其存储在变量 Pattern 中。因为我们使用共阳极

| 引脚编号 | 段 |
| :--- | :--- |
| 1 | e |
| 2 | d |
| 3 | 共阳极 |
| 4 | c |
| 5 | 小数点 |
| 6 | b |
| 7 | a |
| 8 | 共阳极 |
| 9 | f |
| 10 | g |

| 数字 | x | g | f | e | d | c | b | a | PORTC 数据 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0x3F |
| 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0x06 |
| 2 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0x5B |
| 3 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 0x4F |
| 4 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0x66 |
| 5 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0x6D |
| 6 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 0x7D |
| 7 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0x07 |
| 8 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0x7F |
| 9 | 0 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 0x6F |

x 未使用，视为 0。

```
BEGIN
Create SEGMENT table
Configure PORTC as digital outputs
Initialize CNT to 0
DO FOREVER
Get bit pattern from SEGMENT corresponding to CNT
Send this bit pattern to PORTC
Increment CNT between 0 and 9
Wait 1 s
ENDDO
END
```

### 图 5.45：本项目的 PDL。





/********************************************************************
 7-SEGMENT DISPLAY
 ----------------------------------------------------------------

 In this project a common anode 7-segment LED display is connected to PORTC of a PIC18F45K22
 microcontroller and the microcontroller is operated from an 8 MHz crystal. The program displays
 numbers 0 to 9 on the display with a 1 s delay between each output.

 Author:      Dogan Ibrahim
 Date:        August 2013
 File:        MIKROC-LED8.C
 ********************************************************************/
void main()
{
  unsigned char Pattern, Cnt = 0;
  unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,
                             0x7D,0x07,0x7F,0x6F};

  ANSELC = 0;       // Configure PORTC as digital
  TRISC = 0;        // Configure PORTC as outputs

  for(;;) {         // Endless loop
    {
      Pattern = SEGMENT[Cnt];   // Number to send to PORTC
      Pattern = ~Pattern;       // Invert bit pattern
      PORTC = Pattern;          // Send to PORTC
      Cnt++;                    // Increment Cnt
      if(Cnt == 10) Cnt = 0;    // Cnt is between 0 and 9
      Delay_ms(1000);           // 1 s delay
    }
  }
}

图 5.46: mikroC Pro for PIC 程序清单.

在显示器中，当某段为逻辑 0 时该段点亮，因此在发送到 PORTC 之前会对位模式进行取反。然后 Cnt 的值在 0 到 9 之间递增，之后程序等待一秒钟，再重复上述序列。

## MPLAB XC8

该程序的 MPLAB XC8 版本如图 5.47（XC8-LED8.C）所示。程序的操作与 mikroC Pro for PIC 中的相同。

## 修改后的程序

请注意，如果我们创建一个显示所需数字的函数，然后从主程序中调用该函数，程序可以变得更易读。

## 七段显示器

在本项目中，一个共阳极七段 LED 显示器连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。程序在显示器上显示数字 0 到 9，每次输出之间有 1 秒的延迟。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-LED8.C

```
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000
//
// This function creates seconds delay. The argument specifies the delay time
// in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++) _delay_ms(10);
    }
}
void main()
{
    unsigned char Pattern, Cnt = 0;
    unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,0x7D,0x07,0x7F,0x6F};
    ANSELC = 0;    // Configure PORTC as digital
    TRISC = 0;    // Configure PORTC as outputs
    for(;;)
    {
        Pattern = SEGMENT[Cnt];    // Number to send to PORTC
        Pattern = ~Pattern;    // Invert bit pattern
        PORTC = Pattern;    // Send to PORTC
        Cnt++;    // Increment Cnt
        if(Cnt == 10) Cnt = 0;    // Cnt is between 0 and 9
        Delay_Seconds(1);    // 1 s delay
    }
}
```

图 5.47: MPLAB XC8 程序清单.

## 项目 5.9—两位多路复用七段 LED

### 项目描述

本项目与前一个项目类似，但此处使用多路复用的两位数字，而不仅仅是一位数字，并显示一个固定数字。在本项目中，数字 25 作为示例显示。在多路复用 LED 应用中（图 5.48），所有数字的 LED 段连接在一起，每个数字的公共引脚由微控制器分别打开。通过每次显示每个数字几毫秒，眼睛无法分辨数字并非始终亮着。这样一来，我们可以将任意数量的七段显示器进行多路复用。例如，要显示数字 53，我们需要将 5 发送到第一个数字并启用其公共引脚。几毫秒后，数字 3 发送到第二个数字，并启用第二个数字的公共点。当此过程连续重复时，用户会看到两个显示器似乎始终亮着。

一些制造商在单个封装中提供多路复用多位显示器。例如，我们可以购买单个封装中的两位、四位或八位多路复用显示器。本项目中使用的显示器是 DC56-11EWA，这是一款高度为 0.56 英寸的红色共阴极两位显示器，具有 18 个引脚，引脚配置如表 5.10 所示。该显示器可从微控制器按以下方式控制：

- 将数字 1 的段位模式发送到段 a–g。
- 启用数字 1。
- 等待几毫秒。
- 禁用数字 1。
- 将数字 2 的段位模式发送到段 a–g。
- 启用数字 2。
- 等待几毫秒。
- 禁用数字 2。
- 连续重复上述过程。

![](img/1211a917271e756b4192a7e17be95088_122_0.png)

表 5.10: DC56-11EWA 双显示器引脚配置

| 引脚编号 | 段 |
| :--- | :--- |
| 1,5 | e |
| 2,6 | d |
| 3,8 | c |
| 14 | 数字 1 使能 |
| 17,7 | g |
| 15,10 | b |
| 16,11 | a |
| 18,12 | f |
| 13 | 数字 2 使能 |
| 4 | 小数点 1 |
| 9 | 小数点 2 |

DC56-11EWA 显示器的段配置如图 5.49 所示。在多路复用显示器应用中，相应段的段引脚连接在一起。例如，引脚 11 和 16 连接为公共 a 段。同样，引脚 15 和 10 连接为公共 b 段，以此类推。

### 项目硬件

本项目的框图如图 5.50 所示。电路图如图 5.51 所示。显示器的段连接到 PIC18F45K22 型微控制器的 PORTD，并由 8 MHz 晶振驱动。显示器的每个段上使用限流电阻。每个数字使用连接到微控制器 RA0 和 RA1 端口引脚的 BC108 型晶体管开关来启用。当向相应段晶体管的基极施加逻辑 1 时，段点亮。

如果您使用的是 EasyPIC V7 开发板，请确保以下跳线已配置，以启用七段显示器的两位数字：

- DIP 开关 SW4：DIS0 和 DIS1 分别启用到 RA0 和 RA1

![](img/1211a917271e756b4192a7e17be95088_123_0.png)

![](img/1211a917271e756b4192a7e17be95088_124_0.png)

![](img/1211a917271e756b4192a7e17be95088_124_1.png)

```
BEGIN
    Create SEGMENT table
    Configure PORTA as digital outputs
    Configure PORTD as digital outputs
    Initialize CNT to 25
    DO FOREVER
        Find MSD digit
        Enable bit pattern from SEGMENT
        Enable digit 2
        Wait for a while
        Disable digit 2
        Find LSD digit
        Enable bit pattern from SEGMENT
        Enable digit 1
        Wait for a while
        Disable digit 1
    END
ENDDO
```

图 5.52: 项目的 PDL.

### 项目 PDL

程序开始时，PORTA 和 PORTD 引脚被配置为输出。然后程序进入一个无限循环，首先计算数字的最高有效位（MSD），调用函数 **显示** 来查找位模式，然后将其发送到显示器并启用数字 1。然后，经过短暂延迟后禁用数字 1，计算数字的最低有效位（LSD），调用函数 **显示** 来查找位模式并将其发送到显示器，启用数字 2。然后，再次经过短暂延迟后禁用数字 2，上述过程无限重复。图 5.52 显示了项目的 PDL。

### 项目程序

*mikroC Pro for PIC*

mikroC Pro for PIC 程序称为 MIKROC-LED9C，程序清单如图 5.53 所示。**DIGIT1** 和 **DIGIT2** 分别定义为等于 PORTA 的位 0 和位 1。要显示的值（数字 25）存储在变量 **Cnt** 中。使用 **for** 语句形成一个无限循环。在循环内，通过将数字除以 10 来计算数字的 MSD。然后调用函数 **显示** 来查找要发送到 PORTD 的位模式。然后，通过设置 DIGIT2 = 1 启用数字 2，程序等待 10 ms。之后，禁用数字 2，并使用模运算符（“%”）计算数字的 LSD 并将其发送到 PORTD。同时，通过设置 DIGIT1 = 1 启用数字 1，程序等待 10 ms。此时间过后，禁用数字 1，程序无限重复。




## 双 7 段数码管显示器

在本项目中，两个共阴极 7 段 LED 数码管连接到 PIC18F45K22 微控制器的 PORTD，微控制器由 8 MHz 晶振驱动。数码管 1（右数码管）使能引脚连接到引脚 RA0，数码管 2（左数码管）使能引脚连接到微控制器的端口引脚 RA1。程序在数码管上显示数字 25。

- 作者：Dogan Ibrahim
- 日期：2013 年 8 月
- 文件：MIKROC-LED9.C

```c
/*----------------------------------------*/
#define DIGIT1 PORTA.RA0
#define DIGIT2 PORTA.RA1

// This function finds the bit pattern to be sent to the port to display a number
// on the 7-segment LED. The number is passed in the argument list of the function.
//
unsigned char Display(unsigned char no)
{
    unsigned char Pattern;
    unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,
                               0x7D,0x07,0x7F,0x6F};
    Pattern = SEGMENT[no];    // Pattern to return
    return (Pattern);
}

// Start of MAIN Program
//
void main()
{
    unsigned char Msb, Lsd, Cnt = 25;

    ANSELA = 0;    // Configure PORTA as digital
    ANSELD = 0;    // Configure PORTD as digital
    TRISA = 0;    // Configure PORTA as outputs
    TRISD = 0;    // Configure PORTD as outputs

    DIGIT1 = 0;    // Disable digit 1
    DIGIT2 = 0;    // Disable digit 2

    for(;;)    // Endless loop
    {
        Msb = Cnt/10;    // MSD digit
        PORTD = Display(Msb);    // Send to PORTD
        DIGIT2 = 1;    // Enable digit 2
```

图 5.53：mikroC Pro for PIC 程序清单。

```c
Delay_Ms(10);          // Wait a while
DIGIT2 = 0;            // Disable digit 2
Lsd = Cnt % 10;        // LSD digit
PORTD = Display(Lsd);  // Send to PORTD
DIGIT1 = 1;            // Enable digit 1
Delay_Ms(10);          // Wait a while
DIGIT1 = 0;            // Disable digit 1
}
```

![](img/1211a917271e756b4192a7e17be95088_127_0.png)

## MPLAB XC8

程序的 MPLAB XC8 版本如图 5.54 所示（XC8-LED9.C）。程序的操作与 mikroC Pro for PIC 相同。

## 项目 5.10—四位多路复用 7 段 LED

### 项目描述

本项目与前一个项目类似，但此处使用四位多路复用数码管，而不是两位。显示数码管的使能和禁用方式与两位数码管示例相同。

### 项目硬件

本项目的框图如图 5.55 所示。电路图如图 5.56 所示。显示器的各段连接到 PIC18F45K22 型微控制器的 PORTD，并由 8-MHz 晶振驱动。显示器的每段都使用限流电阻。每个数码管使用连接到微控制器 RA0:RA3 端口引脚的 BC108 型晶体管开关进行使能。当向相应段晶体管的基极施加逻辑 1 时，该段点亮。

如果您使用 EasyPIC V7 开发板，请确保以下跳线已配置为启用 7 段数码管的四位显示：

- DIP 开关 SW4：DIS0:DIS3 分别使能到 RA0:RA3

### 项目 PDL

图 5.57 显示了本项目的 PDL。程序开始时，定义 DIGIT1–DIGIT4 连接。然后，将 PORTA 和 PORTD 配置为数字输出，并禁用所有数码管。程序在无限 for

```c
/* ***********************************************************
Dual 7-SEGMENT DISPLAY
*********************************************************** */

In this project two common cathode 7-segment LED displays are connected to PORTD of a PIC18F45K22 microcontroller and the microcontroller is operated from an 8 MHz crystal. Digit 1 (right digit) enable pin is connected to port pin RA0 and digit 2 (left digit) enable pin is connected to port pin RA1 of the microcontroller. The program displays number 25 on the displays.

Author: Dogan Ibrahim
Date: August 2013
File: XC8-LED9.C

**********************************************************************************************/
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

#define DIGIT1 PORTBbits.RA0
#define DIGIT2 PORTBbits.RA1

//
// This function finds the bit pattern to be sent to the port to display a number on the
// 7-segment LED. The number is passed in the argument list of the function.
//
unsigned char Display(unsigned char no)
{
    unsigned char Pattern[];
    unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,0x7D,
                               0x07,0x7F,0x7F,0x6F};

    Pattern = SEGMENT[no];    // Pattern to return
    return(Pattern);
}

void main()
{
    unsigned char Msd, Lsd, Cnt = 25;

    ANSELA = 0;    // Configure PORTA as digital
    ANSELD = 0;    // Configure PORTD as digital
    TRISA = 0;     // Configure PORTA as outputs
    TRISD = 0;     // Configure PORTD as outputs

    DIGIT1 = 0;    // Disable digit 1
    DIGIT2 = 0;    // Disable digit 2

    for(;;)        // Endless loop
    {
```

图 5.54：MPLAB XC8 程序清单。

```c
Msd = Cnt/10;
    PORTD = Display(Msd);        // MSD digit
                                 // Send to PORTD
    DIGIT2 = 1;                  // Enable digit 2
    _delay_ms(10);               // Wait a while
    DIGIT2 = 0;
                                 // Disable digit 2
    Lsd = Cnt % 10;
    PORTD = Display(Lsd);        // LSD digit
                                 // Send to PORTD
    DIGIT1 = 1;                  // Enable digit 1
    _delay_ms(10);               // Wait a while
    DIGIT1 = 0;                  // Disable digit 1
}
```

图 5.54（续）

循环。在此循环中，提取要显示的数字（1234）的各位，发送到 PORTD，并使能相应的数码管。

函数 Display 提取与数字对应的位模式。每个数码管显示 5 ms。

### 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序名为 MIKROC-LED10.C，程序清单如图 5.58 所示。DIGIT1–DIGIT4 分别定义为 PORTA 的 bit 0–bit 3。要显示的值（本示例中为数字 1234）存储在变量 Cnt 中。使用 for 语句形成无限循环。在此循环中，提取一个数码管

![](img/1211a917271e756b4192a7e17be95088_129_0.png)

图 5.55：本项目框图。

![](img/1211a917271e756b4192a7e17be95088_130_0.png)

图 5.56：本项目电路图。

提取，发送到显示器，然后使能相应的数码管。5 ms 延迟后，禁用该数码管，并处理下一个数码管。

各位数字存储在以下变量中：

- D1 千位
- D3 百位
- D5 十位
- D6 个位

### MPLAB XC8

程序的 MPLAB XC8 版本如图 5.59 所示（XC8-LED10.C）。程序的操作与 mikroC Pro for PIC 相同。

```c
BEGIN
  Define digits
  Configure PORTA as digital outputs
  Configure PORTD as digital outputs
  Initialize CNT to 1234
DO FOREVER
  FOR digit = 0000 digit
    Find digit
    CALL Display to get bit pattern
    Enable digit 4
    Wait for a while
    Disable digit 4
    Find digit
    CALL Display to get bit pattern
    Enable digit 3
    Wait for a while
    Disable digit 3
    Find digit
    CALL Display to get bit pattern
    Enable digit 2
    Wait for a while
    Disable digit 2
    Find digit
    CALL Display to get bit pattern
    Enable digit 1
    Wait for a while
    Disable digit 1
  ENDDO
END
```

```c
BEGIN/Display
  Create Segment table
  Find the bit pattern corresponding to the number
  Return the bit pattern
END/Display
```

图 5.57：本项目 PDL。

## 项目 5.11—LED 电压表

### 项目描述

在本项目中，设计了一个带 LED 显示的电压表。该电压表可用于测量 0–5 V 的电压。待测电压施加到 PIC18F45K22 微控制器的一个模拟输入上。微控制器读取模拟电压，将其转换为数字，进行格式化，然后点亮五个 LED 中的一个以指示施加的电压范围。

图 5.60 显示了本项目的框图。

### 项目硬件

电路图如图 5.61 所示。LED 连接到 PORTD，并使用模拟输入 RA0（AN0，通道 0）读取输入电压。




## 4位七段数码管

在本项目中，四个共阴极七段LED数码管连接到PIC18F45K22微控制器的PORTD，微控制器由8 MHz晶振驱动。使用四个PORTA引脚来启用/禁用LED。程序显示数字1234。

```
/*
Author:      Dogan Ibrahim
Date:        August 2013
File:        MIKROC-LED10.C
********************************************************************/
#define DIGIT1 PORTA.RA0
#define DIGIT2 PORTA.RA1
#define DIGIT3 PORTA.RA2
#define DIGIT4 PORTA.RA3
//
// This function finds the bit pattern to be sent to the port to display a number
// on the 7-segment LED. The number is passed in the argument list of the function.
//
// unsigned char Display(unsigned char no)
{
    unsigned char Pattern;
    unsigned char SEGMENT[] = {0X3F,0X06,0X5B,0X4F,0X66,0X6D,0X7D,0X07,0X7F,0X6F};
    Pattern = SEGMENT[no];      // Pattern to return
    return (Pattern);
}
//
// Start of MAIN Program
//
void main()
{
    unsigned int Cnt = 1234;
    unsigned int D1,D2,D3,D4,D5,D6;
    ANSELA = 0;       // Configure PORTA as digital
    ANSELB = 0;       // Configure PORTB as digital
    TRISA = 0;        // Configure PORTA as outputs
    TRISB = 0;        // Configure PORTB as outputs

    DIGIT1 = 0;       // Disable digit 1
    DIGIT2 = 0;       // Disable digit 2
    DIGIT3 = 0;       // Disable digit 3
    DIGIT4 = 0;       // Disable digit 4

    for(;;)           // Endless loop
    {
        D1 = Cnt/1000;
        PORTD = Display(D1);
        DIGIT4 = 1;
        Delay_Ms(5);
        DIGIT4 = 0;

        D2 = Cnt % 1000;
        D3 = D2/100;
        PORTD = Display(D3);
        DIGIT3 = 1;
        Delay_Ms(5);
        DIGIT3 = 0;

        D4 = D2 % 100;
        D5 = D4/10;
        PORTD = Display(D5);
        DIGIT2 = 1;
        Delay_Ms(5);
        DIGIT2 = 0;

        D6 = D4 % 10;
        PORTD = Display(D6);
        DIGIT1 = 1;
        Delay_Ms(5);
        DIGIT1 = 0;
    }
}
```

图 5.58：mikroC Pro for PIC 程序清单。

如果您使用的是EasyPIC V7开发板，请确保连接了以下跳线，以便在RA0输入处启用电位器：

- 跳线 J15（ADC输入）：连接RA0输入

### 项目PDL

图 5.62 显示了项目的PDL。程序开始时，PORTD被配置为数字输出，RA0被配置为模拟输入。然后形成一个无限循环，读取施加的电压并将其转换为毫伏值。然后打开相应的LED。此过程连续重复，每次迭代之间有10 ms的延迟。

### 项目程序

mikroC Pro for PIC

mikroC Pro for PIC程序名为MIKROC-LED11.C，程序清单如图 5.63 所示。程序开始时，LED被赋予符号以

## 4位七段数码管

在本项目中，两个共阴极七段LED数码管连接到PIC18F45K22微控制器的PORTD，微控制器由8 MHz晶振驱动。使用四个PORTA引脚来启用/禁用LED。

程序显示数字1234。

Author: Dogan Ibrahim
Date: August 2013
File: XC8-LED10.C

```
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000
#define DIGIT1 PORTAbits.RA0
#define DIGIT2 PORTAbits.RA1
#define DIGIT3 PORTAbits.RA2
#define DIGIT4 PORTAbits.RA3
//
// This function finds the bit pattern to be sent to the port to display a number
// on the 7-segment LED. The number is passed in the argument list of the function.
// 
unsigned char SEGMENT(unsigned char no)
{
    unsigned char Pattern;
    unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,0x7D,0x07,0x7F,0x6F};
    Pattern = SEGMENT[no];    // Pattern to return
    return (Pattern);
}
void main()
{
    unsigned int Cnt = 1234;
    unsigned int D1,D2,D3,D4,D5,D6;
    ANSELA = 0;    // Configure PORTA as digital
    ANSELD = 0;    // Configure PORTD as digital
    TRISA = 0;     // Configure PORTA as outputs
    TRISD = 0;     // Configure PORTD as outputs
    DIGIT1 = 0;    // Disable digit 1
    DIGIT2 = 0;    // Disable digit 2
    DIGIT3 = 0;    // Disable digit 3
    DIGIT4 = 0; // Disable digit 4
    for(;;) // Endless loop
    {
        D1 = Cnt/1000; // 1000s digit
        PORTD = Display(D1); // Send to PORTD
        DIGIT4 = 1; // Enable digit 4
        _delay_ms(5); // Wait a while
        DIGIT4 = 0; // Disable digit 4

        D2 = Cnt % 1000; // 100s digit
        D3 = D2/100;
        PORTD = Display(D3); // Send to PORTD
        DIGIT3 = 1; // Enable digit 3
        _delay_ms(5); // Wait a while
        DIGIT3 = 0; // Disable digit 3

        D4 = D2 % 100; // 10s digit
        D5 = D4/10;
        PORTD = Display(D5); // Send to PORTD
        DIGIT2 = 1; // Enable digit 2
        _delay_ms(5); // Wait a while
        DIGIT2 = 0; // Disable digit 2

        D6 = D4 % 10; // Send to PORTD
        PORTD = Display(D6); // Enable digit 1
        DIGIT1 = 1; // Wait a while
        _delay_ms(5); // Disable digit 1
        DIGIT1 = 0;
    }
}
```

图 5.59：MPLAB XC8 程序清单。

图 5.59 续

![](img/1211a917271e756b4192a7e17be95088_135_0.png)

图 5.60：项目框图。

![](img/1211a917271e756b4192a7e17be95088_136_0.png)

图 5.61：项目电路图。

```
BEGIN
    Define LED connections with symbols
    Configure PORTD as digital outputs
    Configure RA0 as analog input
    Configure the A/D converter
    DO FOREVER
        Read analog data (voltage) from channel 0
        Convert the data into millivolts
        Display the data on one of the LEDs
        Wait 10 ms
    END
END
```

图 5.62：项目的PDL。

## 带LED显示的电压表

在本项目中，5个LED连接到PORTD。另外，输入端口RA0（AN0）用作模拟输入。要测量的电压施加到此引脚。微控制器读取模拟电压，将其转换为数字，然后打开一个LED以指示电压范围。

模拟输入范围为0至5 V。本项目使用PIC18F45K22型微控制器，由8 MHz晶振驱动。

模拟数据使用mikroC Pro for PIC内置函数Adc_Read读取。

Author: Dogan Ibrahim
Date: August 2013
File: MIKROC-LED11.C

```
#define LED01V PORTD.RD0
#define LED12V PORTD.RD1
#define LED23V PORTD.RD2
#define LED34V PORTD.RD3
#define LED45V PORTD.RD4

void main()
{
    unsigned long Vm, mV;

    ANSELD = 0;                 // Configure PORTD as digital
    ANSELA = 1;                 // Configure RA0 as analog
    TRISD = 0;                  // Configure PORTD as outputs
    TRISA = 1;                  // Configure RA0 as input

    //
    // Configure A/D converter. Channel 0 (RA0, or AN0) is used in this project.
    //
    ADCON2 = 0x80;              // Right justify the result

    for(;;)                     // Endless loop
    {
        PORTD = 0;              // Clear all LEDs to start with
        Vm = Adc_Read(0);       // Read from channel 0 (AN0)
        mV = (Vm * 5000) >> 10; // mV = Vm * 5000/1024

        //
        // Find which LED to turn ON
        //
        if(mV > 0 && mV <= 1000)  // Between 1-2 V
        {
            LED01V = 1;         // Turn ON LED0-1 V
        }
        else if(mV > 1000 && mV <= 2000)  // Between 2-3 V
        {
            LED12V = 1;    // Turn ON LED1-2 V
        }
        else if(mV > 2000 && mV < 3000) // Between 2-3 V
        {
            LED23V = 1;    // Turn ON LED2-3 V
        }
        else if(mV > 3000 && mV < 4000) // Between 3-4 V
        {
            LED34V = 1;    // Turn ON LED3-4 V
        }
        else if(mV > 4000 && mV < 5000) // Between 4-5 V
        {
            LED45V = 1;    // Turn ON LED4-5 V
            Delay_Ms(10);  // 10 ms delay
        }
    }
}
```

图 5.63：mikroC Pro for PIC 程序清单。

图 5.63 续

使其易于识别。然后，PORTD被配置为数字输出，RA0被配置为模拟输入。A/D转换器被配置为右对齐结果。程序使用for语句在无限循环中执行。在该循环内，使用**Adc_Read(0)**内置函数从通道0读取模拟数据。转换后的数字数据存储在名为**Vin**的变量中，该变量声明为**unsigned long**。A/D转换器宽度为10位，因此我们有1024个步骤（0–1023），对应参考电压5000 mV。每个步骤对应5000 mV/1024 = 4.88 mV。在循环中，变量**Vin**乘以5000并除以1024后转换为毫伏值。除法通过右移10位完成。此时，变量**mV**包含转换后的输入电压（毫伏）。然后使用多个条件语句打开所需的LED。

### MPLAB XC8

MPLAB XC8版本的程序如图 5.64 所示（XC8-LED11.C）。A/D转换器过程稍微复杂一些。XC8支持以下A/D转换器函数（参见 **PIC18外设库帮助文档**）。

**OpenADC**：此函数用于配置A/D模块。所需参数的数量取决于所使用的微控制器类型（参见 **PIC18外设库帮助文档**）。PIC18F45K22微控制器需要三个参数。参数的位应使用AND运算符（&）分隔，参数应使用逗号分隔。





## 带LED显示的电压表

在本项目中，5个LED连接到PORTD。另外，输入端口RA0（AN0）用作模拟输入。待测电压施加到该引脚。微控制器读取模拟电压，将其转换为数字，然后打开其中一个LED以指示电压范围。

模拟输入范围为0至5 V。本项目使用PIC18F45K22型微控制器，并以8 MHz晶体振荡器运行。

模拟数据使用MPLAB XC8内置函数读取。

- 作者：Dogan Ibrahim
- 日期：2013年8月
- 文件：XC8-LED11.C

```c
#include <xc.h>
#include <plib/adc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000
#define LED01V PORTDbits.RD0
#define LED12V PORTDbits.RD1
#define LED23V PORTDbits.RD2
#define LED34V PORTDbits.RD3
#define LED45V PORTDbits.RD4
void main()
{
    unsigned long mV, mVn;
    ANSELD = 0;       // Configure PORTD as digital
    ANSELA = 1;       // Configure RA0 as analog
    TRISD = 0;        // Configure PORTD as outputs
    TRISA = 1;        // Configure RA0 as input
// Configure A/D converter
//
OpenADC(ADC_FOSC_2 & ADC_RIGHT_JUST & ADC_12_TAD,
    ADC_CH0 & ADC_INT_OFF,
    ADC_REF_VDD_VREF & ADC_VREF_VSS);
for(;;)    // Endless loop
{
    PORTD = 0;        // Clear LEDs to start with
    SetChanConvADC(ADC_CH0); // Select channel 0 and start conversion
    while(BusyADC()); // Wait for completion
    mV = ReadADC();   // Read converted data
    mVn = (mV * 5000) >> 10; // mV = Vin X 5000/1024
}

// Find which LED to turn ON
//
if(mV <= 1000)        // Between 0-1 V
{
    LED01V = 1;       // Turn ON LED0-1 V
}
else if(mV > 1000 && mV <= 2000)  // Between 1-2 V
{
    LED12V = 1;       // Turn ON LED1-2 V
}
else if(mV > 2000 && mV <= 3000)  // Between 2-3 V
{
    LED23V = 1;       // Turn ON LED2-3 V
}
else if(mV > 3000 && mV <= 4000)  // Between 3-4 V
{
    LED34V = 1;       // Turn ON LED3-4 V
}
else if(mV > 4000 && mV <= 5000)  // Between 4-5 V
{
    LED45V = 1;       // Turn ON LED4-5 V
    _delay_ms(10);    // 10 ms delay
}
}
```

## 图5.64：MPLAB XC8程序清单。

图5.64（续）

以下参数适用于PIC18F45K22微控制器：

### 参数1：

- A/D时钟源
  - ADC_FOSC_2
  - ADC_FOSC_4
  - ADC_FOSC_8
  - ADC_FOSC_16
  - ADC_FOSC_32
  - ADC_FOSC_64
  - ADC_FOSC_RC
  - ADC_FOSC_MASK
- A/D结果对齐方式
  - ADC_RIGHT_JUST
  - ADC_LEFT_JUST
  - ADC_RESULT_MASK

### A/D采集时间选择

- ADC_0_TAD
- ADC_2_TAD
- ADC_4_TAD
- ADC_6_TAD
- ADC_12_TAD
- ADC_16_TAD
- ADC_20_TAD
- ADC_TAD_MASK

### 参数2：

### 通道

- ADC_CH0
- ADC_CH1
- ADC_CH2
- ADC_CH3
- ADC_CH4
- ADC_CH5
- ADC_CH6
- ADC_CH7
- ADC_CH8
- ADC_CH9
- ADC_CH10
- ADC_CH11
- ADC_CH12
- ADC_CH13
- ADC_CH14
- ADC_CH15
- ADC_CH16
- ADC_CH17
- ADC_CH18
- ADC_CH19
- ADC_CH20
- ADC_CH21
- ADC_CH22
- ADC_CH23
- ADC_CH24
- ADC_CH25
- ADC_CH26
- ADC_CH27
- ADC_CH_CTMU
- ADC_CH_DAC
- ADC_CH_FVR
- A/D中断
  - ADC_INT_ON
  - ADC_INT_OFF
  - ADC_INT_MASK

### 参数3：

- 特殊触发选择
  - ADC_TRIG_CTMU
  - ADC_TRIG_CCP5

- A/D VREF+配置
  - ADC_REF_VDD_VDD
  - ADC_REF_VDD_VREFPLUS
  - ADC_REF_FVR_BUF

- A/D VREF-配置
  - ADC_REF_VDD_VSS
  - ADC_REF_VDD_VREFMINUS

- SetChanADC：此函数选择用于A/D转换器的通道。
- SetChanConvADC：此函数选择要使用的通道，同时启动转换。
- ConvertADC：此函数启动A/D转换。
- BusyADC：此函数返回A/D转换状态。
- ReadADC：此函数返回A/D结果。
- CloseADC：此函数关闭A/D转换器模块。

MPLAB XC8 A/D转换过程按以下步骤进行：

- 配置A/D转换器（OpenADC）。
- 选择要使用的通道（SetChanConvADC）。
- 等待转换完成（BusyADC）。
- 读取转换后的数据（ReadADC）。

## 项目5.12—LCD电压表

### 项目描述

本项目描述了一种带LCD显示的电压表的设计。该电压表可用于测量0–5 V范围内的电压。待测电压施加到PIC18F45K22型微控制器的一个模拟输入上。微控制器读取模拟电压，将其转换为数字，然后在LCD上显示。

在微控制器系统中，测量变量的输出通常使用LED、七段数码管或LCD类型显示器来显示。LCD的优点在于可以用于显示字母数字或图形数据。某些LCD具有≥40个字符长度，并能显示多行。其他一些LCD显示器可用于显示图形图像。某些模块提供彩色显示，而其他一些则集成背光，以便在光线昏暗的条件下查看。

就接口技术而言，LCD基本分为两种类型：并行LCD和串行LCD。并行LCD（例如Hitachi HD44780）使用多条数据线连接到微控制器，数据以并行形式传输。通常使用四条或八条数据线。使用四线连接可节省I/O引脚，但速度较慢，因为数据分两阶段传输。串行LCD仅使用一条数据线连接到微控制器，数据通常使用标准RS-232异步数据通信协议发送到LCD。串行LCD使用更加简便，但价格比并行LCD高。

并行LCD的编程通常是一项复杂的任务，需要深入了解LCD控制器的内部操作，包括时序图。幸运的是，大多数高级语言都提供用于在字母数字LCD和图形LCD上显示数据的特殊库命令。用户只需将LCD连接到微控制器，在软件中定义LCD连接，然后发送特殊命令以在LCD上显示数据即可。

## HD44780 LCD模块

HD44780是工业界和爱好者中最常用的字母数字LCD模块之一。该模块为单色，并有多种尺寸可选。提供8、16、20、24、32和40列的模块。根据所选型号，行数在1、2或4之间变化。显示器提供一个14针（或16针）连接器以连接微控制器。表5.11给出了14针LCD模块的引脚配置和引脚功能。以下是引脚功能摘要：

VSS是0 V电源或地。VDD引脚应连接到正电源。尽管制造商规定5 V直流电源，但模块通常在低至3 V或高至6 V的情况下也能工作。

引脚3名为VEE，这是对比度控制引脚。该引脚用于调节显示器的对比度，应连接到可变电压电源。通常将电位器连接在电源线之间，其滑动臂连接到该引脚，以便调节对比度。

| 引脚编号 | 名称 | 功能 |
| :--- | :--- | :--- |
| 1 | Vss | 地 |
| 2 | VDD | 正电源 |
| 3 | Vee | 对比度 |
| 4 | RS | 寄存器选择 |
| 5 | R/W | 读/写 |
| 6 | E | 使能 |
| 7 | D0 | 数据位0 |
| 8 | D1 | 数据位1 |
| 9 | D2 | 数据位2 |
| 10 | D3 | 数据位3 |
| 11 | D4 | 数据位4 |
| 12 | D5 | 数据位5 |
| 13 | D6 | 数据位6 |
| 14 | D7 | 数据位7 |

引脚4是寄存器选择（RS），当该引脚为低电平时，传输到显示器的数据被视为命令。当RS为高电平时，可以将字符数据传输到模块或从模块传输。

引脚5是读/写（R/W）线。该引脚拉低以向LCD模块写入命令或字符数据。当该引脚为高电平时，可以从模块读取字符数据或状态信息。

引脚6是使能（E）引脚，用于启动模块与微控制器之间的命令或数据传输。向显示器写入时，数据仅在此线的高到低跳变时传输。从显示器读取时，数据在使能引脚的低到高跳变后可用，并且只要使能引脚处于逻辑高电平，这些数据保持有效。

引脚7–14是八条数据总线线（D0–D7）。数据可以使用单个8位字节，或作为两个4位半字节在微控制器和LCD模块之间传输。在后一种情况下，仅使用高四条数据线（D4–D7）。四位模式的优点是与LCD通信所需的I/O线更少。在本书中，我们将仅使用基于字母数字的LCD，并且仅研究四位接口。

## 将LCD连接到微控制器

四位模式下使用以下引脚：

- D4:D7
- E
- RS



![](img/1211a917271e756b4192a7e17be95088_145_0.png)

图 5.65: 项目框图。

在本书中，我们将按照以下表格将 LCD 连接到微控制器：

| LCD 引脚 | 微控制器引脚 |
|---|---|
| D4 | RB0 |
| D5 | RB1 |
| D6 | RB2 |
| D7 | RB3 |
| RS | RB4 |
| E | RB5 |

## 项目硬件

图 5.65 显示了项目的框图。微控制器读取模拟电压，将其转换为数字，进行格式化，然后在 LCD 上显示。

项目的电路图如图 5.66 所示。要测量的电压（0 至 5 V 之间）施加到端口 AN0，该端口在软件中配置为模拟输入。LCD 如前所述连接到微控制器的 PORTB。使用电位计调节 LCD 显示器的对比度。

## 项目 PDL

项目的 PDL 如图 5.67 所示。程序开始时，PORTB 配置为输出，PORTA 配置为输入。然后配置 LCD 和 A/D 转换器。程序随后进入无限循环，其中模拟输入电压转换为数字并在 LCD 上显示。此过程每秒重复一次。

## 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序清单（MIKROC-LCD1.C）如图 5.68 所示。程序开始时，使用若干 *sbit* 语句定义 LCD 与微控制器之间的连接。PORTB 定义为输出，PORTA 定义为输入。然后配置 LCD，文本“VOLTMETER”在 LCD 上显示 2 秒。通过将寄存器 ADCON1 设置为 0x80 配置 A/D，使 A/D 结果右对齐，Vref 电压设置为 VDD（+5 V），且所有 PORTA 引脚配置为模拟输入。消息“VOLTMETER”在 LCD 第一行显示 2 秒。

主程序循环以 for 语句开始。在该循环中，LCD 被清除，使用语句 Adc_Read(0) 从通道 0（引脚 AN0）读取模拟数据。转换后的数字数据存储在变量 Vin 中，该变量声明为 unsigned long。A/D 转换器宽 10 位，因此有 1024 个步骤（0–1023），对应参考电压 5000 mV。每个步骤对应 5000 mV/1024 = 4.88 mV。在循环中，变量 Vin 通过乘以 5000 并

```
BEGIN
    Configure PORTB as digital outputs
    Configure RA0 as input
    Configure LCD
    Display heading LCD
    Configure the A/D converter
DO FOREVER
    Read analog data (voltage) from channel 0
    Format the data
    Display the data (voltage)
    Wait 1 s
END DO
END
```

图 5.67: 项目的 PDL。

## 带 LCD 显示的电压表

在本项目中，LCD 连接到 PORTB。此外，输入端口 AN0 用作模拟输入。要测量的电压施加到 AN0。微控制器读取模拟电压，将其转换为数字，然后在 LCD 上显示。

模拟输入范围为 0 至 5 V。本项目使用 PIC18F45K22 类型微控制器，配合 8 MHz 晶体振荡器工作。

模拟数据使用 Adc_Read 内置函数读取。

LCD 连接到微控制器如下：

| 微控制器 | LCD |
|---|---|
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | RS |
| RB5 | E |

```
/*
Author: Dogan Ibrahim
Date: August 2013
File: MIKROC-LCD1.C
*******************************************************************/
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

void main()
{
    unsigned long Mv, mV;
    unsigned char op[12];
    unsigned char j,lcd[5];
}
```

图 5.68: mikroC Pro for PIC 程序清单。

```
char *str;

ANSELB = 0;     // Configure PORTB as digital
ANSELA = 1;     // Configure RA0 as analog
TRISB = 0;      // Configure PORTB as outputs
TRISA = 1;      // Configure RA0 as input

//
// Configure LCD
//
Lcd_Init();     // LCD is connected to PORTB
Lcd_Cmd(_LCD_CLEAR);               // Hide cursor
Lcd_Cmd(_LCD_CURSOR_OFF);
Lcd_Out(1,1,"VOLTMETER");
Delay_ms(2000);

//
// Configure A/D converter. AN0 is used in this project.
//
ADCON1 = 0x80;    // Use AN0 and Vref = +5 V

//
// Program loop
//
for(;;) {       // Endless loop
    Lcd_Cmd(_LCD_CLEAR);   // Clear LCD
    Vin = Adc_Read(0);     // Read from channel 0 (AN0)
    Lcd_Out(1,1,"mV = ");  // Display "mV = "
    mV = Vin * 5000 >> 10; // mV = Vin x 5000/1024
    LongToStr(mV, op);     // Convert to string into op
    str = Ltrim(op);       // Remove leading spaces

    //
    // Display result on LCD
    //
    Lcd_Out(1,6,str);      // Output to LCD
    Delay_ms(1000);        // Wait 1 s
}
```

图 5.68（续）

除以 1024。除法通过右移 10 位完成。此时，变量 mV 包含以毫伏为单位的转换数据。

调用函数 LongToStr 将 mV 转换为字符数组 op 中的字符串。LongToStr 将长整型变量转换为固定宽度为 12 个字符的字符串。如果生成的字符串少于 12 个字符，则数据左侧填充前导空格。使用内置函数 Ltrim 删除这些前导空格，并将数据存储在名为 str 的字符变量中。调用函数 Lcd_Out 从第 1 行第 6 列开始在 LCD 上显示数据。例如，如果测量电压为 1267 mV，则在 LCD 上显示为

```
mV = 1267
```

表 5.12: MPLAB XC8 LCD 函数

| 函数 | 描述 |
| :--- | :--- |
| BusyXLCD | 检查 LCD 控制器是否忙 |
| OpenXLCD | 配置 LCD 的 I/O 端口线并初始化 |
| putcXLCD | 向 LCD 写入一个字节数据 |
| putsXLCD | 将数据存储器中的字符串写入 LCD |
| putrsXLCD | 将程序存储器中的字符串写入 LCD |
| ReadAddrXLCD | 从 LCD 控制器读取地址字节 |
| ReadDataXLCD | 从 LCD 控制器读取一个字节 |
| SetCGRamAddr | 设置字符发生器地址 |
| SetDDRamAddr | 设置显示数据地址 |
| WriteCmdXLCD | 向 LCD 写入命令（在发送命令前 LCD 不得忙） |

上述过程在 1 秒延迟后重复。

## MPLAB XC8

由于 LCD 函数的原因，MPLAB XC8 版本的程序稍微复杂一些。表 5.12 列出了可用的 MPLAB XC8 LCD 函数。请注意，使用这些函数时，必须在程序开头包含头文件“xlcd.h”。

LCD 库要求在使用 LCD 库的程序中包含以下延迟函数：

- DelayFor18TCY：延迟 18 个周期
- DelayPORXLCD：延迟 15 ms
- DelayXLCD：延迟 5 ms

假设微控制器时钟频率为 4 MHz，则指令周期时间为 1 µs。时钟频率为 8 MHz 时，指令周期时间为 0.5 µs。图 5.69 显示了如何针对 4 MHz 和 8 MHz 时钟频率大约获得上述延迟函数。18 个周期的延迟通过 NOP 操作获得，每个 NOP 操作执行一个周期。没有“return”语句的函数结束需要两个周期。当使用“return”语句时，BRA 语句分支到函数末尾，在那里执行 RETURN 0 以从函数返回，从而增加两个周期。例如，以下函数执行需要四个周期：

```
void test(void)
{
   nop();    : 1 cycle
   nop();    : 1 cycle
}        : RETURN 0, takes 2 cycles
```

### 4 MHz 时钟

```
#include<delays.h>

void DelayFor18TCY(void)
{
    Nop(); Nop(); Nop(); Nop();     // 18 cycle delay
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```
void DelayPORXLCD(void)
{
    // 15 ms delay
    Delay1KTCYx(15);
}
```

```
void DelayXLCD(void)
{
    Delay1KTCYx(5);     // 5 ms delay
}
```

### 8 MHz 时钟

```
#include<delays.h>

void DelayFor18TCY(void)
{
    Nop(); Nop(); Nop(); Nop();     // 18 cycle delay
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```
void DelayPORXLCD(void)
{
    // 15 ms delay
    Delay1KTCYx(30);
}
```

```
void DelayXLCD(void)
{
    Delay1KTCYx(10);     // 5 ms delay
}
```

图 5.69: 4 MHz 和 8 MHz 时钟的 LCD 延迟函数。





以下函数执行需要六个周期：

```
void test(void)
{
    nop();    : 1 cycle
    movl();   : 1 cycle
    return;   : BRA X, 2 cycles
    }       : X: RETURN 0, 2 cycles
```

请注意，我们也可以分别使用 `__delay_ms(15)` 和 `__delay_ms(5)` 来实现 15 ms 和 5 ms 的延迟，而无需使用 `Delay1KTCYx()` 函数。

下面简要介绍常用的 C18 LCD 函数。

## BusyXLCD

此函数用于检查 LCD 控制器是否忙碌，如果控制器忙碌，则不应向 LCD 发送数据或命令。如果控制器忙碌，该函数返回 1，否则返回 0。程序可以通过使用以下语句强制等待，直到 LCD 控制器准备就绪：

```
while(BusyXLCD());
```

请注意，此函数要求 LCD 的 RW 引脚连接到微控制器（而非接地）。

## OpenXLCD

此函数用于配置微控制器 I/O 端口与 LCD 引脚之间的接口。该函数需要一个参数来指定接口模式（4 位或 8 位），以及 LCD 字符模式和使用的行数。应从以下两组中选择一个值并进行逻辑 AND 运算：

- FOUR_BIT
- EIGHT_BIT
- LINE_5X7
- LINE_5X10
- LINES_5X7

`LINES_5X7` 用于多行显示。例如，如果我们使用四线连接连接一个具有单行 5x7 字符的 LCD，则应按如下方式初始化该函数：

```
OpenXLCD(FOUR_BIT & LINE_5X7);
```

对于双行显示，初始化如下：

```
OpenXLCD(FOUR_BIT & LINES_5X7);
```

LCD 与微控制器 I/O 端口之间的实际物理连接在文件 `xlcd.h` 中定义，默认设置在 4 位模式下使用 PORTB 引脚，其中端口的低 4 位（RB0–RB3）连接到 LCD 的高数据线（D4–D7）（有关默认连接的更多信息，请参阅手册 MPLAB C18 C Compiler Libraries）。

LCD 与微控制器之间的默认连接如下所示。请注意，假设 E 和 RS 分别连接到 RB4 和 RB5。如果使用 EasyPIC V7 开发板，则正好相反。此外，在 EasyPIC V7 开发板上，RW 引脚连接到地。

| LCD 引脚 | 微控制器引脚 |
| :--- | :--- |
| E | RB4 |
| RS | RB5 |
| RW | RB6 |
| D4 | RB0 |
| D5 | RB1 |
| D6 | RB2 |
| D7 | RB3 |

可以通过编辑 `xlcd.h` 文件来修改 LCD 与微控制器之间的连接。之后，需要重新编译 `xlcd` 例程并将其添加到目标微控制器的微控制器库中。

## putcXLCD

此函数用向 LCD 写入一个字节。字节作为参数传递给该函数。在以下示例中，字符 "A" 显示在 LCD 上：

```
unsigned char x = 'A';
putcXLCD(x);
```

## putsXLCD

此函数将数据内存中的字符串写入 LCD。当检测到 NULL 字符时，写入停止。此函数的示例用法如下：

```
char txt[] = "My text";
putsXLCD(txt);
```

## putrsXLCD

此函数将程序内存中的字符串写入 LCD。当检测到 NULL 字符时，写入停止。此函数的示例用法如下：

```
putrsXLCD("My Computer");
```

## SetDDRamAddr

此函数设置显示数据地址。例如，使用此函数，我们可以向 LCD 的指定行和列写入数据。在调用此函数之前，应检查 LCD 的忙碌状态。

每个字符占用一个 DDRAM 地址。第一行地址从 00 到 0x27，第二行地址从 0x40 到 0x67。例如，要将光标移动到第二行开头，DDRAM 地址将为 0x40，所需命令为：

```
SetDDRamAddr(0x40);
```

## WriteCmdXLCD

此函数向 LCD 发送命令。可以在命令参数中指定以下命令：

- DOFF 关闭显示
- CURSOR_OFF 启用显示，隐藏光标
- BLINK_ON 启用光标闪烁
- BLINK_OFF 禁用光标闪烁
- SHIFT_CUR_LEFT 将光标左移
- SHIFT_CUR_RIGHT 将光标右移
- SHIFT_DISP_LEFT 将显示向左移动
- SHIFT_DISP_RIGHT 将显示向右移动

此外，可以在参数中指定表 5.13 中给出的 LCD 控制函数来控制 LCD。

重要的是，在向 LCD 控制器发送命令时，控制器不应忙碌（使用 `BusyXLCD` 函数检查）。下面给出了一些示例命令：

```
WriteCmdXLCD(BLINK_ON); // Blink ON
WriteCmdXLCD(1); // Clear LCD
```

## 表 5.13：LCD 函数

| 命令 | 操作 |
|---|---|
| 0x1 | 清除显示 |
| 0x2 | 光标归位 |
| 0x0C | 光标关闭 |
| 0x0E | 下划线光标开启 |
| 0x0F | 闪烁光标开启 |
| 0x10 | 将光标左移一位 |
| 0x14 | 将光标右移一位 |
| 0x80 | 将光标移动到第一行开头 |
| 0xC0 | 将光标移动到第二行开头 |
| 0x94 | 将光标移动到第三行开头 |
| 0xD4 | 将光标移动到第四行开头 |

![](img/1211a917271e756b4192a7e17be95088_154_0.png)

图 5.70：项目电路图。

图 5.70 显示了在使用 MPLAB XC8 编译器时本项目的电路图。请注意，这与图 5.66 类似，但 LCD 的 E 和 RS 引脚互换，并且 RW 引脚连接到微控制器的 RB6 引脚。

本项目的 MPLAB XC8 程序版本如图 5.71 所示（XC8-LCD1.C）。程序中使用了以下函数：

- Delay_Seconds：按指定秒数创建延迟
- DelayFor18TCY：18 周期延迟（xlcd 库所需）
- DelayPORXLCD：15 ms 延迟（xlcd 库所需）
- DelayXLCD：5 ms 延迟（xlcd 库所需）
- LCD_Clear：清除 LCD
- LCD_Move：将光标移动到指定行和列

该程序配置 LCD 和 A/D 转换器。然后，显示标题 "VOLTMETER"，程序进入无限循环。在该循环中，读取通道 0 的外部电压并将其转换为毫伏。然后使用 MPLAB XC8 函数 `itoa` 将电压转换为 ASCII 字符串，并从 LCD 的第 6 列开始显示。经过 1 秒延迟后，此过程重复。

## 带 LCD 显示的电压表

在本项目中，LCD 连接到 PORTB。另外，输入端口 AN0 用作模拟输入。要测量的电压施加到 AN0。微控制器读取模拟电压，将其转换为数字，然后在 LCD 上显示。

模拟输入范围为 0 至 5 V。本项目使用 PIC18F45K22 型微控制器，并使用 8 MHz 晶振运行。

模拟数据使用 Adc_Read 内置函数读取。

LCD 与微控制器的连接如下：

| 微控制器 | LCD |
| :--- | :--- |
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | E |
| RB5 | RS |
| RB6 | RW |

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-LCD1.C

```
#include <xc.h>
#include <stdlib.h>
#include <plib/adc.h>
#include <plib/delays.h>
#include <plib/timers.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HS
#define _XTAL_FREQ 8000000

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}
```

图 5.71：MPLAB XC8 程序清单。

```
//
// This function creates 18 cycles delay for the xlcd library
//
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```
//
// This function creates 15 ms delay for the xlcd library
//
void DelayPORXLCD( void )
{
    __delay_ms(15);
    return;
}
```

```
//
// This function creates 5 ms delay for the xlcd library
//
void DelayXLCD( void )
{
    __delay_ms(5);
    return;
}
```

```
//
// This function clears the screen
//
void LCD_clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}
```

```
//
// This function moves the cursor to position row,column
//
void LCD_Move(unsigned char row, unsigned char column)
{
    char ddaddr = 40*(row - 1) + column;
    while (BusyXLCD());
    SetDDRamAddr( ddaddr );
}
```

## 图 5.71 续





```c
void main()
{
    unsigned long Vin, mV;
    char op[10];

    ANSELB = 0;        // Configure PORTB as digital
    ANSELA = 1;        // Configure RA0 as analog
    TRISB = 0;         // Configure PORTB as outputs
    TRISA = 1;         // Configure RA0 as input

    // Configure the LCD to use 4-bits, in multiple display mode
    //
    Delay_Seconds(1);
    OpenXLCD(FOUR_BIT & LINES_5X7);

    // Configure the A/D converter
    //
    OpenADC(ADC_FOSC_2 & ADC_RIGHT_JUST & ADC_20_TAD,
            ADC_CH0 & ADC_INT_OFF,
            ADC_TRIG_CTMU & ADC_REF_VDD_VSS & ADC_REF_VDD_VSS);

    while(BusyXLCD());
    WriteCmdXLCD(DON);     // Wait if the LCD is busy
    while(BusyXLCD());     // Turn Display ON
    while(BusyXLCD());
    WriteCmdXLCD(0x06);    // Wait if the LCD is busy
    putsXLCD("VOLTMETER"); // Move cursor right
    Delay_Seconds(2);      // Display heading
    LCD_Command(2);        // 2 s delay
    LCD_Clear();           // Clear display

    for(;;)                // Endless loop
    {
        LCD_Clear();       // Clear LCD
        SelChanConvADC(ADC_CH0); // Select channel 0 and start conversion
        while(BusyADC());  // Wait for completion
        Vin = ReadADC();   // Read converted data
        mV = (Vin * 5000) >> 10; // Move result x 5000/1024
        LCD_Move(1,1);     // Move to row = 1, column = 1
        putsXLCD("mV = "); // Display "mV = "
        mV = (Vin * 5000) >> 10; // mv = Vin x 5000/1024
        itoa(op, mV, 10);  // Convert mV into ASCII string
        //
        // Display result on LCD
        //
        LCD_Move(1,6);     // Move to row = 1, column = 6
        putsXLCD(op);      // Display the measured voltage
        Delay_Seconds(1);  // Wait 1 s
    }
}
```

## 项目 5.13—生成声音

### 项目描述

本项目展示了如何使用简单的蜂鸣器生成不同频率的声音。本项目展示了如何使用蜂鸣器播放简单的旋律“生日快乐”。

图 5.72 显示了本项目的框图。

### 项目硬件

蜂鸣器是一种小型压电器件，受激时会发出声音输出。通常，蜂鸣器使用方波信号（也称为脉冲宽度调制（PWM）信号）来激励。信号的频率决定了生成声音的音调，信号的占空比可用于增加或降低音量。大多数蜂鸣器的工作频率范围为 2–4 kHz。生成声音所需的 PWM 信号可以使用 PIC 微控制器的 PWM 模块来产生。

在本项目中，一个蜂鸣器通过晶体管开关连接到 PIC18F45K22 类型微控制器的引脚 RC2，如图 5.73 所示。

如果您使用的是 EasyPIC V7 开发板，应选择以下跳线：

- J21: 选择 RC2

### 项目 PDL

演奏旋律时，每个音符以特定的时长和特定的频率演奏。此外，两个连续音符之间需要一定的间隔。从中央 C（即 C4）开始的音乐音符频率如下所示。音符的泛音是通过将频率加倍获得的。例如，C5 的频率为 2 × 262 = 524 Hz。

| 音符 | C4 | C4# | D4 | D4# | E4 | F4 | F4# | G4 | G4# | A4 | A4# | B4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Hz | 261.63 | 277.18 | 293.66 | 311.13 | 329.63 | 349.23 | 370 | 392 | 415.3 | 440 | 466.16 | 493.88 |

![](img/1211a917271e756b4192a7e17be95088_158_0.png)

图 5.72：项目框图。

![](img/1211a917271e756b4192a7e17be95088_159_0.png)

图 5.73：项目电路图。

要演奏一首歌曲的曲调，我们需要知道其音乐音符。每个音符以特定的时长演奏，两个连续音符之间有一定的时间间隔。

接下来我们想知道如何生成具有所需频率和时长的声音。幸运的是，mikroC Pro for PIC 编译器提供了一个声音库，包含以下两个函数：

- **Sound_Init**：此函数用于指定声音设备连接到哪个端口和哪个引脚
- **Sound_Play**：此函数从初始化函数指定的端口引脚生成具有指定频率（赫兹）和时长（毫秒）的方波信号。上表中给出的频率已近似为其最接近的整数，因为该函数仅接受整数频率。

在本项目中，我们将生成经典的“生日快乐”旋律，因此我们需要知道音符及其时长。这些在下表中给出，其中时长以毫秒为单位，应乘以 400 以获得正确值。

| 音符 | C4 | C4 | D4 | C4 | F4 | E4 | C4 | D4 | C4 | G4 | F4 | C4 | C4 | C5 | A5 | F4 | E4 | D4 | A4# | A4# | A4 | F4 | G4 | F4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 时长 | 1 | 1 | 2 | 2 | 2 | 3 | 1 | 1 | 2 | 2 | 2 | 3 | 1 | 1 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 4 |

本项目的 PDL 如图 5.74 所示。基本上，使用两个表来存储音符及其对应的时长。然后，在循环中调用 Sound_Play 函数来播放所有音符。旋律在 3 秒延迟后重复。

```
BEGIN
Create Notes and Durations tables
Initialize the Sound library
DO FOREVER
DO for all notes
play the note with specified duration
Delay 100 ms
ENDDO
ENDDO
Wait 3 s
END
```

图 5.74：本项目的 PDL。

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单（MIKROC-SOUND1.C）如图 5.75 所示。表 Notes 和 Durations 分别存储每个音符的频率（赫兹）和时长（1/400 毫秒）。初始化声音库后，建立一个无限循环，在该循环中，每个音符以指定的时长播放。每个音符之间使用 100 毫秒的间隔。可以更改时长和间隔以增加或降低旋律的速度。

### MPLAB XC8

MPLAB XC8 编译器没有内置声音库。但是，我们可以编写自己的函数来生成声音。我们可以生成用于驱动蜂鸣器的精确方波的方法基本有两种：使用处理器内置的 PWM 模块，或编写定时器中断服务例程。PWM 模块的问题是无法使用 PWM 模块生成音频频率信号。在本节中，我们将了解如何开发定时器中断服务例程来生成音频频段的方波。

我们希望生成的音乐音符频率在几百到几千赫兹的范围内。我们将使用 Timer0 的 16 位中断模式，这样每次产生中断时，我们都会切换连接到蜂鸣器的输出端口引脚。因此，我们将有效地生成方波。

当 TIMER0 以 16 位模式运行时，要在时间 T 后产生中断，应加载到寄存器 TMR0H 和 TMR0L 的值由以下公式给出

```
TMR0H:TMR0L = 65,536 – T/4 x Tosc x Prescaler value
```

我们的时钟频率为 8 MHz，其周期为 Tosc = 0.125 μs。如果将预分频器设置为 2，则上述方程变为

```
TMR0H:TMR0L = 65,536 – T
```

```
/*************************************************
PLAYING MELODY
*************************************************/
```

在本项目中，一个蜂鸣器连接到使用 8 MHz 晶体的 PIC18F45K22 微控制器的端口引脚 RC2。

该程序播放经典的“生日快乐”旋律。

```
Author: Dogan Ibrahim
Date: August 2013
File: MIKROC-SOUND1.C
###############################################################/
#define Max_Notes 25

void main()
{
    unsigned char i;

    unsigned int Notes[Max_Notes] =
    {
        262, 262, 294, 262, 349, 330, 262, 262, 294, 262, 392,
        349, 262, 262, 524, 440, 349, 330, 294, 466, 466, 440,
        349, 392, 349
    };

    unsigned char Durations[Max_Notes] =
    {
        1, 1, 2, 2, 3, 1, 1, 2, 2, 2, 3, 1, 1, 2, 2, 2, 2,
        1, 1, 2, 2, 2, 3
    };

    ANSELC = 0;        // Configure PORTC as digital
    Sound_Init(&PORTC, 2);   // Initialize the Sound library

    for(;;)            // Endless loop
    {
        for(i = 0; i < Max_Notes; i++)    // Do for all notes
        {
            Sound_Play(Notes[i], 400*Durations[i]);   // Play the notes
            Delay_ms(100);            // Note gap
        }
        Delay_Ms(3000);        // Repeat after 3 s
    }
}
```

### 图 5.75：mikroC Pro for PIC 程序清单。

产生中断的时间 T 取决于我们希望生成的波形的频率 f。当发生中断时，如果输出信号处于逻辑 1，则将其清除为 0；如果处于逻辑 0，则将其置为 1。假设我们希望生成占空比相等的方波，则时间 T（微秒）由以下公式给出

T = 500,000/f



我们可以因此计算要加载到定时器寄存器中的值，如下所示：

```
TMR0H:TMR0L = 65,536 - 500,000/f
```

例如，假设我们希望生成频率为 f = 100 Hz 的方波信号，则要加载到 Timer0 寄存器中的值将是

```
TMR0H:TMR0L = 65,536 - 500,000/100 = 60,536
```

这里 60,536 相当于十六进制的 0xEC78。因此，TMR0H = 0xEC 且 TMR0L = 0x78。

用于生成方波并播放旋律的 MPLAB XC8 程序如图 5.76 所示（名为 XC8-SOUND1.C）。程序中使用了以下函数：

**中断 isr:** 这是中断服务例程。在这里，定时器寄存器被重新加载，蜂鸣器输出被切换，定时器中断标志被清除，以便微控制器可以接受新的定时器中断。

- **Delay_Ms**: 此函数生成由参数指定的毫秒延迟。
- **Sound_Play**: 此函数类似于 mikroC Pro for PIC 的 Sound_Play 函数。它生成具有指定频率和持续时间的方波信号。要加载到定时器寄存器中的值按上述方式计算。加载定时器寄存器后，启用定时器计数器，程序等待直到出现指定的持续时间。此后，禁用定时器计数器以停止进一步产生中断，从而有效停止蜂鸣器。
- **Delay_Seconds**: 此函数生成由参数指定的秒延迟。

假设蜂鸣器连接到微控制器的 RC2 引脚。在程序开始时，PORTC 被配置为数字输出。然后，TIMER0 被初始化为以 16 位模式运行，使用内部时钟，预分频值为 2。通过在寄存器 INTCON 中设置适当位来启用全局中断和 TIMER0 中断。程序的其余部分与 mikroC Pro for PIC 中的相同，通过生成所需音符来播放所需旋律。

## 项目 5.14—生成自定义 LCD 字体

### 项目描述

在某些应用中，我们可能希望在 LCD 上创建自定义字体，例如特殊字符、符号或徽标。本项目将展示如何在 LCD 上创建一个指向右侧的箭头符号，然后在 LCD 的第一行显示“右箭头 <侧箭头符号>”。

/* *******************************************************
PLAYING MELODY
******************************************************* */

在本项目中，一个蜂鸣器连接到 PIC18F45K22 微控制器的端口引脚 RC2，使用 8 MHz 晶体振荡器。

程序播放经典的“生日快乐”旋律。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-SOUND1.C

```
/* ******************************************************* */

#include <xc.h>

#pragma config MCLE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000
#define BUZZER LATCbits.LATC2
#define Max_Notes 25

unsigned char TIMER_H, TIMER_L;

unsigned int Notes[Max_Notes] =
{
    262, 262, 296, 349, 330, 262, 262, 296, 392,
    349, 262, 262, 524, 440, 349, 330, 296, 466, 466, 440,
    349, 392, 349
};

unsigned char Durations[Max_Notes] =
{
    1, 1, 2, 2, 3, 1, 1, 2, 2, 3, 1, 1, 2, 2, 2, 2,
    1, 1, 2, 2, 3
};

// Timer interrupt service routine
void interrupt isr(void)
{
    TMR0H = TIMER_H;
    TMR0L = TIMER_L;
    BUZZER = ~BUZZER;
    INTCONbits.TMR0IF = 0;
}

// This function generates millisecond delays
void Delay_Ms(unsigned int s)
{
    unsigned int i;
    for(i = 0; i < s; i++) _delay_ms(1);
}

//
// This function plays a note with the specified frequency and duration
//
void Sound_Play(unsigned int freq, unsigned int duration)
{
    float period;
    period = 5000000/freq;
    period = 65536 - period;
    TIMER_H = (char)(period/256);
    TIMER_L = (char)(period - 256*TIMER_H);
    TMR0H = TIMER_H;
    TMR0L = TIMER_L;
    T0CONbits.TMR0ON = 1;
    Delay_Ms(duration);
    T0CONbits.TMR0ON = 0;
}

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(i = 0; i < s; i++)
    {
        for(j = 0; j < 100; j++) _delay_ms(10);
    }
}

void main()
{
    unsigned char i;

    ANSELC = 0;       // Configure PORTC as digital
    TRISC = 0;        // Configure PORTC as output
    BUZZER = 0;       // Buzzer = 0 to start with

    // Configure TIMER0 for 16 bit, prescaler = 2
    //
    T0CONbits.TMR0ON = 0;   // Timer OFF
    T0CONbits.T08BIT = 0;   // Timer in 16 bit mode
    T0CONbits.T0CS = 0;       // Use internal clock
    T0CONbits.T0SE = 0;       // Low-to-high transition
    T0CONbits.PSA = 0;        // Use the prescaler
    T0CONbits.T0PS = 0;       // Prescaler = 2
    INTCON = 0xA0;            // Enable global and TMR0 interrupts
    for(;;)                   // Endless loop
    {
      for(i = 0; i < Max_Notes; i++)
      {
        Sound_Play(Notes[i], 400 * Durations[i]); // Play the notes
        Delay_Ms(100);        // Gap between notes
      }
      Delay_Seconds(3);       // Repeat after 3 s
    }
}
```

图 5.76：MPLAB XC8 程序清单。

图 5.76（续）

mikroC Pro for PIC 编译器提供了一个工具，使自定义字体的创建变得非常容易。创建任何形状字体的步骤如下：

- 启动 mikroC Pro for PIC 编译器。
- 选择 Tools → LCD Custom Character。您将看到图 5.77 所示的 LCD 字体编辑器窗体。
- 选择 5 × 7（默认值）。
- 单击“Clear all”以清除字体编辑器。
- 现在，通过单击编辑器窗口中的方块来绘制字体的形状。在本项目中，我们将创建一个“右箭头”符号，如图 5.78 所示。
- 当您对字体满意时，单击“mikroC Pro for PIC”选项卡，以便生成的代码适用于 mikroC Pro for PIC 编译器。
- 单击“Generate Code”按钮。您将得到如图 5.79 所示的代码。
- 单击“Copy Code To Clipboard”以保存代码。
- 我们将在本项目后面部分了解如何使用生成的代码显示此字体。

### 电路图

本项目的电路图如图 5.80 所示。

### 项目 PDL

本项目的 PDL 非常简单，如图 5.81 所示。

![](img/1211a917271e756b4192a7e17be95088_166_0.png)

图 5.77：LCD 字体编辑器。

![](img/1211a917271e756b4192a7e17be95088_166_1.png)

图 5.78：创建“侧箭头”字体。

### 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序名为 MIKROC-LCD2.C，本项目的程序清单如图 5.82 所示。在项目开始时，使用 sbit 语句定义微控制器与 LCD 之间的连接。PORTB 是

```
mikroC PRO mikroPascal PRO mikroBasic PRO
const char character[] = {0,4,2,31,2,4,0,0};
void CustomChar(char *pos_row, char *pos_char) {
char i;
Lcd_Cmd(64);
for (i = 0; i<7; i++) Lcd_Chr_CP(character[i]);
Lcd_Cmd(_LCD_RETURN_HOME);
Lcd_Out(pos_row, pos_char, 0);
}
```

图 5.79：为字体生成代码。

![](img/1211a917271e756b4192a7e17be95088_167_0.png)

图 5.80：本项目的电路图。

BEGIN
定义微控制器 - LCD 连接
定义所需字体的位图
将 PORTB 配置为数字输出
初始化 LCD
在 LCD 上显示文本
调用 CustomChar 以显示创建的字体
END

BEGIN/CustomChar
将所需字体显示为字符 0
END/CustomChar

图 5.81：本项目的 PDL。

## 在 LCD 上创建自定义字体

本项目在 LCD 上显示自定义字体。如下所示，显示带有文本的“右箭头”：

右箭头 <-上箭头符号>

该字体已使用 mikroC 字体编辑器创建。

在本项目中，基于 HD44780 控制器的 LCD 连接到 PIC18F45K22 微控制器，使用 8 MHz 晶体振荡器。

LCD 按以下方式连接到微控制器的 PORTB：

| LCD 引脚 | 微控制器引脚 |
|---|---|
| D4 | RB0 |
| D5 | RB1 |
| D6 | RB2 |
| D7 | RB3 |
| R/W | RB4 |
| E | RB5 |

LCD 的 R/W 引脚未使用，并连接到 GND。LCD 的亮度通过将 10 k 电位计的滑动端连接到 LCD 的 Vo 引脚来控制。电位计的其他引脚连接到电源和地。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-LCD2.C

```
//Start of LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End of LCD module connections
```

图 5.82：本项目的程序清单。




```
// const char character[] = {0,4,31,2,4,0,0};
void CustomChar(char pos_row, char pos_char) {
    char i;
    Lcd_Cmd(64);
    for (i = 0; i <= 7; i++) Lcd_Chr_CP(character[i]);
    Lcd_Cmd(_LCD_RETURN_HOME);
    Lcd_Chr(pos_row, pos_char, 0);
}
//
// Start of Main program
//
void main()
{
    ANSELB = 0; // Configure PORTB as digital
    TRISB = 0; // Configure PORTB pins as output

    Lcd_Init(); // Initialize LCD
    Lcd_Cmd(_LCD_CLEAR); // Clear display
    Lcd_Cmd(_LCD_CURSOR_OFF); // Cursor off

    Lcd_Out(1, 1, "Right arrow"); // Display text "Right arrow"
    CustomChar(1, 13); // Display the "right arrow" symbol
    while(1); // End of program, wait here forever
}
```

### 图 5.82（续）

![](img/1211a917271e756b4192a7e17be95088_169_0.png)

### 图 5.83：LCD 显示屏。

配置为数字输出端口。LCD 被初始化、清屏，并关闭光标。然后，调用 Lcd_Out 函数显示文本“Right arrow”，起始位置为 LCD 的第 1 行第 1 列。函数 CustomChar 由编译器生成，该函数在指定的行和列位置显示创建的字体。

图 5.83 显示了 LCD 显示屏的图片。

## 项目 5.15——数字温度计

### 项目描述

本项目介绍了一款数字温度计的设计。使用模拟温度传感器来感知温度，并将温度显示在 LCD 上。数字温度计的框图如图 5.84 所示。

本项目使用 LM35DZ 类型模拟温度传感器。这是一个三引脚小型传感器，提供与所测温度成正比的模拟输出电压。输出电压公式为

V₀ = 10 mV/°C

例如，在 20 °C 时，输出电压为 200 mV；在 25 °C 时为 250 mV，以此类推。

### 电路图

本项目的电路图如图 5.85 所示。温度传感器连接到微控制器的模拟输入 AN0 (RA0)。LCD 连接到 PORTB，与之前的 LCD 项目相同。

### 项目 PDL

本项目的 PDL 非常简单，如图 5.86 所示。

![](img/1211a917271e756b4192a7e17be95088_170_0.png)

### 图 5.84：数字温度计框图。

![](img/1211a917271e756b4192a7e17be95088_171_0.png)

### 图 5.85：本项目电路图。

### 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序名为 MIKROC-THERMO.C，该项目的程序清单如图 5.87 所示。在项目开始时，使用 sbit 语句定义微控制器与 LCD 之间的连接。

```
BEGIN
    Define LCD connections
    Configure PORTA and PORTB as digital
    Configure RA0 (AN0) as input
    Initialize LCD
DO FOREVER
    Read temperature from channel 0
    Convert reading into millivolts
    Divide by 10 to find the temperature in Degrees C
    Convert temperature into string
    Display
    Display reading "Temperature"
    Display the temperature
    Wait 1 s
ENDDO
END
```

### 图 5.86：本项目的 PDL。

```
/********************************************************************
 Digital Thermometer
 ====================================================================

This project is a digital thermometer with LCD display. An LM35DZ type analog temperature sensor is used to sense the temperature. The sensor is connected to analog input AN0 (RA0) of a PIC18F45K22 microcontroller operating with an 8 MHz crystal. The program reads the temperature every second and displays it on the LCD.

+   Programmer: Dogan Ibrahim
+   Date: September 2013
+   File: MIKROC-THERMO.C
```

```
/* LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
/* End LCD module connections */

void main()
{
 unsigned char Txt[14];
 unsigned int temp;
 float mv;
 float tempC;

 ANSELA = 0; // Configure PORTA as digital
 ANSELB = 0; // Configure PORTB as digital
 TRISA.RA0 = 1; // RA0 is input
 Lcd_Init(); // Initialize LCD

 Lcd_Cmd(_LCD_CURSOR_OFF); // Disable cursor

 for(;;)
 {
 temp = ADC_Read(0); // Read from channel 0
 mv = temp * 5000.0/1024.0; // Convert to mV
 mv = mv/10.0; // mV is now the Degrees C
 Floattostr(mv, txt); // Convert to string
 Lcd_Cmd(_LCD_CLEAR); // Clear LCD
 Lcd_out(1,1,"Temperature"); // Display heading
 Lcd_out(2,1,Txt); // Display temperature
 Delay_ms(1000); // Wait 1 s and repeat
 }
}
```

### 图 5.87：mikroC Pro for PIC 程序清单。

PORTA 被配置为数字输入。LCD 被初始化、清屏，并关闭光标。程序的其余部分在无限循环中执行。在此，从模拟通道 0 (AN0 或 RA0) 读取温度，通过乘以 5000 并除以 A/D 转换器分辨率（10 位）将其转换为毫伏，然后除以 10 以求得温度。随后将温度转换为字符串并在 LCD 上显示。本程序使用浮点运算来查找并显示温度，以提高精度。

# 中级 PIC18 项目

## 章节大纲

- 项目 6.1——使用外部中断的四位多路复用七段发光二极管事件计数器 175
- 项目描述 175
- 项目硬件 177
- 项目 PDL 179
- 项目程序 179
- mikroC Pro for PIC 179
- 修改后的程序 186
- MPLAB XC8 186

- 项目 6.2——带键盘和液晶显示器的计算器 190
- 项目描述 190
- 项目硬件 191
- 项目 PDL 192
- 项目程序 192
- 使用内置键盘功能的程序 198
- MPLAB XC8 201

- 项目 6.3——大小游戏 206
- 项目描述 206
- 生成随机数 207
- 框图 207
- 电路图 208
- 项目 PDL 209
- 项目程序 209
- mikroC Pro for PIC 209

- 项目 6.4——生成波形 214
- 项目描述 214
- DAC 转换器 215
- SPI 总线 216
- 生成锯齿波 217
- 项目 PDL 219
- 项目程序 219
- mikroC Pro for PIC 219
- 修改后的锯齿波程序 222
- MPLAB XC8 226
- 生成三角波 229
- 生成任意波形 229

- 生成正弦波 234
- mikroC Pro for PIC 236
- 生成方波 239

- 项目 6.5——超声波人体身高测量 248
- 项目描述 248
- 项目硬件 249
- 项目 PDL 251
- 项目程序 252
- mikroC Pro for PIC 252
- MPLAB XC8 258

- 项目 6.6——微型电子琴 258
- 项目描述 258
- 项目硬件 260
- 项目 PDL 260
- 项目程序 260
- mikroC Pro for PIC 260

- 项目 6.7——带 LCD 显示器的频率计 262
- 项目描述 262
- 方法 I 262
- 方法 II 262
- 项目 PDL 264
- 项目程序 264
- mikroC Pro for PIC 264

- 项目 6.8——反应计时器 268
- 项目描述 268
- 项目硬件 269
- 项目 PDL 269
- 项目程序 270
- mikroC Pro for PIC 270

- 项目 6.9——温度和相对湿度测量 277
- 项目描述 277
- 复位 277
- 传输起始序列 278
- 转换命令 279
- 应答 279
- 状态寄存器 279
- 信号输出转换 280
- 框图 281
- 电路图 281
- 项目 PDL 282
- 项目程序 282
- mikroC Pro for PIC 282

- 项目 6.10——带 RS232 串行输出的温度计 290
- 项目描述 290
- 项目硬件 293
- 项目 PDL 294
- 项目程序 294
- mikroC Pro for PIC 294
- 程序测试 297
- 使用 USB-RS232 转换器线缆 297
- 使用 USB UART 端口 299
- MPLAB XC8 299

- 项目 6.11——微控制器与基于 PC 的计算器 304
- 项目描述 304
- 项目硬件 304
- 项目 PDL 304
- 项目程序 306
- 程序测试 306

- 项目 6.12——带 LCD 输出的 GPS 306
- 项目描述 306
- 项目硬件 310
- 项目 PDL 312
- 项目程序 313
- mikroC Pro for PIC 313

- 项目 6.13——开关温度控制 317
- 项目描述 317
- 项目硬件 318
- 项目 PDL 319
- 项目程序 319
- mikroC Pro for PIC 319

在本章中，我们将使用各种外围设备开发更复杂的项目。与前一章一样，每个项目的项目描述、硬件设计、PDL、完整程序清单和程序描述将详细介绍。

## 项目 6.1——使用外部中断的四位多路复用七段发光二极管事件计数器

### 项目描述

本项目与项目 5.10 类似，但此处使用微控制器的定时器中断来刷新显示器。在项目 5.10 中，微控制器一直忙于更新显示器，因此无法执行任何其他任务。例如，如果我们希望在每次计数之间设置 1 秒延迟的计数器，则无法使用项目 5.10 中给出的程序，因为在程序等待 1 秒期间无法更新显示器。

本项目将设计一个基于外部中断的事件计数器，每次检测到外部事件时计数加一并在七段显示器上显示。在本项目中，外部中断输入 INT0 (RB0) 用作事件输入。一个事件被认为是

当 INT0 输入从逻辑 0 变为逻辑 1 时发生。事件计数将在中断服务例程（ISR）内递增。显示将在定时器 ISR 内刷新，以便处理器在刷新显示的同时可以执行其他任务。

在本项目中，Timer0 采用 8 位模式（因为所需延迟仅为几毫秒）来刷新显示。定时器中断的时间由以下公式给出：

```
Time = (4 × clock period) × Prescaler × (256 – TMR0L)
```

其中 Prescaler 是选定的分频器值，TMR0L 是加载到定时器寄存器 TMR0L 中的值，用于每隔 Time 周期产生定时器中断。在我们的应用中，时钟频率为 8 MHz，即时钟周期 = 0.125 µs，Time = 5 ms。选择分频器值为 64，加载到 TMR0L 中的数值可按以下公式计算：

```
TMR0L = 256 - Time / (4 * clockperiod * prescaler)
```

或

```
TMR0L = 256 - 5000 / (4 * 0.125 * 64) = 100
```

因此，TMR0L 应加载值 100。随后可按以下方式确定要加载到 TMR0 控制寄存器 T0CON 中的值：

![](img/1211a917271e756b4192a7e17be95088_177_0.png)

因此，T0CON 寄存器应加载十六进制值 0xC5。接下来要配置的寄存器是中断控制寄存器 INTCON，我们将禁用基于优先级的中断，并启用全局中断以及 TMR0 和 INT0 中断：

![](img/1211a917271e756b4192a7e17be95088_178_0.png)

将不关心的位（X）视为 0，因此要加载到寄存器 INTCON 中的十六进制值为 0xB0。

此外，我们必须设置寄存器 INTCON2 的第 6 位，以便在 INT0 引脚从低电平变为高电平时识别外部中断。查看数据手册，我们发现该位在上电（或复位）后默认自动置位。

在本项目中，中断源可以来自定时器，也可以来自外部事件。在 ISR 内，我们应检查每个源的中断标志以确定中断的实际原因。

当发生定时器中断时，TMR0L 寄存器应在定时器 ISR 内重新加载。两个中断源的中断标志必须在各自的 ISR 例程内清除，以便可以接受来自这些源的进一步中断。

图 6.1 显示了本项目的框图。

## 项目硬件

本项目的电路图如图 6.2 所示。电路基本与图 5.56 相同，但此处额外使用了外部中断输入用于事件触发。

如果您使用的是 EasyPIC V7 开发板，请确保板上以下跳线设置正确：

- SW4: DIS0, DIS1, DIS2, DIS3 设置为 ON
- J17: 设置为 GND

![](img/1211a917271e756b4192a7e17be95088_179_0.png)

### 图 6.1: 本项目框图。

![](img/1211a917271e756b4192a7e17be95088_179_1.png)

### 图 6.2: 本项目电路图。

### 主程序：

```
BEGIN
Configure PORTD as digital and output
Configure PORTA as digital and output
Configure PORTB as digital and RB0 input
Clear all digits
Configure TIMER0
Configure and enable external interrupts
WAIT FOREVER
END
```

### 中断服务例程：

```
BEGIN
IF the interrupt source = Timer0
    Reload timer register
    Clear timer interrupt flag
    CALL Display to display digit data
    Enable appropriate display digit
ELSE IF the interrupt source = INT0
    Increment event count
    Clear INT0 interrupt flag
ENDIF
END
```

### 开始/显示

```
    Extract the bit pattern to send to the port to display a number
    Return the bit number to the calling program
END/DISPLAY
```

图 6.3: 本项目的 PDL。

## 项目 PDL

本项目的 PDL 如图 6.3 所示。程序分为两个部分：主程序和 ISR。在主程序内，TMR0L 被配置为每隔 5 ms 产生中断。此外，输入 INT0 (RB0) 被配置为接受外部中断。每当发生中断时，将检测中断源。如果源是定时器中断，则刷新显示。如果中断源是 INT0，则假设发生了外部事件，计数器加 1。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序名为 MIKROC-EVENT1.C，如图 6.4 所示。在主程序开始时，PORTD 和 PORTA 被配置为

## 四位七段显示器事件计数器

在本项目中，四个共阴极七段 LED 显示器连接到 PIC18F45K22 微控制器的 PORTD，微控制器由 8 MHz 晶振工作。PORTA 的四个引脚用于启用/禁用 LED。此外，外部中断输入 INT0 (RB0) 用于接收外部事件。如果引脚 INT0 从逻辑 0 变为逻辑 1，则假设发生了一个事件。

该程序使用两个 ISR 例程：定时器例程用于每隔 5 ms 刷新显示器。外部中断 ISR 用于递增事件计数。事件计数会在七段显示器上连续显示。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-EVENT1.C

```
#define DIGIT1 PORTA.RA0
#define DIGIT2 PORTA.RA1
#define DIGIT3 PORTA.RA2
#define DIGIT4 PORTA.RA3

unsigned int Cnt = 0;
unsigned char flag = 0;
unsigned int D1,D2,D3,D4,D5,D6;

//
// This function finds the bit pattern to be sent to the port to display a number
// on the 7-Segment LED. The number is passed in the argument list of the function.
//
unsigned char display(unsigned char no)
{
    unsigned char Pattern;
    unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,0x7D,0x07,0x7F,0x6F};

    Pattern = SEGMENT[no];    // Pattern to return
    return(Pattern);
}

//
// Interrupt Service Routine
//
void interrupt( void)
{
    if(INTCON.TMR0IF == 1)    // If Timer interrupt occurred
    {
        TMR0L = 100;          // Reload timer register
        INTCON.TMR0IF = 0;    // Clear timer interrupt flag
        switch(flag)
```

图 6.4: mikroC Pro for PIC 程序清单。

```
{
    case 0:
    {
        DIGIT1 = 0;    // Disable digit 1
        D1 = Cnt/1000; // 1000s digit
        PORTD = Display(D1); // Send to PORTD
        DIGIT4 = 1;    // Enable digit 4
        flag = 1;
        break;
    }
    case 1:
    {
        DIGIT4 = 0;    // Disable digit 4
        D2 = Cnt % 1000;
        D3 = D2/100;   // 100s digit
        PORTD = Display(D3); // Send to PORTD
        DIGIT3 = 1;    // Enable digit 3
        flag = 2;
        break;
    }
    case 2:
    {
        DIGIT3 = 0;    // Disable digit 3
        D4 = D2 % 100;
        D5 = D4/10;    // 10s digit
        PORTD = Display(D5); // Send to PORTD
        DIGIT2 = 1;    // Enable digit 2
        flag = 3;
        break;
    }
    case 3:
    {
        DIGIT2 = 0;    // Disable digit 2
        D6 = D4 % 10;
        PORTD = Display(D6); // Send to PORTD
        DIGIT1 = 1;    // Enable digit 1
        flag = 0;
        break;
    }
    }
    if(INTCON.INT0IF == 1) // If external interrupt occurred
    {
        Cnt++;    // Increment event count
        INTCON.INT0IF = 0; // Clear ext interrupt flag
    }
}
// Start of MAIN Program
//
// void main()
{
```

图 6.4 续

```
ANSELA = 0;       // Configure PORTA as digital
ANSELD = 0;       // Configure PORTD as digital
ANSELB = 0;       // Configure PORTB as digital
TRISA = 0;        // Configure PORTA as outputs
TRISD = 0;        // Configure PORTD as outputs
TRISB = 1;        // RB0 is event input

DIGIT1 = 0;       // Disable digit 1
DIGIT2 = 0;       // Disable digit 2
DIGIT3 = 0;       // Disable digit 3
DIGIT4 = 0;       // Disable digit 4

// Configure TIMER0 interrupts
//
T0CON = 0xC5;     // TIMER0 in 8-bit mode
TMR0L = 100;      // Load Timer register

//
// Configure External interrupts and enable interrupts
//
INTCON = 0xB0;

for(;;)
{
    ;             // Wait and process interrupts
}
```

### 图 6.4 续

数字输出。引脚 INT0 (RB0) 被配置为数字输入，因为这是事件输入。

然后，清除所有显示位，并将寄存器 T0CON 加载为 0xC5 以启用 TMR0 并将分频器设置为 64。TMR0L 寄存器加载为 100，以便每隔 5 ms 产生一个中断。随后将 INTCON 设置为 0xB0，以启用全局中断、定时器中断以及来自输入 INT0 的外部中断。主程序的其余部分等待中断发生，不执行任何有用操作。

在 ISR 内，程序检查以确定中断源。如果定时器导致了中断，则重新加载定时器寄存器，并清除定时器中断标志，以便处理器可以接受来自定时器的进一步中断。随后在定时器 ISR 内刷新显示位。在此，任何时候只启用一个位。




## 4位七段显示器事件计数器

在本项目中，四个共阴极七段LED显示器连接到PIC18F45K22微控制器的PORTD，微控制器由8 MHz晶振驱动。四个PORTA引脚用于启用/禁用LED。此外，外部中断输入INT0 (RB0)用于接收外部事件。如果引脚INT0从逻辑0变为逻辑1，则假设发生一个事件。

程序使用两个ISR例程：定时器例程用于每5 ms刷新一次显示器。外部中断ISR用于递增事件计数。事件计数在七段显示器上连续显示。

在本版本的程序中，前导零被消隐。

作者：Dogan Ibrahim
日期：2013年8月
文件：MIKROC-EVENT2.C

```c
#define DIGIT1 PORTA.RA0
#define DIGIT2 PORTA.RA1
#define DIGIT3 PORTA.RA2
#define DIGIT4 PORTA.RA3

unsigned int Cnt = 0;
unsigned char flag = 0;
unsigned int D1,D2,D3,D4,D5,D6;

// This function finds the bit pattern to be sent to the port to display a number
// on the 7-segment LED. The number is passed in the argument list of the function.
// ==============================================================================
unsigned char Display(unsigned char no)
{
    unsigned char Pattern;

    unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,0x7D,0x07,0x7F,0x6F};

    Pattern = SEGMENT[no];    // Pattern to return
    return (Pattern);
}

// Interrupt Service Routine
void interrupt (void)
{
    if(INTCON.TMR0IF == 1)    // If Timer interrupt occured
    {
        TMR0L = 100;            // Reload timer register
        INTCON.TMR0IF = 0;      // Clear timer interrupt flag
        switch(flag)
        {
            case 0:
            {
                DIGIT1 = 0;
                D1 = Cnt/1000;        // Disable digit 1
                                        // 1000s digit
                if(D1 == 0)           // Check if blanking required
                {
                    PORTD = Display(D1);    // Send to PORTD
                    DIGIT4 = 1;             // Enable digit 4
                }
                flag = 1;
                break;
            }
            case 1:
            {
                DIGIT4 = 0;           // Disable digit 4
                D2 = Cnt % 1000;
                D3 = D2/100;          // 100s digit
                if(D3 == 0 || D1 == 0)  // Check if blanking required
                {
                    PORTD = Display(D3);    // Send to PORTD
                    DIGIT3 = 1;             // Enable digit 3
                }
                flag = 2;
                break;
            }
            case 2:
            {
                DIGIT3 = 0;           // Disable digit 3
                D4 = D2 % 100;
                D5 = D4/10;           // 10s digit
                if(D5 == 0 || D3 == 0 || D1 == 0)  // Check if blanking is required
                {
                    PORTD = Display(D5);    // Send to PORTD
                    DIGIT2 = 1;             // Enable digit 2
                }
                flag = 3;
                break;
            }
            case 3:
            {
                DIGIT2 = 0;           // Disable digit 2
                D6 = D4 % 10;
                PORTD = Display(D6);    // Send to PORTD
                DIGIT1 = 1;             // Enable digit 1
                flag = 0;
                break;
            }
        }
    }
    if(INTCON.INT0IF == 1)       // If external interrupt occurred
    {
        Cnt++;                  // Increment event count
        INTCON.INT0IF = 0;      // Clear ext interrupt flag
    }
}

// Start of MAIN Program
//
void main()
{
    ANSELA = 0;    // Configure PORTA as digital
    ANSELD = 0;    // Configure PORTD as digital
    ANSELB = 0;    // Configure PORTB as digital
    TRISA = 0;     // Configure PORTA as outputs
    TRISD = 0;     // Configure PORTD as outputs
    TRISB = 1;     // RB0 is event input

    DIGIT1 = 0;    // Disable digit 1
    DIGIT2 = 0;    // Disable digit 2
    DIGIT3 = 0;    // Disable digit 3
    DIGIT4 = 0;    // Disable digit 4

    // Configure TIMER0 interrupts
    //
    T0CON = 0xC5;    // TIMER0 8-bit mode
    TMR0L = 100;     // Load Timer register

    // Configure External interrupts and enable interrupts
    //
    INTCON = 0x80;

    for(;;)    // Endless loop
    {        // Wait and process interrupts
    }
}
```

图6.5：用于PIC的mikroC Pro修改程序。

图6.5（续）

![](img/1211a917271e756b4192a7e17be95088_187_0.png)

图6.6：示例显示。（本图的彩色版本，读者请参阅本书的在线版本。）

对于每个连续的中断，数据被发送到相应的数位，并启用该数位。使用switch语句和标志变量来确定应刷新哪个数位。

另一方面，如果中断源是外部事件，则事件计数(Cnt)加1，并清除INT0中断标志，以便处理器可以从此源接受进一步的中断。

与之前一样，Display函数确定要发送到端口以显示给定数字的位模式。

### 修改后的程序

在图6.4中，显示器显示前导零，例如，数字14显示为0014。该程序可以轻松修改以消隐前导零。修改后的程序（称为MIKROC-EVENT2.C）如图6.5所示。

图6.6显示了一个示例显示。

### MPLAB XC8

该程序的MPLAB XC8版本如图6.7所示（XC8-EVENT1.C）。程序的操作与图6.5相同。

## 4位七段显示器事件计数器

在本项目中，四个共阴极七段LED显示器连接到PIC18F45K22微控制器的PORTD，微控制器由8 MHz晶振驱动。四个PORTA引脚用于启用/禁用LED。此外，外部中断输入INT0 (RB0)用于接收外部事件。如果引脚INT0从逻辑0变为逻辑1，则假设发生一个事件。

程序使用两个ISR例程：定时器例程用于每5 ms刷新一次显示器。外部中断ISR用于递增事件计数。事件计数在七段显示器上连续显示。

在本版本的程序中，前导零被消隐。

作者：Dogan Ibrahim
日期：2013年8月
文件：XC8-EVENT2.C
**************************/

```c
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000
#define DIGIT1 PORTAbits.RA0
#define DIGIT2 PORTAbits.RA1
#define DIGIT3 PORTAbits.RA2
#define DIGIT4 PORTAbits.RA3
unsigned int Cnt = 0;
unsigned char flag = 0;
unsigned int D1,D2,D3,D4,D5,D6;
//
// This function finds the bit pattern to be sent to the port to display a number
// on the 7-segment LED. The number is passed in the argument list of the function.
//
unsigned char Display(unsigned char no)
{
  unsigned char Pattern;
  unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,0x7D,0x07,0x7F,0x6F};
  Pattern = SEGMENT[no]; // Pattern to return
  return (Pattern);
}
//
// Interrupt Service Routine
//
void interrupt isr (void)
{
if(INTCONbits.TMR0IF == 1)                // If Timer interrupt occurred
{
TMR0L = 100;                              // Reload timer register
INTCONbits.TMR0IF = 0;                    // Clear timer interrupt flag
switch(flag)
{
case 0:
{
DIGIT1 = 0;                               // Disable digit 1
D1 = Cnt/1000;                            // 1000s digit
if(D1 != 0)                               // Check if blanking required
{
PORTD = Display(D1);                      // Send to PORTD
DIGIT4 = 1;                               // Enable digit 4
}
flag = 1;
break;
}
case 1:
{
DIGIT4 = 0;                               // Disable digit 4
D2 = Cnt % 1000;                          // 100s digit
D3 = D2/100;                              // 100s digit
if(D3 != 0 || D1 == 0)                    // Check if blanking required
{
PORTD = Display(D3);                      // Send to PORTD
DIGIT3 = 1;                               // Enable digit 3
}
flag = 2;
break;
}
case 2:
{
DIGIT3 = 0;                               // Disable digit 3
D4 = D2 % 100;                            // 10s digit
D5 = D4/10;                               // 10s digit
if(D5 != 0 || D3 != 0 || D1 != 0)         // Check if blanking is required
{
PORTD = Display(D5);                      // Send to PORTD
DIGIT2 = 1;                               // Enable digit 2
}
flag = 3;
break;
}
case 3:
{
DIGIT2 = 0;                               // Disable digit 2
D6 = D4 % 10;
PORTD = Display(D6);                      // Send to PORTD
```

图6.7：MPLAB XC8程序清单。

图6.7（续）





```c
DIGIT1 = 1;               // Enable digit 1
flag = 0;
break;
}
}
if(INTCONbits.INT0IF == 1)   // If external interrupt occurred
{
    Cnt++;                // Increment event count
    INTCONbits.INT0IF = 0; // Clear ext interrupt flag
}
}

//
// Start of MAIN Program
//
void main()
{
    ANSELA = 0;           // Configure PORTA as digital
    ANSELB = 0;           // Configure PORTB as digital
    TRISA = 0;            // Configure PORTA as outputs
    TRISB = 0;            // Configure PORTB as outputs
    TRISB = 1;            // RB0 is event input

    DIGIT1 = 0;           // Disable digit 1
    DIGIT2 = 0;           // Disable digit 2
    DIGIT3 = 0;           // Disable digit 3
    DIGIT4 = 0;           // Disable digit 4

    // Configure TIMER0 interrupts
    //
    T0CON = 0xC5;         // TIMER0 in 8-bit mode
    TMR0L = 100;          // Load Timer register

    // Configure External interrupts and enable interrupts
    //
    INTCON = 0xB0;

    for(;)
    {                     // Endless loop
    }                     // Wait and process interrupts
}
```

## 项目 6.2—带键盘和液晶显示器的计算器

### 项目描述

键盘是小型键盘，用于向微控制器系统输入数字或字母数字数据。键盘有多种尺寸和样式，从 2 × 2 到 4 × 4 甚至更大。

在本项目中，使用了一个 4 × 4 键盘和一个液晶显示器（LCD），并设计了一个简单的计算器。图 6.8 显示了所用键盘的图片。

图 6.9 显示了本项目中使用的键盘结构，它由 16 个开关组成，排列成 4 × 4 阵列，命名为 0–9、Enter、+、–、* 和 /。假设键盘连接到 PORTC，检测哪个键被按下的步骤如下：

- 通过 RC0 向第一列施加逻辑 1。
- 读取端口引脚 RC4–RC7。如果数据非零，则表示有开关被按下。如果 RC4 为 1，则按下键 1；如果 RC5 为 1，则按下键 4；如果 RC6 为 1，则按下键 9，依此类推。
- 通过 RC1 向第二列施加逻辑 1。
- 再次读取端口引脚 RC4–RC7。如果数据非零，则表示有开关被按下。如果 RC4 为 1，则按下键 2；如果 RC5 为 1，则按下键 6；如果 RC6 为 1，则按下键 0，依此类推。
- 上述过程对所有四列连续重复。

在本项目中，设计了一个简单的整数计算器。计算器可以对整数进行加、减、乘、除运算，并在 LCD 上显示结果。计算器的操作

![](img/1211a917271e756b4192a7e17be95088_191_0.png)

图 6.8：4 × 4 键盘。（此图的彩色版本，读者请参阅本书的在线版本。）

![](img/1211a917271e756b4192a7e17be95088_192_0.png)

计算器的操作如下：当系统上电时，LCD 显示文本 CALCULATOR 2 秒。然后，LCD 第一行显示文本 No1:，用户预期输入第一个数字并按下 ENTER 键。然后，LCD 第二行显示文本 No2:，用户在其中输入第二个数字并按下 ENTER 键。之后，应按下所需的操作键。结果将在 LCD 上显示 5 秒，然后 LCD 将被清除，准备好进行下一次计算。下面的示例显示如何将数字 12 和 20 相加：

```
No1: 12 ENTER
No2: 20 ENTER
Op: +
Res = 32
```

在本项目中，键盘标记如下：

| 1 | 2 | 3 | 4 |
|---|---|---|---|
| 5 | 6 | 7 | 8 |
| 9 | 0 | ENTER | |
| + | - | * | / |

项目中未使用 0 和 ENTER 之间的一个键。

### 项目硬件

项目的框图如图 6.10 所示。电路图如图 6.11 所示。本项目使用带有 8 MHz 晶振的 PIC18F45K22 微控制器。键盘的列连接到端口 RC0–RC3，行

![](img/1211a917271e756b4192a7e17be95088_193_0.png)

连接到端口 RC4–RC7，通过下拉电阻。LCD 在默认模式下连接到 PORTB。还提供了一个外部复位按钮，以便在必要时复位微控制器。

如果您使用带有 mikroElektronika 4 × 4 键盘的 EasyPIC V7 开发板，只需将键盘 IDC10 排线连接器连接到板边缘的 PORTC 头部，并通过向下移动它们来启用 PORTC 下拉电阻（有关下拉电阻要求，请参见图 6.11）。

### 项目 PDL

项目 PDL 如图 6.12 所示。程序由两部分组成：函数 getkeypad 和主程序。函数 getkeypad 从键盘接收一个键。在主程序中，PORTB 被配置为数字输出，LCD 被初始化，标题“CALCULATOR”显示 2 秒。程序随后在无限循环中执行。在此循环中，从键盘接收两个数字和所需的操作。微控制器执行所需的操作并在 LCD 上显示结果。

### 项目程序

程序清单（MIKROC-KEYPAD.C）如图 6.13 所示。每个键被赋予如下数值：

| 0 | 1 | 2 | 3 |
|---|---|---|---|
| 4 | 5 | 6 | 7 |
| 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 |

![](img/1211a917271e756b4192a7e17be95088_194_0.png)

图 6.11：项目电路图。

程序由一个名为 getkeypad 的函数和主程序组成，该函数读取按下的键。变量 MyKey 存储按下的键值（0–15），变量 Op1 和 Op2 分别存储用户输入的第一个和第二个数字。所有这些变量在程序开始时都清零。然后形成一个 while 循环来读取第一个数字并存储在变量 Op1 中。当用户按下 ENTER 键时，此循环退出。同样，第二个数字在第二个 while 循环中从键盘读取。然后，读取要执行的操作并存储在变量 MyKey 中，并使用 switch 语句执行所需的操作并将结果存储在变量 Calc 中。结果使用函数 LongToStr 转换为字符串数组，并删除前导空格字符。程序在 LCD 上显示结果，等待

```
BEGIN
    Configure LCD connections
    Configure PORTB as digital output
    Initialize LCD
    Display heading
    Wait 2 s
    Clear headings
DO FOREVER
    DISPLAY
        Read first number:
        Read No1
        Display No2:
        Read second number
        Display Op:
        Read operation
        Perform operation
        Display result
        Wait 5 s
    ENDDO
END
ENDDO

BEGIN/GETKEYPAD
    IF a key is pressed
        Get the key code (0 to 15)
        Return the key code
    ENDIF
END/GETKEYPAD

Figure 6.12: Project PDL.
```

5 秒，然后清除屏幕并准备好进行下一次计算。此过程永远重复。

函数 getkeypad 从键盘接收一个键。我们首先向列 1 发送一个 1，然后检查所有行。当按下一个键时，在相应的行中检测到逻辑 1，程序跳出 while 循环。然后，使用 for 循环找到用户实际按下的键，作为 0 到 15 之间的数字。

重要的是要意识到，当按下或释放键时，会出现所谓的接触噪声，即键输出短暂地上下跳变，这会在输出端产生多个逻辑 0 和 1 脉冲。开关接触噪声通常通过硬件或编程来消除，此过程称为接触消抖。在软件中，消除接触

## 带键盘和 LCD 的计算器

在本项目中，一个 4 × 4 键盘连接到 PIC18F45K22 微控制器的 PORTC。一个 LCD 也连接到 PORTB。该项目是一个可以执行整数运算的简单计算器。

键的组织方式如下：

| 0 | 1 | 2 | 3 |
|---|---|---|---|
| 4 | 5 | 6 | 7 |
| 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 |

键的标记如下：

| 1 | 2 | 3 | 4 |
|---|---|---|---|
| 5 | 6 | 7 | 8 |
| 9 | 0 | Enter | |
| + | - | * | / |

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-KEYPAD.C

```c
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define MASK 0xF0
#define Enter 11
#define Plus 12
#define Minus 13
#define Multiply 14
#define Divide 15

//
// This function gets a key from the keypad and returns it to calling program
//
```

图 6.13：mikroC Pro for PIC 程序清单。




unsigned char getkeypad()
{
    unsigned char i, Key = 0;

    PORTC = 0x01;        // Start with column 1
    while((PORTC & MASK) == 0)  // While no key pressed
    {
        PORTC = (PORTC << 1);   // next column
        Key++;
        if(Key == 4)
        {
            PORTC = 0x01;       // Back to column 1
            Key = 0;
        }
    }
    Delay_Ms(20);        // Switch debounce

    for(i = 0x10; i != 0; i <<=1)   // Find the key pressed
    {
        if((PORTC & i) != 0) break;
        Key += 4;
    }
    PORTC = 0x0F;
    while((PORTC & MASK) != 0);     // Wait until key released
    Delay_Ms(20);                   // Switch debounce
    return (Key);                   // Return key number
}

//
// Start of MAIN program
//
void main()
{
    unsigned char MyKey, i, j, op[12];
    unsigned long Calc, Op1, Op2;
    char *lcd;

    ANSELB = 0;        // Configure PORTB as digital
    ANSELC = 0;        // Configure PORTC as digital
    TRISB = 0;         // PORTB are outputs (LCD)
    TRISC = 0xF0;      // RC4-RC7 are inputs

    //
    // Configure LCD
    //
    Lcd_Init();        // Initialize LCD
}

### 图 6.13 续

Lcd_Cmd(_LCD_CLEAR); // Clear LCD
Lcd_Out(1,1,"CALCULATOR"); // Display CALCULATOR
Delay_ms(2000); // Wait 2 s
Lcd_Cmd(_LCD_CLEAR); // Clear display

//
// Program loop
//
// for(;;) // Endless loop
{
    MyKey = 0;
    Op1 = 0;
    Op2 = 0;

    Lcd_Out(1,1,"No1: "); // Display No1:
    while(1) // Get first no
    {
        MyKey = getkeypad();
        if(MyKey == Enter)break; // If ENTER pressed
        MyKey++; // Key number pressed
        if(MyKey == 10)MyKey = 0; // If 0 key pressed
        Lcd_Chr_Cp(MyKey + '0');
        Op1 = 10 * Op1 + MyKey; // First number in Op1
    }

    Lcd_Out(2,1,"No2: "); // Display No2:
    while(1) // Get second no
    {
        MyKey = getkeypad();
        if(MyKey == Enter)break; // If ENTER pressed
        MyKey++; // Key number pressed
        if(MyKey == 10)MyKey = 0; // If 0 key pressed
        Lcd_Chr_Cp(MyKey + '0');
        Op2 = 10 * Op2 + MyKey; // Second number in Op2
    }

    Lcd_Cmd(_LCD_CLEAR); // Clear LCD
    Lcd_Out(1,1,"Op: "); // Display Op:
    MyKey = getkeypad(); // Get operation
    Lcd_Cmd(_LCD_CLEAR);
    Lcd_Out(1,1,"Res="); // Display Res=
    switch(MyKey) // Perform the operation
    {
    case Plus:
        Calc = Op1 + Op2; // If ADD
        break;
    case Minus:
        Calc = Op1 - Op2; // If Subtract
        break;
    case Multiply:
        Calc = Op1 * Op2; // If Multiply
        break;
    }

### 图 6.13 续

case Divide:
    Calc = Op1/Op2;             // If Divide
    break;
}
LongToStr(Calc, op);          // Convert to string in op
lcd = Trim(op);               // Remove leading blanks
Lcd_Out_Cp(lcd);              // Display result
Delay_ms(5000);               // Wait 5 s
Lcd_Cmd(_LCD_CLEAR);          // Clear LCD
}

### 图 6.13 续

消抖处理是在按下开关键后等待约 20 ms，并在开关键释放后也等待约 20 ms。在本项目中，触点消抖在函数 getkeypad 中完成。

## 使用内置键盘功能的程序

在图 6.13 的程序清单中，已开发出名为 getkeypad 的函数，用于从键盘读取按键。mikroC Pro for PIC 语言具有一个内置键盘库，其中包含函数 Keypad_Key_Press 和 Keypad_Key_Click，可在按下按键时从键盘读取按键。返回的键代码为 1–16（请注意，返回的按键编号不是从 0 到 15）。图 6.14 显示了使用 Keypad_Key_Click 函数实现计算器项目的修改程序（MIKROC-KEYPAD2.C）清单。电路图与图 6.11 相同。

在使用任何键盘函数之前，必须先调用 Keypad_Init 函数来初始化键盘库。此外，必须在程序开头声明键盘的连接端口。在本项目中，键盘连接到 PORTC，必须在程序开头做出以下声明：

```
char keypadPort at PORTC;
```

## 带键盘和 LCD 的计算器

在本项目中，一个 4 x 4 键盘连接到 PIC18F45K22 微控制器的 PORTC。另外，一个 LCD 连接到 PORTB。该项目是一个简单的计算器，可以执行整数运算。

按键标记如下：

```
1 2 3 4
5 6 7 8
9 0 Enter
+ - * /
```

本版本的程序使用了内置键盘库。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-KEYPAD2.C

```
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

// Keypad module connections
char keypadPort at PORTC;
// End of keypad module connections

#define Enter 12
#define Plus 13
#define Minus 14
#define Multiply 15
#define Divide 16

//
// Start of MAIN program
//
void main()
```

### 图 6.14：修改后的 mikroC Pro for PIC 程序清单。

```
{
    unsigned char MyKey, j, op[12];
    unsigned long Calc, Op1, Op2;
    char *lcd;

    ANSELB = 0;     // Configure PORTB as digital
    ANSELC = 0;     // Configure PORTC as digital
    TRISB = 0;      // PORTB are outputs (LCD)
    TRISC = 0xF0;   // RC4-RC7 are inputs

    Keypad_Init();  // Initialize keypad library

    // Configure LCD
    //
    Lcd_Init();     // Initialize LCD
    Lcd_Cmd(_LCD_CLEAR);
    Lcd_Out(1,1,"CALCULATOR"); // Display CALCULATOR
    Delay_ms(2000);   // Wait 2 s
    Lcd_Cmd(_LCD_CLEAR); // Clear display

    // Program loop
    //
    for(;;) {       // Endless loop
    {
        MyKey = 0;
        Op1 = 0;
        Op2 = 0;

        Lcd_Out(1,1,"No1: ");   // Display No1:
        while(1) {      // Get first no
        {
            do
            MyKey = Keypad_Key_Click();
            while(!MyKey);

            while(MyKey);     // If ENTER pressed
            if(MyKey == Enter)break;
            if(MyKey == 10)MyKey = 0;   // If 0 key pressed
            Lcd_Chr_Cp(MyKey + '0');
            Op1 = 10 * Op1 + MyKey; // First number in Op1
        }

        Lcd_Out(2,1,"No2: ");   // Display No2:
        while(1) {      // Get second no
        {
            do
            MyKey = Keypad_Key_Click();
            while(!MyKey);

            while(MyKey);     // If ENTER pressed
            if(MyKey == Enter)break;
            if(MyKey == 10)MyKey = 0;   // If 0 key pressed
            Lcd_Chr_Cp(MyKey + '0');
            Op2 = 10 * Op2 + MyKey; // Second number in Op2
        }
    }
}
```

### 图 6.14 续

Lcd_Cmd(_LCD_CLEAR);
Lcd_Out(1,1,"Op: ");        // Display Op:
do
MyKey = Keypad_Key_Click(); // Get operation
while(!MyKey);
Lcd_Cmd(_LCD_CLEAR);
Lcd_Out(1,1,"Res: ");       // Display Res=
switch(MyKey)               // Perform the operation
{
case Plus:
    Calc = Op1 + Op2;           // If ADD
    break;
case Minus:
    Calc = Op1 - Op2;           // If Subtract
    break;
case Multiply:
    Calc = Op1 * Op2;           // If Multiply
    break;
case Divide:
    Calc = Op1/Op2;             // If Divide
    break;
}
LongToStr(Calc, op);        // Convert to string in op
lcd = Ltrim(op);            // Remove leading blanks
Lcd_Out_Cp(lcd);            // Display result
Delay_ms(5000);             // Wait 5 s
Lcd_Cmd(_LCD_CLEAR);        // Clear LCD
}

![](img/1211a917271e756b4192a7e17be95088_202_0.png)

## MPLAB XC8

图 6.15 显示了 MPLAB XC8 版本程序的程序清单。请注意，使用 MPLAB XC8 编译器时，默认的 LCD 连接略有不同，其中 RB4 连接到 E 而不是 RS，RB5 连接到 RS 而不是 E。另外，LCD 的 RW 引脚连接到微控制器的 RB6。

/**********************************************************
 CALCULATOR WITH KEYPAD AND LCD
 **********************************************************/

在本项目中，一个 4 x 4 键盘连接到 PIC18F45K22 微控制器的 PORTB。另外，一个 LCD 连接到 PORTC。该项目是一个简单的计算器，可以执行整数运算。

LCD 与微控制器的连接如下：

| 微控制器 | LCD |
|---|---|
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | E |
| RB5 | R/S |
| RB6 | RW |

按键组织如下：

```
0 1 2 3
4 5 6 7
8 9 10 11
12 13 14 15
```

按键标记如下：

```
1 2 3 4
5 6 7 8
9 0 * /
+ - * /
```

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-KEYPAD.C
**********************************************************/

#include <xc.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <spi/delays.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 80000000

#define MASK 0xF0
#define Enter 11
#define Plus 12
#define Minus 13

### 图 6.15：MPLAB XC8 程序清单。




```c
#define Multiply 14
#define Divide 15
```

```c
//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}
```

```c
//
// This function creates 18 cycles delay for the xlcd library
//
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();

    return;
}
```

```c
//
// This function creates 15 ms delay for the xlcd library
//
void DelayPORXLCD( void )
{
    __delay_ms(15);

    return;
}
```

```c
//
// This function creates 5 ms delay for the xlcd library
//
void DelayXLCD( void )
{
    __delay_ms(5);

    return;
}
```

```c
//
// This function clears the screen
//
void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}
```

```c
// This function moves the cursor to position row,column
//
void LCD_Move(unsigned char row, unsigned char column)
{
    char ddaddr = 40 * (row-1) + column;
    while(BusyXLCD());
    setDDRamAddr( ddaddr );
}
```

```c
// This function gets a key from the keypad and returns it to calling program
//
unsigned char getkeypad()
{
    unsigned char i, Key = 0;
    PORTC = 0x01;            // Start with column 1
    while((PORTC & MASK) == 0) // While no key pressed
    {
        PORTC = (PORTC << 1); // next column
        Key++;               // column number
        if(Key == 4)
        {
            PORTC = 0x01;    // Back to column 1
            Key = 0;
        }
    }
    __delay_ms(20);          // Switch debounce
    for(i = 0x10; i != 0; i <<=1) // Find the key pressed
    {
        if((PORTC & i) != 0)break;
        Key += Key + 4;
    }
    PORTC = 0x0F;
    while((PORTC & MASK) != 0); // Wait until key released
    __delay_ms(20);          // Switch debounce
    // Return key number
    return( Key );
}
```

图 6.15（续）

```c
// Start of MAIN program
//
void main()
{
    unsigned char MyKey, i,j,op[10];
    unsigned long Calc, Op1, Op2;

    ANSELB = 0;          // Configure PORTB as digital
    ANSELC = 0;          // Configure PORTC as digital
    TRISB = 0;           // PORTB are outputs (LCD)
    TRISC = 0xF0;        // RC4-RC7 are inputs

    OpenXLCD(FOUR_BIT & LINES_5X7); // Initialize LCD
    while(BusyXLCD());   // Wait if the LCD is busy
    WriteCmdXLCD(DON);   // Turn Display ON
    while(BusyXLCD());   // Wait if the LCD is busy
    WriteCmdXLCD(0x06);  // Move cursor right
    putsXLCD("CALCULATOR"); // Display heading
    Delay_Seconds(2);    // 2 s delay
    LCD_Clear();         // Clear display

    // Program loop
    //
    for(;)               // Endless loop
    {
        MyKey = 0;
        Op1 = 0;
        Op2 = 0;

        LCD_Move(1,1);   // Move to row = 1,column = 1
        putrsXLCD("No1: "); // Display No1:
        while(1)         // Get first no
        {
            MyKey = getkeypad();
            if(MyKey == Enter)break; // IF ENTER pressed
            MyKey++;       // Key number pressed
            if(MyKey == 10)MyKey = 0; // If 0 key pressed
            putcXLCD(MyKey+'0');
            Op1 = 10 * Op1 + MyKey; // First number in Op1
        }

        LCD_Move(2,1);   // Move to row = 2,column = 1
        putrsXLCD("No2: "); // Display No2:
        while(1)         // Get second no
        {
            MyKey = getkeypad();
            if(MyKey == Enter)break; // IF ENTER pressed
            MyKey++;
            if(MyKey == 10)MyKey = 0;
            putcXLCD(MyKey + '0');
            Op2 = 10 * Op2 + MyKey;
        }

        LCD_Clear();
        LCD_Move(1,1);
        putrsXLCD("Op: ");

        MyKey = getkeypad();
        LCD_Clear();
        LCD_Move(1,1);
        putrsXLCD("Res=");
        switch(MyKey)
        {
        case Plus:
            Calc = Op1 + Op2;
            break;
        case Minus:
            Calc = Op1 - Op2;
            break;
        case Multiply:
            Calc = Op1 * Op2;
            break;
        case Divide:
            Calc = Op1/Op2;
            break;
        }

        Itoa(op, Calc, 10);
        putrsXLCD(op);
        Delay_Seconds(5);
        LCD_Clear();
    }
}
```

图 6.15
（续）

## 项目 6.3——高/低游戏

### 项目描述

本项目使用 4×4 键盘和 LCD 创建经典的高/低游戏。对于不熟悉如何玩该游戏的读者，本版本游戏的规则如下：

- 计算机将生成 1 到 32767 之间的一个秘密随机数。
- LCD 的第一行将显示 "Guess Now..."。
- 玩家将通过在键盘上输入一个数字并按下 ENTER 键来尝试猜出该数字。
- 如果猜测的数字高于秘密数字，则 LCD 的底行将显示 "HIGH—Try Again"。
- 如果猜测的数字低于秘密数字，则 LCD 的底行将显示 "LOW—Try Again"。
- 如果玩家猜中了数字，则底行将显示 "Well Done..."。
- 程序等待 5 秒，然后游戏重新开始。

### 生成随机数

在我们的程序中，将使用 mikroC Pro for PIC 库函数 "srand" 和 "rand" 生成一个随机整数。必须使用整数参数（或称为“种子”）调用函数 "srand"，以初始化随机数生成器库。 thereafter，每次调用函数 "rand" 时，都将在 1 到 32767 之间生成一个新的随机数。如果使用相同的“种子”对函数 "srand" 进行调用来重新启动程序，则生成的 _数字集_ 是相同的。因此，如果在重置微控制器后重新启动游戏，将生成相同的一组数字。

### 框图

该项目的框图如图 6.10 所示。

键盘上的按键布局如下所示：

1 2 3 A
4 5 6 B
7 8 9 C
* 0 # D

当在键盘上按下按键时，mikroC Pro for PIC 将返回以下数字：

| 按下的按键 | 返回的数字 |
|---|---|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| A | 4 |
| 4 | 5 |
| 5 | 6 |
| 6 | 7 |
| B | 8 |
| 7 | 9 |
| 8 | 10 |
| 9 | 11 |
| C | 12 |
| * | 13 |
| 0 | 14 |
| # | 15 |
| D | 16 |

在我们的程序中，将使用按键 "C" 作为 ENTER 键。此外，我们将在程序中更正按键编号，例如，当在键盘上按下 "7" 时，将返回 7 而不是上表中的 9。

### 电路图

该项目的电路图如图 6.16 所示。LCD 与之前的项目一样连接到 PORTB。键盘的行和列连接到 PORTC。

![](img/1211a917271e756b4192a7e17be95088_209_0.png)

图 6.16：项目的电路图。

### 项目 PDL

本项目的 PDL 如图 6.17 所示。

```text
BEGIN
Declare keypad port number
Define LCD to microcontroller pin connections
Configure PORTB as digital
Initialize keypad library
Initialize LCD
Display heading "High/Low Game"
Set new game flag
Wait 2 s
DO FOREVER
IF new game flag is set THEN
    Clear LCD
    Turn OFF cursor
    Generate a random number (secret number)
    Display "Guess Now" on row 1
ENDIF
Read and display (on row 2) numbers until ENTER is pressed
IF entered number > secret number THEN
    Display "HIGH—Try Again"
    Wait 1 s
    Clear second row of LCD
ELSE IF entered number < secret number THEN
    Display "LOW—Try Again"
    Wait 1 s
    Clear second row of LCD
ELSE IF entered number = secret number THEN
    Display "Well Done..."
    Wait 5 s
    Set new game flag
ENDIF
END
```

图 6.17：项目的 PDL。

### 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序命名为 MIKROC-HILO.C，该项目的程序清单如图 6.18 所示。

## 使用键盘和 LCD 的高/低游戏

本项目使用 4×4 键盘和 LCD 实现高/低游戏。程序生成 1 到 32767 之间的随机数，并期望玩家猜出该数字。LCD 显示屏的第一行显示“Guess Now.”。

然后，玩家通过键盘输入一个数字并按下 ENTER 键来猜测该数字。如果猜测的数字大于生成的数字，则 LCD 底行将显示消息“HIGH– Try Again”。

如果猜测的数字小于生成的数字，则 LCD 底行将生成消息“LOW– Try Again”。另一方面，如果玩家正确猜出数字，则 LCD 底行将显示消息“Well Done.”。

游戏将在 5 秒延迟后重新开始。

本项目中的微控制器是 PIC18F45K22，如前所述，由 8 MHz 晶振驱动。一个 4×4 键盘连接到 PORTC。LCD 连接到 PORTB。

程序员：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-HILO.C

```c
// Declare LCD connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;

// End of LCD connections

// Declare keypad connection
char keypadPORT at PORTC;
// End of keypad connection

#define ENTER_KEY 12
```

图 6.18：项目的程序清单。





```c
unsigned char kp, new_game;
unsigned int GuessNumber, PlayerNumber;
int Diff;

void main()
{
    unsigned char Txt1[4];

    ANSELB = 0;       // Configure PORT B as digital
    ANSELC = 0;       // Configure PORTC as digital
    Keypad_Init();    // Initialize keypad library
    Lcd_Init();       // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF, 1); // Wait 2 s
    Lcd_Out(1, 1, "High/Low Game");
    Delay_ms(2000);

    new_game = 1;
    srand(5);         // Random number seed

    for(;;)           // DO FOREVER
    {
        if(new_game == 1)
        {
            Lcd_Cmd(_LCD_CLEAR);          // Clear LCD
            Lcd_Cmd(_LCD_CURSOR_OFF);     // Turn Off cursor
            Lcd_Out(1, 1, "Guess Now..."); // Display "Guess Now..."
            GuessNumber = rand();         // Generate a random number
        }

        kp = 0;
        PlayerNumber = 0;
        Lcd_Out(2, 1, "");                // Position cursor at 1,1
        while(kp != ENTER_KEY)            // Until ENTER pressed
        {
            do
            {
                kp = Keypad_Key_Click();  // Look for key press
            }while(kp);

            if(kp != ENTER_KEY)           // If not ENTER key
            {
                // 5 is 4, 6 is 5...
                if(kp > 8 && kp < 48 && kp != 9) kp = kp - 1;
                // 7 is 9, 8 is 10...
                if(kp == 14) kp = 0;
                PlayerNumber = 10 * PlayerNumber + kp;
                ByteToStr(kp, Txt1);
                Txt1[0] = Txt1[2];
                Txt1[1] = '\0';
                Lcd_Out_Cp(Txt1);         // Display on LCD
            }
        }
    }
}

Delay_ms(1000);                        // Wait one s
Diff = PlayerNumber - GuessNumber;     // Find the diff

if(Diff > 0)
{
    Lcd_Out(2, 1, "HIGH - Try Again"); // Greater ?
    new_game = 0;                      // Not a new game
    Delay_ms(1000);
    Lcd_Out(2,1, " ");                 // Clear second row
}

if(Diff < 0)
{
    Lcd_Out(2, 1, "LOW - Try Again");  // Less ?
    new_game = 0;                      // Not a new game
    Delay_ms(1000);
    Lcd_Out(2,1, " ");                 // Clear second row
}

if(Diff == 0)
{
    Lcd_Out(2,1,"Well Done...");       // Equal ?
    new_game = 1;                      // New game
    Delay_ms(5000);                    // Wait 5 s to
                                       // re-start game
}                                      // End of for
}                                      // End of program

图 6.18（续）

程序开始时，键盘端口被声明为 PORTC，程序中使用的其他一些变量也被声明。然后，将 PORTB 配置为数字输出，初始化键盘库，初始化 LCD，并在 LCD 上显示消息“高/低游戏”。2 s 延迟后，程序继续在无限循环中运行。

如果是新游戏，LCD 将被清除，消息“立即猜测...”将显示在 LCD 的第一行。然后，通过调用库函数“rand”生成 1 到 32767 之间的随机数，并将该数字存储在变量“GuessNumber”中。请注意，在调用“rand”之前，必须使用整数调用“srand”库函数。

然后检查键盘，并在按下 ENTER 键（键 C）之前接收数字。然后调整按键编号，例如，如果按下 4，程序使用数字 4 而不是 5。同样，如果按下键 0，程序使用数字 0 而不是键盘库例程返回的 14。玩家输入的数字在输入时会显示在 LCD 的第二行，以便玩家可以查看自己输入的内容。玩家按下 ENTER 键后，会引入 1 s 延迟。玩家输入的数字以十进制格式存储在变量“PlayerNumber”中。

然后，程序计算“GuessNumber”中的秘密数字与玩家输入的数字（在 PlayerNumber 中）之间的差值。此差值存储在变量“Diff”中。

如果“Diff”为正，即玩家输入的数字大于秘密数字，则程序显示消息“HIGH - Try Again”，等待一秒钟，并清除 LCD 的第二行，以便玩家尝试另一个数字。

![](img/1211a917271e756b4192a7e17be95088_214_0.png)

图 6.19：来自游戏的显示——游戏开始。

![](img/1211a917271e756b4192a7e17be95088_214_1.png)

图 6.20：来自游戏的显示——用户猜测 258。

![](img/1211a917271e756b4192a7e17be95088_215_0.png)

图 6.21：来自游戏的显示——猜测太低。

如果“Diff”为负，即玩家输入的数字小于秘密数字，则程序显示消息“LOW - Try Again”，等待一秒钟，并清除 LCD 的第二行，以便玩家尝试另一个数字。

如果“Diff”为 0，即玩家输入的数字等于秘密数字，则程序显示消息“Well Done...”，等待 5 s，并设置“new_game”标志，以便程序可以生成一个新的秘密数字。游戏将像以前一样继续。

图 6.19–6.21 显示了游戏中的各种显示。请注意，键盘库中未对键盘按键进行消抖，有时即使您只按一次键，也可能会收到双重按键。按键时应果断且迅速，以避免发生这种情况。

## 项目 6.4—生成波形

### 项目描述

本项目演示了如何使用微控制器生成各种波形。本项目将生成以下波形：锯齿波、三角波、任意波、正弦波和方波。前三种波形将使用数字模拟转换器（DAC）生成。

图 6.22 显示了典型基于微控制器的波形生成系统的框图。在此，微控制器将所需波形作为数字信号生成，然后 DAC 将该信号转换为模拟信号。在实际应用中，DAC 之后使用低通滤波器来清理信号并去除任何高频分量。

![](img/1211a917271e756b4192a7e17be95088_216_0.png)

图 6.22：基于微控制器的波形生成框图。

基本上，波形生成使用两种方法：

- 微控制器实时计算波形点并将其发送到 DAC。
- 波形点存储在查找表中。微控制器从表中读取这些点并将其发送到 DAC（此方法用于生成任何任意波形，或生成更高频率的波形）。

如我们稍后将看到的，将波形点发送到 DAC 的速率决定了波形的频率。

在深入探讨波形生成的细节之前，也许值得先了解 DAC 的工作原理。

### DAC 转换器

DAC 将数字信号转换为模拟信号。典型 DAC 的框图如图 6.23 所示。它具有数字输入（用 D 表示）、模拟输出（用 Vo 表示）以及稳定且精确的电压参考（Vref）。此外，还使用一些控制线，例如片选、增益选项等。数字输入可以是串行或并行形式。在并行转换器中，数字输入的宽度等于转换器的宽度。例如，12 位转换器有 12 个输入位。串行转换器通常使用 SPI 或 I²C 总线，基本上，使用时钟和数据信号将数据发送到转换器。并行转换器提供更快的转换时间，但其封装尺寸更大。

就输出电压而言，DAC 可分为单极性或双极性制造。单极性转换器只能提供正输出电压，而双极性转换器既提供正电压也提供负电压。在本书中，我们将仅使用单极性转换器。

数字输入–输出与电压参考之间的关系由下式给出

$V_o = \frac{DV_{ref}}{2^n}$ (6.1)

其中，$V_o$ 是输出电压，$V_{ref}$ 是参考电压，$n$ 是转换器的宽度。例如，在参考电压为 +5 V 的 12 位转换器（分辨率 = 12 位）中，

$V_o = \frac{5D}{2^{12}} = 1.220 \text{ mV}$ (6.2)

因此，例如，如果输入数字值为 1，则模拟输出电压将为 1.22 mV；如果输入值为 2，则模拟输出电压将为 2.44 mV，以此类推。

在本书中，我们将出于方便和低成本考虑使用串行 DAC。大多数串行 DAC 使用 SPI 总线与微控制器通信。在继续项目之前，了解 SPI 总线的基本原理是值得的。

### SPI 总线

SPI 总线是微控制器与外围设备之间串行通信中最常用的协议之一。SPI 总线是一种主从型总线协议。在此协议中，一个设备（通常是微控制器）被指定为主设备，一个或多个其他设备（通常是传感器、转换器等）被指定为从设备。在最小配置中，仅使用一个主设备和一个从设备。主设备与从设备通信并控制总线上的所有活动。

图 6.24 显示了一个主设备和三个从设备的配置。SPI 总线使用三个信号：时钟（SCK）、数据输入（SDI）和数据输出（SDO）。主设备的 SDO 连接到从设备的 SDI，从设备的 SDO 连接到



![](img/1211a917271e756b4192a7e17be95088_218_0.png)

主设备的SDI。主设备生成SCK信号，以便在总线上传输数据。在每个时钟脉冲中，1位数据从主设备移动到从设备，或从从设备移动到主设备。通信仅在主设备和从设备之间进行，从设备之间不能相互通信。需要注意的是，由于没有识别从设备的机制，任何时候只能有一个从设备处于活动状态。因此，从设备具有使能线（例如CS），这些线通常由主设备控制。主设备与多个从设备之间的典型通信可以如下：

- 主设备使能从设备1。
- 主设备发送SCK信号以读取或写入从设备1的数据。
- 主设备禁用从设备1并使能从设备2。
- 主设备发送SCK信号以读取或写入从设备2的数据。
- 上述过程按需继续。

PIC18F微控制器提供一组或多组专用的SPI总线兼容引脚，以使微控制器能够连接到SPI从设备外设。mikroC Pro for PIC和MPLAB XC8编译器都提供SPI库，以简化SPI总线上的编程和通信。

## 生成锯齿波形

在本项目部分中，我们将按照以下规格生成锯齿波形：

| 输出电压 | 0 到 +5 V |
| 频率 | 100 Hz（周期：10 ms） |
| 步长 | 0.1 ms |

![](img/1211a917271e756b4192a7e17be95088_219_0.png)

图6.25：项目电路图。

项目的电路图如图6.25所示。一种MCP4921型串行DAC连接到PIC18F45K22微控制器的SPI端口（PORTC）。微控制器与DAC之间使用以下连接：

| 微控制器引脚 | DAC引脚 |
| :--- | :--- |
| RC3 (SCK) | SCK |
| RC5 (SDO) | SDI |
| RC0 | CS |

如果您使用的是EasyPIC V7开发板和12位DAC板，只需将DAC板插入开发板的PORTC IDC10连接器，并配置DAC板的DIL跳线以实现上述连接。另外，将DAC板上的参考电压跳线设置为+5 V。

MCP4921是由Microchip Inc.制造的12位串行DAC，具有以下基本规格：

- 12位分辨率，
- 最高20-MHz时钟频率（SPI），
- 快速建立时间4.5 µs，
- 单位或2x增益输出，
- 外部Vref输入，

![](img/1211a917271e756b4192a7e17be95088_220_0.png)

图6.26：MCP4921 DAC引脚布局。

- 2.7–5.5 V工作电压，
- 扩展温度范围（–40到+125 °C），
- 8引脚DIL封装。

图6.26显示了MCP4921的引脚布局。引脚定义如下：

| 引脚 | 描述 |
|---|---|
| Vdd, AVss | 电源和地 |
| CS | 片选（低电平使能芯片） |
| SCK, SDI | SPI总线时钟和数据输入 |
| VOUTA | 模拟输出 |
| VrefA | 参考输入电压 |
| LDAC | DAC输入锁存（将输入数据传输到DAC寄存器。通常接地，以便CS控制数据传输）。 |

数据以2字节形式写入DAC。低字节指定数字输入数据的位D0:D8。高字节由以下位组成：

| 位 | 描述 |
|---|---|
| D8:D11 | 数字输入数据的位D8:D11 |
| SHDN | 1：输出掉电模式，0：禁用输出缓冲器 |
| GA | 输出增益控制：0：增益为2x，1：增益为1x |
| BUF | 0：输入未缓冲，1：输入缓冲 |
| A/B | 0：写入DACA；1：写入DACB（MCP4921仅支持DACA） |

## 项目PDL

项目的PDL如图6.27所示。

## 项目程序

## mikroC Pro for PIC

mikroC Pro for PIC程序名为MIKROC-WAVE1.C，如图6.28所示。在程序开始处，定义了DAC的CS使能输入。PORTC被配置为数字，并使用内置函数SPI_Init初始化SPI总线模块。在主程序中，形成一个无限循环，并在for循环中发送锯齿波形的步骤。由于波形中有11个步骤

```
BEGIN
    Define DAC port
    Configure PORT C as digital
    Initialize SPI module
    DO FOREVER
        Generate 11 step sawtooth wave
        Send the steps to DAC
        Wait 909 µs
    ENDDO
END
```

```
BEGIN/DAC
    Enable DAC
    Send high byte with 1x gain
    Send low byte
    Disable DAC
END/DAC
```

图6.27：项目PDL。

（0–10）在波形中，所需频率为100 Hz，即周期10 ms，那么每个步骤的持续时间应为10,000/11 = 909 µs。使用delay_us函数生成所需的延迟。DAC函数在其参数中接收数字数据（0–4095）并将数据发送到DAC。芯片被使能（CS = 0），并先通过将输出增益设置为1x发送高字节。然后，通过SPI总线发送低字节。

图6.29显示了使用PSCGU250数字示波器获得的输出波形。在此，垂直轴为每格1 V，水平轴为每格5 ms。为清晰起见，图表向下移动了0 V点。请注意，波形的周期约为13 ms（即频率约为77 kHz，而非100 Hz）。这是因为*for*循环内部的语句造成的延迟。我们将在下一节中了解如何提高频率。

mikroC Pro for PIC SPI库支持以下函数（这些函数中的“x”可以是1或2，用于指定要使用的SPI模块编号）：

- SPIx_Init：在主模式下初始化SPI模块，使用Fosc/4时钟，在低到高边沿传输数据，并在间隔中间采样数据。
- SPIx_Init-Advanced：类似于SPIx_Init，但可以选择各种初始化参数。
- SPIx_Read：从SPI总线读取一个字节。
- SPIx_Write：通过SPI总线写入一个字节。

## 锯齿波形生成

本项目展示了如何使用微控制器生成具有指定频率的锯齿波形。使用PIC18F45K22微控制器配合8 MHz晶振。

生成的锯齿波形幅值为0到+5 V，频率为100 Hz（周期：10 ms）。

使用MCP4921 DAC芯片将生成的信号转换为模拟信号。这是一个由SPI总线信号控制的12位转换器。

程序员：Dogan Ibrahim
日期：2013年9月
文件：MIKROC-WAVE1.C

```
/******************************************************************/
// DAC module connections
sbit Chip_Select at RC0_bit;
sbit Chip_Select_Direction at TRISC0_bit;
// End DAC module connections

//
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called "value"
//
void DAC(unsigned int value)
{
  char temp;

  Chip_Select = 0;       // Enable DAC chip

  // Send High Byte
  temp = (value >> 8) & 0x0F;   // Store bits 8:11 to temp
  temp |= 0x30;        // Define DAC setting (choose 1x gain)
  SPI1_Write(temp);    // Send high byte via SPI

  // Send Low Byte
  temp = value;        // Store bits 0:7 to temp
  SPI1_Write(temp);    // Send low byte via SPI

  Chip_Select = 1;   // Disable DAC chip
}

void main()
{
  float i;
  unsigned int DAC_Value;
```

图6.28：mikroC Pro for PIC程序清单。

```
ANSELC = 0;
Chip_Select = 1;
Chip_Select_Direction = 0;
SPI1_Init();
//
// Generate the Sawtooth waveform
//
for(;)
{
    for(i = 0; i <= 1; i = i + 0.1)
    {
        DAC_Value = i * 4095;
        DAC(DAC_Value);
        Delay_us(909);
    }
}
```

图6.28（续）

![](img/1211a917271e756b4192a7e17be95088_223_0.png)

图6.29：生成的锯齿波形。

SPI_Set_Active：设置要使用的活动SPI模块（适用于具有多个SPI模块的处理器）。

## 修改后的锯齿波程序

图6.29中给出的程序可以通过使用定时器生成非常接近909 µs的中断来改进。然后可以在ISR中将数据发送到DAC。

图6.30显示了修改后的程序（MIKROC-WAVE2.C）。Timer0以8位模式使用。要生成909 µs的延迟，加载到定时器寄存器中的值计算如下（项目6.1）





## 锯齿波形生成

本项目展示了如何使用微控制器生成具有指定频率的锯齿波形。所使用的微控制器是 PIC18F45K22，配合 8 MHz 晶振。

生成的锯齿波形由 0 到 +5 V 的 11 个步骤组成，频率为 100 Hz（周期为 10 ms）。

使用 MCP4921 DAC 芯片将生成的信号转换为模拟信号。这是一个 12 位转换器，通过 SPI 总线信号进行控制。

此版本的程序使用 Timer0 中断以指定频率生成波形。

Programmer: Dogan Ibrahim
Date: September 2013
File: MIKROC-WAVE2.C

```
// DAC module connections
sbit Chip_Select at RC0_bit;
sbit Chip_Select_Direction at TRISC0_bit;
// End DAC module connections

float Sample = 0.0;

//
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called "value"
//
void DAC(unsigned int value)
{
   char temp;

   Chip_Select = 0;      // Enable DAC chip

   // Send High Byte
   temp = (value >> 8) & 0x0F;   // Store bits 8-11 to temp
   temp |= 0x30;     // Define DAC setting (choose 1x gain)
   SPI1_Write(temp); // Send high byte via SPI

   // Send Low Byte
   temp = value;     // Store bits 0-7 to temp
   SPI1_Write(temp); // Send low byte via SPI

   Chip_Select = 1;    // Disable DAC chip
}
//
```

图 6.30：修改后的程序。

### 图 6.30 续

```
// Tmr interrupt service routine. Program jumps here at every 10 ms
//
void interrupt (void)
{
    unsigned int DAC_Value;

    TMR0L = 28;        // Reload timer register
    INTCON.TMR0IF = 0; // Clear timer interrupt flag

    //
    // Generate the Sawtooth waveform
    //
    DAC_Value = Sample * 4095;
    DAC(DAC_Value);    // Send to DAC converter
    Sample = Sample + 0.1; // Next sample
    if(Sample > 1.0)Sample = 0.0;
}

void main()
{
    ANSELC = 0;        // Configure PORTC as digital
    Chip_Select = 1;   // Disable DAC
    Chip_Select_Direction = 0; // Set CS as output
    SPI1_Init();       // Initializes SPI module

    //
    // Configure TIMER0 interrupts
    //
    T0CON = 0xC2;      // TIMER0 in 8-bit mode
    TMR0L = 28;        // Load Timer register
    INTCON = 0xA0;     // Enable global and Timer0 interrupts
    for(;)
    {
    }
}
```

Time = (4 × clock period) × Prescaler × (256 – TMR0L)

其中 Prescaler 是选定的分频器值，TMR0L 是加载到定时器寄存器 TMR0L 中的值，用于在每个 Time 周期生成定时器中断。在我们的应用中，时钟频率为 8 MHz，即时钟周期 = 0.125 µs，Time = 909 µs。选择分频器值为 8，加载到 TMR0L 中的数值可按以下方式计算：

TMR0L = 256 – Time / (4 * clockperiod * prescaler)

TMR0L = 256 - 909 / (4 * 0.125 * 8) = 28

因此，TMR0L 应加载 28。然后可按以下方式找到应加载到 TMR0 控制寄存器 T0CON 的值：

![](img/1211a917271e756b4192a7e17be95088_226_0.png)

因此，T0CON 寄存器应加载十六进制值 0xC2。接下来要配置的寄存器是中断控制寄存器 INTCON：

![](img/1211a917271e756b4192a7e17be95088_226_1.png)

将不关心项（X）视为 0，因此应加载到寄存器 INTCON 的十六进制值为 0xA0。

图 6.31 显示了新波形，纵轴为每格 1 V，横轴为每格 5 ms。显然，该波形具有指定的 10 ms 周期。

![](img/1211a917271e756b4192a7e17be95088_226_2.png)

图 6.31：生成的波形。

## MPLAB XC8

程序的 MPLAB XC8 版本（XC8-WAVE2.C）如图 6.32 所示。MPLAB XC8 编译器支持以下 SPI 函数（“x”为 1 或 2，表示多 SPI 处理器中的 SPI 模块编号。在单 SPI 处理器中，“x”可以省略）：

- OpenSPIx：初始化 SPIx 模块以进行 SPI 通信。此函数接受以下三个参数：
  - sync_mode
    - SPI_FOSC_4：主模式，时钟 = FOSC/4
    - SPI_FOSC_16：主模式，时钟 = FOSC/16
    - SPI_FOSC_64：主模式，时钟 = FOSC/64
    - SPI_FOSC_TMR2：主模式，时钟 = TMR2 输出/2
    - SLV_SSON：从模式，/SS 引脚控制已启用
    - SLV_SSOFF：从模式，/SS 引脚控制已禁用
  - bus_mode
    - MODE_00：SPI 总线模式 0,0 的设置（时钟空闲低电平，上升沿发送）
    - MODE_01：SPI 总线模式 0,1 的设置（时钟空闲低电平，下降沿发送）
    - MODE_10：SPI 总线模式 1,0 的设置（时钟空闲高电平，下降沿发送）
    - MODE_11：SPI 总线模式 1,1 的设置（时钟空闲高电平，上升沿发送）
  - smp_phase
    - SMPEND：在数据输出结束时采样输入数据
    - SMPMID：在数据输出中间采样输入数据
- CloseSPIx：此函数禁用 SPIx 模块
- DataRdySPIx：此函数确定 SPIx 缓冲区中是否有新值可用。如果没有数据，函数返回 0；如果有数据，返回 1
- getcSPIx：此函数从 SPIx 总线读取一个字节
- getsSPIx：此函数从 SPIx 总线读取一个字符串
- putcSPIx：此函数向 SPIx 总线写入一个字节
- putsSPIx：此函数向 SPIx 总线写入一个字符串
- ReadSPIx：此函数从 SPIx 总线读取一个字节
- WriteSPIx：此函数向 SPIx 总线写入一个字节

请注意，在 MPLAB XC8 版本中，SPI 信号 SCK 和 SDO 必须配置为输出。SPI 总线使用 OpenSPI 函数初始化。数据使用 WriteSPI 函数发送到 SPI 总线。程序的其余部分与 mikroC Pro for PIC 版本相同。

## 锯齿波形生成

本项目展示了如何使用微控制器生成具有指定频率的锯齿波形。所使用的微控制器是 PIC18F45K22，配合 8 MHz 晶振。

生成的锯齿波形由 0 到 +5 V 的 11 个步骤组成，频率为 100 Hz（周期为 10 ms）。

使用 MCP4921 DAC 芯片将生成的信号转换为模拟信号。这是一个 12 位转换器，通过 SPI 总线信号进行控制。

此程序使用 Timer0 中断以指定频率生成波形。

Programmer: Dogan Ibrahim
Date: September 2013
File: XC8-WAVE2.C

```
#include <xc.h>
#include <plib/spi.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

// DAC module connections
#define Chip_Select PORTCbits.RC0
#define Chip_Select_Direction TRISCbits.TRISC0
// End DAC module connections

// SPI bus directions
#define SCK_Direction TRISCbits.TRISC3
#define SDO_Direction TRISCbits.TRISC5
// End of SPI bus direction directions

float Sample = 0.0;

// This function sends 12 bits digital data to the DAC. The data is passed through the
// function argument called "value"
void DAC(unsigned int value)
{
    char temp;

    Chip_Select = 0;    // Enable DAC chip

    // Send High Byte
    temp = (value >> 8) & 0x0F;    // Store bits 8:11 to temp
    temp |= 0x30;    // Define DAC setting (choose 1x gain)
```

图 6.32：MPLAB XC8 程序清单。

```
WriteSPI1(temp);             // Send high byte via SPI
// Send Low Byte
temp = value;                // Store bits 0:7 to temp
WriteSPI1(temp);             // Send low byte via SPI
Chip_Select = 1;             // Disable DAC chip
}

// Timer interrupt service routine. Program jumps here at every 909 µs
void interrupt isr (void)
{
    unsigned int DAC_Value;

    TMR0L = 28;              // Reload timer register
    INTCONbits.TMR0IF = 0;   // Clear timer interrupt flag

    // Generate the Sawtooth waveform

    DAC_Value = (unsigned int)(Sample * 4095);
    DAC(DAC_Value);          // Send to DAC converter
    Sample = Sample + 0.1;   // Next sample
    if(Sample > 1.0)Sample = 0.0;
}

void main()
{
    ANSELC = 0;
    Chip_Select_Direction = 0;
    SCK_Direction = 0;
    SDO_Direction = 0;

    Chip_Select = 1;         // Disable DAC
    OpenSPI1(SPI_FOSC_4, MODE_00, SMPMID); // Initialize SPI module

    // Configure TIMER0 interrupts

    T0CON = 0xC2;             // TIMER0 in 8-bit mode
    TMR0L = 28;              // Load Timer register
    INTCON = 0xA0;           // Enable global and Timer0 interrupts
    for(;;)                  // Wait for interrupts
    {
    }
}
```

### 图 6.32 续





## 生成三角波形

在本项目部分中，我们将生成具有以下规格的三角波形：

| 输出电压 | 0 至 +5 V |
| 频率 | 100 Hz（周期：10 ms） |
| 步长 | 0.1 ms |

项目的电路图如图 6.25 所示。由于所需周期为 10 ms，波形的上升和下降部分各为 454 µs。因此应加载到定时器寄存器的值应更改为

```
TMR0L = 256 - Time / (4 * clockperiod * prescaler)

or

TMR0L = 256 - 454 / (4 * 0.125 * 8) = 142
```

图 6.33 显示了程序清单（MIKROC-WAVE3.C）。中断服务程序代码也已更改以生成所需的三角波形。

生成的波形如图 6.34 所示，使用 PGSCU250 PC 示波器。垂直轴为每格 1 V，水平轴为每格 5 ms。

## 生成任意波形

在本项目部分中，我们将生成一个任意波形。将绘制波形的一个周期，并提取波形在不同点的值并加载到查找表中。程序将在适当的时间输出数据点以生成所需的波形。

要生成的波形的一个周期形状如图 6.35 所示。假设所需周期为 20 ms（50 Hz）。

## 三角波形生成

本项目展示了如何使用微控制器生成具有指定频率的三角波形。使用 PIC18F45K22 微控制器，配合 8 MHz 晶振。

生成的三角波形由从 0V 到 +5V 的 11 个上升步和 11 个下降步组成，频率为 100 Hz（周期 10 ms，5 ms 上升和 5 ms 下降）。

使用 MCP4921 DAC 芯片将生成的信号转换为模拟信号。这是一个由 SPI 总线信号控制的 12 位转换器。

此版本的程序使用 Timer0 中断以指定频率生成波形。

程序员：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-WAVE3.C

```
// DAC module connections
sbit Chip_Select at RC0_bit;
sbit Chip_Select_Direction at TRISC0_bit;
// End DAC module connections

float Sample = 0.0, Inc = 0.1;

//
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called "value"
//
void DAC(unsigned int value)
{
 char temp;

 Chip_Select = 0; // Enable DAC chip

 // Send High Byte
temp = (value >> 8) & 0x0F; // Store bits 8:11 to temp
temp |= 0x30; // Define DAC setting (choose 1x gain)
SPI1_Write(temp); // Send high byte via SPI

 // Send Low Byte
temp = value; // Store bits 0:7 to temp
SPI1_Write(temp); // Send low byte via SPI

 Chip_Select = 1; // Disable DAC chip
}
//
```

图 6.33：mikroC Pro for the PIC 程序清单。

```
// Timer interrupt service routine. Program jumps here at every 10 ms
//
void interrupt (void)
{
    unsigned int DAC_Value;
    TMR0L = 142;    // Reload timer register
    INTCON.TMR0IF = 0;    // Clear timer interrupt flag
    //
    // Generate the Triangle waveform
    //
    DAC_Value = Sample * 4095;
    DAC(DAC_Value);    // Send to DAC converter
    Sample = Sample + Inc;    // Next sample
    if(Sample > 1.0 || Sample < 0)
    {
        Inc = -Inc;
        Sample = Sample + Inc;
    }
}
```

```
void main()
{
    ANSELC = 0;    // Configure PORTC as digital
    Chip_Select = 1;    // Disable DAC
    Chip_Select_Direction = 0;    // Set CS as output
    SPI1_Init();    // Initialize SPI module
    //
    // Configure TIMER0 interrupts
    //
    T0CON = 0x02;    // TIMER0 in 8-bit mode
    TMR0L = 142;    // Load Timer register
    INTCON = 0xA0;    // Enable global and Timer0 interrupts
    for(;;)
    {
        // Wait for interrupts
    }
}
```

### 图 6.33（续）

![](img/1211a917271e756b4192a7e17be95088_232_0.png)

### 图 6.34：生成的三角波形。

![](img/1211a917271e756b4192a7e17be95088_233_0.png)

### 图 6.35：要生成的波形。

波形取以下值：

| 时间 (ms) | 幅度 (V) | 时间 (ms) | 幅度 (V) |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 11 | 5.000 |
| 1 | 0.625 | 12 | 5.000 |
| 2 | 1.250 | 13 | 4.364 |
| 3 | 1.875 | 14 | 3.750 |
| 4 | 2.500 | 15 | 3.125 |
| 5 | 3.125 | 16 | 2.500 |
| 6 | 3.750 | 17 | 1.875 |
| 7 | 4.375 | 18 | 1.250 |
| 8 | 5.000 | 19 | 0.625 |
| 9 | 5.000 | 20 | 0 |
| 10 | 5.000 | | |

项目的电路图如图 6.25 所示。由于所需周期为 20 ms，每个采样时间为 1 ms。应加载到定时器寄存器的值计算如下：

```
TMR0L = 256 - \frac{Time}{4 * clockperiod * prescaler}

or

TMR0L = 256 - \frac{1000}{4 * 0.125 * 8} = 6
```

图 6.36 显示了 mikroC Pro for PIC 程序清单（名为 MIKROC-WAVE4.C）。在程序开头，波形点存储在名为 Waveform 的浮点数组中，并使用名为 Sample 的指针对该数组进行索引。定时器配置为每毫秒产生一次中断。在定时器中断服务程序内部，将波形样本发送到 DAC，并递增指针 Sample 以准备下一个样本。程序的其余部分与前一个项目相同。

## 任意波形生成

本项目展示了如何使用微控制器生成具有指定频率的任意波形。使用 PIC18F45K22 微控制器，配合 8 MHz 晶振。

首先绘制生成的波形，提取波形点并存储在浮点数组中。在此示例中，Waveform 的周期为 20 ms，使用 20 个 Waveform 点定义。

使用 MCP4921 DAC 芯片将生成的信号转换为模拟信号。这是一个由 SPI 总线信号控制的 12 位转换器。

此版本的程序使用 Timer0 中断以指定频率生成波形。

程序员：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-WAVE4.C

```
/* DAC module connections
sbit Chip_Select at RC0_bit;
sbit Chip_Select_Direction at TRISC0_bit;
// End DAC module connections

unsigned char Sample = 0;
//
// Store the waveform points in an array
//
float Waveform[] = {0, 0.625, 1.250, 1.875, 2.5, 3.125, 3.750, 4.375, 5, 5,
5, 5, 5, 4.375, 3.750, 3.125, 2.5, 1.875, 1.250, 0.625};
//
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called "value"
//
void DAC(unsigned int value)
{
    char temp;

    Chip_Select = 0; // Enable DAC chip

    // Send High Byte
    temp = (value >> 8) & 0x0F; // Store bits 8:11 to temp
    temp |= 0x30; // Define DAC setting (choose 1x gain)
    SPI1_Write(temp); // Send high byte via SPI

    // Send Low Byte
    temp = value; // Store bits 0:7 to temp
```

图 6.36：mikroC Pro for PIC 程序清单。

```
SPI1_Write(temp);       // Send low byte via SPI
Chip_Select = 1;        // Disable DAC chip
}
```

图 6.36（续）

图 6.37 显示了程序生成的波形。在此，垂直轴为每格 1 V，水平轴为每格 5 ms。

## 生成正弦波形

在本项目部分中，我们将了解如何使用内置三角函数 sin 生成低频正弦波，然后将输出发送到 DAC。





![](img/1211a917271e756b4192a7e17be95088_236_0.png)

## 图 6.37：生成的波形。

生成的正弦波幅值为 2 V，频率为 50 Hz，偏移量为 2.5 V。

该项目的电路图如图 6.25 所示，DAC 连接到 PIC18F45K22 微控制器的 PORTC。

要生成的正弦波频率为 50 Hz。该波的周期为 20 ms，即 20,000 µs。假设正弦波包含 100 个采样点，则每个采样点应以 20,000/100 = 200 µs 的间隔输出。因此，我们将配置 Timer0 每隔 200 µs 产生一次中断，并在中断服务程序内输出一个新的正弦波采样点。采样点的值将使用编译器的三角函数 sin 进行计算。

sin 函数的格式如下：

```
sin((2π × Count) / T)
```

其中 T 是波形的周期，等于 100 个采样点。Count 是一个变量，范围从 0 到 100，每次发生定时器中断时在中断服务程序内递增 1。因此，正弦波被分为 100 个采样点，每个采样点以 200 µs 输出。上述公式可改写为：

```
sin (0.0628 × Count)
```

要求波形幅值为 2 V。在参考电压为 ±5 V 且使用 12 位 DAC 转换器（0–4095 个量化电平）的情况下，2 V 等于十进制数 1638。因此，我们将在每个采样点将正弦函数乘以幅值，得到

```
1638 * sin (0.0628 × Count)
```

本项目使用的 D/A 转换器为单极性，无法输出负值。因此，在正弦波中添加一个偏移量将其移位，使其始终为正。偏移量应大于正弦波最大负值的绝对值，当上述 sin 函数等于 1 时，该值为 1638。在本项目中，我们添加了 2.5 V 的偏移量，对应 DAC 输出的十进制值 2048。因此，在每个采样点，我们将计算并向 DAC 输出以下值：

```
2048 + 2457 * sin(0.0628 x Count)
```

为了在每隔 200 µs 产生中断，需要加载到 Timer0 的值如下（分频系数为 8）：

```
TMR0L = 256 - Time / (4 * clockperiod * prescaler)
```

或

```
TMR0L = 256 - 200 / (4 * 0.125 * 8) = 206
```

## mikroC Pro for PIC

图 6.38 显示了 mikroC Pro for PIC 的程序清单（名为 MIKROC-WAVE5.C）。在程序开始处，定义了 DAC 芯片的片选连接。然后，将正弦波幅值设置为 1638，偏移量设置为 2048，并将变量 R 定义为 2π/100。片选方向配置为输出，通过设置 DAC 的片选使能输入禁用 DAC，并初始化 SPI2。使用以下语句在中断服务程序外部离线获取一个周期的正弦波形值。在中断服务程序外部计算这些值的原因是尽量减少中断服务程序内部的时间，以便生成更高频率的正弦波（也可以通过提高时钟频率来生成更高频率的波形。例如，启用时钟 PLL 后，频率可乘以 4 达到 32 MHz）：

```
for(i = 0; i < 100; i++)sin[i] = offset + Amplitude * sin(R * i);
```

主程序随后配置 Timer0 每隔 200 µs 产生一次中断。定时器分频系数取 8，定时器寄存器加载值为 206。主程序随后在无限循环中等待，每当定时器溢出时，处理继续在中断服务程序内进行。

图 6.39 显示了程序生成的波形。从该图可以清楚地看出，生成的正弦波周期为 20 ms，符合设计要求。在此图中，纵轴为每格 1 V，横轴为每格 20 ms。

## 生成正弦波

在本项目中，DAC 连接到微控制器输出，并在 DAC 输出端实时生成一个幅值为 2 V、偏移量为 2.5 V 的 50 Hz 正弦波。

本项目使用 MCP4921 12 位 DAC。该转换器可在 +3.3 V 至 +5 V 范围内工作，典型转换时间为 4.5 ms。DAC 的操作基于标准 SPI 接口。

使用 mikroC Pro for PIC 的三角函数“sin”来计算正弦点。50 Hz 波形的周期 T = 20 ms，即 T = 20,000 us。如果取 100 个点对正弦波进行采样，则每个 Sample 每 200 us 出现一次。因此，我们需要一个定时器中断服务程序，每隔 200 us 产生一次中断，并在该程序内计算一个新的正弦点并将其发送到 DAC。结果是我们将得到一个 50 Hz 正弦波。由于 DAC 是单极性的，我们必须将输出波形移位到高于其最大负值的电平，以便波形始终为正且可由 DAC 输出。

作者：Dogan Ibrahim  
日期：2013 年 9 月  
文件：MIKROC-WAVES.C

```
// DAC module connections
sbit Chip_Select at RC0_bit;
sbit Chip_Select_Direction at TRISC0_bit;
// End DAC module connections

#define T 100        // 100 samples
#define R 0.0628     // 2 * PI/T
#define Amplitude 1638   // 2 V * 4096/5 V
#define offset 2048    // 2.5 * 4096/5 V

unsigned char temp, Count = 0;
float Sample;
unsigned int Value;
float sin[100];

//
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called “value”
//
void DAC(unsigned int value)
{
   char temp;

   Chip_Select = 0;      // Enable DAC chip

   // Send High Byte
   temp = (value >> 8) & 0X0F;    // Store bits 8:11 to temp
   temp |= 0x30; // Define DAC setting (choose 1x gain)
   SPI1_Write(temp); // Send high byte via SPI
   // Send Low Byte
   temp = value; // Store bits 0-7 to temp
   SPI1_Write(temp); // Send low byte via SPI
   Chip_Select = 1; // Disable DAC chip
}

// Timer ISR. Program jumps here at every 200 µs
void interrupt (void)
{
TMR0L = 206; // Reload timer register

// Get sine wave samples and send to DAC
Value = sin[Count]; // Send to DAC converter
DAC(Value);
Count++;
if(Count == 100)Count = 0;
INTCON.TMR0IF = 0; // Clear timer interrupt flag
}

void main()
{
unsigned char i;
ANSELC = 0; // Configure PORTC as digital
Chip_Select = 1; // Disable DAC
Chip_Select_Direction = 0; // Set CS as output
SPI1_Init(); // Initialize SPI module

// Generate the sine wave samples offline and load into an array called sins
for(i = 0; i < 100; ++i)sin[i] = offset + Amplitude * sin(R * i);

// Configure TIMER0 interrupts
TOCON = 0xC2; // TIMER0 in 8-bit mode
TMR0L = 206; // Load Timer register
INTCON = 0xA0; // Enable global and Timer0 interrupts
for(;;)
{
}
}
```

图 6.38：mikroC Pro for PIC 程序清单。

![](img/1211a917271e756b4192a7e17be95088_240_0.png)

请注意，mikroC Pro for PIC 编译器生成的代码大于 2 K，编译图 6.38 中给出的程序需要该编译器的授权完整版。

## MPLAB XC8

图 6.40 显示了 MPLAB XC8 版本的程序（XC8-WAVE5.C）。在本程序中，通过在程序开始处的配置寄存器定义中添加 PLLCFG = ON 来启用 PLL 时钟倍频器。然后将时钟频率 (_XTAL_FREQ) 更改为 32 MHz。为了在每隔 200 µs 产生中断，需要加载到 Timer0 的值计算如下（分频系数为 16）：

```
TMR0L = 256 - Time / (4 * clockperiod * prescaler)
```

或

```
TMR0L = 256 - 200 / (4 * 0.03125 * 16) = 156
```

请注意，时钟频率现在为 32 MHz，其周期为 0.03125 µs。

## 生成方波

方波可能是最容易生成的波形。如果不需要精确频率，则可以形成一个循环来生成方波信号。例如，假设我们希望在引脚 RB0 上生成 1 kHz（周期 = 1 ms）的方波信号 on pin RB0 of

## 生成正弦波

在本项目中，DAC 连接到微控制器输出，并在 DAC 输出端实时生成一个幅值为 2 V、偏移量为 2.5 V 的 50 Hz 正弦波。

本项目使用 MCP4921 12 位 DAC。该转换器可在 +3.3 V 至 +5 V 范围内工作，典型转换时间为 4.5 ms。DAC 的操作基于标准 SPI 接口。

使用 mikroC PRO for PIC 的三角函数“sin”来计算正弦点。50 Hz 波形的周期 T = 20 ms，即 T = 20,000 us。如果取 100 个点对正弦波进行采样，则每个 Sample 每 200 us 出现一次。因此，我们需要一个定时器中断服务程序，每隔 200 us 产生一次中断，并在该程序内计算一个新的正弦点并将其发送到 DAC。结果是我们将得到一个 50 Hz 正弦波。由于 DAC 是单极性的，我们必须将输出波形移位到高于其最大负值的电平，以便波形始终为正且可由 DAC 输出。

作者：Dogan Ibrahim  
日期：2013 年 9 月  
文件：XC8-WAVES.C

```
#include <xc.h>
#include <math.h>
#include <plib/spi.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP, PLLCFG = ON
#define _XTAL_FREQ 32000000
// DAC module connections
#define Chip_Select PORTCbits.RC0
#define Chip_Select_Direction TRISCbits.TRISC0
// End DAC module connections
// SPI connections
#define SCK_Direction TRISCbits.RC3
#define SDO_Direction TRISCbits.RC5
//
#define T 100 // 100 samples
#define R 0.0628 // 2 * PI/T
#define Amplitude 1638 // 2.5V * 4096/5 V
#define offset 2048 //2.5 * 4096/5 V
unsigned char temp, Count = 0;
float Sample;
unsigned int Value;
float sin[100];
```

图 6.40：MPLAB XC8 程序清单。





```c
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called "value"
//
void DAC(unsigned int value)
{
    char temp;

    Chip_Select = 0;        // Enable DAC chip

    // Send High Byte
    temp = (value >> 8) & 0x0F;    // Store bits 8:11 to temp
    temp |= 0x30;        // Define DAC setting (choose 1x gain)
    WriteSPI1(temp);        // Send high byte via SPI

    // Send Low Byte
    temp = value;        // Store bits 0:7 to temp
    WriteSPI1(temp);        // Send low byte via SPI

    Chip_Select = 1;        // Disable DAC chip
}
```

```c
// Timer interrupt service routine. Program jumps here at every 200 us
//
void interrupt isr (void)
{
    TMR0L = 156;        // Reload timer register

    // Get sine wave samples and send to DAC
    //
    Value = (unsigned int)sins[Count];    // Send to DAC converter
    DAC(Value);
    Count++;
    if(Count == 100)Count = 0;
    INTCONbits.TMR0IF = 0;    // Clear timer interrupt flag
}
```

```c
void main()
{
    unsigned char i;

    ANSELC = 0;
    PI_Select_Direction = 0;
    SCK_Direction = 0;
    SDO_Direction = 0;

    Chip_Select = 1;        // Disable DAC
}
```

### 图 6.40 续

```c
OpenSPI1(SPI_FOSC_4, MODE_00, SMPMID);
// Initialize SPI module

//
// Generate the sine wave samples offline and load into an array called sins
//
for(i = 0; i < 100; ++i)sins[i] = offset + Amplitude * sin(R * i);

//
// Configure TIMER0 interrupts
//
T0CON = 0xC3;       // TIMER0 in 8-bit mode
TMR0L = 156;        // Load Timer register
INTCON = 0xA0;      // Enable global and Timer0 interrupts
for(;;)
{                   // Wait for interrupts
}
```

### 图 6.40 续

微控制器具有相等的开启和关闭时间，以下 PDL 显示如何轻松生成该信号：

```
BEGIN
Configure RB0 as digital output
DO FOREVER
    Set RB0 = 1
    Wait 0.5 ms
    Set RB0 = 0
    Wait 0.5 ms
ENDDO
END
```

这段代码的问题是生成的频率不准确，原因有二：首先，内置的延迟函数并非旨在非常准确；其次，循环内其他指令的执行时间未被考虑在内。

如前面的波形生成项目中所述，可以使用定时器中断例程生成准确的方波信号。在 ISR 中，我们只需切换要生成波形的输出引脚即可。以下示例对此进行了说明。在此示例中，从 PIC18F45K22 微控制器的端口引脚 RD0 生成一个频率为 1 kHz（周期 = 1 ms）的方波信号。

所需的 mikroC Pro for PIC 程序清单如图 6.41（MIKROC-WAVE6.C）所示。在主程序中，PORTD 配置为模拟输出，引脚 RD0 配置为输出引脚。Timer0 配置为每 500 µs 产生一次中断。在 ISR 中，切换引脚 RD0，并清除定时器中断标志，以便处理器可以接受进一步的中断。

## 生成方波

在本项目中，生成一个频率为 1 kHz 的方波信号。程序使用定时器中断将信号发送到输出。

Timer0 配置为每 0.5 ms 提供一次中断。在 ISR 内部切换输出引脚，从而生成方波信号。

作者：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-WAVE6.C

```c
#define OUT_PIN LATD.LATD0
//
// Timer ISR. Program jumps here at every 0.5 ms
//
void interrupt (void)
{
    TMR0L = 131; // Reload timer register
    OUT_PIN = ~OUT_PIN; // Toggle the output pin
    INTCON.TMR0IF = 0; // Clear timer interrupt flag
}

void main()
{
    ANSELD = 0; // Configure PORTD as digital
    TRISD = 0;
    OUT_PIN = 0;
    // Configure TIMER0 interrupts
    //
    T0CON = 0xC2; // TIMER0 in 8-bit mode
    TMR0L = 131; // Load Timer register
    INTCON = 0xA0; // Enable global and Timer0 interrupts
    for(;;)
    {
    }
}
```

### 图 6.41：mikroC Pro for PIC 程序清单

![](img/1211a917271e756b4192a7e17be95088_245_0.png)

### 图 6.42：生成的波形。

为了以 500 µs 的间隔向 Timer0 加载值以产生中断，计算方法如下（预分频器为 8）：

```
TMR0L = 256 - \frac{Time}{4 * clockperiod * prescaler}
```

或

```
TMR0L = 256 - \frac{500}{4 * 0.125 * 8} = 131
```

图 6.42 显示了生成的波形。在此图中，纵轴为每格 1 V，横轴为每格 1 ms。

生成方波的另一种准确方法是使用微控制器的 PWM 模块（第 2 章，示例 2.1）。PWM 模块使用微控制器上的 CCP1、CCP2、CCP3 等端口。但不幸的是，此模块不能用于生成周期较大的 PWM 信号，例如 20 ms。使用 PWM 模块的优点是，一旦配置完成，该模块即可独立于中央处理器（CPU）工作，因此 CPU 可以处理其他任务，而 PWM 模块正在运行。

本节给出了一个示例，以展示如何编程 PWM 模块。在此程序中，需要生成一个 20 kHz（周期 = 50 µs）的方波，其开启和关闭时间均为 25 µs。输出信号将在微控制器的引脚 RC2（CCP1）上可用。所需的程序清单如图 6.43（MIKROC-WAVE7.C）所示。PWM 模块配置如下：

要加载到 Timer2 寄存器的值可以按以下方式计算：

PR2 = \frac{PWM period}{TMR2PS * 4 * T_{osc}} - 1

其中 PR2 是要加载到 Timer2 寄存器的值，TMR2PS 是 Timer2 预分频器值，Tosc 是时钟振荡器周期（以秒为单位）。

```c
/********************************************************************
GENERATE SQUARE WAVE
********************************************************************/
In this project a square wave signal with frequency 20 kHz (period 50 us) is generated. The
program uses the built-in PWM module to generate accurate square wave signal.
The output signal is available on pin RC2 (CCP1) of the microcontroller.
Author: Dogan Ibrahim
Date: September 2013
File: MIKROC-WAVE7.C
********************************************************************/
void main()
{
ANSELC = 0; // Configure PORT C as digital
TRISC = 0; // PORT C as output
T2CON = 0b00000101; // Timer 2 with prescaler 4
PR2 = 24; // Load PR2 register of Timer 2
CCPTMRS0 = 0; // Enable PWM
CCPR1L = 0X0C; // Load duty cycle
CCP1CON = 0X2C; // Load duty cycle and enable PWM
for(;;) // Wait here forever
{
}
}
```

### 图 6.43：mikroC Pro for PIC 程序清单。

将数值代入方程，并假设预分频器为 4，振荡器频率为 8 MHz（Tosc = 0.125 µs），PWM 周期为 50 µs，占空比（开启时间）为 25 µs，则得到

PR2 = \frac{50 \times 10^{-6}}{4 \times 4 \times 0.125 \times 10^{-6}} - 1

这将 PR2 得出为 24。

要加载到 PWM 寄存器的 10 位值由以下公式给出（第 2 章）：

CCPR1L : CCP1CON(5 : 4) = \frac{\text{PWM duty cycle}}{\text{TMR2PS} * T_{osc}}

其中高 8 位将加载到寄存器 CCPR1L，两个最低有效位（LSB）将加载到 CCP1CON 的位 4 和 5 中。

或

CCPR1L : CCP1CON(5 : 4) = \frac{25 \times 10^{-6}}{4 \times 0.125 \times 10^{-6}} = 50

该数字的 12 位二进制形式为 "00001100 10"。因此，要加载到 CCP1CON 位 4 和 5 中的值是两个最低有效位，即 "10"。CCP1CON 的位 2 和 3 必须设置为 HIGH 以进行 PWM 操作，位 6 和 7 未使用。因此，CCP1CON 必须设置为（“X”表示不关心）：

XX101100 即十六进制 0x2C

要加载到 CCPR1L 的数字是高 8 位，即 "00001100"，也就是十六进制 0x0C。

![](img/1211a917271e756b4192a7e17be95088_247_0.png)

### 图 6.44：生成的波形。

在程序开始时，PORTC 配置为数字输出端口。然后配置 Timer2 并加载定时器寄存器 PR2 以获得所需周期。PWM 寄存器 CCPR1L 和 CCP1CON 加载占空比（开启时间）并启用 PWM 模块。主程序随后永久等待，PWM 在后台工作以生成所需波形。

图 6.44 显示了生成的波形，其周期正好为 50 µs。在此图中，纵轴为每格 1 V，横轴为每格 10 µs。

该程序的 MPLAB XC8 版本如图 6.45（XC8-WAVE7.C）所示。

```c
/******************************************************************/
GENERATE SQUARE WAVE
/******************************************************************/

In this project a square wave signal with frequency 20 kHz (period 50 µs) is generated. The program uses the built-in PWM module to generate accurate square wave signal.

The output signal is available on pin RC2 (CCP1) of the microcontroller.

Author: Dogan Ibrahim
Date: September 2013
File: XC8-WAVE7.C
/******************************************************************/
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

void main()
{
    ANSELC = 0;               // Configure PORTC as digital
    TRISC = 0;                // PORT C as output

    T2CON = 0b00000101;       // Timer 2 with prescaler 4
    PR2 = 24;                 // Load PR2 register of Timer 2
    CCPTMRS0 = 0;             // Enable PWM
    CCPR1L = 0x0C;            // Load duty cycle
    CCP1CON = 0x2C;           // Load duty cycle and enable PWM

    for(;;)
    {
    } // Wait here forever
}
```

### 图 6.45：MPLAB XC8 程序清单。




## 项目 6.5—超声波人体身高测量

### 项目描述

本项目旨在设计一种基于微控制器的设备，利用超声波技术测量人体身高。在儿童发育阶段，获得正确的身高非常重要。人体身高通常使用身高计来测量。身高计可以是机械式的，也可以是电子式的。大多数身高计是便携式的，尽管它们也可以安装在墙上。机械身高计常用于学校、诊所、医院和医生办公室。

如图 6.46 所示，机械身高计由一把长尺组成，最好垂直安装在墙上，并带有一个可移动的水平片，该水平片放在被测者的头部。然后在尺子上读取与水平片位置对应的身高。使用此类设备，可以测量约 14 至 200 cm 的身高，刻度为 0.1 cm。

在本项目中，我们将了解如何基于超声波原理设计电子身高计。图 6.47 显示了测量系统的框图。基本上，一对超声波换能器（一个发射器 TX 和一个接收器 RX）安装在杆子的顶部，杆子离地面的高度已知，设为 H。待测身高的人站在超声波换能器下方。系统通过 TX 发送超声波信号。该信号击中人的头部并被 RX 接收。通过知道空气中声速和信号返回所需的时间，我们可以计算换能器到人头部的距离。如果将此距离称为 h，则人的身高简单地由差值 H – h 给出。

![](img/1211a917271e756b4192a7e17be95088_249_0.png)

图 6.46：机械身高计。

![](img/1211a917271e756b4192a7e17be95088_250_0.png)

图 6.47：身高测量系统框图。

在本项目中，使用了由 Parallax 制造的 PING))) 超声波换能器对（图 6.48）。该换能器对主要用于距离测量。

### 项目硬件

项目的电路图如图 6.49 所示。PING))) 可用于测量 2 cm 至 3 m 的距离。该设备的规格如下：

- 5 V 供电电压，
- 30 mA 供电电流，
- 40 kHz 工作频率，
- 小尺寸（22 × 46 × 16 mm），
- 仅需一个引脚即可连接到微控制器。

![](img/1211a917271e756b4192a7e17be95088_250_1.png)

图 6.48：PING))) 超声波换能器对。

![](img/1211a917271e756b4192a7e17be95088_251_0.png)

图 6.49：项目电路图。

该设备通过 SIG 引脚连接到微控制器，该引脚既作为输入也作为输出。在图 6.49 中，此 I/O 引脚连接到 PIC18F45K22 微控制器的 RD0 引脚，由 8 MHz 晶体振荡器驱动。PING))) 的引脚布局如图 6.50 所示。PING))) 的操作如下：

该设备通过从 TX 输出发射 40 kHz 的短超声波脉冲，然后监听回声来工作。该脉冲以声速在空气中传播，击中一个

```
BEGIN
    Define the LCD connections
    Define PING))) connection
    Define PORTD as digital
    Configure PORTB as digital
    Initialize LCD
    Send start-up message to the LCD
    Configure Timer0 as 16-bit counter with count time of 1 µs
DO FOREVER
    Send a pulse to the ultrasonic module
    Start timer
    Wait until echo pulse is received
    Calculate the elapsed time
    Divide the time by 2 to find the time to the object
    Calculate the distance to the object
    Calculate the height of the person (H - h)
    Display the height of the person on the LCD
    Wait 1 s
ENDDO
END
```

图 6.51：项目的 PDL。

对象，然后反弹并被 RX 传感器接收。PING))) 向微控制器提供一个输出脉冲，该脉冲在检测到回声时终止，因此，该脉冲的宽度与到目标的距离成正比。

一个连接到 PORTB 的 LCD 用于显示人的身高。

### 项目 PDL

项目的 PDL 如图 6.51 所示。微控制器的 Timer0 配置为在 16 位模式下作为计数器运行，使用分频系数为 2 的预分频器将计数时间设置为 1 µs，其中，时钟周期为 0.125 µs 时，计数时间由以下公式给出

计数时间 = 4 x 0.125 x 预分频器 = 4 x 0.125 x 2 = 1 µs。

对于预分频器为 2，寄存器 T0CON 的低 2 位必须加载为“00”。

假设总测量时间为 Tm，则到对象的距离 h 将为（假设空气中声速为 340 m/s，即 34 cm/ms，或 0.034 cm/µs）：

T = Tm/2           (到对象的时间 T，单位为微秒)
h = 0.034 * T      (距离 = 速度 × 时间，其中 h 的单位为 cm)

其中 T 是信号击中对象后返回所需的时间。Tm 是 Timer0 测量的总时间（微秒）。上述方程中的距离 h 单位为厘米，时间 T 单位为微秒。

上述操作需要浮点运算。相反，我们可以使用长整数运算以较好的精度计算身高，方法如下：

h = 34 * T/1000

其中 T 是长整数。

假设 PING))) 设备安装在高度为 H 厘米的杆子上，人的身高简单地由以下公式给出

人的身高 = H – h

身高在 LCD 上显示。1 s 后，上述过程重复。

### 项目程序

### mikroC Pro for PIC

PIC 的 mikroC Pro 程序名为 MIKROC-HEIGHT.C，如图 6.52 所示。在主程序开始时，定义了 LCD 和超声波模块的连接，并将 PORTB 和 PORTD 配置为数字 I/O 端口。然后，初始化 LCD，并在 LCD 上显示标题“HEIGHT”2 s。配置计时器寄存器 T0CON，使 TIMER0 以 1 µs 的计数速率在 16 位计数器模式下运行。Timer0 预分频器设置为 2。

身高计算在使用 for 循环形成的无限循环内进行。在该循环内，清除计数器，向超声波模块发送脉冲，启动计数器，程序等待直到接收到回声信号。当接收到回声信号时，停止计数器，读取总经过时间并存储在变量 Tm 中。然后，计算人的身高并存储在变量 Person_Height 中。将此数字转换为变量 Txt 中的字符串，并在 LCD 上显示。程序在延迟 1 s 后重复。例如，如果人的身高为 150 cm，则按以下格式显示：

```
Height (cm)
150
```

图 6.52 给出的程序可以通过以下修改进行改进：

- 身高计算可以使用浮点运算来获得更准确的结果。
- 该程序假设空气中声速固定为 340 m/s。实际上，空气中声速取决于多种因素，如环境温度，以及较小程度的大气压力和相对湿度。可以向项目添加温度传感器，以获得更准确的声速结果。

### 超声波人体身高测量

在本项目中，测量人的身高并在 LCD 上显示。该项目使用 PING))) 超声波距离测量换能器对，连接到 PIC18F45K22 微控制器的 RD0 引脚，由 8 MHz 晶体振荡器驱动。

LCD 连接到微控制器的 PORTB。

该程序假设换能器对安装在离人站立地面 200 cm 处的杆子上。

作者：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-HEIGHT.C

```
/* LCD module connections
sbit LCD_RS at LATB4_bit;
sbit LCD_EN at LATB5_bit;
sbit LCD_D4 at LATB0_bit;
sbit LCD_D5 at LATB1_bit;
sbit LCD_D6 at LATB2_bit;
sbit LCD_D7 at LATB3_bit;
sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

// Ultrasonic module connection
sbit Ultrasonic_R at RD0_bit;
sbit Ultrasonic_Direction at TRISD0_bit;
// End of Ultrasonic module connections

#define Pole_Height 200

void main()
{
  unsigned long Tm;
  unsigned char T1, Th;
  unsigned int h, Person_Height;
  char Txt[7];

  ANSELB = 0;       // Configure PORTB as digital
  ANSELD = 0;       // Configure PORTD as digital

  Lcd_Init();       // Initialize LCD
}
```

图 6.52：mikroC Pro for PIC 程序清单。




```c
Lcd_Cmd(_LCD_CURSOR_OFF);       // Disable cursor
Lcd_Out(1,1,"HEIGHT");        // Display heading
Delay_Ms(2000);               // Wait 2 s
//
// Configure Timer 0 as a counter to operate in 16-bit mode with 1 ms
// count time. The prescaler is set to 2. The timer is stopped at this point.
//
T0CON = 0x00;
//
// Start of program loop
// Send a pulse, start timer, get echo, stop timer, calculate distance and display
// for(;;)
{
    Ultrasonic_Direction = 0;     // RD0 in output mode
    TMR0H = 0;                    // Clear high byte of timer
    TMR0L = 0;                    // Clear low byte of timer

    Ultrasonic = 0;
    Delay_us(5);
    Ultrasonic = 1;               // Send a PULSE to Ultrasonic module
    Delay_us(5);
    Ultrasonic = 0;
    Ultrasonic_Direction = 1;     // RD0 in input mode
    while(Ultrasonic == 0);       // Wait until echo is received
    T0CON.TMR0ON = 1;             // Start Timer0
    while(Ultrasonic == 1);
    T0CON.TMR0ON = 0;             // Stop Timer0
    Th = TMR0H;                  // Read timer low byte
    Tl = TMR0L;                  // Read timer high byte
    Tm = Th * 256 + Tl;          // Timer as 16 bit value
    //
    // Now find the distance to person's head
    Tm = Tm/2;                       // Tm is half the time
    Tm = 34 * Tm;
    Tm = Tm / 1000;                // Divide by 1000
    h = (unsigned int)Tm;          // h is the distance to person's head
    Person_Height = Pole_Height - h; // Person's height
    //
    // Now display the height
    IntToStr(Person_Height, Txt);    // Convert into string to display
    Lcd_Cmd(_LCD_CLEAR);           // Clear LCD
    Lcd_Out(1,1,"Height (cm)");    // Display heading
    Lcd_Out(2,1, Txt);             // Display the height
    Delay_Ms(1000);                // Wait 1 s
}
}
```

## 超声波人体身高测量

在本项目中，将测得的人体身高并在LCD上显示。该项目使用PING)))超声波测距换能器对，连接到PIC18F45K22微控制器的RD0引脚，由8 MHz晶振驱动。

LCD与微控制器的连接如下：

| 微控制器 | LCD |
|---|---|
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | E |
| RB5 | RS |
| RB6 | RW |

该程序假设换能器对安装在一个人站立地面以上200 cm的杆子上。

作者：Dogan Ibrahim
日期：2013年9月
文件：XC8-HEIGHT.C

```c
#include <xc.h>
#include <plib/xlcd.h>
#include <stdlib.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

// Ultrasonic module connection
#define Ultrasonic PORTDbits.RD0
#define Ultrasonic_Direction TRISDbits.TRISD0
// End of Ultrasonic module connections

#define Pole_Height 200

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}

// This function creates 18 cycles delay for the xlcd library
//
// void DelayFor18TCY( void )
// {
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    return;
}

// This function creates 15 ms delay for the xlcd library
//
// void DelayPORXLCD( void )
// {
    __delay_ms(15);
    return;
}

// This function creates 5 ms delay for the xlcd library
//
// void DelayXLCD( void )
// {
    __delay_ms(5);
    return;
}

// This function clears the screen
//
// void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}

// This function moves the cursor to position row,column
//
// void LCD_Move(unsigned char row, unsigned char column)
{
    char ddaddr = 40 * (row-1) + column;

    while(BusyXLCD());
    SetDDRamAddr(ddaddr);
}

void main()
{
    unsigned long Tm;
    unsigned char Tl, Th;
    unsigned int n, Person_Height;
    char Txt[10];

    ANSELB = 0;       // Configure PORTB as digital
    ANSELD = 0;       // Configure PORTD as digital

    OpenXLCD(FOUR_BIT & LINES_5X7); // Initialize LCD

    while(BusyXLCD());    // Wait if the LCD is busy
    WriteCmdXLCD(DON);    // Turn Display ON
    while(BusyXLCD());    // Wait if the LCD is busy
    WriteCmdXLCD(0x06);   // Move cursor right
    while(BusyXLCD());    // Wait if the LCD is busy
    Delay_Seconds(2);     // 2 sec delay
    LCD_Clear();          // Clear display
    //
    // Configure Timer 0 as a counter to operate in 16-bit mode with 1 ms
    // count time. The prescaler is set to 2. The timer is stopped at this point.
    //
    T0CON = 0x00;
    //
    // Start of program loop
    // Send a pulse, start timer, get echo, stop timer, calculate distance and display
    //
    for(;;)
    {
        Ultrasonic_Direction = 0;   // RD0 in output mode
        TMR0H = 0;      // Clear high byte of timer
        TMR0L = 0;      // Clear low byte of timer

        Ultrasonic = 0;
        Delay_us(3);
        Ultrasonic = 1;
        Delay_us(5);
        Ultrasonic = 0;

        Ultrasonic_Direction = 1;   // RD0 in input mode
        while(Ultrasonic == 0);     // Wait until echo is received
        T0CONbits.TMR0ON = 1;       // Start Timer0
        while(Ultrasonic == 1);
        T0CONbits.TMR0ON = 0;       // Stop Timer0
        Tl = TMR0L;     // Read timer low byte
        Th = TMR0H; // Read timer high byte
        Tm = Th * 256 + Tl; // Timer as 16 bit value
        //
        // Now find the distance to person's head
        Tm = Tm / 2; // Tm is half the time
        Tm = 34 * Tm;
        Tm = Tm/1000; // Divide by 1000
        h = (unsigned int)Tm; // h is the distance to person's head
        Person_Height = Pole_Height - h; // Person's height
        //
        // Now display the height
        //
        itoa(Txt, Person_Height, 10); // Convert into string to display
        LCD_Clear(); // Clear LCD
        LCD_Move(1,1);
        printf(LCD_PutChar("Height (cm)")); // Display heading
        LCD_Move(2,1);
        putsXLCD(Txt); // Display the height
        Delay_Seconds(1); // Wait 1 s
    }
}
```

图6.53：MPLAB XC8程序清单。

图6.53（续）

干燥空气中声速的温度依赖关系由以下公式给出

Speed = 331.4 + 0.6Tc.

其中速度单位为米/秒，Tc为环境温度（摄氏度）。在15 °C时，声速接近340 m/s。

### MPLAB XC8

MPLAB XC8程序名为XC8-HEIGHT.C，如图6.53所示。请注意，尽管LCD连接到微控制器的PORTB，但以下引脚连接与图6.49不同：

- RB4连接到LCD的E引脚。
- RB5连接到LCD的RS引脚。
- RB6连接到LCD的RW引脚。

## 项目6.6——微型电子琴

### 项目描述

本项目旨在设计一种基于微控制器的微型电子琴，使用带有16个键的4×4键盘产生一个八度音阶内的音乐音符。图6.54显示了项目的框图。

![](img/1211a917271e756b4192a7e17be95088_260_0.png)

图6.54：项目框图。

![](img/1211a917271e756b4192a7e17be95088_260_1.png)

图6.55：项目电路图。

```
BEGIN
   Store musical notes in a table
   Configure PORTE as digital
   Configure PORTC as digital
   Initialize Keypad library
   Initialize Sound library
DO FOREVER
   Get the code of the key pressed
   IF this is a valid key code (< 13)
      Play the note corresponding to this note
   ENDIF
ENDDO
END
```

图6.56：项目的PDL。

音乐音符在键盘上的配置如下：

C4   D4   E4   F4
G4   A4   B4   C5
C4#  D4#  F4#  G4#
A4#

音符的频率如下

| 音符 | C4 | C4# | D4 | D4# | E4 | F4 | F4# | G4 | G4# | A4 | A4# | B4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Hz | 261.63 | 277.18 | 293.66 | 311.13 | 329.63 | 349.23 | 370 | 392 | 415.3 | 440 | 466.16 | 493.88 |

### 项目硬件

项目的电路图如图6.55所示。键盘连接到微控制器的PORTC。蜂鸣器连接到端口引脚RE1。

### 项目PDL

项目的PDL如图6.56所示。

### 项目程序

mikroC Pro for PIC

mikroC Pro for PIC的程序清单如图6.57所示（MIKROC-MUSIC.C）。该程序非常简单。音符存储在名为Notes的数组中。程序初始化键盘库和声音库。然后，形成一个无限循环，并



## 微型电子琴

在本项目中，一个 4 x 4 键盘连接到 PIC18F45K22 微控制器的 PORTC。蜂鸣器连接到端口引脚 RE1。键盘的组织方式是按下一个键会播放一个音符。键盘上的音符组织如下：

| C4 | D4 | E4 | F4 |
|---|---|---|---|
| G4 | A4 | B4 | C5 |
| C#4 | D#4 | F#4 | G#4 |
| A4# | | | |

```
Author: Dogan Ibrahim
Date: September 2013
File: MIKROC-MUSIC.C
```

```
//******************************************************************/
// Keypad module connections
char keypadPort at PORTC;
// End of keypad module connections
//
//
// Start of MAIN program
//
void main()
{
unsigned char MyKey;
unsigned Notes[] = {0,262,294,330,349,392,440,494,524,277,311,370,415,466};
ANSELE = 0; // Configure PORTE as digital
ANSELC = 0; // Configure PORTC as digital
TRISC = 0xF0; // RC4-RC7 are inputs
Keypad_Init(); // Initialize keypad library
Sound_Init(&PORTB, 1); // Initialize sound library
// Program loop
//
for(;) // Endless loop
{
do
MyKey = Keypad_Key_Press(); // Get code of pressed key
while(!MyKey);
if(MyKey <= 13)Sound_Play(Notes[MyKey], 100); // Play the note
}
}
```

图 6.57: mikroC Pro for PIC 程序清单。

在此循环中，确定按下键的代码，并将其用作 Notes 数组的索引，以播放对应按键的音符。按下键时，音符播放最短为 100 ms。有效键码范围为 1 到 13，代码大于 13 的键不会播放。

## 项目 6.7—带 LCD 显示器的频率计

### 项目描述

在本项目中，我们探讨带 LCD 显示器的简单频率计的设计。

测量外部信号频率基本上有两种方法。

### 方法 I

这可能是最简单的方法。要测量频率的信号连接到微控制器计数器（定时器）的时钟输入。计数器在已知时间窗口内启用，并读取总计数。由于每个计数对应外部信号的一个时钟脉冲，我们可以轻松确定其频率。例如，假设时间窗口设置为 1 s，且计数器在 1 s 结束时达到 1000，则信号频率为 1 kHz。因此，我们可以直接将计数器值显示为信号的频率（单位：赫兹）。这样，使用 16 位计数器，我们可以测量高达 65,535 Hz 的频率。如果使用 32 位计数器，可测量的最大频率将为 4,294,967,295 Hz。对于高频测量，我们实际上可以使用 16 位计数器，并在每次计数器溢出（65535–0）时递增一个变量。然后可以通过将该变量乘以 65536 并加上当前计数器读数来得到总计数。

使用 1 s 时间窗口的好处是，我们可以通过简单读取计数器值来直接以赫兹显示频率。这也意味着测量分辨率为 1 Hz，对于大多数测量来说是可接受的。将时间窗口增加到 10 s 会将分辨率提高到 0.1 Hz。另一方面，将时间窗口减小到 0.1 s 会将分辨率降低到 10 Hz。图 6.58 说明了这种方法。

### 方法 II

在此方法中，测量信号两个或多个连续沿之间的时间。然后可以轻松计算周期和频率。一旦检测到信号的前沿，计数器（定时器）即开始计数。当检测到下一个前沿时，计数器停止。然后可以轻松计算经过的时间，从而得到信号的周期和频率。例如，假设计数器配置为使用内部时钟以 1 µs 的速率计数，如果两个沿之间的经过时间为 1000 µs，则信号周期为 1 ms（1 kHz）。测量精度取决于内部时钟的精度和外部信号的频率稳定性。为了提高精度，有时会采集超过两个信号沿。

![](img/1211a917271e756b4192a7e17be95088_263_0.png)

图 6.58: 频率测量—方法 I。

![](img/1211a917271e756b4192a7e17be95088_264_0.png)

图 6.59: 项目电路图。

在本项目中，将通过设计频率计系统来说明方法 I 的使用。

### 使用方法 I

图 6.59 显示了项目的电路图。在此设计中，Timer0 以 16 位计数器模式使用。要测量频率的外部信号施加到 Timer0 时钟输入 T0CKI (RA4)。LCD 连接到微控制器的 PORTB，与之前的 LCD 项目一样。

Timer1 用于创建 1 s 时间窗口。由于微控制器时钟频率较高，无法使用 Timer1 生成 1 s 延迟。相反，定时器配置为每 250 ms 产生一个中断，当产生 4 个中断时，假设已过去 1 s。

```
BEGIN
Configure PORTA and PORTB as digital
Configure RA4 (T0CKI) as input
Initialize LCD
DO FOREVER
    Clear Timer0 registers
    Load Timer1 registers for 250 ms interrupt
    Clear Overflow and Carry
    Enable Overflow and Timer1
    Wait until 1 s elapsed (Cnt = 4)
    Stop Timer0 and Timer1
    Calculate Timer0 count
    Convert count into string
    Clear Display
    Display heading "Frequency (Hz)"
    Display the frequency
    Wait 1 s
ENDDO
END
```

图 6.60: 项目的 PDL。

假设分频器设置为 8，要加载到 Timer1 寄存器以在 250 ms（250,000 µs）间隔产生中断的值，可根据以下公式计算：

TMR0L = 65536 - Time / (4 * clockperiod * prescaler)

or

TMR0L = 65536 - 250000 / (4 * 0.125 * 8) = 3036

十进制 3036 等同于十六进制 0x0BDC。因此，TMR0H = 0x0B 且 TMR0L = 0xDC。

### 项目 PDL

项目 PDL 如图 6.60 所示。

### 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 6.61 (MIKROC-FREQ1.C) 所示。在程序开始时，PORTA 和 PORTB 配置为数字模式。RA4 配置为输入，LCD 已初始化，光标已禁用。

## 频率计

本项目是一个频率计。要测量频率的信号施加到 PIC18F45K22 微控制器的引脚 RA4 (T0CKI)，该微控制器使用 8 MHz 晶体振荡器工作。该项目测量频率并在 LCD 上以 Hz 显示。

测量分辨率为 1 Hz。该项目可以测量从 1 Hz 到几 MHz 的频率。

该项目使用 2 个定时器，TIMER0 和 TIMER1。TIMER1 用于打开宽度为 1 s 的时间窗口。在此期间，外部信号的脉冲递增计数器。1 s 结束时，两个定时器都停止。TIMER0 中的计数直接以 Hz 给出频率。

两个定时器都产生中断以提高精度。TIMER0 使用一个名为“Overflow”的变量来查找它溢出了多少次（如果有）。此变量用于计算总计数。TIMER1 每 250 ms 中断一次，并在每次中断时递增名为 Cnt 的变量。当 Cnt = 4 时，假设已过去 1 s。

程序员：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-FREQ01.C

```
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define PULSE PORTA.RA4

unsigned int Overflow;
unsigned char Cnt;
// Timer interrupt service routineProgram jumps here at every 10 ms
//
void interrupt (void)
{
if((INTCON.TMR0IF == 1))
{
    // Increment Overflow count
    INTCON.TMR0IF = 0;    // Clear Timer0 interrupt flag
}
if(PIR1.TMR1IF == 1)
{
    // Reload timer register
    TMR1H = 0x0B;
    TMR1L = 0x0DC;
    Cnt++;
    PIR1.TMR1IF = 0;    // Clear Timer1 interrupt flag
}
}

void main()
{
    unsigned char Txt[11];
    unsigned long Elapsed;
    unsigned char b_Byte, H_Byte;

    ANSELA = 0;    // Configure PORTA as digital
    ANSELB = 0;
    TRISA.RA4 = 1;    // RA4 is input
    Lcd_Init();    // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF);    // Disable cursor

// Configure TIMER0 for 16-bit mode, no prescaler, clock provided by external
// signal into pin TOCKI. Timer is not started here
//
    TOCON = 0x28;    // TIMER0 16-bit,no prescaler,TOCKI clk

// Configure Timer1 for 250 ms Overflow. Timer1 is not started here
//
    T1CON = 0x36;

    PIE1 = 0x01;    // Enable TIMER1 interrupts
    PIR1.TMR1IF = 0;    // Clear TIMER1 interrupt flag
    INTCON = 0xE0;    // Enable TIMER0 and TIMER1 interrupts

for(;;)
{    // Wait for interrupts
    TMR0H = 0;    // Clear Timer0 registers
    TMR0L = 0;
    TMR1H = 0x0B;    // Load Timer1 registers
    TMR1L = 0x0DC;
    //
    Overflow = 0;    // Clear Overflow count
    Cnt = 0;
//
}
}
```

图 6.61: mikroC Pro for PIC 程序清单。





```
/******************************************************************/
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define LED PORTB.RC0
#define SWITCH PORTC.RC7

void main()
{
    unsigned char T_Low, T_High, Txt[11];
    unsigned int No;
    unsigned long Cnt;

    ANSELB = 0;     // Configure PORTB as digital
    ANSELC = 0;     // Configure PORTC as digital
    TRISC.RC0 = 0;  // Configure RC0 as output
    TRISC.RC7 = 1;  // Configure RC7 as input

    Lcd_Init();     // Initialize LCD
}

// Start TIMER0. It will increment each time an external pulse is detected.
// TIMER0 increments on the rising edge of the external clock
//
T0CON.TMR0ON = 1;
//
// Start Timer1 to count 4 x 250 ms = 1 s
//
T1CON.TMR1ON = 1;
while(Cnt != 4);        // Wait until 1 s has elapsed
//
// 1 s has elapsed. Stop both timers
//
T0CON.TMR0ON = 0;       // Stop TIMER0
T1CON.TMR1ON = 0;       // Stop Timer1
// Get Timer0 count
L_Byte = TMR0L;
H_Byte = TMR0H;
//
// Store TIMER0 count is variable Elapsed
//
Elapsed = (unsigned long)256 * H_Byte + L_Byte;
Elapsed = 65536 * Overflow + Elapsed;
//
// Convert into string and display
//
LongWordToStr(Elapsed, Txt);    // Long to string conversion
Lcd_Cmd(_LCD_CLEAR);            // Clear LCD
Lcd_Out(1,1, Frequency ("HZ")); // Display heading
Lcd_Out(2,1,txt);               // Display measured frequency
Delay_ms(1000);                 // Wait 1 s and repeat
}
```

图 5.61（续）

程序随后将 Timer0 配置为计数器。Timer0 控制寄存器 T0CON 加载如下：

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Value | 0 | 0 | 1 | 0 | 1 | X | X | X |
| Description | 禁用 TMR0 | 16 位模式 | 外部时钟 | 低-高跳变 | 无分频器 | | | |

因此，T0CON 寄存器应加载十六进制值 0x28。

同样，Timer1 控制寄存器 T1CON 加载如下：

![](img/1211a917271e756b4192a7e17be95088_269_0.png)

因此，T1CON 寄存器应加载十六进制值 0x36。

随后，通过设置 PIE1 = 1 启用 Timer1 中断，并通过清除 PIR1.TMR1IF = 0 清除 Timer1 中断标志。下一步是配置中断寄存器 INTCON，以启用 Timer0 中断、未屏蔽的中断（例如 Timer1）和全局中断。这是通过将 INTCON 设置为十六进制 0xE0 来完成的。程序的其余部分在无限循环中执行。以下操作在此循环内执行：

- Timer0 寄存器已清零。
- Timer1 寄存器已加载，用于 250 ms 中断。
- 变量 Overflow 和 Cnt 已清零。
- 已启用 Timer0，以便每次接收到外部脉冲时计数器均进行计数。
- 已启用 Timer1，以便每 250 ms 产生一次中断。
- 程序随后等待，直到 1 秒已过去（Cnt = 4）。
- 此时，Timer0 和 Timer1 已停止。
- 读取 Timer0 的高字节和低字节计数。
- 计算 Timer0 总计数。
- 将 Timer0 计数转换为字符串格式并在 LCD 上显示。
- 程序等待 1 秒，上述过程重复。

例如，如果频率为 25 kHz，则显示如下：

```
Frequency (Hz)
25000
```

## 项目 6.8——反应计时器

### 项目描述

本项目用于测试人的反应时间。基本上，在 1–10 秒的随机延迟后，发光二极管（LED）将亮起。项目计时人响应并按下开关所需的时间。反应时间以毫秒显示在 LCD 上。

图 6.62 显示了本项目的框图。

![](img/1211a917271e756b4192a7e17be95088_270_0.png)

图 6.62：项目框图。

### 项目硬件

图 6.63 显示了电路图。LED 和按钮开关分别连接到端口引脚 RC0 和 RC7。开关配置为低电平有效模式，因此当按下开关时，逻辑 0 会发送到微控制器。LCD 与之前的 LCD 项目一样连接到 PORTB。

### 项目 PDL

本项目的 PDL 如图 6.64 所示。程序以毫秒计数并显示反应时间。Timer0 以 16 位模式用于确定反应时间。使用 256 的分频器，Timer0 计数速率由以下公式给出：

4 × 0.125 × 256 = 128 µs

![](img/1211a917271e756b4192a7e17be95088_270_1.png)

图 6.63：项目电路图。

```
BEGIN
Define interface between the LCD and microcontroller
Configure PORTB and PORTC as digital
Configure RC0 as output and RC7 as input
Initialize LCD
Configure Timer0 in 16-bit,prescaler 256
Turn OFF LED
Initialize random number seed
DO FOREVER
Generate random number 1 to 10
Clear timer registers
Turn ON LED
Turn ON timer
Wait until switch is pressed
Stop timer
Read timer counter
Convert count to milliseconds
Convert count to string
Display count on LCD
Turn OFF LED
Delay 2 s
Clear LCD
ENDDO
END
```

图 6.64：项目 PDL。

一旦 LED 亮起，我们就会启动计时器，并在按下开关时停止它。如果计时器计数为 N，则毫秒级的反应时间将为

反应时间 = 128 × N / 1000

16 位 Timer0 的最大计数为 65535。这对应于 128 × 65535 = 8388 µs。因此，可测量的最大反应时间略超过 8.3 秒（对于任何人来说都太长，无法对 LED 做出反应），之后计时器溢出，计时器标志 TMR0IF 设置为 1。如果按下开关时计时器标志已置位，则表示计时器已溢出，并要求用户重试。

要以 16 位模式运行 Timer0 且分频器为 256，应加载到寄存器 T0CON 的值为 "0000 0111"，即十六进制 0x07。请注意，计时器最初处于停止状态。

### 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 6.65（MIKRO-REACT.C）所示。在程序开始处，定义了 LCD 与微控制器之间的连接；符号 LED 和 SWITCH 分别分配给端口引脚 RC0 和 RC7，

### 反应计时器

本项目是一个反应计时器。基本上，LED 连接到 RC0，按钮开关连接到 RC7，LCD 连接到 PORTB。

在 1 到 10 秒的随机延迟后，LED 将亮起，用户应在看到 LED 后尽快按下按钮。LED 亮起到按钮被按下之间的经过时间将以毫秒显示在 LCD 上。

本项目可测量 1 毫秒到略超过 8.3 秒的反应时间（实际上，任何人都不可能在几秒钟以上做出反应）。如果超过最大反应时间，则会向 LCD 发送一条消息。

程序员：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-REACT.C

```
/******************************************************************/
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define LED PORTB.RC0
#define SWITCH PORTC.RC7

void main()
{
    unsigned char T_Low, T_High, Txt[11];
    unsigned int No;
    unsigned long Cnt;

    ANSELB = 0;     // Configure PORTB as digital
    ANSELC = 0;     // Configure PORTC as digital
    TRISC.RC0 = 0;  // Configure RC0 as output
    TRISC.RC7 = 1;  // Configure RC7 as input

    Lcd_Init();     // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF);       // Disable cursor
    T0CON = 0x07;               // Timer0, 16-bit, prescaler = 256
    LED = 0;                    // Turn OFF LED to start with
    srand(10);                  // Initialize random number seed
    INTCON.TMR0IF = 0;          // Clear timer overflow flag

    for(;;)
    {
    //
    // Generate a random number between 1 and 32767 and change it to be between 1 and 10
    //
    No = rand();                // Random number between 1 and 32767
    No = No % 10 + 1;           // Number between 1 and 10
    Delay_Ms(1000 * No);       // Delay No seconds
    TMR0H = 0;                  // Clear Timer0 H register
    TMR0L = 0;                  // Clear Timer0 L register
    LED = 1;                    // Turn ON LED
    //
    // Turn ON Timer0 (counts in multiples of 128 microseconds)
    //
    T0CON.TMR0ON = 1;            // Turn ON Timer0
    while(SWITCH == 1);         // Wait until the switch is pressed
    //
    // Switch is pressed. Stop timer and get the count
    //
    T0CON.TMR0ON = 0;            // Stop Timer0
    T_Low = TMR0L;              // Read timer low byte
    T_High = TMR0H;             // read timer high byte
    Cnt = (unsigned long)256 * T_High + T_Low; // Get timer count
    Cnt = 128 * Cnt/1000;       // Convert to milliseconds

    if(INTCON.TMR0IF == 1)      // If timer overflow detected
    {
    Lcd_Out(1,1,"Too long...");
    Lcd_Out(2,1,"Try again...");
    INTCON.TMR0IF = 0;          // Clear timer overflow flag
    }
    else
    //
    // Convert count to string and display on LCD
    //
    LongWordToStr(Cnt, Txt);
    Lcd_Out(1,1,"Reaction time (ms)");
    Lcd_Out(2,1,Txt);
    }
    LED = 0;                    // Turn OFF LED
    Delay_ms(2000);             // Wait 2 s and repeat
    Lcd_Cmd(_LCD_CLEAR);        // Clear LCD
    }
}
```

图 6.65：mikroC Pro for PIC 程序清单。




## 反应计时器

本项目是一个反应计时器。基本上，一个 LED 连接到 RC0，一个按钮开关连接到 RC7，一个 LCD 连接到 PORTB。

LED 在随机延迟（1 到 10 秒之间）后亮起，用户应在看到 LED 后尽快按下按钮。LED 亮起到按钮被按下之间的经过时间以毫秒显示在 LCD 上。

该项目可以测量 1 ms 到 8.3 秒多一点的反应时间（实际上，没有人能在几秒钟以上做出反应）。如果超过最大反应时间，将向 LCD 发送一条消息。

程序员：Dogan Ibrahim  
日期：2013 年 9 月  
文件：XC8-REACT.C

```c
#include <xc.h>
#include <plib/xlcd.h>
#include <stdlib.h>
#include <stdio.h>
#include <stdint.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

#define LED PORTBbits.RB0
#define SWITCH PORTCbits.RC7

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(i = 0; i < s; i++)
    {
        for(j = 0; j < 100; j++) __delay_ms(10);
    }
}

//
// This function creates 18 cycles delay for the xlcd library
//
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}

//
// This function creates 15 ms delay for the xlcd library
//
void DelayPORXLCD( void )
{
    __delay_ms(15);
    return;
}

//
// This function creates 5 ms delay for the xlcd library
//
void DelayXLCD( void )
{
    __delay_ms(5);
    return;
}

//
// This function clears the screen
//
void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}

//
// This function moves the cursor to position row, column
//
void LCD_Move(unsigned char row, unsigned char column)
{
    char ddaddr = 40*(row - 1) + column;
    while( BusyXLCD() );
    SetDDRamAddr( ddaddr );
}

void main()
{
    unsigned char T_Low, T_High, Txt[11];
    unsigned int No;
    unsigned long Cnt;

    ANSELB = 0; // Configure PORTB as digital
    ANSELC = 0; // Configure PORTC as digital
    TRISCbits.TRISC0 = 0; // Configure RC0 as output
    TRISCbits.TRISC7 = 1; // Configure RC7 as input

    OpenXLCD(FOUR_BIT & LINES_5X7); // Initialize LCD

    while(BusyXLCD()); // Wait if the LCD is busy
    WriteCmdXLCD(DON); // Turn Display On
    while(BusyXLCD()); // Wait if the LCD is busy
    WriteCmdXLCD(0x06); // Move cursor right
    LCD_Clear(); // Clear display

    TOCON = 0x07; // Timer0 for 16-bit, prescaler = 256
    LED = 0; // Turn OFF LED to start with
    srand(10); // Initialize random number seed
    INTCONbits.TMR0IF = 0; // Clear timer overflow flag

    for(;;)
    {
    //
    // Generate a random number between 1 and 32767 and change it to be between 1 and 10
    //
    No = rand(); // Random number between 1 and 32767
    No = No % 10 + 1; // Make the number between 1 and 10
    Delay_Seconds(No); // Delay No seconds
    TMR0H = 0; // Clear Timer0 H register
    TMR0L = 0; // Clear Timer0 L register
    LED = 1; // Turn ON LED

    //
    // Turn ON Timer0 (counts in multiples of 128 microseconds)
    //
    TOCONbits.TMR0ON = 1; // Turn On Timer0
    while(SWITCH == 1); // Wait until the switch is pressed

    //
    // Switch is pressed. Stop timer and get the count
    //
    TOCONbits.TMR0ON = 0; // Stop Timer0
    T_Low = TMR0L; // Read timer low byte
    T_High = TMR0H; // Read timer high byte
    Cnt = (unsigned long)256 * T_High + T_Low; // Get timer count
    Cnt = 128 * Cnt/1000; // Convert to milliseconds

    if(INTCONbits.TMR0IF == 1)
    { // If timer overflow detected
    LCD_Move(1,1);
    putrsXLCD("Too long..."); // Display message
    LCD_Move(2,1);
    putrsXLCD("Try again..."); // Display message
    INTCONbits.TMR0IF = 0; // Clear timer overflow flag
    }
    else
    {
    //
    // Convert count to string and display on LCD
    //
    utoa(Txt, Cnt, 10);        // Convert to string
    LCD_Move(1,1);
    putsXLCD("Reaction (ms)");    // Display heading
    LCD_Move(2,1);
    putsXLCD(Txt);    // Display reaction time in ms
    }
    LED = 0;    // Turn OFF LED
    Delay_Seconds(2);    // Wait 2 s and repeat
    LCD_Clear();    // Clear LCD
    }
}
```

图 6.66：MPLAB XC8 程序清单。

分别。然后，将 PORTB 和 PORTC 配置为数字；RC7 配置为输入引脚。LCD 被初始化，Timer0 被配置为在 16 位模式下运行，预分频器为 256，此时计数被禁用。定时器溢出标志 (TMR0IF) 被清除，LED 被关闭，随机数种子 rand 被加载为一个整数。程序的其余部分在无限循环内执行。

在无限循环内，LED 被打开，Timer0 被打开以开始计时反应时间。当 SWITCH 被按下时，定时器停止，读取计数并将其转换为毫秒。如果定时器溢出（TMR0IF 被置位），则忽略测量，因为它不再正确，并且消息“太长...再试一次...”被发送到 LCD。否则，计数被转换为字符串并在 LCD 上显示。程序在 2 秒延迟后重复。

例如，如果反应时间为 2568 ms，则将按以下方式显示：

| 反应时间 (ms) |
|---|
| 2568 |

如果需要，该程序可以修改为测量对声音的反应时间。这将需要将 LED 替换为蜂鸣器，并生成所需频率的可听声音。

## MPLAB XC8

图 6.66 (XC8-REACT.C) 中显示了该程序的 MPLAB XC8 版本。该程序的操作方式与 mikroC Pro for PIC 版本相同。

## 项目 6.9—温度和相对湿度测量

### 项目描述

本项目演示了如何测量环境温度和相对湿度，然后在 LCD 上显示。

本项目使用 SHT11 相对湿度和温度传感器芯片。这是一款由 Sensirion (http://www.sensirion.com) 制造的微型八引脚芯片，尺寸为 4.93 × 7.47 mm，厚度为 2.6 mm。电容式传感器元件用于测量相对湿度，而温度由带隙传感器测量。提供经过校准的数字输出，以便轻松连接到微控制器。相对湿度测量精度为 ±4.5%RH，温度精度为 ±0.5 °C。

由于传感器非常小，它作为安装在小型印刷电路板上的形式提供，以便于操作。图 6.67 显示了 SHT11 传感器的图片。

传感器使用四个引脚操作。引脚 1 和引脚 4 是电源和地引脚。引脚 2 和引脚 3 分别是数据和时钟引脚。时钟引脚同步芯片的所有活动。制造商建议数据引脚通过 10 K 电阻上拉，并在电源线之间连接 100 nF 去耦电容器。

SHT11 基于串行通信，数据随 SCK 时钟同步输入和输出。SHT11 与微控制器之间的通信包含以下协议（有关更详细的信息，请参阅 SHT11 数据手册）。

### 复位

在数据传输开始时，建议向 SHT11 发送一个 RESET，以防与设备的通信丢失。该信号由在 DATA 线为高电平时发送九个或更多 SCK 信号组成。将端口引脚配置为输入会使引脚强制为逻辑高电平。RESET 后必须跟随传输启动序列。

![](img/1211a917271e756b4192a7e17be95088_278_0.png)

图 6.67：SHT11 温度和相对湿度传感器。

以下是实现 RESET 序列作为函数的 C 代码（SDA 和 SCK 分别是 DATA 和 SCK 线）。请注意，制造商的数据手册规定，SCK 改变状态后必须在其新状态下保持最少 100 ns。在此，每次 SCK 状态变化之间引入 1 µs 的延迟：

```c
void Reset_Sequence()
{
    SCK = 0;                        // SCK low
    SDA_Direction = 1;              // Define SDA as input so that the SDA line
                                    // becomes HIGH
    for (j = 0; j < 10; j++)        // Repeat 10 times
    {
        SCK = 1;                    // send 10 clocks on SCK line with 1 us delay
        Delay_us(1);                // 1 us delay
        SCK = 0;                    // SCK is LOW
        Delay_us(1);                // 1 us delay
    }
    Transmission_Start_Sequence();  // Send Transmission-start-sequence
}
```

### 传输启动序列

在向 SHT11 发送温度或相对湿度转换命令之前，必须发送传输启动序列。该序列包括在 SCK 为高电平时拉低 DATA 线，然后在 SCK 上产生一个脉冲，并在 SCK 仍为高电平时再次拉高 DATA。

实现传输启动序列的 C 代码如下：

```c
void Transmission_Start_Sequence()
{
    SDA_Direction = 1;              // Set SDA HIGH
    SCK = 1;                        // SCK HIGH
    Delay_us(1);                    // 1 us delay
    SDA_Direction = 0;              // SDA as output
    SDA = 0;                        // Set SDA LOW
    Delay_us(1);                    // 1 us delay
    SCK = 0;                        // SCK LOW
    Delay_us(1);                    // 1 us delay
    SCK = 1;                        // SCK HIGH
    Delay_us(1);                    // 1 us delay
    SDA_Direction = 1;              // Set SDA HIGH
    Delay_us(1);                    // 1 us delay
    SCK = 0;                        // SCK LOW
}
```



## 转换命令

发送传输起始序列后，设备即可接收转换命令。该命令由三个地址位（仅支持“000”）后跟五个命令位组成。有效命令列表如表 6.1 所示。例如，相对湿度和温度的命令分别为“00000101”和“00000111”。发出测量命令后，传感器在第八个 SCK 脉冲下降沿发送一个 ACK 脉冲。ACK 脉冲通过 DATA 线拉低来识别。DATA 线保持低电平，直到第九个 SCK 脉冲变为低电平。随后微控制器需要等待测量完成。这最多可能需要 320 ms。在此期间，建议停止在 SCK 线上产生时钟并释放 DATA 线。测量完成后，传感器将 DATA 线拉低，表示数据已就绪。此时，微控制器可以重新在 SCK 线上启动时钟以读取测量数据。请注意，数据会保留在 SHT11 内部存储器中，直到被微控制器读出。

## 确认

微控制器发送命令后，传感器通过将 DATA 线拉低一个时钟周期来发送确认脉冲。这发生在 SCK 线上第八个时钟下降沿之后，DATA 线保持低电平直到 SCK 线上第九个时钟结束。

## 状态寄存器

状态寄存器是一个内部 8 位寄存器，用于控制设备的某些功能，例如选择测量分辨率、电池电量耗尽检测以及使用内部加热器。要向状态寄存器写入一个字节，微控制器必须先发送写命令（“00110”），然后发送要写入的数据字节。请注意，传感器在接收到命令和数据字节后都会生成确认信号。状态寄存器的第 0 位控制分辨率：当该位为 1 时，温度分辨率和相对湿度分辨率均为 12 位。当该位为 0（默认状态）时，温度分辨率为 14 位，相对湿度分辨率为 12 位。

传感器内置加热元件，可通过设置状态寄存器的第 2 位来启用（加热器默认关闭）。使用加热器可将传感器温度升高 5–10 °C。加热器可用于分析温度变化对湿度的影响。请注意，在温度测量期间，传感器测量的是加热传感器元件的温度，而非环境温度。

读取湿度和温度的步骤总结如下：

## 表 6.1: 有效命令列表

| 命令 | 代码 |
|---|---|
| 00011 | 测量温度 |
| 00101 | 测量相对湿度 |
| 00111 | 读取状态寄存器 |
| 00110 | 写入状态寄存器 |
| 11110 | 软复位（复位接口，清除状态寄存器） |

## 湿度（假设 12 位操作且无 CRC）

- 发送 Reset_Sequence。
- 发送 Transmission_start_sequence。
- 发送 "00000101" 以转换相对湿度。
- 在第八个 SCK 脉冲变为低电平时，从传感器接收 ACK。ACK 由传感器拉低 DATA 线来识别。
- 等待测量完成（最多 320 ms），或直到 DATA 线变为低电平。
- 忽略前四个 SCK 脉冲。
- 从最高位 (MSB) 开始获取四个高半字节。
- 在第八个时钟结束时，通过拉低 DATA 线并在 SCK 上发送脉冲向传感器发送 ACK。
- 接收低 8 位。
- 通过保持 DATA 线为高电平来忽略 CRC。
- 重复上述步骤即可开始下一次测量。

## 温度

读取温度的步骤类似，只是发送命令“00000011”而不是“00000101”。

## 信号输出转换

### 相对湿度读数 (SORH)

湿度传感器具有非线性，需要进行计算才能获得正确的读数。制造商的数据手册推荐使用以下公式进行校正：

RHlinear = C1 + C2·SORH + C3·SORH² (%RH) (6.3)

| SO_RH | C1 | C2 | C3 |
|---|---|---|---|
| 12 位 | −2.0468 | 0.0367 | −1.5955E-6 |
| 8 位 | −2.0468 | 0.5872 | −4.0845E-4 |

其中 SO_RH 是从传感器读取的值，系数如表 6.2 所示。

当温度与 25 °C 相差较大时，制造商建议对相对湿度进行如下另一项校正：

RH_TRUE = (T – 25)·(t1 + t2·SO_RH) + RH_linear (6.4)

其中 T 是进行相对湿度读数时的温度（摄氏度），系数如表 6.3 所示。

### 温度读数 (SO_T)

制造商建议根据以下公式对 SHT11 的温度读数进行校正：

T_TRUE = d1 + d2·SO_T (6.5)

其中 SO_T 是从传感器读取的值，系数如表 6.4 所示。

## 框图

项目的框图如图 6.68 所示。

## 电路图

项目的电路图如图 6.69 所示。SHT11 传感器连接到 PIC18F45K22 微控制器的 PORTC，由 8-MHz 晶振提供时钟。DATA 和 SCK 引脚分别连接到 RC4 和 RC3。DATA 引脚按照制造商推荐使用 10 K 电阻上拉。此外，一个 100 nF 去耦电容连接在 VDD 引脚与地之间。

| SO_RH | t1 | t2 |
|---|---|---|
| 12 位 | 0.01 | 0.00008 |
| 8 位 | 0.01 | 0.00128 |

## 表 6.4: 温度校正系数

| VDD | d₁ (°C) | d₁ (°F) |
|---|---|---|
| 5 | −40.1 | −40.2 |
| 4 | −39.8 | −39.6 |
| 3.5 | −39.7 | −39.5 |
| 3 | −39.6 | −39.3 |
| 2.5 | −39.4 | −38.9 |

| SO_T | d₂ (°C) | d₂ (°F) |
|---|---|---|
| 14 位 | 0.01 | 0.018 |
| 12 位 | 0.04 | 0.072 |

![](img/1211a917271e756b4192a7e17be95088_283_0.png)

图 6.68: 项目框图。

该项目使用插入式 SHT11 模块（由 mikroElektronika 制造）连同 EasyPIC V7 开发板进行了测试，模块连接到 EasyPIC V7 开发板边缘的 PORTC I/O 连接器（图 6.70）。

## 项目 PDL

本项目的 PDL 如图 6.71 所示。

## 项目程序

mikroC Pro for PIC

项目程序清单如图 6.72 所示 (MIKROC-SHT11.C)。程序开头定义了 LCD 与微控制器之间的连接。然后，定义了 SHT11 传感器与微控制器之间的

![](img/1211a917271e756b4192a7e17be95088_284_0.png)

图 6.69: 项目电路图。

![](img/1211a917271e756b4192a7e17be95088_284_1.png)

图 6.70: 在 EasyPIC V7 开发板上使用 SHT11 模块。

```
BEGIN
    Define the connections between the LCD and microcontroller
    Define the connections between the SHT11 and microcontroller
    Define SHT11 correction coefficients
    Configure PORTB, PORTC, PORTD as digital
    Initialise LCD
    Clear display
    CALL SHT11_Startup_Delay
DO FOREVER
    CALL Measure to measure temperature
    CALL Measure to measure relative humidity
    Convert temperature to a string
    Convert relative humidity to a string
    Append degree symbol and letter "C" after the temperature value
    Append % sign after the relative humidity value
    Display temperature
    Display relative humidity
    Wait for 1 s
ENDDO
END
```

```
BEGIN/SHT11_Startup_Delay
    Wait for 20 ms
END/SHT11_Startup_Delay
```

```
BEGIN/Reset_Sequence
    Implement SHT11 reset sequence
END/Reset_Sequence
```

```
BEGIN/Transmission_Start_Sequence
    Implement SHT11 transmission_start_sequence
END/Transmission_Start_Sequence
```

```
BEGIN/Send_ACK
    Send ACK signal to SHT11
END/Send_ACK
```

```
BEGIN/Measure
    Get type of measurement required
    Send Reset_Sequence
    Send Transmission_Start_Sequence
    Send command for temperature or humidity convert command to SHT11
    Send SCK pulse for the ACK signal
    Wait until measurement is ready (until DATA goes LOW)
    Read 8 bit measurement data
    Send ACK to SHT11
    Read remaining 8 bits
    Make corrections for temperature (or humidity)
END/Measure
```

图 6.71: 项目 PDL。



## 温度和相对湿度测量

本项目同时测量环境温度和相对湿度，并将读数显示在LCD上。

本项目使用SHT11单芯片温度和相对湿度传感器。传感器以8 MHz运行的PIC18F45K2型微控制器连接如下：

| 传感器 | 微控制器端口 |
|--------|--------------|
| DATA | RC4 |
| SCK | RC3 |

DATA引脚上使用了10 k上拉电阻。此外，在VDD和GND引脚之间使用了100 nF去耦电容。传感器由+5 V电源供电。

LCD与微控制器之间的连接与之前基于LCD的项目相同。

作者：Dogan Ibrahim  
日期：2013年9月  
文件：MIKROC-SHT11.C

图6.72：mikroC Pro for PIC程序清单。

```c
/*----------------------------------------------------
TEMPERATURE AND RELATIVE HUMIDITY MEASUREMENT
====================================================
This project measures both the ambient temperature and the relative humidity and then
displays the readings on an LCD.

The SHT11 single chip temperature and relative humidity sensor is used in this project. The
sensor is connected as follows to a PIC18F45K2 type microcontroller, operating at 8 MHz:

   Sensor       Microcontroller Port
   DATA         RC4
   SCK          RC3

A 10 k pull-up resistor is used on the DATA pin. In addition, a 100 nF decoupling capacitor is
used between the VDD and the GND pins. The sensor is operated from a +5 V supply.

The connections between the LCD and the microcontroller is as in the earlier LCD based projects.

Author:  Dogan Ibrahim
Date:    September 2013
File:    MIKROC-SHT11.C
-----------------------------------------------------*/
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_RS_Direction at RB4_bit;
sbit LCD_EN_Direction at RB5_bit;
sbit LCD_D4_Direction at RB0_bit;
sbit LCD_D5_Direction at RB1_bit;
sbit LCD_D6_Direction at RB2_bit;
sbit LCD_D7_Direction at RB3_bit;
// End LCD module connections

//SHT11 connections
sbit SHT11_SDA at RC0_bit;    // SHT11 DATA pin
sbit SHT11_SCK at RC3_bit;    // SHT11 SCK pin
sbit SHT11_SDA_Direction at TRISC4_bit; // DATA pin direction
sbit SHT11_SCK_Direction at TRISC3_bit; // SCK pin direction
//

// SHT11 Constants for calculating humidity (in 12 bit mode)
//
const float C1 = -2.0468;    // -2.0468
const float C2 = 0.0367;     // 0.0367
const float C3 = -1.5955E-6; // -1.5955 * 10^-6
//
// SHT11 Constants for relative humidity temperature correction (in 12 bit mode)
//
const float t1 = 0.01; // 0.01
const float t2 = 0.00008; // 0.00008
//
// SHT11 temperature conversion coefficients (14 bit mode)
//
const float d1 = -40.1; // -40.1
const float d2 = 0.01; // 0.01
unsigned char i, mode;
unsigned int buffer;
flag Res, True, Rhtrue;
char T[] = "T ";
char H[] = "H ";

// Function to send the Transmission_Start_Sequence
void Transmission_Start_Sequence(void)
{
// Set SDA as input
SHT11_SDA_Direction = 1; // SCK HIGH
SHT11_SCK = 1; // 1 us delay
Delay_us(1); // Set SDA as output
SHT11_SDA_Direction = 0; // SDA LOW
SHT11_SDA = 0; // 1 us delay
Delay_us(1); // SCK LOW
SHT11_SCK = 0; // SCK LOW
Delay_us(1); // SCK HIGH
SHT11_SCK = 1; // 1 us delay
Delay_us(1); // Set SDA as input
SHT11_SDA_Direction = 1; // 1 us delay
Delay_us(1); // SCK low
SHT11_SCK = 0;
}

// This function sends the Reset_Sequence
void Reset_Sequence(void)
{
SHT11_SCK = 0; // SCL low
SHT11_SDA_Direction = 1; // Define SDA as input
for (i = 1; i <= 10; i++) // Repeat 10 times
{
SHT11_SCK = 1; // Send clock pulses
Delay_us(1);
SHT11_SCK = 0;
Delay_us(1);
}
Transmission_Start_Sequence();
}

// This function sends ACK
void Send_ACK()
{
    SHT11_SDA_Direction = 0;    // Define SDA as output
    SHT11_SDA = 0;              // SDA low
    SHT11_SCK = 1;              // SCL high
    Delay_us(1);                // SCL low
    SHT11_SCK = 0;              // SCL low
    Delay_us(1);                // 1 us delay
    SHT11_SDA_Direction = 1;    // Define SDA as input
}

// This function returns temperature or humidity depending on the argument
// Mode: unsigned char command)
float Measure(unsigned char command)
{
    mode = command;             // Mode is 3 or 5
    Reset_Sequence();           // Reset SHT11
    Transmission_Start_Sequence(); // Start transmission sequence
    SHT11_SDA_Direction = 0;    // Set SDA as output
    SHT11_SCK = 0;              // Set SCK as LOW

    // Send address and command to SHT11 sensor. A total of 8 bits are sent
    for(i = 0; i < 8; i++)
    {                               // Send address and command
        if(mode.F7 == 1)SHT11_SDA_Direction = 1; // If MSB (bit 7) is 1, Set SDA to 1
        else            // If MSB is 0
        {
            SHT11_SDA_Direction = 0; // Define SDA as output
            SHT11_SDA = 0;           // Set SDA to 0
        }
        Delay_us(1);                // 1 us delay
        SHT11_SCK = 1;              // SCL high
        Delay_us(1);                // 1 us delay
        SHT11_SCK = 0;              // SCL low
        mode = mode << 1;           // Move contents of j one place left
    }

    // Give a SCK pulse for the ACK
    SHT11_SDA_Direction = 1;        // Set SDA to input (to read ACK)
    SHT11_SCK = 1;                  // SCL high
    Delay_us(1); // 1 us delay
    SHT11_SCK = 0; // SCK low
    Delay_us(1); // 1 us delay

    // Wait until the measurement is ready (SDA goes LOW when data becomes ready)
    while (SHT11_SDA == 1)Delay_us(1); // Wait until SDA goes LOW

    // Now, the data is ready, read the data as 2 bytes. Read all 16 bits even though the
    // upper nibble may not be relevant
    buffer = 0;
    for (i = 1; i <= 16; i++) // DO 16 times
    {
        buffer = buffer << 1; // Move MSB one place left
        SHT11_SCK = 1; // Move MSB one place left
        if (SHT11_SDA == 1)buffer = buffer | 0x0001; // Get the bit at 1 (OR with data)
        SHT11_SCK = 0; //
        if (i == 8)Send_ACK(); // If counter i = 8 then send ACK
    }

    // Now make the corrections to the measured value. If mode = 3 then temperature, if on the
    // other hand, mode = 5 then relative humidity
    if(command == 0x03) // Temperature correction
        Res = d1 + d2*buffer;
    else if(command == 0x05) // Relative humidity correction
    {
        Res = C1 + C2*buffer + C3*buffer*buffer;
        Res = (True - 25)*(t1 + t2*buffer) + Res;
    }
    return Res; // Return temperature or humidity
}

// This is the SHT11 startup delay (20 ms)
void SHT11_Startup_Delay()
{
    Delay_ms(20);
}

// Start of MAIN program
void main()
{
    ANSELB = 0;
    ANSELC = 0;
    TRISB = 0;
    TRISC = 0;
    SHT11_SCK_Direction = 0;    // SCL is output

    LCD_Init();                 // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF);   // Disable cursor
    SHT11_Startup_Delay();      // SHT11 startup delay

    for(;;) {                   // DO FOREVER
    {
        SHT11_SCK_Direction = 0;   // Define SCK as output
        TValue = Measure(0x03);    // Measure temperature
        RHvalue = Measure(0x05);   // Measure relative humidity
        SHT11_SCK_Direction = 1;   // Define SCK as input
        FloatToStr(TValue, T+3);   // Convert temperature to string
        FloatToStr(RHvalue, H+3);  // Convert rel humidity to string

        Lcd_Cmd(_LCD_CLEAR);       // Clear display
        T[9] = 178;                // Insert Degree sign
        T[10] = 0;
        T[10] = 0x00;              // Terminate with NULL
        H[8] = '%';                // Insert %
        H[9]=0x00;                 // Terminate with NULL
        Lcd_Out(1,1,T);            // Display temperature
        Lcd_Out(2,1,H);            // Display humidity
        Delay_ms(1000);            // Delay 1 s
    }
    }
}
```

图6.72（续）

已定义。温度和相对湿度校正系数随后以浮点数给出。

主程序随后将PORTB、PORTC和PORTD配置为数字输出，初始化LCD并清除显示。程序随后进入由`for`语句形成的无限循环。在该循环中，通过调用参数为3的函数Measure来测量和校正温度，并将其存储在浮点变量T_true中。然后，读取、校正相对湿度，并将其存储在浮点变量RH_true中。测量值使用内置函数FloatToStr转换为字符串。最后，将度数符号和字母“C”附加到温度读数上。同样，在显示相对湿度读数之前，将符号“%”附加到其上。

函数Measure是程序中最复杂的函数。该函数实现了前文所述项目中的测量步骤。参数`command`指定所需的测量类型：3用于温度测量，5用于相对湿度测量。在调用函数Reset_Sequence和Transmission_Start_Sequence后，地址和命令被发送到SHT11器件。




![](img/1211a917271e756b4192a7e17be95088_291_0.png)

### 图 6.73：典型显示。

模式（3 或 5）的位在将数据向左循环移位后，通过最高有效位（MSB）发送出去。程序随后等待转换就绪，这由 DATA 线变为低电平指示。一旦数据就绪，程序会形成一个循环来从传感器读取 2 个字节。在第八个时钟脉冲结束时，向传感器发送一个 ACK 信号。在此函数的最后部分，根据所需的转换类型，温度或相对湿度读数会被修正并返回给调用程序。

程序在延迟 1 秒后重复。

图 6.73 显示了典型显示。

## 项目 6.10—带 RS232 串行输出的温度计

### 项目描述

串行通信是一种快速、可靠地远距离发送数据的简单方式。最常用的串行通信方法基于 RS232 标准。在此标准中，数据以预设速度（也称为波特率，即每秒发送的位数）以位串行格式，从发送设备通过单条线路发送到接收设备。典型的波特率有 4800、9600、19200、38400 等。

RS232 串行通信是一种异步数据传输形式，数据按字符发送。每个字符前都有一个起始位、七或八个数据位、一个可选的奇偶位，以及一个或多个停止位。最常用的格式是八个数据位、无奇偶位和一个停止位。最低有效数据位先发送，最高有效位最后发送。

逻辑高电平定义为 –12 V，逻辑 0 为 +12 V。

![](img/1211a917271e756b4192a7e17be95088_292_0.png)

### 图 6.74：以串行格式发送字符“A”。

然后从最低有效位开始发送八个数据位。最后，通过将线路从低电平拉高来发送停止位。

在串行连接中，通信至少使用三条线路：发送（TX）、接收（RX）和地线（GND）。一些高速串行通信系统使用额外的控制信号进行同步，例如 CTS、DTR 等。一些系统使用软件同步技术，其中特殊字符（XOFF）用于告诉发送者停止发送，另一个字符（XON）用于告诉发送者重新开始传输。在本书中，我们将使用低速通信，因此将使用表 6.5 中显示的基本引脚，不使用硬件或软件同步。

串行设备使用两种类型的连接器相互连接：九针连接器和 25 针连接器。表 6.5 显示了每种连接器的 TX、RX 和 GND 引脚。RS232 串行通信中使用的连接器如图 6.75 所示。

如上所述，RS232 电压电平为 ±12 V。另一方面，微控制器输入–输出端口在 0 到 +5 V 电压电平下运行。因此，在微控制器可以连接到 RS232 兼容设备之前，有必要转换电压电平。因此，微控制器的输出信号必须转换为 ±12 V，而来自 RS232 设备的输入必须转换为 0 到 +5 V，然后才能连接到微控制器。这种电压转换通常使用特殊的 RS232 电压转换芯片完成。其中一款流行的芯片是 MAX232。

### 表 6.5：串行通信所需的最小引脚

| 引脚 | 功能 |
|---|---|
| | 九针连接器 |
| 2 | 发送 (TX) |
| 3 | 接收 (RX) |
| 5 | 地线 (GND) |
| | 25 针连接器 |
| 2 | 发送 (TX) |
| 3 | 接收 (RX) |
| 7 | 地线 (GND) |

![](img/1211a917271e756b4192a7e17be95088_293_0.png)

### 图 6.75：RS232 连接器。

这是一款双转换器芯片，其引脚配置如图 6.76 所示。该特定器件在其操作中需要四个外部 1-µF 电容器。

在 PIC18F 系列微控制器中，串行通信可以通过硬件或软件来处理。使用硬件选项非常简单。PIC18F 系列微控制器内置了通用异步接收发送器（UART）电路，为串行通信提供特殊的输入–输出引脚。对于串行通信，所有数据传输均由 USART 处理，但在接收和发送数据之前，我们必须配置 USART。使用软件选项时，所有串行位时序均在软件中处理，任何输入–输出引脚都可以编程并用于串行通信。在本书中，我们将仅使用硬件 UART 功能。

在此项目中，PC 通过 RS232 电缆连接到微控制器。该项目每秒接收一次环境温度，然后将其发送到 PC，在 PC 屏幕上显示。

![](img/1211a917271e756b4192a7e17be95088_293_1.png)

### 图 6.76：MAX232 引脚配置。

![](img/1211a917271e756b4192a7e17be95088_294_0.png)

### 图 6.77：项目框图。

项目的框图如图 6.77 所示。

### 项目硬件

项目的电路图如图 6.78 所示。在此项目中，使用带有 8 MHz 晶振的 PIC18F45K22 微控制器。本项目使用了微控制器的内置 USART。微控制器的串行通信引脚（RC6 和 RC7）连接到 MAX232 电压转换芯片，然后通过九针连接器连接到 PC 的串行输入端口（COM1）。一个 LM35DZ 类型的模拟温度传感器连接到微控制器的端口引脚 AN0（RA0）。

![](img/1211a917271e756b4192a7e17be95088_294_1.png)

### 图 6.78：项目电路图。

```
BEGIN
    Send carriage return to USART
    Send line feed to USART
END

Main program:

BEGIN
    Configure USART to 9600 Baud
    Display "AMBIENT TEMPERATURE"
    CALL Newline
    Display "......................."
    CALL Newline
    DO FOREVER
        Read temperature from analog sensor
        Convert temperature to Degrees C
        Send temperature over the serial line
        CALL Newline
        Wait 1 s
    ENDDO
END
```

### 图 6.79：项目 PDL。

如果您使用 EasyPIC V7 开发板，必须在开发板上配置以下跳线：

- 将跳线 J3 设置为 RS232。
- 将跳线 J4 设置为 RS232。
- 将 DIL 开关 SW1，开关 1 设置为 ON 位置（到 RC7）。
- 将 DIL 开关 SW2，开关 1 设置为 ON 位置（到 RC6）。
- 通过合适的 RS232 电缆将开发板的 RS232 端口连接到您的 PC。

### 项目 PDL

项目的 PDL 如图 6.79 所示。该项目由主程序和一个名为 Newline 的函数组成。函数 Newline 向串行端口发送回车和换行。主程序每秒读取一次温度，并通过串行链路将其发送到 PC。

### 项目程序

mikroC Pro for PIC

该项目的 mikroC Pro for PIC 程序清单如图 6.80 所示（MIKROC-RS232-1.C）。该程序由主程序和一个名为 Newline 的函数组成。函数 Newline 向 UART 发送回车和换行，以将光标移动到下一行。在程序开始时，UART 被初始化为以 9600 波特率运行，并且标题“AMBIENT TEMPERATURE”被发送到串行线路。然后，形成一个无限循环，在该循环内部，温度从

## 带 RS232 串行输出的温度计

在此项目中，PC 连接到 PIC18F45K22 微控制器。该项目使用 LM35DZ 类型的模拟温度传感器读取环境温度。然后，温度通过 RS232 通信线路发送到 PC。PC 在屏幕上显示温度。

此程序使用微控制器的内置 USART。USART 被配置为以 9600 波特率运行。

串行 TX 引脚是 RC6，串行 RX 引脚是 RC7。

作者：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-RS232-1.C

```
// *********************************************************************
// This functions send carriage-return and line-feed to USART
// void Newline()
{
    Uart1_Write(0x0D);    // Send carriage return
    Uart1_Write(0x0A);    // Send line feed
}

// *********************************************************************
// Start of MAIN program
// void main()
{
    unsigned char Tx[14];
    unsigned char msg1[] = "AMBIENT TEMPERATURE";
    unsigned char msg2[] = "*****************";
    unsigned int temp;
    float mv;
    char *res;

    ANSELA = 1;    // Configure RA0 as analog
    ANSELC = 0;    // Configure PORTC as digital
    TRISA = 1;     // Configure RA0 as input

    Uart1_Init(9600);    // Initialize UART to Baud = 9600

    Uart1_Write_Text(msg1);    // Display heading
    Newline();
    Uart1_Write_Text(msg2);
    Newline();
```

### 图 6.80：mikroC Pro for PIC 程序。





```c
for(;;)
{
  temp = ADC_Read(0);
  mV = temp * 5000.0/1024;
  mV = mV/10.0;
  FloatToStr(mV, txt);
  res = strchr(txt, '.');
  *(res + 3) = 0;
  Uart1_Write_Text(txt);
  Newline();
  Delay_Ms(1000);
}
```

图 6.80 续

通道 0 被读取，并乘以 5000/1024 后转换为毫伏。然后将结果除以 10，以得到摄氏温度（Degrees Centigrade）。温度使用内置函数 **FloatToStr** 转换为字符串。生成的字符串包含小数点后几位数字，如下例所示：

29.23687

可以通过查找小数点的位置并在所需位置插入 NULL 字符来终止字符串，从而选择显示小数点后的位数。在此程序中，内置字符串函数 **strchr** 用于查找小数点的地址（指针），并将其存储在字符指针 **res** 中。然后，在字符串 **Txt** 的小数点后三位处添加一个 NULL 字符。结果是字符串将显示小数点后两位。因此，29.23687 将显示为 29.23。

mikroC Pro for the PIC 编译器支持以下硬件 UART 函数（“x”取 1 或 2，具体取决于多 UART 处理器中使用的 UART 模块）：

- **UARTx_Init**：此函数初始化 UART 模块。必须在参数中指定所需的波特率。
- **UARTx_Data_Ready**：此函数用于检查接收缓冲区中是否有可用数据。如果有可读取的数据，函数返回 1。
- **UARTx_Tx_Idle**：此函数用于测试发送缓冲区是否为空。如果发送缓冲区为空，函数返回 1。
- **UARTx_Read**：此函数从 UART 读取一个字节。应使用函数 UARTx_Data_Ready 确保接收缓冲区中有数据可用。
- **UARTx_Read_Text**：此函数用于从 UART 读取文本。应指定分隔符和检测分隔符的尝试次数，以识别数据的结束。
- **UARTx_Write**：此函数向 UART 写入一个字节。
- **UARTx_Write_Text**：此函数用于向 UART 写入以 NULL 结尾的文本。
- **UARTx_Set_Active**：在具有多个 UART 的处理器中指定要使用的 UART。

## 测试程序

可以使用终端仿真软件（如随 Windows 操作系统免费提供的 Hyperterminal）来测试程序。测试程序的步骤如下（这些步骤假设使用串行端口 COM15。如果您不确定 PC 上有哪些串行端口可用，请转到控制面板 -> 系统 -> 设备管理器并查找可用端口。串行端口的标识符为 COM，后跟一个数字）：

- 将微控制器的 RS232 输出连接到 PC 的串行输入端口（例如 COM15）。
- 启动 Hyperterminal 终端仿真软件并为会话命名。
- 选择文件 -> 新建连接 -> 使用连接，然后选择 COM15。
- 选择波特率为 9600，数据位为 8，无奇偶校验位，1 个停止位，流控制为无。
- 重置微控制器。

Hyperterminal 屏幕上的示例输出如图 6.81 所示。

或者，可以使用 mikroC Pro for PIC 编译器内置的终端仿真软件。步骤如下（假设将使用 COM15）：

- 单击工具 -> USART 终端。
- 选择 COM15、9600 波特率、1 个停止位、无奇偶校验、流控制无、数据格式 ASCII（图 6.82）。
- 单击连接。您应该能在终端上看到显示的数据（图 6.83）。

## 使用 USB-RS232 转换器电缆

如今大多数 PC 都没有 RS232 串行端口；相反，它们配备了通用串行总线（USB）端口。如果是这种情况，您应该能够购买并使用 USB-RS232 转换器电缆。这是一种带有内置电子元件的特殊电缆，可将 RS232 信号转换为 USB 信号，反之亦然。当此类电缆连接到 PC 时，它会在 PC 上创建一个虚拟串行通信端口。您应转到控制面板 -> 系统 -> 设备管理器以查看创建的 COM 端口的名称，然后使用上述终端仿真软件，例如 Hyperterm 或 mikroC Pro for PIC 内置终端仿真器。

![](img/1211a917271e756b4192a7e17be95088_299_0.png)

图 6.81：Hyperterminal 屏幕。

![](img/1211a917271e756b4192a7e17be95088_299_1.png)

图 6.82：使用 mikroC Pro for PIC 内置终端仿真器。

![](img/1211a917271e756b4192a7e17be95088_300_0.png)

图 6.83：使用 mikroC Pro for PIC 终端仿真器显示数据。

## 使用 USB UART 端口

EasyPIC V7 开发板带有板载 USB-RS232 转换器模块，可让您将开发板连接到 PC 的 USB 端口。使用此端口的步骤如下：

- 将跳线 J3 设置为 USB UART。
- 将跳线 J4 设置为 USB UART。
- 将 DIL 开关 SW1 的开关 1 设置为 ON 位置（连接到 RC7）。
- 将 DIL 开关 SW2 的开关 1 设置为 ON 位置（连接到 RC6）。
- 通过 USB 电缆将开发板的 USB UART 端口连接到 PC。

图 6.84 显示了配置为 USB UART 操作的 EasyPIC V7 开发板。

请注意，开发板上的 USB UART 模块使用 FT232RL 芯片转换信号。该芯片要求在使用 USB UART 通信之前，PC 上必须安装 FTDI 驱动程序（称为 VCP_DRIVERS）。该驱动程序可在 EasyPIC V7 产品 DVD 上找到。或者，也可以从 Internet 免费下载。

## MPLAB XC8

图 6.85 显示了该项目的 mikroC Pro for PIC 程序清单（MIKROC-RS232-1.C）。以下是一些重要的 MPLAB XC8 硬件 UART 库函数（“x”可以是 1 或 2，并指定在具有多个 UART 的处理器中要使用的 UART）：

- BusyUSART：如果 UART 发送器忙，此函数返回 1。
- CloseUSART：此函数禁用 UART。
- DataRdyxUSART：如果 UART 接收缓冲区中有可用数据，此函数返回 1。
- getsxUSART：此函数从 UART 读取固定长度的字符。要读取的字符数在函数参数中指定。
- OpenxUSART：此函数配置指定的 UART。该函数有两个参数。第一个参数可以是以下标识符的按位 AND：

### 发送中断：

- UART_TX_INT_ON 发送中断开启
- UART_TX_INT_OFF 发送中断关闭

### 接收中断：

- UART_RX_INT_ON 接收中断开启
- UART_RX_INT_OFF 接收中断关闭

### USART 模式：

- UART_ASYNCH_MODE 异步模式
- UART_SYNCH_MODE 同步模式

## 带 RS232 串行输出的温度计

在此项目中，PC 连接到 PIC18F45K22 微控制器。该项目使用 LM35DZ 类型模拟温度传感器读取环境温度。然后通过 RS232 通信线将温度发送到 PC。PC 在屏幕上显示温度。

该程序使用微控制器的内置 USART。USART 配置为以 9600 波特率运行。

串行 TX 引脚是 RC6，串行 RX 引脚是 RC7。

```
/*
*************************************************************
 Author: Dogan Ibrahim
 Date: September 2013
 File: XC8-RS232-1.C
*************************************************************/
#include <xc.h>
#include <string.h>
#include <stdlib.h>
#include <stdio.h>
#include <plib/adc.h>
#include <plib/delays.h>
#include <stdio.h>
#pragma config config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
  unsigned char i,j;
  for(i = 0; i < s; j++)
  {
    for(i = 0; i < 100; i++) _delay_ms(10);
  }
}

void Newline()
{
  WriteUSART(0x0D);    // Send carriage return
  while(BusyUSART());  // Wait while UART is busy
  WriteUSART(0x0A);    // Send line feed
}

//
// Start of MAIN program
```

图 6.85：MPLAB XC8 程序。





```c
// main()
{
    char *Txt;
    unsigned char msg1[] = "AMBIENT TEMPERATURE";
    unsigned char msg2[] = "==================";
    unsigned int temp;
    float mV;
    char *res;
    int status;

    ANSELA = 1;                    // Configure RA0 as analog
    ANSELC = 0;                    // Configure PORTC as digital
    TRISA = 1;                     // Configure RA0 as input

    Open1USART( USART_TX_INT_OFF &
                USART_RX_INT_OFF &
                USART_ASYNCH_MODE &
                USART_EIGHT_BIT &
                USART_CONT_RX &
                USART_BRGH_LOW,
                12);

    puts1USART(msg1);              // Display heading
    Newline();                     // Newline
    puts1USART(msg2);
    Newline();

    // Configure A/D converter
    OpenADC(ADC_FOSC_2 & ADC_RIGHT_JUST & ADC_12_TAD,
            ADC_CH0 & ADC_INT_OFF,
            ADC_TRIG_CTMU & ADC_REF_VDD_VREF & ADC_REF_VDD_VSS);

    for(;;)                        // Endless loop
    {
        SelChanConvADC(ADC_CH0);   // Select channel 0 and start conversion
        while(BusyADC());          // Wait for completion
        temp = ReadADC();          // Read converted data
        mV = temp * 5000/1024;     // Convert to millivolt
        mV = mV/10.0;              // Convert to Degrees Centigrade
        Txt = ftoa(mV, &status);   // Convert to string

        res = strchr(Txt, '.');    // Locate "."
        *(res+3) = '\0';           // Insert NULL character 2 digits after "."
        puts1USART(Txt);
        Newline();
        Delay_Seconds(1);          // Wait 1 s
    }
}
```

图 6.85（续）

### 传输宽度：

- USART_EIGHT_BIT: 8 位发送/接收
- USART_NINE_BIT: 9 位发送/接收

### 从机/主机选择（仅同步模式）：

- USART_SYNC_SLAVE: 同步从机模式
- USART_SYNC_MASTER: 同步主机模式

### 接收模式：

- USART_SINGLE_RX: 单次接收
- USART_CONT_RX: 连续接收

### 波特率：

第二个参数指定要写入波特率发生器寄存器的值，以实现所需的波特率。用于确定波特率的公式如下（FOSC 为振荡器频率）：

### 异步模式，高速：

```
FOSC/(16 * (spbrg + 1))
```

### 异步模式，低速：

```
FOSC/(64 * (spbrg + 1))
```

### 同步模式：

```
FOSC/(4 * (spbrg + 1))
```

putrsUSART：此函数将字符串（包括 NULL 字符）写入 UART。
ReadUSART：此函数从 UART 读取 1 个字节。
WriteUSART：此函数向 UART 写入 1 个字节。

请注意，在图 6.85 中，必须在程序开头包含头文件 usart.h。UART 模块通过使用以下标识符进行初始化：

```
Open1USART(USART_TX_INT_OFF & \
USART_RX_INT_OFF & \
USART_ASYNCH_MODE & \
USART_EIGHT_BIT & \
USART_CONT_RX & \
USART_BRGH_LOW, \
12);
```

第二个参数指定波特率。在低速模式下，所需波特率为 9600，时钟频率为 8 MHz（Fosc）= 8 × 10^6 Hz，则有

9600 = Fosc/(64 * (spbrg + 1))

或

spbrg = [Fosc/(64 * 9600)] - 1 = 12

## 项目 6.11—微控制器与基于 PC 的计算器

### 项目描述

在本项目中，PC 通过 RS232 电缆连接到微控制器。该项目作为一个简单的整数计算器运行，数字和要执行的操作通过 PC 键盘发送到微控制器，结果在 PC 屏幕上显示。

示例计算如下：

```
CALCULATOR PROGRAM
Enter First Number: 12
Enter Second Number: 2
Enter Operation: +
Result = 14
```

### 项目硬件

本项目的电路图如图 6.86 所示。微控制器的串行通信线（RC6 和 RC7）连接到 MAX232 电平转换芯片，然后通过九针连接器连接到 PC 的串行输入端口（COM1）。

### 项目 PDL

本项目的 PDL 如图 6.87 所示。主程序从 PC 键盘接收两个数字和要执行的操作。数字会在 PC 显示器上回显。操作结果也会在显示器上显示。

![](img/1211a917271e756b4192a7e17be95088_306_0.png)

图 6.86：本项目电路图。

```
BEGIN/NEWLINE
Send carriage return to UART
Send line feed to UART
END/NEWLINE
```

主程序：

```
BEGIN
Configure USART to 9600 Baud
DO FOREVER
    Display "CALCULATOR PROGRAM"
    Display "Enter First Number:"
    Read first number
    Display "Enter Second Number:"
    Read second number
    Display "+"
    Read operation
    Perform required operation
    Convert result into string
    Remove leading spaces from the result
    Display Result
    Display line feed
END
ENDDO
```

图 6.87：项目 PDL。

### 项目程序

本项目的程序清单如图 6.88 所示（MIKRO-RS232-2.C）。程序开头定义了程序中使用的各种消息 msg1 到 msg5。然后，使用 mikroC 库例程 Uart1_Init 将 USART 初始化为 9600 波特率。接着，标题 CALCULATOR PROGRAM 在 PC 显示器上显示。程序使用库函数 Uart1_Read 从键盘读取第一个数字。函数 Uart1_Data_Ready 在读取前检查新数据字节是否已就绪。变量 Op1 存储第一个数字。同样，形成另一个循环，第二个数字读入变量 Op2。然后程序读取要执行的操作（+、-、*、/）。所需操作在 switch 语句内执行，结果存储在变量 Cal 中。然后程序通过调用库函数 LongToStr 将结果转换为字符串格式。使用 Ltrim 内置函数从此字符串中删除前导空格，最终结果存储在字符数组 op 中，并发送到 UART 以在 PC 屏幕上显示。

### 测试程序

本程序可以通过在 PC 上使用终端仿真程序进行测试，如上一项目所述。如果您使用 mikroC Pro for PIC 终端仿真器，则在单击 Connect 按钮之前应进行以下设置：

- 新行设置：CR (0x0D)
- 追加新行

键盘数据应在终端仿真器窗口顶部输入，并单击 Send 按钮。

图 6.89 显示了使用 Hyperterm 终端仿真软件运行该程序的示例。

## 项目 6.12—带 LCD 输出的 GPS

### 项目描述

本项目是关于设计一个基于全球定位系统的系统，以在 LCD 显示器上显示当前位置的纬度和经度。

GPS 是一种卫星导航系统，可在全球任何地方、全天 24 小时、各种天气条件下提供时间和位置信息。目前，该系统被机动车、船舶和航空广泛使用。该系统由美国政府维护，任何拥有 GPS 接收器的人都可以免费使用。

## 带 PC 接口的计算器

在本项目中，PC 连接到 PIC18F45K22 微控制器。该项目是一个简单的整数计算器。用户使用 PC 键盘输入数字。结果在 PC 显示器上显示。

可执行以下操作：

- + - * /

本程序使用微控制器的内置 USART。USART 配置为以 9600 波特率运行。

串行 TX 引脚是 RC6，串行 RX 引脚是 RC7。

作者：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKRO-RS232-2.C

```c
#define Enter 13
#define Plus '+' 
#define Minus '-'
#define Multiply '*'
#define Divide '/'

//
// These functions send carriage-return and line-feed to USART
//
void Newline()
{
  Uart1_Write(0x0D);        // Send carriage return
  Uart1_Write(0x0A);        // Send line feed
}

void main()
{
  unsigned char MyKey, i, j, kbd[12];
  unsigned char *Op;
  unsigned long Cal, Op1, Op2, Key;
  unsigned char msg1[] = "CALCULATOR PROGRAM";
  unsigned char msg2[] = " Enter First Number: ";
  unsigned char msg3[] = " Enter Second Number: ";
  unsigned char msg4[] = " Enter Operation: ";
  unsigned char msg5[] = " Result = ";
}
```

图 6.88：mikroC Pro for PIC 程序。





```c
ANSELC = 0;
// Configure the USART
Uart1_Init(9600);            // Baud = 9600
// Program loop
for(;;)            // Endless loop
{
    MyKey = 0;
    Op1 = 0;
    Op2 = 0;

    Newline();
    Newline();            // Send newline
    Uart1_Write_Text(msg1);    // Send newline
    Newline();            // Send TEXT
    Newline();            // Send newline

    // Get the first number
    Uart1_Write_Text(msg2);    // Send TEXT to USART
    do    // Get first number
    {
        if(Uart1_Data_Ready())    // If a character ready
        {
            MyKey = Uart1_Read();    // Get a character
            if(MyKey == EnterBreak);    // If ENTER key
            Uart1_Write(MyKey);    // Echo the character
            Key = MyKey - '0';
            Op1 = 10*Op1 + Key;    // First number in Op1
        }
    }while(1);

    Newline();

    // Get the second character
    Uart1_Write_Text(msg3);    // Send TEXT to USART
    do    // Get second number
    {
        if(Uart1_Data_Ready())    // Get a character
        {
            MyKey = Uart1_Read();    // If ENTER key
            if(MyKey == EnterBreak);
            Uart1_Write(MyKey);    // Echo the character
            Key = MyKey - '0';
            Op2 = 10*Op2 + Key;    // Second number in Op2
        }
    }while(1);

    Newline();
    //
    // Get the operation
    //
    Uart1_Write_Text(msg4);
    do {
        if(Uart1_Data_Ready())
        {
            MyKey = Uart1_Read(); // Get a character
            if(MyKey == Enter)break; // If ENTER key
            Uart1_Write(MyKey); // Echo the character
            Key = MyKey;
        }
    }while(1);
    //
    // Perform the operation
    //
    // Newline(); // Calculate
    switch(Key)
    {
        case Plus:
            Calc = Op1 + Op2; // If ADD
            break;
        case Minus:
            Calc = Op1 - Op2; // If Subtract
            break;
        case Multiply:
            Calc = Op1 * Op2; // If Multiply
            break;
        case Divide:
            Calc = Op1/Op2; // If Divide
            break;
    }
    LongToStr(Calc, kbd);
    op = Ltrim(kbd);
    Uart1_Write_Text(msg5);
    Uart1_Write_Text(op); // Display result
}
}
```

### Figure 6.88 cont'd
GPS系统由24颗卫星组成，这些卫星在距地球20,000 km高度的六个轨道平面上环绕地球运行。轨道周期约为12小时，因此每颗卫星每天绕地球运行两次。轨道的组织方式使得从地球上的任何一点通常可以看到六颗卫星。要计算位置，至少需要三颗卫星。如果第四颗卫星可用，也可以计算高度。关于GPS系统的理论和运行有很多书籍。此外，互联网上关于此主题也有大量信息。

![](img/1211a917271e756b4192a7e17be95088_311_0.png)

### Figure 6.89: 程序示例运行。

GPS接收器是小型手持设备，用于从卫星接收信息，并在图形显示屏上报告位置（纬度和经度）以及用户的高度。GPS接收器通常提供ASCII输出数据以指示位置和时间信息。这些数据称为NMEA语句，由若干文本组成，每个文本之间用换行符分隔。我们可以读取和解码这些语句以获取当前坐标的信息。

在本项目中，我们将使用一个带有天线的小型GPS接收器板，并在LCD显示屏上显示我们的经度和纬度。

项目的框图如图6.90所示。

## 项目硬件

本项目基于由mikroElektronika制造的GPS Click板（www.mikroe.com）。Click板是为

![](img/1211a917271e756b4192a7e17be95088_311_1.png)

### Figure 6.90: 项目框图。

![](img/1211a917271e756b4192a7e17be95088_312_0.png)

### Figure 6.91: 将GPS Click板连接到EasyPIC V7开发板。（此图的彩色版本，读者请参阅本书的在线版本。）

mikroBUS接口。有许多外围设备的Click板可用，例如LED、A/D转换器、DAC、温度传感器、GPS、继电器、压力传感器、光传感器、加速度计、WiFi、以太网、GSM、指南针等。

mikroBUS是一个2 × 8针母插座，提供接口信号，使许多“Click板”可以连接到此总线。mikroBUS为以下内容提供接口信号：

- 模拟引脚，
- 复位引脚，
- SPI总线引脚（CS、时钟和数据I/O），
- +3.3 V、+5 V、GND，
- PWM输出线，
- 硬件中断引脚，
- UART（TX和RX）引脚，
- I²C总线引脚（时钟和数据）。

EasyPIC V7开发板包含两个相同的mikroBUS连接器，可使最多两个Click板直接连接到板上。图6.91显示GPS Click板连接到EasyPIC V7开发板上的一个mikroBUS连接器。

GPS Click板使用LEA-6S高性能GPS芯片。该板可以通过UART、I²C总线或USB连接与微控制器接口。在本项目中，为简单起见使用UART接口。可以将有源或无源天线连接到该板以提高其灵敏度。工作电压为3.3 V，如果该板在EasyPIC V7开发板外使用，应使用电压调节器提供3.3 V。

图6.92显示了项目的电路图。在此图中，仅显示了到GPS Click板的UART接口（有关此Click板的完整电路图，请参阅mikroelektronika网站）。微控制器的UART TX（RC6）和RX（RC7）引脚直接连接到GPS芯片。PORTB连接到一个LCD，如

![](img/1211a917271e756b4192a7e17be95088_313_0.png)

在以前的项目中。一个LED连接到GPS芯片的Time_Pulse输出以查看设备工作情况。一个天线连接到GPS芯片的RF_IN引脚。

## 项目PDL

GPS接收器生成的NMEA语句以“$”字符开头，后跟语句名称及其参数。每个参数之间用逗号分隔。末尾使用一个校验字节。

下面给出了LEA-6 GPS每秒生成的NMEA语句示例（不同的GPS芯片可能生成不同的语句）：

```
$GPRMC,101241.00,A,5127.36070,N,0003.12726,,0.118,,28813,,A*7F
$GPVTG,,T,,M,0.218,N,0.404,K,A*03
$GPGGA,01241.00,57.36070,N,0003.000,1272,E,1,06,1.0,40.8,M,4.4,M,,*63
$GPGSA,A,329,02,31,25,15,14,,,,,,2.57,1.6,2.01*0C
$GPGSV,2,0,9,24,0,142,25,7,072,21,29,167,189,34,1,52,298,3*79
$GPDLL,517,35744,N,0003,13373E,103109,00,A,465
$GPRMC,101242.00,A,5127.36058,N,0003.12714,E,0.326,,28061.6,40.8,N,454,M,,*6C
```

在微控制器连接到PC并在PC上运行终端仿真器软件后，通过以下程序代码在PC屏幕上获得了上述语句列表。参见项目6.11：

```
Uart1_Init(9600);
for(;;)
```

```
BEGIN
    Define connection between LCD and microcontroller
    Configure PORTB and PORTC as digital output
    Initialize LCD
    Initialize UART to 9600 Baud
    DO
    DO FOREVER
        Read until string "$GPGLL" is detected
        Read until character "*" is detected
        Extract latitude
        Extract longitude
        Display latitude and longitude
        Wait 2 s
    ENDDO
END
```

### Figure 6.93: 项目PDL。

```
{
if(Uart1_Data_Ready() == 1)
{
c = Uart1_Read();
Uart1_Write(c);
}
}
```

当前位置的坐标可以从$GPGLL语句中获得。该语句解码如下：

$GPGLL,517.35744,N,00003.13373,E,103109.00,A,A*65
5127.35744,N 纬度 51度 27.35744分 北纬
00003.1276,E 经度 000度 03.1276分 东经
10124100 定位时间为 10:31:09 UTC
A 数据有效（V = 数据无效）
A 模式（A = 自主，D = 差分）
*65 校验和

程序的PDL如图6.93所示。程序最初搜索字符$GPGLL，然后读取其余文本直到获得换行符。然后提取纬度和经度并在LCD上显示。

## 项目程序

### microC Pro for PIC

mikroC Pro for PIC程序清单如图6.94所示（MIKROC-GPS.C）。在程序开始时，定义LCD与微控制器之间的连接，并将PORTB和PORTC配置为数字。然后初始化LCD，并最初显示消息“无效数据”。然后初始化UART，程序的其余部分在无限循环中执行。





## 带 LCD 输出的 GPS

在本项目中，GPS 连接到 PIC18F45K22 微控制器。读取当前位置的坐标（纬度和经度），并在 LCD 上显示。

本项目使用 GPS Click Board（www.mikroe.com）以及 EasyPIC V7 开发板。GPS 板连接到开发板上的 mikroBUS 连接器之一。

LCD 与前面的项目一样，连接到微控制器的 PORTB。

GPS 与微控制器之间的通信通过串行端口进行。微控制器的 Tx 引脚（RC6）和 RX 引脚（RC7）连接到 GPS 的相应串行引脚。

通过解码 NMEA 语句 $GPGLL 来确定纬度和经度。示例如下：

```
$GPGLL,5127.3574,N,00003.1373,E,103109.00,A,A*65
5127.3574,N Latitude 51 deg. 27.3574 min. North
00003.1276,E Longitude 000 deg. 03.1276 min. East
103109.00 Fix taken at 10:31:09 UTC
A Data valid
A Data autonomous
*65 Checksum
```

该程序假设 NMEA 语句为固定长度。

- 作者：Dogan Ibrahim
- 日期：2013 年 9 月
- 文件：MIKRO_GPS.C

```
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections
```

图 6.94：mikroC Pro for PIC 程序。

```
void main()
{
    unsigned char buffer[50];
    unsigned char i,flag,c;
    unsigned char Lat[13], Lon[13];
    unsigned char gps[]="$GPGLL,";

    ANSELB = 0;
    ANSELC = 0;

    LCD_Init();        // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF); // Disable cursor
    Lcd_Out(1,1,"INVALID DATA"); // Display INVALID DATA to start with

    Uart1_Init(9600);   // Baud = 9600

    for(;;)             // Endless loop
    {
        for(i = 0; i < 50; i++)buffer[i] = 0; // Clear the buffer

        i = 0;
        flag = 0;

        //
        // Read until "$GPGLL," is detected
        //
        while(flag == 0)
        {
            if(Uart1_Data_Ready() == 1)
            {
                c = Uart1_Read();
                if(c == gps[i])
                {
                    i++;
                    if(i == 7)flag=1;
                }
                else i = 0;
            }
        }

        // We come to this point when the string "$GPGLL," has been detected
        //
        Uart1_Read_Text(buffer,"**",255); // Read until "**" detected
        if(buffer[37] == 'A')           // If the sentence is valid
        {
            Lat[0] = buffer[0];
            Lat[1] = buffer[1];
            Lat[2] = 178;               // Degree character
            Lat[3] = '.';
            Lat[4] = buffer[2];
            Lat[5] = buffer[3];
            Lat[6] = 0;                 // Get latitude minutes
            for(i = 0; i < 6; i++)Lat[5+i] = buffer[2+i]; // Get latitude direction
            Lat[11] = buffer[11];
            Lat[12] = 0x00;             // Terminate the string
            Lon[0] = buffer[13];       // Get longitude Degrees
            Lon[1] = buffer[14];
            Lon[2] = buffer[15];
            Lon[3] = 178;              // Degree character
            for(i = 4; i < 6; i++)Lon[5+i] = buffer[16+i]; // Get longitude minutes
            Lon[11] = buffer[25];      // Get longitude direction
            Lon[12] = 0;               // Terminate the string
            Lcd_Cmd(_LCD_CLEAR);       // Clear LCD
            Lcd_Out(1,1,"LAT=");       // Display LAT+
            Lcd_Out_Cp(Lat);           // Display the latitude
            Lcd_Out(2,1,"LON=");       // Display LON+
            Lcd_Out_Cp(Lon);           // Display the longitude
        }
        else                       // If invalid data
        {
          Lcd_Cmd(_LCD_CLEAR);     // Clear LCD
          Lcd_Out(1,1,"INVALID DATA"); // Display INVALID DATA
        }
        Delay_Ms(2000);            // Wait 2 s
    }
}
```

## 图 6.94 续

循环开始时，用于保存 GPS 数据的缓冲区被清除。程序随后从 GPS 读取数据并查找字符串 "$GPGLL."。检测到该字符串后，使用 Uart1_Read_Text 函数从 GPS 读取数据，直到检测到分隔字符 "*"（该字符位于 $GPGLL 语句末尾，校验和之前）。此时，缓冲区包含 $GPGLL 语句的所有参数，从纬度参数开始。程序的其余部分提取纬度和经度参数，并分别加载到名为 LAT 和 LON 的两个字符串数组中。在适当位置添加度数符号和空格后，这些数组在 LCD 上显示。

请注意，检测 NMEA 语句 "GPGLL," 的代码也可以使用以下两行完成。虽然代码看起来更小，但它需要非常大的缓冲区大小（例如 ≥ 1000 个字符），因为所有生成的 NMEA 语句都将被读取，直到将 "$GPGLL." 检测为分隔符：

```
Uart1_Read_Text(buffer, "$GPGLL.", 255);   // Read until "$GPGLL." detected
Uart1_Read_Text(buffer, "**", 255);         // Read until "**" detected
```

该程序每秒检查一次 NMEA 语句的有效性，如果语句无效，则显示消息 INVALID DATA。该程序假设 "$GPGLL." 语句中的参数宽度具有固定大小。虽然大多数 GPS 接收器的情况都是如此，但如果不是这种情况，可能需要先定位逗号，然后提取参数。

示例显示如图 6.95 所示。

![](img/1211a917271e756b4192a7e17be95088_318_0.png)

图 6.95：示例显示。（有关本图的彩色版本，读者请参阅本书的在线版本。）

## 项目 6.13—开关式温度控制

### 项目描述

本项目是关于为小型工厂设计开关式温度控制系统。图 6.96 显示了要设计的系统的框图。

所需温度设置通过键盘输入。使用模拟温度传感器测量工厂的温度。微控制器读取温度

![](img/1211a917271e756b4192a7e17be95088_318_1.png)

图 6.96：系统框图。

![](img/1211a917271e756b4192a7e17be95088_319_0.png)

图 6.97：项目电路图。

每 5 秒读取一次温度，并将其与所需值进行比较。如果所需值高于测量值，则加热器打开。另一方面，如果测量值高于所需值，则加热器关闭。LCD 显示屏连续显示测量温度。如果所需值与测量值之间的绝对差值 > 2 °C，则蜂鸣器每 5 秒鸣响一次作为警报，并且只要温度过高或过低，蜂鸣器保持开启。当所需值与实际值之间的差值 < 2 °C 时，蜂鸣器将关闭。

### 项目硬件

图 6.97 显示了项目的电路图。LCD 与前面的项目一样连接到 PORTC。LM35 模拟温度传感器芯片连接到模拟输入引脚 AN0（RA0）。4 × 4 键盘连接到 PORTC。蜂鸣器连接到引脚 RE1。加热器使用连接到微控制器引脚 RD0 的晶体管和继电器进行控制。

```
BEGIN
  Define LCD to microcontroller connections
  Define Keypad port
  Assign symbols BUZZER, HEATER, ON, OFF to port pins
  Configure PORTB, PORTC, PORTD, PORTE as digital
  Configure RA0 as input, RD0, RE1 and RC0:RC3 as output
  Initialize Keypad and Sound libraries
  Display reading "ON-OFF CONTROL"
  Wait 2 s
  Loop:
    Read desired temperature
    Wait until ENTER is pressed
DO FOREVER
  Read plant temperature from channel 0
  Convert Temperature to Degrees Centigrade
  Display the Set Point and actual plant temperatures
  IF Set Point > Plant temperature
    Turn HEATER ON
    IF Set Point - Plant temperature > 2
      Sound alarm
    ENDIF
  ELSE
    Turn HEATER OFF
    IF Set Point - Plant temperature > 2
      Sound alarm
    ENDIF
  ENDIF
  Wait 5 s
ENDDO
END
```

图 6.98：项目 PDL。

### 项目 PDL

项目 PDL 如图 6.98 所示。

### 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 6.99 所示（MIKROC-ON-OFF.C）。在程序开始时，定义 LCD 与微控制器之间的连接，定义键盘端口，定义 BUZZER、HEATER 以及 ON 和 OFF，并将其作为符号分配给端口引脚，将 PORTB、PORTC、PORTD 和 PORTE 配置为数字。RA0 配置为输入引脚。RD0、RE1、PORTB 和 PORTC 的一半配置为输出引脚。程序随后初始化键盘和声音库。LCD 被清除，消息“ON–OFF CONTROL”显示 2 秒。




## 开关–关闭温度控制

在本项目中，使用简单的开关–关闭型控制器控制装置的温度。

装置温度使用LM35DZ型模拟温度传感器进行测量。LCD有助于输入设定点温度，并实时显示设定点以及实际装置温度。

使用4×4键盘设置所需温度。如果设定温度低于实际装置温度，则加热器继电器接通（ON）。另一方面，如果设定温度高于实际装置温度，则继电器断开（OFF）。如果所需温度与实际温度之间的绝对差值超过2 °C，则蜂鸣器发声。

- LCD连接到PORTB
- 蜂鸣器通过晶体管开关连接到引脚RE1
- 键盘连接到PORTC
- 加热器继电器通过晶体管开关连接到引脚RD0
- LM35DZ温度传感器连接到引脚AN0（RA0）

程序使用内置键盘库函数。

控制动作每5 s执行一次。

作者：Dogan Ibrahim
日期：2013年9月
文件：MIKROC-ON-OFF.C

```c
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

// Keypad module connections
char keypadPort at PORTC;
// End of keypad module connections

#define BUZZER PORTC.RE1

#define HEATER PORTD.RD0
#define Enter 12
#define ON 1
#define OFF 0
//
// // Start of MAIN program
// void main()
{
    unsigned char MyKey,txt[14];
    unsigned int SetPoint;
    unsigned char temp;
    float mV,PlantTemp;

    ANSELB = 0;       // Configure PORTB as digital
    ANSELC = 0;       // Configure PORTC as digital
    ANSELD = 0;       // Configure PORTD as digital
    ANSELE = 0;
    TRISB = 0;        // Configure PORTB as digital
    TRISA_bit = 1;    // Configure AN0 (RA0) as input
    TRISB = 0;        // PORTB are outputs (LCD)
    TRISC = 0;        // RC0-RC7 are inputs
    TRISD_bit = 0;    // is output
    TRISE_bit = 0;    // RE1 is output

    Keypad_Init();    // Initialize keypad library
    Sound_Init(&PORTF,1); // Initialize Sound library
    //
    // Configure LCD
    //
    Lcd_Init();       // Initialize LCD
    Lcd_Cmd(_LCD_CLEAR);
    Lcd_Out(1,1,"ON-OFF CONTROL"); // Display CALCULATOR
    Delay_ms(2000);   // Wait 2 s
    Lcd_Cmd(_LCD_CLEAR); // Clear display

    BUZZER = OFF;     // Turn OFF buzzer to start with
    HEATER = OFF;     // Turn OFF heater to start with
    //
    // On startup read the set point temperature from the keypad
    //
    Lcd_Out(1,1,"Enter Set Point");
    SetPoint = 0;

    Lcd_Out(2,1,"SP: ");
    while(1)
    {
        do
        {
            MyKey = Keypad_Key_Click();
            while(MyKey);
            if(MyKey == Enter)break; // If ENTER pressed
            if(MyKey == 10)MyKey = 0;     // if 0 key pressed
            Lcd_Chr_Cp(MyKey + '0');      // First number in Op1
            SetPoint = 10*SetPoint + MyKey;
        }
    }
    Lcd_Cmd(_LCD_CLEAR);          // Clear LCD
    Lcd_Out(1,1,"SP = ");         // Display SP=
    IntToStr(SetPoint,txt);       // Convert to string
    Lcd_Out_Cp(txt);              //
    Lcd_Out_Cp(" ");              // Remove leading spaces
    Lcd_Out_Cp(txt);              //
    Lcd_Out(2,1,"ENTER to cont.");//
    // Wait until ENTER is pressed
    //
    MyKey = 0;
    while(MyKey != Enter)
    {
      do
      {
        MyKey = Keypad_Key_Click();
      }while(MyKey);
    }
    // Program loop
    //
    for(;;)     // Endless loop
    {
    //
    // Display the SetPoint and the Actual temperatures
    //
    temp = ADC_Read(0);     // Read from AN0 (RA0)
    mV = temp*5000.0/1024.0; // Convert to mV
    PlantTemp = mV/10.0;     // Convert to degrees C
    Lcd_Cmd(_LCD_CLEAR);
    IntToStr(SetPoint,txt); // Convert to string
    Lcd_Out(1,1,"SP=");
    Lcd_Out_Cp(txt);        // Display SP=
    Lcd_Out_Cp(txt);        // Display Set Point
    Lcd_Chr_Cp(178);
    Lcd_Chr_Cp('C');        // Display C
    Lcd_Out(2,1,"AC=");     // Display AC=
    IntToStr(PlantTemp, txt); // Convert to string
    Lcd_Out_Cp(txt);
    Lcd_Chr_Cp(178);        // Display Degree sign
    Lcd_Chr_Cp('C');        // Display C character
    // Implement the ON-OFF controller algorithm
    //
    if(SetPoint > PlantTemp) // If SetPoint is bigger than actual
    {
      // Turn ON heater
      HEATER = ON;
    }
    if((SetPoint - PlantTemp) > 2.0)
        Sound_Play(1000,1000);
    }
    else
    {
        HEATER = OFF;
        if((PlantTemp - SetPoint) > 2.0)
            Sound_Play(1000,1000);
        }
        Delay_ms(5000);
    }
}
```

### 图6.99：mikroC Pro for PIC程序。

程序随后在显示以下消息并等待用户输入所需温度后，从键盘读取所需温度设置（设定点温度）：

输入设定点
SP:

读取所需温度后，程序显示一条消息，提示用户按ENTER键继续。程序的其余部分在一个每5 s重复一次的无限循环内执行。

在此循环中，程序从微控制器的模拟通道0（AN0，即RA0）读取装置温度，并将其存储在浮点变量PlantTemp中（单位：摄氏度）。随后以以下格式显示设定点和实际装置温度（假设设定点温度为25 °C，实际装置温度为20.45189 °C）：

SP = 25 °C
AC = 20.45189 °C

程序的下一部分实现开关–关闭控制算法。如果设定点温度大于测量温度，则装置温度偏低，加热器（HEATER）接通。如果设定点与测量温度之间的差值也大于2 °C，则蜂鸣器（BUZZER）作为报警发声。如果设定点温度小于（或等于）测量温度，则加热器（HEATER）断开。同时，如果设定点与测量值之间的差值大于2 °C，则蜂鸣器（BUZZER）发声。上述过程每5 s重复一次。

图6.99给出的程序可通过以下修改进行改进：

- 设定点温度可以存储在微控制器的电可擦除可编程只读存储器中，因此不需要每次都输入。

![](img/1211a917271e756b4192a7e17be95088_325_0.png)

### 图6.100：示例显示1。（此图的彩色版本，读者请参阅本书在线版。）

![](img/1211a917271e756b4192a7e17be95088_325_1.png)

### 图6.101：示例显示2。（此图的彩色版本，读者请参阅本书在线版。）

![](img/1211a917271e756b4192a7e17be95088_325_2.png)

### 图6.102：示例显示3。（此图的彩色版本，读者请参阅本书在线版。）

![](img/1211a917271e756b4192a7e17be95088_326_0.png)

### 图6.103：示例显示4。（此图的彩色版本，读者请参阅本书在线版。）

![](img/1211a917271e756b4192a7e17be95088_326_1.png)

### 图6.104：示例显示5。（此图的彩色版本，读者请参阅本书在线版。）

- 与简单的开关–关闭相比，可以使用更强大的控制算法（例如PID），
- 目前，设定点温度必须是整数。可以修改键盘输入例程以接受浮点型设定点温度。

图6.99给出的程序超出了编译器的免费2 K限制，用户必须拥有编译器的授权副本才能编译该程序。

图6.100–6.104显示了该项目的示例显示。

# 高级PIC18项目

## 章节大纲

- 项目7.1—蓝牙串行通信—从机模式 333
  - RN41蓝牙模块 334
  - 项目硬件 336
  - SA, <值> 339
  - SM, <值> 340
  - SN, <值> 340
  - SO, <值> 340
  - SP, <字符串> 340
  - SU, <值> 340
  - D 340
  - C, <地址> 341
  - K 341
  - R, 1 341
  - I, <值1>, <值2> 341
  - SR, <十六进制值> 341
  - 项目PDL 346
  - 项目程序 346
  - mikroC Pro for PIC 346
  - MPLAB XC8 355

- 项目7.2—蓝牙串行通信—主机模式 361
  - 项目硬件 361
  - 项目PDL 361
  - 项目程序 363
  - mikroC Pro for PIC 363

- 项目7.3—使用RFID 369
  - 射频识别 369
  - 项目硬件 371
  - CR95HF工作模式 374
  - CR95HF启动序列 374
  - UART通信 374
  - 被动RFID标签 375
  - 项目PDL 377
  - 项目程序 379
  - mikroC Pro for PIC 379
  - MPLAB XC8 387

- 项目7.4—RFID锁 387
  - 项目硬件 388
  - 项目PDL 389




- 项目程序 389
- mikroC Pro for PIC 389
- **项目 7.5—复杂 SPI 总线项目 389**
- 主同步串行端口模块 389
- SPI 模式下的 MSSP 396
- SPI 模式寄存器 397
- SSPSTAT 398
- SSPCON1 398
- SPI 模式下的操作 398
- 向从设备发送数据 400
- 从从设备接收数据 400
- SPI 主模式下的 MSSP 配置 400
- 数据时钟速率 400
- 时钟边沿模式 401
- 启用 SPI 模式 401
- TC72 温度传感器 402
- TC72 读/写操作 404
- TC72 的内部寄存器 405
- 控制寄存器 405
- LSB 和 MSB 寄存器 405
- 制造商 ID 405
- 项目硬件 406
- 程序 407
- MPLAB XC8 407
- 显示负温度 413
- 显示小数部分 414
- **项目 7.6—使用 RTC 芯片的实时时钟 414**
- 项目硬件 425
- 项目 PDL 427
- 项目程序 427
- mikroC Pro for PIC 427
- MPLAB XC8 435
- **项目 7.7—实时闹钟 436**
- 项目硬件 438
- 项目 PDL 438
- 项目程序 439
- mikroC Pro for PIC 439
- **项目 7.8—SD 卡项目—将文本写入文件 439**
- SPI 模式下的 SD 卡操作 449
- 读取数据 451
- 写入数据 451
- 项目描述 452
- 项目硬件 452
- 项目 PDL 453
- 项目程序 453
- mikroC Pro for PIC 453
- MPLAB XC8 457
- 设置配置文件 462
- MPLAB XC8 MDD 库函数 463
- 库选项 464
- 微控制器内存使用 464
- 函数调用序列 465
- 从现有文件读取 465
- 向现有文件写入 465
- 删除现有文件 466

- 项目 7.9 – 基于 SD 卡的温度数据记录仪 466
- 硬件描述 468
- 项目程序 469
- mikroC Pro for PIC 469
- MPLAB XC8 476

- 项目 7.10 – 使用图形 LCD—显示各种图形 477
- 128×64 像素 GLCD 478
- GLCD 操作 480
- mikroC Pro for PIC GLCD 库函数 481
- Glcd_Init 481
- Glcd_Set_Side 482
- Glcd_Set_X 482
- Glcd_Set_Page 482
- Glcd_Write_Data 482
- Glcd_Fill 482
- Glcd_Dot 482
- Glcd_Line 483
- Glcd_V_Line 483
- Glcd_H_Line 483
- Glcd_Rectangle 483
- Glcd_Rectangle_Round_Edges 484
- Glcd_Rectangle_Round_Edges_Fill 484
- Glcd_Box 484
- Glcd_Circle 485
- Glcd_Circle_Fill 485
- Glcd_Set_Font 485
- Glcd_Set_Font_Adv 486
- Glcd_Write_Char 486
- Glcd_Write_Char_Adv 486
- Glcd_Write_Text 486
- Glcd_Write_Text_Adv 487
- Glcd_Write_Const_Text_Adv 487
- Glcd_Image 487
- 项目硬件 487
- 项目程序 487
- mikroC Pro for PIC 487

## 项目 7.11—GLCD 上的气压计、温度计和高度计显示 490

- 项目硬件 493
- 项目 PDL 494
- 项目程序 494
- 项目硬件 494
- mikroC Pro for PIC 494

## 项目 7.12—在 GLCD 上绘制温度变化 501

- 项目描述 501
- 框图 501
- 电路图 501
- 项目 PDL 502
- 项目程序 502
- mikroC Pro for PIC 502

## 项目 7.13—使用以太网—基于 Web 浏览器的控制 508

- 以太网连接 509
- 嵌入式以太网控制器芯片 510
- 嵌入式以太网访问方法 510
- 在 PC 上使用 Web 浏览器 511
- 使用 HyperTerminal 511
- 嵌入式系统发送电子邮件 512
- 使用自定义应用程序 512
- 基于以太网的嵌入式控制项目示例 513
- 项目硬件 513
- 构建 515
- 项目 PDL 516
- 项目软件 516
- 项目程序 516
- mikroC Pro for PIC 516

## 项目 7.14—使用以太网—基于 UDP 的控制 521

- 硬件 521
- PC 程序 521
- 微控制器程序 522
- mikroC Pro for PIC 522

## 项目 7.15—数字信号处理—低通 FIR 数字滤波器项目 522

- 滤波器结构 525
- 硬件 528
- 项目 PDL 528
- 项目程序 529
- mikroC Pro for PIC 529

## 项目 7.16—汽车项目—局部互连网络总线项目 535

- LIN 协议 536
- 项目描述 538
- 项目硬件 538
- 项目 PDL 541
- 项目程序 541
- mikroC Pro for PIC 541
- Get_Response 函数 546

## 项目 7.17—汽车项目—CAN 总线项目 550

- 数据帧 553
- 帧起始 554
- 仲裁字段 554
- 控制字段 554
- 数据字段 554
- CRC 字段 555
- ACK 字段 555
- 远程帧 555
- 错误帧 555
- 过载帧 555
- 比特填充 556
- 名义比特时序 556
- PIC 微控制器 CAN 接口 558
- PIC18F258 微控制器 559
- 配置模式 561
- 禁用模式 561
- 正常操作模式 561
- 仅监听模式 561
- 环回模式 561
- 错误识别模式 562
- CAN 消息传输 562
- CAN 消息接收 562
- 计算时序参数 563
- mikroC Pro for PIC CAN 函数 564
- CAN 总线编程 568
- CAN 总线项目描述—温度传感器和显示 568
- COLLECTOR 处理器 569
- DISPLAY 处理器 569
- DISPLAY 程序 570
- COLLECTOR 程序 574

## 项目 7.18 多任务 578

- 协作式调度 579
- 轮询调度 579
- 抢占式调度 580

## 项目 7.19—使用协作式多任务 581

- 项目硬件 582
- 项目 PDL 582
- 项目程序 582
- mikroC Pro for PIC 582

## 项目 7.19—使用带可变 CPU 时间分配的轮询多任务 590

- 项目描述 591
- 项目硬件 591
- 项目程序 594
- mikroC Pro for PIC 594

## 项目 7.20—步进电机控制项目—简单单极电机驱动 598

- 单极步进电机 598
- 单相全步进序列 598
- 双相全步进序列 598
- 双相半步进序列 599
- 双极步进电机 600
- 项目描述 600
- 项目硬件 601
- 项目 PDL 602
- 项目程序 602
- mikroC Pro for PIC 602

## 项目 7.20—步进电机控制项目—单极电机复杂控制 604

- 项目硬件 604
- 项目程序 604
- mikroC Pro for PIC 604

## 项目 7.21—步进电机控制项目—简单双极电机驱动 608

- 项目描述 608
- 项目硬件 609
- 项目程序 611
- mikroC Pro for PIC 611
- MPLAB XC8 611

## 项目 7.22—直流电机控制项目—简单电机驱动 613

- 项目描述 616
- 项目硬件 617
- 项目程序 618
- mikroC Pro for PIC 618

## 项目 7.23—用于电机速度测量的自制光学编码器 619

- 项目硬件 620
- 项目程序 621
- mikroC Pro for PIC 621

## 项目 7.24—闭环直流电机速度控制—开/关控制 624

- 项目硬件 626
- 项目程序 626
- mikroC Pro for PIC 626

在本章中，我们将使用各种外围设备和协议（例如蓝牙、射频识别 (RFID)、WiFi、以太网、控制器局域网 (CAN) 总线、安全数字 (SD) 卡、通用串行总线 (USB) 和电机控制）开发高级项目。与前一章一样，每个项目的项目描述、硬件设计、程序描述语言 (PDL)、完整程序清单和程序描述将详细介绍。

## 项目 7.1—蓝牙串行通信—从模式

在本项目中，我们将使用蓝牙模块与个人计算机 (PC) 进行通信。程序将从 PC 接收文本消息，并在液晶显示器 (LCD) 上显示它。在本项目中，我们的蓝牙设备用作从设备，PC 用作主设备。

在深入项目细节之前，回顾一下蓝牙设备的工作原理是有价值的。

蓝牙是一种数字通信标准，用于在工业、科学和医疗 (ISM) 频段（2.402 至 2.489 GHz）中使用短波无线电波进行短距离数据交换。蓝牙最初构想于 1994 年，作为 RS232 串行通信的替代方案。蓝牙通信以数据包形式进行，传输数据被分成数据包，每个数据包使用指定的蓝牙信道之一进行传输。共有 79 个信道，每个信道带宽为 1 MHz，起始频率为 2.402 GHz。信道每秒跳频 1600 次，采用自适应跳频算法。由于通信基于射频 (RF)，设备之间无需互相视线即可通信。

每个蓝牙设备都有一个媒体访问控制 (MAC) 地址，通信设备可以根据需要识别并建立链接。

蓝牙通信采用主从结构，一个主设备最多可与七个从设备通信。所有设备共享主设备的时钟。相互接触的蓝牙设备形成一个小网 (piconet)。随时可以在主设备和从设备之间传输数据。主设备可以选择与哪个从设备通信。在有多个从设备的情况下，主设备会在从设备之间切换。蓝牙是一种在各种设备（如手机、笔记本电脑、PC、打印机、传真机、全球定位系统 (GPS) 接收器和数码相机）之间连接和交换数据的安全方式。

蓝牙的主要特点可总结如下：

- 蓝牙标准分为两类。Class 1 设备的通信距离可达 100 米，Class 2 设备可达 10 米，Class 3 设备可达 1 米。
- Class 1 设备耗电 100 mW，Class 2 设备耗电 2.5 mW，Class 3 设备仅耗电 1 mW。
- 数据速率最高可达 3 Mbps。

有效通信距离取决于多种因素，例如天线尺寸和配置、电池状况以及墙壁造成的衰减。




关于蓝牙通信标准的更多信息可以从许多书籍、互联网以及蓝牙专业兴趣小组获得。

## RN41 Bluetooth 模块

在本项目中，将使用由 Roving Networks 制造的流行 RN41 蓝牙模块。RN41（图 7.1）是一款 Class 1 蓝牙模块，可在高达 100 m 的距离内提供最高 3-Mbps 的数据速率。该模块设计用于轻松与嵌入式系统接口。RN41 的基本特性如下：

- 低功耗运行（连接时 30 mA，睡眠模式下 250 µA）；
- 支持通用异步收发传输器（UART）和 USB 数据连接接口；
- 板载陶瓷芯片天线；
- 3.3-V 运行；
- 波特率从 1200 bps 到 921 kbps；
- 用于安全通信的 128 位加密；
- 用于保证数据包传输的纠错功能。

RN41 是一个 35 引脚器件。使用 UART 接口操作时，以下引脚很重要：

- 1: GND
- 3: GPIO6（设置蓝牙模式。1 = 自动主机模式
- 4: GPIO7（设置波特率。1 = 9600 bps，0 = 115 kbps，或固件设置）
- 5: Reset（低电平有效）
- 11: VDD（3.3-V 电源）
- 12: GND
- 13: UART_RX（UART 接收输入）
- 14: UART_TX（UART 发送输出）

![](img/1211a917271e756b4192a7e17be95088_334_0.png)

图 7.1：RN41 蓝牙模块。

- 15: UART_RTS（UART RTS，拉高以禁用主机发送器）
- 16: UART_CTS（UART CTS，如果拉高，则禁用发送器）
- 20: GPIO3（自动发现 = 1）
- 28: GND
- 29: GND

在低速接口中，不使用 RTS 和 CTS 引脚。引脚 3 设置为 1 以启用自动主机模式，引脚 4 设置为 1 以使用 9600 波特率，引脚 5 设置为 1 以进行正常操作，引脚 20 设置为 1 以启用自动发现，GND 和 VDD 引脚连接到地和 3.3-V 电源线。因此，该模块仅需要两个引脚（引脚 13 和引脚 14）即可与微控制器接口。

PIC18F45K22 微控制器使用 +5-V 电源运行。I/O 引脚的输出逻辑高电平最小为 +4.3 V。同样，被识别为逻辑高电平的最小输入电压为 +2.0 V。

RN41 模块使用 +3.3-V 电源运行。最小输出逻辑高电平 VDD - 0.2 = +3.1 V。同样，最大输入逻辑高电平为 VDD + 0.4 = +3.7 V。

RN41 模块不能直接连接到 PIC18F45K22 微控制器。虽然低逻辑电平没有问题，但微控制器的 +4.3 V 输出高电压远大于 RN41 的最大允许输入高电压 +3.7 V。同样，RN41 的最小输出高电压 +3.1 V 刚好足以提供微控制器输入所需的最小逻辑高电平电压（最小 +2.0 V）。在实际应用中，微控制器和 RN41 模块之间使用 +3.3-V 到 +5.0-V 和 +5.0-V 到 +3.3-V 电压转换芯片。可以使用一对晶体管作为开关设计一个简单的电压转换电路，以提供所需的电压电平和正确的逻辑极性。图 7.2 和 7.3 分别显示了 +5.0-V 到 3.3-V 电平转换器和 +3.3-V 到 +5.0-V 电平转换器电路。

![](img/1211a917271e756b4192a7e17be95088_335_0.png)

![](img/1211a917271e756b4192a7e17be95088_336_0.png)

## 项目硬件

本项目使用由 mikroelektronika 制造的 EasyBluetooth 板（HW Rev. 1.02）。这是一个小型插件板，具有以下规格：

- RN41 蓝牙模块，
- 电源选择跳线（+5 或 +3.3 V），
- +5-V 到 +3.3-V 电源稳压器，
- GPIO3、GPIO4、GPIO6 和 GPIO7 引脚的上拉跳线，
- 电压电平转换晶体管电路，
- 用于为微控制器选择信号的双列直插式开关，
- IDC10 连接器。

RN41 蓝牙模块有两种工作模式：数据模式和命令模式。数据模式是默认模式，在此模式下，当模块接收数据时，它只需剥离协议头部和尾部，并将原始数据传递到 UART 端口。同样，要发送的数据会通过添加协议头部和尾部进行封装，然后传递到 UART 进行传输。因此，数据通信过程对微控制器是透明的。

RN41 蓝牙模块的默认配置如下：

- 蓝牙从机模式；
- 引脚代码：1234；
- 串行端口 115,200（在本项目中通过上拉引脚 GPIO7 设置为 9600），八位数据位，无奇偶校验，一位停止位；
- 无流量控制。

将模块置于命令模式并发送适当的 ASCII 字符后，即可对其进行配置。有两种方法可以将模块置于命令模式：通过 UART 端口与模块进行本地通信，以及通过蓝牙链路。新配置在模块重新启动后生效。

在本书中，我们将了解如何通过其 UART 端口配置蓝牙模块。此过程理想情况下要求模块通过其 UART 端口连接到 PC，并使用终端仿真程序（例如 Hyperterm 或 mikroC pro for PIC 内置终端仿真器）。模块重新启动后，必须在 60 秒内发送命令（如有需要，此时间可以更改）。

如果您使用 EasyPIC V7 开发板，可以通过开发板的 USB UART 模块配置蓝牙模块。步骤如下：

- 按如下方式配置 EasyBluetooth 板跳线：
  - DIL 开关 SW1：将 1 设置为 ON（这将 RN41 RX 连接到 UART TX）
  - DIL 开关 SW1：将 4 设置为 ON（这将 RN41 TX 连接到 UART RX）
  - DIL 开关 SW1：将 7 设置为 ON（这将 RN41 RESET 连接到 RC1）
  - 将 J1 设置为 5 V（EasyPIC V7 在 +5 V 下运行）
  - 将 PIO3（GPIO3）设置为 Pull-Up
  - 将 PIO7（GPIO7）设置为 Pull-Up（9600 波特率）

- 按如下方式配置 EasyPIC V7 开发板：
  - 将跳线 J3 设置为 USB UART
  - 将跳线 J4 设置为 USB UART
  - DIL 开关 SW1：将 1 设置为 ON（RC7 到 RX）
  - DIL 开关 SW2：将 1 设置为 ON（RC6 到 TX）
  - J17 到 GND（按下按钮时引脚变为低电平）
  - 在“禁用保护”跳线位置插入一个跳线（靠近按钮电平）

- 使用 USB UART 时，RX 和 TX 引脚应反转，因此无法直接将 EasyBluetooth 板连接到 EasyPIC V7 开发板的 PORTC。

将带有两个母连接器的绝缘位移连接器（IDC）电缆连接到 PORTC，然后使用导线在 IDC 电缆的一端和 EasyBluetooth 板连接器之间进行以下连接：

- 将 RC6 连接到 EasyBluetooth 板的引脚 P7
- 将 RC7 连接到 EasyBluetooth 板的引脚 P6
- 将 RC1 连接到 EasyBluetooth 板的引脚 P1
- 将 VCC 连接到 EasyBluetooth 的引脚 VCC
- 将 GND 连接到 EasyBluetooth 板的引脚 GND

- 将 EasyPIC V7 开发板的 USB UART 端口连接到 PC USB 端口。

- 在 PC 上启动终端仿真程序，并选择串行端口、9600 波特率、8 位、无奇偶校验、1 位停止位和无流量控制。

在终端仿真窗口中输入字符“$$$”，不要有其他字符（例如无回车）。蓝牙模块应响应字符“CMD”。如果蓝牙模块没有响应，请按下 EasyPIC V7 开发板上的按钮 RC1 重置模块，然后再次发送“$$$”字符。

图 7.4 显示了使用 mikroC Pro for PIC 终端仿真器的蓝牙模块响应。请注意，“追加新行”框已禁用，因此在“$$$”之后不会发送任何其他字符。

现在，单击该框启用“追加新行”，并将“新行设置”设置为 CR (0x0D)。现在，输入字符“h”以获取默认配置设置列表。图 7.5 显示了显示的一部分。

输入有效命令时，模块返回字符串“AOK”。如果输入无效命令，模块返回“ERR”，对于未识别的命令则返回“”字符。下面列出了一些有用的命令。命令“—”退出命令模式并返回到数据模式。

各种返回代码具有以下数值：

命令有三种类型：设置命令、获取命令、更改命令、操作命令和通用输入输出（GPIO）命令。

![](img/1211a917271e756b4192a7e17be95088_338_0.png)

图 7.4：来自蓝牙模块的“CMD”响应。




![](img/1211a917271e756b4192a7e17be95088_339_0.png)

### 图 7.5：默认配置设置的一部分。

设置命令：这些命令将信息存储到闪存中。更改在断电重启或重新启动后生效。

获取命令：这些命令检索并显示存储的信息。

更改命令：这些命令临时更改各种设置的值。

操作命令：这些命令执行诸如连接之类的操作。

GPIO 命令：这些命令配置和操作 GPIO 信号。

下面给出了一些常用命令示例（完整命令列表的详细信息可从制造商的数据表中获得）：

### SA, <value>

当远程设备尝试连接时，此命令强制进行身份验证。<value> 可以是 0、1、2 或 4。默认值为 1，此时远程主机会收到配对提示。用户应在远程设备上按 OK 或 YES 进行身份验证。

### SM, <value>

此命令设置操作模式。选项如下

- 0: 从模式
- 1: 主模式
- 2: 触发模式
- 3: 自动连接主模式
- 4: 自动连接 DTR 模式
- 5: 自动连接任意模式
- 6: 配对模式

默认值为 0。

### SN, <value>

此命令设置设备名称。在以下示例中，设备名称设置为 Micro-Book：

```
SN.Micro-Book
```

### SO, <value>

此命令设置扩展状态字符串（最多八个字符）。设置后，两条状态消息将发送到本地串行端口：当建立 Bluetooth 连接时，设备发送字符串 <string>CONNECT。同样，在断开连接时，设备发送字符串 <string>DISCONNECT。

### SP, <string>

此命令设置安全 PIN 码。字符串最多可为 20 个字符。默认值为 1234。

### SU, <value>

此命令设置波特率。有效值为 1200、2400、4800、9600、19.2、28.8、38.4、57.6、115、230、460 或 921 K。默认值为 115 K 或 9600，由 GPIO7 引脚设置。

### D

此命令显示基本设置，例如地址、名称和 PIN 码。图 7.6 显示了一个示例。

![](img/1211a917271e756b4192a7e17be95088_341_0.png)

### 图 7.6：使用 D 命令显示基本设置。

### C, <address>

此命令强制设备连接到指定的远程地址，地址必须以十六进制格式指定。

### K

此命令断开当前连接。

### R,1

此命令导致 Bluetooth 模块重新启动。

### I, <value1>, <value2>

此命令扫描设备。<value1> 是扫描时间，如果未指定，则假设为 10 秒。最大扫描时间为 48 秒。<value2> 是设备的可选 COD。

### SR, <hex value>

此命令将远程地址存储为 12 位十六进制代码（6 字节）。可以使用此命令指定两个附加字符：

SR.I 写入使用查询命令获得的最后一个地址。当范围内只有一个其他 Bluetooth 设备时，此选项很有用。

SR,Z 擦除任何存储的地址。

## 建立连接

RN41 Bluetooth 模块有多种操作模式。默认情况下，RN41 Bluetooth 模块是从设备，而其他设备（例如 PC）是主设备。假设设备配置为从设备，连接到主设备的步骤如下：

- 发现：此阶段仅在从模式下可用。当我们在从模式下打开设备时，它会自动可被发现。在此阶段，Bluetooth 设备准备好与其他设备配对，并广播其名称、配置文件和 MAC 地址。如果主设备是 PC，则蓝牙管理器会显示可发现设备列表（如果有多个）。

- 配对：在此阶段，主设备和从设备验证 PIN 码，如果验证成功，它们会交换安全密钥，并建立链接密钥。在 PC 上双击蓝牙管理器将与设备配对并创建用于通信的虚拟串行 COM 端口。

- 连接：如果配对成功且建立了链接密钥，则主设备和从设备相互连接。

如果设备配置为主设备，则连接到从设备的步骤如下：

- 当模块接收到连接命令时会建立连接。远程节点的 Bluetooth 地址可以在命令字符串中指定。当我们希望发起连接而不是接收连接时，主模式很有用。请注意，在主模式下，设备既不可发现也不可连接。

RN41 Bluetooth 模块还支持自动连接模式，模块在上电时自动建立连接，并在连接丢失时重新连接。

## 手动连接示例

本节给出了一个手动连接示例，以展示连接到主设备的步骤。这里，我们假设主设备是 PC，并且 PC 上已启用 Bluetooth：

- 确保 PC 上的 Bluetooth 已启用以接受连接。打开 Bluetooth 设置并启用发现，如图 7.7 所示。

- 按照前面所述配置并将 EasyBluetooth 板连接到 PORTC，配置 EasyPIC V7 开发板，将开发板上的 USB UART 通过电缆连接到 PC USB 端口。在 PC 上启动终端仿真软件。进入命令模式（按 RCI 按钮并输入 $$$，不要输入任何其他字符）。将设备命名为“Bluetooth-Slave”（可选，命令 SN），将扩展状态字符串设置为“Slave”（可选，命令 SO），将模式设置为从模式（可选，命令 SM），启用身份验证（可选，命令 SA），将密码更改为 1234（命令 SP），查找 Bluetooth 设备（命令 I），并存储找到的设备地址（命令 SR）。这些步骤如图 7.8 所示。

![](img/1211a917271e756b4192a7e17be95088_343_0.png)

### 图 7.7：启用 PC 以接受连接。

![](img/1211a917271e756b4192a7e17be95088_343_1.png)

### 图 7.8：查找 Bluetooth 设备的步骤。

![](img/1211a917271e756b4192a7e17be95088_344_0.png)

### 图 7.9：输入密码。

- 连接（命令 C）。输入密码（默认 1234），如图 7.9 所示。您应该会收到一条消息，表明设备已添加到计算机（图 7.10）。

您可以通过单击“蓝牙设备”然后选择“显示 Bluetooth 设备”来检查设备是否已添加到计算机（图 7.11。设备名称为“Bluetooth-Slave”）。

- 通过输入字符“--”退出命令菜单。Bluetooth 设备应响应字符串“END”。

图 7.12 显示了项目的电路图。RN41 Bluetooth 模块的 RX、TX 和 RESET 引脚分别连接到微控制器的引脚 RC7（UART RX）、引脚 RC6（UART TX）和引脚 RC1。

如果您将 EasyBluetooth 板与 EasyPIC V7 开发板一起使用，应直接将 EasyBluetooth 板插入开发板的 PORTC 连接器（无需引脚反转），然后在 EasyBluetooth 板上配置以下跳线：

- DIL 开关 SW1：将 1 设置为 ON（这将 RN41 RX 连接到 UART TX）
- DIL 开关 SW1：将 4 设置为 ON（这将 RN41 TX 连接到 UART RX）
- DIL 开关 SW1：将 7 设置为 ON（这将 RN41 RESET 连接到 RC1）

![](img/1211a917271e756b4192a7e17be95088_344_1.png)

### 图 7.10：设备已添加到计算机。

![](img/1211a917271e756b4192a7e17be95088_345_0.png)

图 7.11：检查新设备是否已添加到计算机。

![](img/1211a917271e756b4192a7e17be95088_345_1.png)

图 7.12：项目电路图。

![](img/1211a917271e756b4192a7e17be95088_346_0.png)

图 7.13：EasyBluetooth 板跳线设置。

将 J1 设置为 5 V（EasyPIC V7 在 +5 V 下运行）
将 PIO3 (GPIO3) 设置为上拉
将 PIO7 (GPIO7) 设置为上拉（9600 波特率）

CTS 和 RTS 引脚连接到 EasyBluetooth 板上的焊盘 (CN2)，在本项目中未使用。

图 7.13 显示了 EasyBluetooth 板上的跳线设置。

## 项目 PDL

项目 PDL 如图 7.14 所示。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.15 (MIKROC-BLUE1.C) 所示。以下序列描述了程序执行的操作：

- 进入命令模式（命令 $$$）。





## 主程序

```
BEGIN
    Define the connection between the LCD and microcontroller
    Configure PORTB and PORTC as digital
    Configure RC1 as output
    Enable UART Interrupts
    Initialize LCD
    Initialize UART to 9600 baud
    Reset the Bluetooth device
    Get into command mode
    Set device name
    Set extended status
    Set slave mode
    Enable authentication
    Set baud rate
    Wait until connected by the master
    DO FOREVER
        IF message received flag is set
            Display message on the LCD
        ENDIF
    ENDDO
END
```

```
BEGIN/INTERRUPT
    IF this is UART receive interrupt
        IF command mode
            Return command response
        ELSE
            Get message
            Set message received flag
        ENDIF
        Clear UART interrupt flag
    ENDIF
END/INTERRUPT
```

```
BEGIN/SEND_COMMAND
    DO WHILE correct response not received
        Send command to Bluetooth module
        Send carriage-return character
        Wait 500ms
    ENDDO
END
```

### 图 7.14：项目 PDL。

- 通过发送以下命令配置设备（这些命令是可选的，如果需要可以使用默认值）：
  - 设备名称（命令 SN），
  - 扩展状态（命令 SO），

## 蓝牙通信

这个项目关于蓝牙通信。在这个项目中，蓝牙模块以从机模式使用。PIC以主机模式使用。发送到从机模块的消息在LCD上显示。

本项目使用Easy Bluetooth开发板（www.mikroe.com），连接到EasyPIC V7开发板的PORTC。LCD与前面的项目一样连接到微控制器的PORTB。

作者：Dogan Ibrahim  
日期：2013年9月  
文件：MIKROE-BLUE1.C

```
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define RESET PORTC.RC1

const CMD = 1;
const AOK = 2;
const CONN = 3;
const END = 4;

unsigned char Command_Mode, temp, Response, Data_Received;
unsigned char Buffer[6], Txt[16];
unsigned char Cnt = 0;
unsigned char i = 0;

// UART receive interrupt handler. In Command Mode we get the following responses:
// CMD, AOK, END, CONN. The interrupt handler returns responses in command mode
// and also stores the received data from the master
//
void interrupt(void)
{
if(PIR1.RC1IF == 1) // Is this a UART receive interrupt ?
{
    temp = UART1_Read();          // Read the received character
    if(Command_Mode == 1 && temp != 0x0)
    {
        Buffer[Cnt] = temp;
        Cnt++;
        if(Cnt == 4)
        {
            if(Buffer[0] == 'C' && Buffer[1] == 'O' && Buffer[2] == 'N' && Buffer[3] == 'N')
            {
                Response = CONN;
                Cnt = 0;
            }
        }
        if(Cnt == 5)
        {
            Cnt = 0;
            Response = 0;
            if(Buffer[0] == 'C' && Buffer[1] == 'Y' && Buffer[2] == 'D' && Buffer[3] == 0x0D &&
            if(Buffer[0] == 'O' && Buffer[1] == 'K' && Buffer[2] == 0x0D &&
            if(Buffer[0] == 'A' && Buffer[1] == 'O' && Buffer[2] == 'K' &&
            if(Buffer[0] == 'E' && Buffer[1] == 'N' && Buffer[2] == 'D' && Buffer[3] == 0x0D &&
            Buffer[4] == 0x0A)Response = END;
            }
        }
    }
    else
    {
        if(temp == 0x0D)          // If End of data
        {
            Data_Received = 1;    // End of data received flag
            Tx[i] = 0x0;          // Terminate data with NULL
        }
        else
        {
            Tx[i] = temp;         // Store received data
            i++;                  // Increment for next character
        }
        PIR1.RC1IF = 0;           // Clear UART interrupt flag
    }
}
```

### 图 7.15：用于PIC的mikroC Pro程序。

```
// Send a command to the Bluetooth Module. The first argument is the command string
// to be sent to the Bluetooth module. The second argument is the Response expected
// from the module (can be CMD, ACK, CON, or CONN)
//
void Send_Command(char *msg, unsigned char Resp)
(
    do
    {
        UART1_Write_Text(msg);
        UART1_Write(0x0D);
        Delay_Ms(500);
    }while(Response != Resp);
}
```

### 图 7.15（续）

```
// Start of MAIN program
//
// void main()
```

```
(
    ANSELB = 0;                    // Configure PORTB as digital
    ANSELC = 0;                    // Configure PORTC as digital
    TRISC1_bit = 0;                // Configure RC1 as an output
    //
    // Enable UART receive interrupts
    //
    PIE1.RCIE = 1;                 // Clear UART1 interrupt flag
    INTCON.PEIE = 1;               // Enable UART1 interrupts
    INTCON.GIE = 1;                // Enable global interrupts
    //
    LCD_Init();                    // initialize LCD
    Lcd_Cmd(_LCD_CLEAR);           // Clear LCD
    Lcd_Cmd(_LCD_CURSOR_OFF);      // Cursor off
    Lcd_Out(1,1," CMD Mode");      // Display message
    //
    UART1_Init(9600);              // Initialize UART1 to 9600 Baud
    //
    Command_Mode = 1;              // We are getting into Command Mode
    RESET = 0;                     // Reset the Bluetooth module
    Delay_Ms(100);
    RESET = 1;
    Delay_Ms(1000);                // End of Resetting the Bluetooth module
    //
    do                             // Send $$$ until in command mode
    {
        UART1_Write_Text("$$$");   // Get into command mode
        Delay_Ms(1000);
    }while(Response != CMD);
    //
    Send_Command("SN,Bluetooth-Testing",AOK); // Set device name
    Send_Command("SO,Slave", AOK);            // Set extended status
    Send_Command("SM,0", AOK);                // Set to slave mode
    Send_Command("SA,1", AOK);                // Enable authentication
    Send_Command("SP,1234", AOK);             // Set pass code
    Send_Command("---", 100);                 // Exit command mode
```

### 图 7.15（续）

```
Lcd_Out(1,1,"Connecting");    // Display message
while(Response == CONN);    // Wait until connected
Command_Mode = 0;
Data_Received = 0;    // Now we are in Data mode
Lcd_Out(1,1,"Connected");
// Display received messages on the LCD
for(;;)
{
  i = 0;
  while(Data_Received == 0);    // Wait until data up to CR is received
  Data_Received = 0;    // Clear data receive flag
  Lcd_Cmd(_LCD_CLEAR);    // Clear LCD
  Lcd_Out(1,1,"Received Data:");    // Display "Received Data:" on first row
  Lcd_Out(2,1,Rx1);    // Displayed received data
  for(i = 0; i < 15; i++) Rx1[i] = 0;    // Clear buffer for next time
}
}
```

### 图 7.15（续）

- 从机模式（命令 SM），
- 启用身份验证（命令 SA），
- 设置密码（命令 SP），
- 退出命令模式（命令 "---"）。
- 等待来自主机（PC）的连接请求。
- 从主机读取数据并在LCD上显示。

在程序开始时，定义了LCD与微控制器之间的连接，将符号RESET分配给端口引脚RC1，并定义了各种模块响应。

主程序将PORTB和PORTC配置为数字，RC1引脚配置为输出引脚。初始化LCD，UART模块初始化为以9600波特率运行，并重置蓝牙模块。

程序随后通过发送字符"$$$"并等待接收响应字符串"CMD"，将蓝牙模块置于命令模式。此过程重复进行，直到从蓝牙模块接收到响应。一旦收到正确响应，就会向模块发送命令以设置设备名称、扩展状态、模式等。使用函数Send_Command向模块发送命令。该函数由以下代码组成：

```
void Send_Command(char *msg, unsigned char Resp)
{
  do
  {
    UART1_Write_Text(msg);
```



```
UART1_Write(0x00);
Delay_Ms(500);
}while(Response != Resp);
}
```

第一个参数是命令字符串，而第二个参数是模块的预期响应。要发送的最后一条命令是“--”，它退出命令模式并等待来自主设备的连接。一旦建立连接，程序将等待直到从主设备接收到数据（直到变量 Data_Received 变为 1）。字符数组 Txt 中接收到的文本消息在 LCD 的第二行显示。然后清除 Txt，准备接收下一条消息。

命令和数据在 UART 数据接收中断服务例程（ISR）内接收。在 ISR 开头，程序检查中断原因是否确实是 UART 数据接收。如果是，接收到的数据将存储在变量 temp 中。如果我们处于命令模式（Command_Mode = 1），则接收到的字符必须构成命令响应的一部分，该字符存储在字符数组 Buffer 中。接收四个字符后，程序检查接收到的响应是否为“CONN”，如果是，则将 Response 设置为 CONN；否则，再接收两个字符，并检查响应是否为“CMD”、“AOK”或“END”之一，后面跟有回车符（0x0D）和换行符（0x0A）。正确的响应将返回给主程序。如果我们处于数据模式（Command_Mode = 0），则 temp 中的接收字符被复制到字符数组 Txt。如果检测到数据结束（0x0D），则在 Txt 末尾插入一个 NULL 字符将其转换为字符串。

各命令的响应如下：

| 命令 | 响应 |
| :--- | :--- |
| $$$ | CMD<cr><lf> |
| SN<cr> | AOK<cr><lf> |
| SO<cr> | AOK<cr><lf> |
| SM<cr> | AOK<cr><lf> |
| SA<cr> | AOK<cr><lf> |
| SP<cr> | AOK<cr><lf> |
| --<cr> | END<cr><lf> |

## 测试程序

在本节中，我们将了解如何连接到 PC 主设备，从 PC 接收消息，然后在 LCD 上显示该消息。本测试使用 Windows 7 PC。

- 确保 PC 上的 Bluetooth 适配器已打开，并且 PC 已设置为允许 Bluetooth 设备查找计算机（如果不是这种情况，请在状态栏的隐藏图标中打开“Bluetooth Devices”，然后打开“Open Settings”并按需要配置）。
- 编译并运行程序。您应该在 LCD 上看到消息“Connecting”。

![](img/1211a917271e756b4192a7e17be95088_353_0.png)

### 图 7.16：设备“Bluetooth Testing”。

- 在 PC 上打开“Bluetooth Devices”。选择“Add a Device”。您应该能看到设备名称“Bluetooth Testing”（图 7.16）。双击该设备，程序将要求您输入配对代码（图 7.17）。输入“1234”（图 7.18）。主设备现在应连接到我们的从设备。

您现在可以向从设备发送消息了。消息可以通过查找 PC 上 Bluetooth 用于发送数据的 COM 端口来发送。在 PC 上打开“Bluetooth Devices”。然后，打开“Open Settings”，单击“COM Ports”并查看哪个端口被分配用于发送数据。在图 7.19 中，COM17 是所需的端口。

现在，我们可以通过 COM17 向 Bluetooth 模块发送数据。启动 Hyperterm 终端仿真软件，为“Connect using”键入 COM17。选择 9600 波特、8 位、无奇偶校验、无流控。键入一条消息，然后按 Enter 键。您应该能在 LCD 上看到显示的消息。请注意，默认情况下，您在 Hyperterm 窗口中键入的字符不会回显。您可以通过选择并启用 File → Properties → Settings → ASCII Setup → Echo Typed Characters Locally 来打开回显。图 7.20 显示了一条示例消息。

![](img/1211a917271e756b4192a7e17be95088_353_1.png)

### 图 7.17：请求配对代码。

![](img/1211a917271e756b4192a7e17be95088_354_0.png)

### 图 7.18：输入配对代码。

![](img/1211a917271e756b4192a7e17be95088_354_1.png)

### 图 7.19：COM17 已分配用于发送数据。

![](img/1211a917271e756b4192a7e17be95088_354_2.png)

### 图 7.20：LCD 上显示的示例消息。

Bluetooth 连接可以断开，设备可以轻松从 PC 中删除。打开“Bluetooth Devices”，单击“Show Bluetooth Devices”，右键单击设备，然后选择“Remove Device”。下次连接时，您需要再次输入通行代码。

## 修改

图 7.20 中的程序可用于远程控制应用。例如，以下修改展示了如何向 Bluetooth 模块发送消息以打开 PORTD 所需的发光二极管（LED）。为简单起见，我们将假设消息格式为

```
PD - nnn
```

其中 nnn 是要发送到 PORTD 的三位十进制数据（000–255）。

在程序开头插入：

```
ANSELD = 0; // Configure PORTD as digital
TRISD = 0; // Configure PORTD as output
PORTD = 0; // Clear PORTD to start with
```

按如下方式修改程序的最后部分：

```
for(;;) // Display received messages on the LCD
{
i = 0;
while(Data_Received == 0); // Wait until data up to CR is received
Data_Received = 0; // Clear data received flag
Lcd_Cmd(_LCD_CLEAR); // Clear LCD
Lcd_Out(1,1,"Received Data:"); // Display "Received Data:"
Lcd_Out(2,1,Txt); // Displayed the received data
// Check for command PD - nn and set PORTD accordingly
if(Txt[0] == 'P' && Txt[1] == 'D' && Txt[2] == '-')
{
i = 100*(Txt[3]-'0') + 10*(Txt[4] - '0') + Txt[5] - '0';
PORTD = i;
}
for(i = 0; i < 15; i++)Txt[i] = 0; // Clear buffer for next time
}
```

例如，输入命令 PD = 067 将打开 PORTD 的 LED 6、1 和 0。

## MPLAB XC8

MPLAB XC8 程序类似，完整的程序清单如图 7.21 所示（XC8-BLUE1.C）。请注意，MPLAB XC8 版本的程序中的 LCD 连接与之前 MPLAB XC8 项目中描述的不同。此外，由于 MPLAB XC8 UART 函数 putsUSART 也发送 NULL 字符到

## 蓝牙通信

本项目关于在项目中使用 Bluetooth 通信。在本项目中，Bluetooth 模块以从模式使用。PIC 以主模式使用。发送到从模块的消息在 LCD 上显示。

本项目使用 Easy Bluetooth 板（www.mikroe.com），连接到 EasyPIC V7 开发板的 PORTC。LCD 连接到微控制器的 PORTB，与之前的 MPLAB XC8 项目一样。

作者：Dogan Ibrahim
日期：2013 年 9 月
文件：XC8-BLUETOOTH.C

```
/******************************************************************/
#include <xc.h>
#include <string.h>
#include <plib/uart.h>
#include <plib/delays.h>
#include <stdlib.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000
#define RST PORTCbits.RC0
unsigned char CMD = 1;
unsigned char AOK = 2;
unsigned char CONN = 3;
unsigned char END = 4;
unsigned char Command_Mode, temp, Response, Data_Received;
unsigned char Buffer[6], Txt[16];
unsigned char cnt = 0;
unsigned char i = 0;
// UART receive interrupt handler. In Command Mode we get the following responses:
// CMD, AOK, END, CONN. The interrupt handler returns responses in command mode
// and also stores the received data from the master
void interrupt isr(void)
{
    if(PIR1bits.RC1IF == 1)    // Is this a UART receive interrupt ?
    {
        temp = getc1USART();    // Read the received character
        if(Command_Mode == 1 && temp != 0x0)
        {
            Buffer[cnt] = temp;
            cnt++;
            if(cnt == 4)
            {
if(Buffer[0] == 'C' && Buffer[1] == 'O' && Buffer[2] == 'N' && Buffer[3] == 'N')
{
    Response = CONN;
    cnt = 0;
}
if(cnt == 5)
{
    cnt = 0;
    Response = 0;
    if(Buffer[0] == 'C' && Buffer[1] == 'M' && Buffer[2] == 'D' && Buffer[3] == 0x0D &&
    Buffer[4] == 0x0A|Response == CMD;
    if(Buffer[0] == 'A' && Buffer[1] == 'O' && Buffer[2] == 'K' && Buffer[3] == 0x0D &&
    Buffer[4] == 0x0A|Response == AOK;
    if(Buffer[0] == 'S' && Buffer[1] == 'N' && Buffer[2] == 'D' && Buffer[3] == 0x0D &&
    Buffer[4] == 0x0A|Response == END;
}
else
{
    if(temp == 0x0D) // If END of data
    {
    Data_Received = 1; // End of data received flag
    Txt[j] = 0x0; // Terminate data with NULL
    }
    else
    {
    Txt[j] = temp; // Store received data
    j++; // Increment for next character
    }
    PIR1bits.RC1IF = 0; // Clear UART interrupt flag
}
}

//
// This function creates seconds delay. The argument specifies the delay time in seconds
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i, j;
    for(j = 0; j < s; j++)
    {
    for(i = 0; i < 100; i++)_delay_ms(10);
    }
}
//
```

### 图 7.21：MPLAB XC8 程序。





```c
// This function creates milliseconds delay. The argument specifies the delay time in ms
//
void Delay_Ms(unsigned int ms)
{
    unsigned int i;
    for(i = 0; i < ms; i++) _delay_ms(1);
}
```

```c
// This function creates 18 cycles delay for the xlcd library
//
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```c
// This function creates 15 ms delay for the xlcd library
//
void DelayPORXLCD( void )
{
    __delay_ms(15);
    return;
}
```

```c
// This function creates 5 ms delay for the xlcd library
//
void DelayXLCD( void )
{
    __delay_ms(5);
    return;
}
```

```c
// This function clears the screen
//
void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}
```

```c
//
// This function moves the cursor to position row,column
//
void LCD_Move(unsigned char row, unsigned char column)
{
  char daddr = 40*(row-1) + column;
  while (BusyXLCD());
  SetDDRamAddr( daddr );
}
```

```c
//
// This function sends commands to the Bluetooth module. The response is checked
// after sending a command
//
void Send_Command(const char msg[], unsigned char Resp)
{
  unsigned char i;

  do
  {
    i = 0;
    do
    {
      while(Busy1USART());    // Check if UART is busy
      putc1USART(msg[i]);     // Send to UART
      i++;
    }while(msg[i] != 0x00);   // Until NULL terminator detected

    while(Busy1USART());
    putc1USART(0x0D);         // Send carriage-return at the end
    Delay_Ms(500);
  }while(Response != Resp);
}
```

```c
//
// Start of MAIN program
//
void main()
{
  ANSELB = 0;      // Configure PORTB as digital
  ANSELC = 0;      // Configure PORTC as digital
  TRISCbits.RC1 = 0; // Configure RC1 as an output

  // Enable UART receive interrupts
  //

  PIE1bits.RC1IE = 1;  // Clear UART1 interrupt flag
  INTCONbits.PEIE = 1; // Enable UART1 interrupts
  INTCONbits.GIE = 1;  // Enable global interrupts
}
```

图 7.21 续

```c
//
// Configure the LCD to use 4-bits, in multiple display mode
//
// Delay_Seconds(1);
OpenXLCD(FOUR_BIT & LINES_5X7);

Open1USART(UART_TX_INT_OFF & // Initialize UART
    USART_RX_INT_ON &
    USART_ASYNCH_MODE &
    USART_EIGHT_BIT &
    USART_CONT_RX &
    USART_BRGH_LOW,
    12);
while(BusyXLCD()); // Wait if the LCD is busy
WriteCmdXLCD(DON); // Turn Display ON
while(BusyXLCD()); // Wait if the LCD is busy
WriteCmdXLCD(0x06); // Move cursor right
LCD_Clear(); // Clear LCD
LCD_Move(1,1);
putrsXLCD("Cmd Mode"); // Display message
Command_Mode = 1;
RST = 0; // Getting into Command Mode
Delay_Ms(100); // Reset the Bluetooth module
RST = 1;
Delay_Seconds(1);
do // End of Reset
{ // Get into command mode
    putc1USART('$'); // Into command mode
    while(BusyUSART());
    putc1USART('$');
    while(BusyUSART());
    putc1USART('$');
    Delay_Seconds(1);
}while(Response != 'CMD');

Send_Command("SN,BLUETOOTH2",AOK); // Set device name
Send_Command("SO,SLAVE",AOK); // Set extended status
Send_Command("SM,0",AOK); // Set into slave mode
Send_Command("SA,1",AOK); // Enable authentication
Send_Command("SP,12&4",AOK); // Set pass code
Send_Command("~~", CMD); // Exit command mode
LCD_Move(1,1); // END;
putrsXLCD("Connecting"); // Display message
while(Response != CONN); // Wait until connected

Command_Mode = 0; // Now we are in Data mode
Data_Received = 0;
```

图 7.21 续

```c
LCD_Move(1,1);
putrsXLCD("Connected ");
//
// The received message is displayed inside this loop
//
for(;;) {
// Endless loop
{
i = 0;
while(Data_Received == 0);
// Wait until CR is received
Data_Received = 0;
// Clear data received flag
LCD_Clear();
// Clear LCD
LCD_Move(1,1);
putrsXLCD("Received Data:");
// Display "Received Data." on
LCD_Move(2,1);
// Display the received data
putrsXLCD(Tx);
// Clear buffer for next time
for(i = 0; i < 15; i++)Tx[i] = 0;
}
}
```

图 7.21 续

在UART中，我们使用了putcUSART函数向蓝牙模块发送字符，没有额外的字节。

## 项目 7.2—蓝牙串行通信—主机模式

在本项目中，我们将使用蓝牙模块与PC进行通信。程序将连接到PC，然后向PC发送一条文本消息，该消息将显示在屏幕上。在本项目中，我们的蓝牙设备用作主设备，PC用作从设备。

本项目与前一个项目非常相似。在此，连接建立后，消息“Bluetooth Test”将每秒发送到主设备。LCD用于显示各种消息以及发送到从设备的文本。

### 项目硬件

本项目的电路图和硬件配置与前一个项目中给出的相同。

### 项目PDL

项目PDL如图7.22所示。

### 主程序：

```
BEGIN
  Define connection between LCD and microcontroller
  Configure PORTB and PORTC as digital outputs
  Enable UART receive interrupts
  Initialize LCD
  Initialize UART to 9600 Baud
  Get UART command mode
  Set Device name (command SN)
  Extended status (command SO)
  Slave mode (command SM)
  Enable authentication (command SA)
  Set pass code (command SP)
  Look for Bluetooth devices (command I)
  Save the address of the found Bluetooth device (command SR)
  Configure slave device (command C)
DO FOREVER
  Send text "Bluetooth Test" to the slave device
  Display text "Bluetooth Test" on the LCD
  Wait 1 second
  Clear LCD
END
ENDDO
```

### 中断服务程序：

```
BEGIN
  IF this is a UART receive interrupt
    Read received character
    ELSE IF command mode
      Return CMD
    ELSE IF AOK
      Return AOK
    ELSE IF Return
      Return IDone
    ELSE IF CONNECT
      Return CONN
  ENDIF
END
```

```
BEGIN/ Send_Command
  Send text to UART
  Send carriage-return character to UART
  Wait 500ms
END/Send_Command
```

### 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC程序清单如图7.23所示（MIKROC-BLUE2.C）。以下序列描述了程序执行的操作：

- 进入命令模式（命令 $$$）。
- 通过发送以下命令配置设备（这些命令是可选的，如果需要可以使用默认值）：
  - 设备名称（命令 SN）；
  - 扩展状态（命令 SO）；
  - 从机模式（命令 SM）；
  - 启用身份验证（命令 SA）；
  - 设置密码（命令 SP）；
  - 查找蓝牙设备（命令 I）；
  - 存储找到的蓝牙设备的地址（命令 SR）；
  - 连接到从设备（命令 C）；
  - 每秒向从设备发送文本“Bluetooth Test”。在LCD上显示发送的消息。

在程序开始时，定义了LCD与微控制器之间的连接，将符号RESET分配给端口引脚RC1，并定义了各种模块响应。

主程序将PORTB和PORTC配置为数字，RC1引脚配置为输出引脚。LCD被初始化，UART模块初始化为以9600波特率运行，蓝牙模块被复位。

然后程序通过发送字符"$$$"并等待接收响应字符串"CMD"，将蓝牙模块置于命令模式。此过程重复进行，直到从蓝牙模块收到响应。一旦收到正确响应，就会向模块发送命令以设置设备名称、扩展状态、模式等。函数Send_Command用于向模块发送命令，与前一个项目一样。命令"I,30"查找蓝牙设备，如果找到设备，则获取其地址。命令"SR,I"存储刚找到的设备的地址。命令"C"连接到从设备。然后程序进入一个循环，每秒向从设备发送消息"Bluetooth Test"。

命令和数据在UART数据接收ISR中接收。此处实现的ISR与图7.15中给出的略有不同。在ISR开始时，程序检查



## 蓝牙通信

本项目关于蓝牙通信。在本项目中，蓝牙模块以主机模式使用。PC以从机模式使用。文本“蓝牙测试”每秒发送一次到从机设备。

本项目使用Easy Bluetooth板（www.mikroe.com），连接到easyPIC V7开发板的PORTC。LCD连接到微控制器的PORTB，与之前的项目一样。

作者：Dogan Ibrahim
日期：2013年9月
文件：MIKROE-BLUE2.C

```c
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
// End LCD module connections

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define RESET PORTC.RC1

const CMD = 1;
const AOK = 2;
const CONN = 3;
const IDone = 4;

unsigned char Response, temp;
unsigned char Buffer[60];
unsigned char i, Cnt = 0;

// UART receive interrupt handler. In Command Mode we get the following responses:
// CMD, AOK, DONE, CONN. The interrupt handler returns responses in command mode
// and also stores the received data from the master
//
void interrupt(void)
{
if(PIR1.RC1IF == 1) // Is this a UART receive interrupt ?
{
    temp = UART1_Read();            // Read the received character
    if(temp != 0x00)
    {
        if(temp == 0x0A)
        {
            if(Buffer[Cnt-4] == 'C' & Buffer[Cnt-3] == 'M' & Buffer[Cnt-2] == 'D' &
               Buffer[Cnt-1] == 0x0D)
            {
                Response = CMD;
                Cnt = 0;
            }
            if(Buffer[Cnt-4] == 'A' & Buffer[Cnt-3] == 'O' & Buffer[Cnt-2] == 'K' &
               Buffer[Cnt-1] == 0x0D)
            {
                Response = AOK;
                Cnt = 0;
            }
            if(Buffer[Cnt-5] == 'D' & Buffer[Cnt-4] == 'o' & Buffer[Cnt-3] == 'n' &
               Buffer[Cnt-2] == 'e' & Buffer[Cnt-1] == 0x0D)
            {
                Response = IDone;
                Cnt = 0;
            }
            if(Buffer[Cnt-8] == 'C' & Buffer[Cnt-7] == 'O' & Buffer[Cnt-6] == 'N' &
               Buffer[Cnt-5] == 'N' & Buffer[Cnt-4] == 'E' & Buffer[Cnt-3] == 'C' &
               Buffer[Cnt-2] == 'C' & Buffer[Cnt-1] == 'T')
            {
                Response = CONN;
                Cnt = 0;
            }
            Cnt=0;
        }
        else
        {
            Buffer[Cnt] = temp;
            Cnt++;
        }
    }
}
PIR1.RC1IF = 0;                 // Clear UART interrupt flag
}

// Send a command to the Bluetooth Module. The first argument is the command string
// to be sent to the Bluetooth module. The second argument is the Response expected
// from the module (can be CMD, AOK, END, or CONN)
// void Send_Command(char *msg, unsigned char Resp)
{
    do
    {
        UART1_Write_Text(msg);
        UART1_Write(0x0D);
        Delay_Ms(500);
    }while(Response != Resp);
}
//
// Start of MAIN program
//
void main()
{
ANSELB = 0; // Configure PORTB as digital
ANSELC = 0; // Configure PORTC as digital
TRISC1_bit = 0; // Configure RC1 as an output
//
// Enable UART receive interrupts
//
PIE1.RCIE = 1; // Clear UART1 interrupt flag
INTCON.PEIE = 1; // Enable UART1 interrupts
INTCON.GIE = 1; // Disable global interrupts
LCD_Init(); // Initialize LCD
Lcd_Cmd(_LCD_CLEAR); // Clear LCD
Lcd_Cmd(_LCD_CURSOR_OFF); // Cursor off
Lcd_Out(1,1,"Cmd Mode"); // Display message
UART1_Init(9600); // Initialize UART to 9600 Baud
RESET = 0; // Reset the Bluetooth module
Delay_Ms(100);
RESET = 1;
Delay_Ms(1000); // End of Resetting the Bluetooth module
do // Send $$$ for command mode
{
    UART1_Write_Text("$$$"); // Get into command mode
    Delay_Ms(1000);
}while(Response != CMD);
Lcd_Out(1,1,"Send Commands");
Send_Command("SN,Bluetooth-Master",AOK); // Set device name
Send_Command("SO,Master",AOK); // Set extended status
Send_Command("SM,1",AOK); // Set to master mode
Send_Command("SA,1",AOK); // Enable authentication
Send_Command("SP,1234",AOK); // Set pass code
Lcd_Out(1,1,"Look For Devices");
Lcd_Out(2,1,"Wait 30 secs");
UART1_Write_Text("I"); // Look for Bluetooth devices (wait 30 s)
UART1_Write(0x0D); // Send carriage-return
while(Response != IDone);
// Wait up to 30 s

Lcd_Cmd(_LCD_CLEAR);
Lcd_Out(1,1,"Device Found:");
// Display message
Send_Command("SR", AOK);
// Store address of the device just found

UART1_Write_Text("C");
UART1_Write(0x0D);
while(Response != CONN);
// Connect to the slave just found

for(j=0;
{
    UART1_Write_Text("Bluetooth Test");
    // Send text to the slave
    UART1_Write(0x0D);
    // Send carriage-return
    Lcd_Out(1,1,"Sent Message:");
    Lcd_Out(2,1,"Bluetooth Test");
    Delay_Ms(1000);
    Lcd_Cmd(_LCD_CLEAR);
}
}
```

图7.23：mikroC Pro for the PIC程序。

### 图7.23（续）

中断实际上是UART数据接收。命令响应以换行符0x0A结尾。程序将接收到的字符存储在数组Buffer中，直到接收到换行符。然后，程序检查响应类型并相应地设置变量Response。Response被设置为CMD、AOK、Done或CONNECT。

发送命令时，蓝牙设备返回以下响应：

| 命令 | 响应 |
| --- | --- |
| $$ | CMD<cr><lf> |
| SN<cr> | AOK<cr><lf> |
| SO<cr> | AOK<cr><lf> |
| SM<cr> | AOK<cr><lf> |
| SA<cr> | AOK<cr><lf> |
| SP<cr> | AOK<cr><lf> |
| --<cr> | END<cr><lf> |
| I<cr> | Inquiry, COD=0<cr><lf>\nFound n<cr><lf>\n<address>,<name>,<COD>,<serial port><cr><lf>\nInquiry Done<cr><lf> |
| SR<cr> | AOK<cr><lf> |
| C<cr> | TRYING<cr><lf>\nMasterCONNECT<cr><lf> |

## 测试程序

在本节中，我们将了解如何连接到PC从机设备并从我们的蓝牙设备发送消息。在此测试中，使用了一台Windows 7 PC。

- 确保PC上的蓝牙适配器已打开，并且PC已设置为允许蓝牙设备找到计算机（在状态栏的隐藏图标中打开“蓝牙设备”，然后打开“设置”，如果不是这种情况，则根据需要进行配置）。您还应启用选项“当有新蓝牙设备想要连接时提醒我”。
- 编译并运行程序。
- 您应该在LCD上看到这些消息：“CMD 模式”、“发送命令”、“查找设备”、“等待30秒”。程序将查找蓝牙设备。这可能需要长达30秒，您应等待直到LCD上显示消息“设备已找到”。
- 此时，PC将显示一条警报消息，表明有新的蓝牙设备想要连接（图7.24）。单击该消息，然后输入配对码1234（图7.25）。打开一个终端模拟会话并输入COM端口号（在蓝牙设置中），以9600波特、8位、无奇偶校验、无流控制进行连接。两个设备将连接，您应该在终端模拟窗口中看到消息“蓝牙测试”。

![](img/1211a917271e756b4192a7e17be95088_368_0.png)

图7.24：来自PC的警报。

![](img/1211a917271e756b4192a7e17be95088_368_1.png)

图7.25：输入配对码。

您现在可以尝试作为练习使用两个EasyBluetooth板，一个配置为主机，一个配置为从机，并将它们相互连接以交换数据。

## 项目7.3—使用RFID

在本项目中，我们将使用RFID接收器读取RFID标签上存储的唯一标识符（UID）号。

在深入项目细节之前，回顾RFID的基本原理是有价值的。

## 射频识别

RFID涉及使用RF电磁波在不与数据源进行任何接触的情况下传输数据。通常，RFID系统由两部分组成：一个读取器和一个或多个应答器（也称为标签），它们携带数据。RFID系统从条形码标签演变而来，作为识别对象的一种手段。将RFID系统与条形码进行比较揭示了以下几点：

- 条形码为只读。大多数RFID系统为读写。
- 条形码基于光学技术，可能受环境照明影响，使可靠读取距离不超过几英尺。RFID系统基于RF波，不受环境照明影响。RFID系统的读取距离可达≥20–40英尺。
- 条形码图像通常印刷在纸上，其可读性受纸张老化和状态影响，例如纸上的污垢和撕裂的纸。RFID系统不受环境照明影响，但如果附着在金属上，其操作可能会受到影响。
- 条形码可以电子生成和分发，例如，通过电子邮件和手机。例如，可以打印带有条形码的登机牌。
- 条形码读取更费人力，因为需要将光束对准它们。另一方面，RFID读取器可以无线读取数据且无需接触标签。
- 条形码的生产和使用成本远低于RFID系统。

RFID系统的一些常见用途如下：

- 货物跟踪，
- 人员和动物跟踪，
- 库存系统，
- 公共交通和航空机票，
- 访问管理，



- 护照，
- 医院和医疗保健，
- 图书馆，
- 博物馆，
- 体育，
- 国防，
- 防盗检测。

RFID标签有三种类型：主动式、被动式或半被动式。被动标签没有内部电源，它们从RFID阅读器生成的电磁场中获取电力（图 7.26）。被动标签没有发射器；它们只是改变阅读器发出的电磁场，以便阅读器可以检测。因为阅读器没有发射，被动标签的范围限制在几英尺以内。被动标签的优势在于与其他类型的标签相比成本较低。

主动标签有自己的电源（小型电池）。这些标签也有自己的发射器。因此，主动RFID系统具有更大的检测范围，通常为几百英尺。为了延长电池寿命，这些标签通常处于低功耗状态，直到检测到RFID接收器发送的电磁波。离开电磁场后，它们返回低功耗模式。

半被动标签有自己的电源（小型电池）。但电源仅用于为标签内嵌的微芯片供电。像被动标签一样，这些标签没有任何发射器，并且依赖与被动标签相同的原理来传输数据。半被动标签的检测范围大于被动标签。

RFID标签可以是只读的，标签上写入固定序列号，阅读器使用该号码来识别标签；也可以是读写型，用户可以将数据写入标签。有些标签是一次写入型，用户只能向标签写入一次，但可以读取任意多次。

![](img/1211a917271e756b4192a7e17be95088_370_0.png)

![](img/1211a917271e756b4192a7e17be95088_371_0.png)

图 7.27：项目框图。

标签上的数据存储在非易失性内存中。这可能是一个小内存，例如仅存储序列号，或者是较大的内存，能够存储例如产品相关信息或个人详细信息。

RFID标签至少包含两个部分：用于接收（某些标签上用于发送）信号的天线，以及带有内存的微芯片，用于控制标签的所有操作并存储数据。

有的标签工作在LF、HF或UHF频段。通常，每个国家都制定自己的规则和频率分配。LF标签通常是被动式，工作在120-150 kHz频段，其检测范围不大于10厘米。13.56 MHz ISM HF频段对被动标签非常流行，提供高达1米的良好检测范围。433 MHz超高频（UHF）频段标签是主动式，提供数百米以上的检测范围，但成本较高。865–868 MHz UHF ISM频段标签是被动式，范围高达10米，成本非常低。微波频段标签是主动式，具有高数据速率和通常较高的范围，但成本较高。

有几种标准用于控制和规范基于RFID的产品的设计和开发。我们使用的标签与所使用的RFID接收器兼容非常重要。此外，接收器通常支持多种标准，特定标准的选择通常是可编程的。我们还应确保接收器和标签使用相同的标准。

项目的框图如图 7.27 所示。RFID接收器芯片连接到微控制器。微控制器读取标签上的序列号（UID）并在LCD上显示。

## 项目硬件

本项目使用由mikroelektronika制造的RFID Click板（图 7.28）。这是一款小型mikroBUS兼容板，配备CR95HF 13.56-MHz RFID

![](img/1211a917271e756b4192a7e17be95088_372_0.png)

图 7.28：RFID Click板。

收发器以及走线天线。该板设计为在3.3 V供电电压下工作，并可以使用多种总线之一与微控制器通信，例如UART和串行外围接口（SPI）。CR95HF芯片的基本规格如下：

- 支持读取和写入；
- 13.56-MHz频率，支持以下标准：
  - ISO/IEC 14443 A型和B型
  - ISO/IEC 15693
  - ISO/IEC 18092
- 用于UART、SPI和INT的主机接口；
- 32引脚VFQFPN封装；
- 3.3 V工作。

在本项目中，我们将使用与ISO/IEC 14443 A型标准兼容的RFID标签。为简单起见，我们将使用UART接口。在UART模式下使用的CR95HF引脚如下：

| 引脚 | 引脚名称 | 引脚描述 |
|---|---|---|
| 1 | TX1 | 线圈驱动输出 |
| 2 | TX2 | 线圈驱动输出 |
| 5 | RX1 | 线圈接收器输入 |
| 6 | RX2 | 线圈接收器输入 |
| 8 | GND | 接地 |
| 12 | UART_RX/IRQ_IN | UART接收引脚 + 中断输入 |
| 13 | VPS | 电源 |
| 14 | UART_TX/IRQ_OUT | UART发送引脚 + 中断输出 |
| 19 | SSI_0 | 选择通信接口 |
| 20 | SSI_1 | 选择通信接口 |
| 22 | GND | 接地 |
| 29 | XIN | 晶体输入 |
| 30 | XOUT | 晶体输出 |
| 31 | GND | 接地 |
| 32 | VPS_TX | 电源 |

CR95HF芯片需要在其XIN-XOUT引脚之间连接一个27.12-MHz晶体，并配合一对10-pF电容。这些元件已包含在RFID Click板上。

图 7.29 显示了项目的电路图。CR95HF芯片的UART引脚UART_RX和UART_TX分别连接到微控制器的UART引脚RC6（TX）和RC7（RX）。天线连接到CR95HF的TX1-TX2和RX1-RX2引脚。LCD连接到PORTB，与早期项目相同。

![](img/1211a917271e756b4192a7e17be95088_373_0.png)

图 7.29：项目电路图。

微控制器与RFID板之间的连接如下（电源引脚除外）：

| RFID板 | 微控制器 |
|---|---|
| UART_RX/IRQ_IN | RC6 |
| UART_TX/IRQ_OUT | RC7 |
| SSI_0 | RA2 |
| SSI_1 | RE1 |

## CR95HF工作模式

CR95HF芯片有两种工作模式：等待事件（WFE）模式和主动模式。WFE模式包括四个低功耗状态：上电、休眠、睡眠和标签检测。芯片可以与外部主机（例如微控制器）通信，而在这些状态中，它只能由主机唤醒。在主动模式下，芯片会主动与标签或外部主机通信。

上电模式：向芯片供电后进入此模式。

休眠模式：在此模式下，芯片功耗最低，必须唤醒才能通信。

睡眠模式：芯片可以通过定时器、IRQ_IN引脚或SPI_SS引脚从此状态唤醒。

标签检测模式：芯片可以通过定时器、IRQ_IN引脚、SPI_SS引脚或标签检测从此状态唤醒。

## CR95HF启动序列

向芯片供电后，IRQ_IN引脚应在最短10 ms后拉高。IRQ_IN引脚应保持高电平最短100 µs。随后，芯片等待IRQ_IN引脚上的低脉冲（最短10 µs）。然后IRQ_IN引脚应保持高电平最短10 ms，之后才选择要使用的通信接口类型（SPI或 UART），设备准备好接收来自主机的命令。

要选择UART接口，SSI_0和SSI_1引脚必须都为低电平。

## UART通信

CR95HF的默认波特率为57,600 bps，但如果需要，可以通过命令更改。主机向CR95HF发送命令并等待回复。命令由以下字节组成。<CMD>和<LEN>始终为1字节长，而<DATA>可以为0到255字节长：

```
<CMD><LEN><DATA...DATA>
```


### 表 7.1: 命令列表。

| 代码 | 命令 | 描述 |
| :--- | :--- | :--- |
| 0x01 | IDN | 请求 CR95HF 的简短信息和修订版本 |
| 0x02 | PROTOCOL_SELECT | 选择所需的 RF 协议及其参数 |
| 0x04 | SEND_RECV | 发送数据并接收标签响应 |
| 0x07 | IDLE | 将 CR95HF 切换至低功耗 WFE 模式，指定唤醒源，并等待事件以退出至就绪状态 |
| 0x08 | RD_REG | 读取唤醒事件寄存器或模拟 ARC_B 寄存器 |
| 0x09 | WR_REG | 写入 ARC_B、定时器窗口或 AutoDetect 过滤器 |
| 0x0A | BAUD_RATE | 使能寄存器（用于 ISO/IEC 18092 标签） |
| 0x55 | ECHO | CR95HF 返回回声响应 (0x55) |

其中 CMD 是命令类型，LEN 是命令长度，DATA 是数据字节。如果 LEN 字段为零，则不会发送或接收任何数据。

CR95HF 的响应采用以下格式：

```
<ResponseCode><LEN><Data>...<DATA>
```

有效命令列表如表 7.1 所示（有关更多信息和命令示例，请参阅 CR95HF 数据手册）。这些命令中的一些用法将在后面的编程部分介绍。

## 被动 RFID 标签

被动 RFID 标签有多种形状、形式、频率和容量。这里给出了一种非常简单的流行只读被动标签（称为 EM4100）的格式供参考（这不是本项目中使用的标签）。图 7.30 显示了一种 EM4100 卡的形式，尽管它们也有信用卡形状。

![](img/1211a917271e756b4192a7e17be95088_375_0.png)

### 图 7.30: 示例 EM4100 RFID 标签。

```
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 HEADER
V00 V01 V02 V03 P0 Version number (or customer ID)+even parity bit (P0)
V04 V05 V06 V07 P1 Version number (or customer ID)+even parity bit (P1)
D08 D09 D10 D11 P2
D12 D13 D14 D15 P3
D16 D17 D18 D19 P4
D20 D21 D22 D23 P5
D24 D25 D26 D27 P6
D28 D29 D30 D31 P7
D32 D33 D34 D35 P8
D36 D37 D38 D39 P9
PC0 PC1 PC2 PC3 STP Column parity bits (PC0:PC3) + stop bit (STP)
```

### 图 7.31: EM4100 标签数据格式。

EM4100 标签由 64 位只读存储器组成。这意味着标签在制造过程中配置，标签上的数据无法更改。

EM4100 标签的格式如下：

- 前 9 位全为 1，这是头部字段。
- 接下来，我们有 11 组 5 位数据。在前 10 组中，前 4 位是数据位，最后 1 位是偶校验位。在最后一组中，前 4 位是列校验位，最后 1 位是停止位。前 8 位是版本号（或客户 ID）。

数据格式如图 7.31 所示。

下面给出了一个示例标签字符串及其解码：

```
111111111       Header
00000            0
11110            F
00000            0
00000            0
00001            1
00001            1
00111            1
01010            5
01010            5
01100            6
10100            A
11000            (column parities and stop-bit)
```

版本号（或客户 ID）= 0x0F。

数据字符串 = 0x0011556A。

本项目中使用的标签称为 MIFARE MF1ICS50，由 NXP 制造。这是 mikroElektronika 为其 RFID Click 板提供的卡片。

该标签具有以下规格（有关更多信息，请参阅制造商数据手册）：

- 工作频率 13.56 MHz，
- 数据传输速率 106 kbps，
- 检测范围可达 100 mm，
- 1 kB 电可擦除可编程只读存储器 (EEPROM)，组织为 16 个扇区，每个扇区有四个 16 字节的块（一个块包含 16 字节）。

标签上的内存组织如图 7.32 所示。块 0，扇区 0 也称为制造商块，标签序列号存储在此块的前 5 个字节中（4 字节序列号 + 检查字节），如图 7.33 所示。

## 项目 PDL

| 扇区 | 块 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 描述 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 15 | 3 | 密钥 A | | | | | | 访问位 | | | | | 密钥 B | | | | 扇区尾 15 |
| 15 | 2 | | | | | | | | | | | | | | | | 数据 |
| 15 | 1 | | | | | | | | | | | | | | | | 数据 |
| 15 | 0 | | | | | | | | | | | | | | | | 数据 |
| : | : | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 14 | 3 | 密钥 A | | | | | | 访问位 | | | | | 密钥 B | | | | 扇区尾 14 |
| 14 | 2 | | | | | | | | | | | | | | | | 数据 |
| 14 | 1 | | | | | | | | | | | | | | | | 数据 |
| 14 | 0 | | | | | | | | | | | | | | | | 数据 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 1 | 3 | 密钥 A | | | | | | 访问位 | | | | | 密钥 B | | | | 扇区尾 1 |
| 1 | 2 | | | | | | | | | | | | | | | | 数据 |
| 1 | 1 | | | | | | | | | | | | | | | | 数据 |
| 1 | 0 | | | | | | | | | | | | | | | | 数据 |
| 0 | 3 | 密钥 A | | | | | | 访问位 | | | | | 密钥 B | | | | 扇区尾 0 |
| 0 | 2 | | | | | | | | | | | | | | | | 数据 |
| 0 | 1 | | | | | | | | | | | | | | | | 数据 |
| 0 | 0 | | | | | | | | | | | | | | | | 制造商块 |

### 图 7.32: MF1ICS50 标签内存组织。

![](img/1211a917271e756b4192a7e17be95088_378_0.png)

### 图 7.33: 序列号是前 4 个字节。

## 主程序：

```
BEGIN:
  Define LCD to microcontroller connections
  Configure PORTB,C,E as digital
  Configure RA2, RC6, RE1 as outputs
  Initialize LCD
  Configure CR95HF to operate in UART mode
  CALL Initialize_CR95HF
  Initialize UART to 57600 Baud
  Display message "RFID" on LCD
  CALL Request_Short_Info to get CR95HF ID
  CALL Select_Protocol to select protocol 14443-A
  CALL RAQ to send RAQ and receive ATQA
  CALL UID to get tag serial number
END
BEGIN/Initialize_CR95HF
  Send startup initialization sequence to CR95HF chip
END/Initialize_CR95HF
BEGIN/Request_Short_Info
  Send command 0x01 to CR95HF
  Get the ID and display on the LCD
END/Request_Short_Info
BEGIN/Select_Protocol
  Send command 0x02 to CR95HF to set ISO/IEC 14443-A protocol
END/Select_Protocol
BEGIN/RAQ
  Send command 0x04 to CR95HF with RAQ parameters
  CALL Get_Data to receive and display the data
END/RAQ
BEGIN/UID
  Send command 0x04 to CR95HF to read the serial number
  CALL Get_Data to receive and display the data
END/UID
BEGIN/Get_Data
  Get the data length
  Display the data on the LCD in hex format
END/Get_Data
```

### 图 7.34: 项目 PDL。

![](img/1211a917271e756b4192a7e17be95088_379_0.png)

### 图 7.35: 将微控制器时钟频率设置为 32 MHz。

## 项目程序

mikroC Pro for PIC

PIC18F45K22 微控制器由 8 MHz 晶振驱动，但启用了 PLL，并通过“项目 → 编辑项目”菜单选项将时钟频率设置为 32 MHz 以获得更高速度（图 7.35）。

mikroC Pro for PIC 程序如图 7.36 所示（MIKROC-RFID1.C）。在程序开始处，定义了 LCD 与微控制器之间的连接，符号 IRQ_IN、SS1_0 和 SS1_1 分别分配给端口引脚 RC6、RA2 和 RE1。然后将端口 A、B、C 和 E 配置为数字，引脚 RA2、RC6、RE1 配置为输出，并初始化 LCD。

程序随后通过清除 SS1_0 和 SS1_1 引脚将 RFID 读卡器配置为 UART 模式。调用函数 Initialize_CR95HF 来初始化芯片，如前面在启动序列中解释的那样。UART 初始化为以 57,600 波特运行，这是 RFID 接收器的默认波特率。LCD 被清除，消息 RFID 显示在顶行。

函数 Request_Short_Info 通过发送命令 1（数据长度为零）请求 CR95HF 的 ID。因此，发送到芯片的命令是

```
0x01      Chip ID request command
0x00      Length of command
```

芯片返回结果代码和数据长度。结果代码必须为 0x00 才表示成功。对接收到的结果代码进行有效性检查，如果有效，则从芯片接收 ID 数据并在 LCD 上显示，如图 7.37 所示。显示内容由以下字母组成：“NFC FS21AST2”，这表示只读存储器 (ROM) 代码修订版 2。此文本后跟循环冗余校验 (CRC) 字节，这些字节不是 ASCII 码，无法在 LCD 上显示。




## RFID

本项目涉及使用RFID阅读器和无源RFID标签。项目读取标签上的信息，并将其显示在LCD上。

设计中使用了一种13.56 MHz CR95HF类型的RFID阅读器芯片。该芯片按照标准ISO/IEC 14443 Type A运行。芯片与微控制器之间的通信通过标准UART接口建立。CR95HF芯片由27.12 MHz晶振提供时钟。

设计中使用了一个兼容的无源RFID标签。读取标签的UID，进行格式化，然后在LCD上显示。LCD的连接方式与之前的LCD项目相同。

项目中为PIC18F45K22微控制器使用了8 MHz晶振。启用了PLL，使得有效的微控制器时钟频率为X4，即32 MHz。

作者：Dogan Ibrahim
日期：2013年10月
文件：MIKROC-RFID.C

```
/* LCD module connections
sbit LCD_RS at LATB4_bit;
sbit LCD_EN at LATB5_bit;
sbit LCD_D4 at LATB0_bit;
sbit LCD_D5 at LATB1_bit;
sbit LCD_D6 at LATB2_bit;
sbit LCD_D7 at LATB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections */
```

```
#define IRQ_IN LATC.RC6 // IRQ_IN is also the UART TX pin
#define SSI_1 LATA.RA2 // SSI_0 pin
#define SSI_1 LATE.RE1 // SSI_1 pin
```

```
unsigned char Info[50];
unsigned char cmd[50];
unsigned char CMD, LEN;
//
```

```
// This function initializes the chip after power-up so that it is in Ready State. See the
// CR95HF Data sheet for the delays
//
void Initialize_CR95HF()
{
 Delay_Ms(10); // t4 delay time
}
```

### 图7.36：PIC的mikroC Pro程序。

```
IRQ_IN = 1; // Set IRQ_IN = 1
Delay_us(100); // 10 delay time
IRQ_IN = 0; // Lower IRQ_IN
delay_ms(500); // t2 delay time (typical 250)
IRQ_IN = 1; // IRQ_IN high
Delay_Ms(10); // t3 delay time. The CR95HF is Ready now
}
```

```
//
// This function waits until the UART is ready and sends a bytes to it
//
void WriteUart(unsigned char c)
{
while(Uart1_Tx_Idle() == 0);
Uart1_Write(c);
}
```

```
//
// This function waits until the UART is ready and reads a byte from it
//
unsigned char ReadUart()
{
unsigned char c;
while(Uart1_Data_Ready() == 0);
c = Uart1_Read();
return c;
}
```

```
//
// This function requests short info (IDN) about the CR95HF Chip. The received information
// is stored in character array called info. Received short info is displayed
//
void Request_Short_info()
{
unsigned char i, Cnt, flag, c;
WriteUart(0x01); // Send IDN command
WriteUart(0x00); // Send length
c = ReadUart();
if(c != 0x00)
{
Lcd_Out(1,1,"Error"); // Error, abort
while(1);
}
i = 0;
flag = 0;
Cnt = 0;
while(flag == 0)        // Read the data bytes
{
  if(Uart1_Data_Ready() == 1)
  {
    Info[i] = Uart1_Read();
    if(i == 0)
    {
      LEN = Info[0];        // Store the length
      Cnt = LEN + 1;
    }
    i++;
    if(i == Cnt)flag = 1;  // All data read, terminate loop
  }
}

LCD_Cmd(_LCD_FIRST_ROW);    // To first row of the LCD
for(i=1; i < Cnt; i++)Lcd_Chr_Cp(Info[i]);  // Write short info to LCD
for(i=0; i < Cnt; i++)Info[i] = 0;          // Clear buffer
}
```

### 图7.36（续）

```
// This function selects protocol 14443 Type A
void Select_Protocol_14443()
{
  unsigned char c;

  WriteUart(0x02);        // Send Select Protocol command
  WriteUart(0x02);        // Send length
  WriteUart(0x02);
  WriteUart(0x00);        // Send protocol 14443 Type A

  // Get result code (must be 0x00)
  c = ReadUart();         // Get result code
  LEN = ReadUart();       // get length

  if(c != 0x00)           // If error, abort
  {
    Lcd_Out(1,1,"Protocol Error");
    while(1);
  }
  else
    Lcd_Out(1,1,"Protocol Selected");
}
```

```
// This function reads the data length and then reads all the data and displays on the
// LCD in hexadecimal format
```

### 图7.36（续）

```
// void Get_Data()
{
    unsigned char i, Cnt, flag;
    unsigned char Txt[3];

    i = 0;
    flag = 0;
    Cnt = 0;

    while(flag == 0)        // Read data
    {
        if(Uart1_Data_Ready() == 1)    // If UART has a character
        {
            Info[i] = Uart1_Read();    // Get the character
            if(i == 0)
            {
                LEN = Info[0];        // Get the data length
                Cnt = LEN + 1;
            }
            i++;

            if(i == Cnt)flag = 1;    // If no more data, exit the loop
        }
    }

    LCD_Cmd(_LCD_FIRST_ROW);        // Goto first row of LCD
    for(i=1; i < Cnt; i++)
    {
        ByteToHex(Info[i], Txt);    // Convert to hex
        Lcd_Out_CP(Txt);            // Display in hex
    }
}
```

```
// This function sends RAQ to the card and receives ATAQ response. The response is
// displayed on the LCD
//
void RAQ()
{
    unsigned char i, Cnt, flag, c;
    unsigned char Txt[3];

    WriteUart(0x04);        // Send IDN command
    WriteUart(0x02);        // Send length
    WriteUart(0x02);        // Send length
    WriteUart(0x07);        // Send length

    c = ReadUart();        // Read result code
    if(c == 0x80)
    {
Lcd_Out(1,1,"Read Error");
while(1);
}
Get_Data();       // Get data and display it
}
//
// This function receives the UID of the card and displays on the LCD
//
void UID()
{
    unsigned char i, Cnt, flag, c;
    unsigned char Txt[3];
    WriteUart(0x04);    // Send IDN command
    WriteUart(0x03);    // Send length
    WriteUart(0x93);    // Send length
    WriteUart(0x20);
    WriteUart(0x08);
    c = ReadUart();     // Get result code
    if(c != 0x80)
    {
        c = ReadUart();     // Read length
        while(1);
    }
    Get_Data();       // Get data and display it
}
void main()
{
    ANSELA = 0;       // Configure PORTA as digital
    ANSELB = 0;       // Configure PORTB as digital
    ANSELC = 0;       // Configure PORTC as digital
    ANSELE = 0;       // Configure PORTE as digital
    TRISA.RA2 = 0;    // Configure RA2 as output
    TRISC.RC1 = 1;
    TRISC.RC6 = 0;      // Configure RC6 as output
    TRISC.RC7 = 0;      // Configure RC7 as output
    Lcd_Init();       // Initialize LCD
    Delay_ms(10);
    SSI0 = 0;         // Configure CR95HF to use UART
    SSI1 = 0;         // Configure CR95HF to use UART
    Initialize_CR95HF(); // Ready mode after power-up
    UART1_Init(57600); // Initialize UART to 57600 Baud
Lcd_Cmd(_LCD_CURSOR_OFF);    // Disable cursor
Lcd_Cmd(_LCD_CLEAR);         // Clear LCD
Lcd_Out(1,8,"RFID");         // Display heading on LCD
Delay_Ms(1000);
Lcd_Cmd(_LCD_CLEAR);         // Wait 1 s for the display
//
// Request short info (IDN) about the CR95HF chip
//
// Request short info:
Delay_Ms(2000);              // Wait 2 s
Lcd_Cmd(_LCD_CLEAR);
//
// Select the protocol used (14443 Type A)
//
Select_Protocol_14443();
Delay_Ms(2000);              // Wait 2 s
Lcd_Cmd(_LCD_CLEAR);
//
// Send RAQ and get ATAQ
//
RAQ();
Delay_ms(1000);
Lcd_Cmd(_LCD_CLEAR);
//
// Read the Tag UID
//
UID();
for(;)                       // Wait here forever
{
}
}
```

### 图7.36（续）

![](img/1211a917271e756b4192a7e17be95088_385_0.png)

### 图7.37：显示CR95HF芯片的ID。

下一步是选择要使用的RF通信协议。为此调用函数Select_Protocol_14443。在本示例中，使用ISO/IEC 14443-A协议。设置协议的命令是0x02。所需协议的协议代码是0x02，参数是0x00，这是以106 kbps发送和接收的推荐设置（参见CR95HF数据手册）。因此，发送到CR95HF的命令是

```
0x02 Protocol select command
0x02 Command length is 2
0x02 Select ISO/IEC 14443-A
0x00 Command parameter
```

芯片返回结果代码和数据长度。如果所需协议成功选定，结果代码必须为0x00。选择协议会自动打开RFID板周围的电磁场，以便可以检测标签。

下一步是发送RAQ请求命令并从芯片接收ATQA响应。为此使用命令0x04（SEND_RECV）。发送RAQ的命令如下：

```
0x04 SEND_RECV command
0x02 Command length 2
0x26 RAQ command
0x07 No of significant bits (RAQ is coded on 7 bits)
```

发出此命令时，标签必须靠近接收器。结果代码0x80对应成功，如果是这种情况，将返回命令长度和数据字节（ATQA）。作者使用的卡片以十六进制格式显示了以下数据：

```
0040280000
```

此数据解码如下（参见ISO/IEC 14443-A规范）：

- 0400 - ATQA响应
二十八的二进制是“0001 1000”。这翻译为
- 位0: 3 = 第一个字节中的有效位数（这里，8），
- 位4: 1 = 奇偶校验错误，0 = 无奇偶校验错误（这里，无奇偶校验错误），
- 位5: 1 = CRC错误，0 = 无CRC错误（这里，该位无意义，因为ATQA响应中没有CRC），
- 位6: 未使用，
- 位7: 1 = 多个标签之间的冲突，0 = 无冲突（这里，无冲突）
- 00 00 - 检测到冲突的索引（这里无冲突）





![](img/1211a917271e756b4192a7e17be95088_387_0.png)

In the next step, we send a command to read the manufacturers' block, which also contains the serial number. Command 0x04 (SEND_RECV) is used for this purpose. The command is as follows:

```
0x04    SEND_RECV command
0x03    Command length 3
0x93    Cascade Level 1 (CL1) command to get the serial number
0x20    Command tail
0x08    Command tail
```

The result code of 0x80 corresponds to success, and if this is the case, the command length and the data bytes are returned. The card used by the author displayed the following data in hexadecimal format (Figure 7.38):

```
AD3D910706280000
```

The serial number is the first 5 bytes (40 bits), that is, AD3D910706, which corresponds to the binary number "1010 1101 0011 1101 1001 0001 0000 0000 0111 0000 0110".

### MPLAB XC8

It is left as an exercise for the reader to convert the program to compile under the MPLAB XC8 compiler.

## 项目 7.4—RFID 锁

In this project, we shall be using an RFID system to create a security lock. The lock will be based on a relay that will operate when the correct tag is placed near the reader.

The block diagram of the project is shown in Figure 7.39.

![](img/1211a917271e756b4192a7e17be95088_388_0.png)

### Figure 7.39: Block Diagram of the Project.

![](img/1211a917271e756b4192a7e17be95088_388_1.png)

### Figure 7.40: Circuit Diagram of the Project.

## Project Hardware

The circuit diagram of the project is very similar to the one given in Figure 7.26, except that here additionally a relay and a lock mechanism are connected to the RC0 pin of the microcontroller via a transistor switch. Figure 7.40 shows the complete circuit diagram.

## Project PDL

The project PDL is shown in Figure 7.41.

## Project Program

mikroC Pro for PIC

The program listing of the project is given in Figure 7.42 (MIKROC-RFID2.C). In this project, it is assumed that the tag used in the previous project is used to open the lock. The program is similar to the one given in Figure 7.36. Additionally, at the beginning of the program, symbol RELAY is assigned to port RC0. Also, there is no need to read and display the ID of the CR95HF chip.

The program selects the required protocol (ISO/IEC 14443-A), displays the message READY on the LCD, and then enters an endless loop formed by a while statement. Inside this loop, the RAQ request is sent with no display of the AQAT. The serial number of the tag is read and compared with what was read in the earlier project (i.e. AD3D9107). If this is the matching tag, then the relay is energized by setting RELAY = 1, message “Opened” is sent to the LCD, and the program stays in this state for 5 s. After this time, the relay is deenergized, and message “Ready...” is displayed on the LCD to inform the user that the system is ready again.

## 项目 7.5—复杂 SPI 总线项目

In Chapter 8, we have seen briefly how to use the SPI bus to generate various waveforms using a DAC. In this project, we will look at the operation of the SPI bus in greater detail as it is very important in the design of microcontroller-based systems. We will also develop a project to measure the temperature using an SPI-based temperature sensor. The ambient temperature will be measured and then displayed on an LCD.

## The Master Synchronous Serial Port Module

The Master Synchronous Serial Port (MSSP) module is a serial interface module on PIC18F series of microcontrollers, used for communicating with other serial devices such as EEPROMs, display drivers, A/D converters, D/A converters, and SD cards. PIC18F45K22 microcontroller has two built-in MSSP modules.

The MSSP module can operate in one of two modes:

- SPI,
- Interintegrated Circuit (I²C).

## Main Program:

```
BEGIN
  Define LCD to microcontroller connections
  Configure PORTA,B,C,E as digital
  Configure RA2, RC6, RE1, RC0 as outputs
  Initialize LCD
  Configure CR95HF to operate in UART mode
  CALL Initialize_CR95HF
  Initialize UART To 75600 Baud
  Display message "RFID LOCK" on LCD
  CALL Select_Protocol to select protocol 14443-A
  Display "Ready..." on LCD
  DO FOREVER
    CALL RAQ to send RAQ and receive AQTA
    CALL UID to get tag serial number
    IF the tag matches the serial number
      Energize the relay
      Display "Opened" on LCD
      Wait for 5 seconds
      De-energize the relay
    ELSE
      Display "Ready..." on LCD to try again
    ENDIF
  ENDDO
END
```

```
BEGIN/Initialize_CR95HF
  Send startup initialization sequence to CR95HF chip
END/Initialize_CR95HF
```

```
BEGIN/Select_Protocol
  Send command 0x02 to CR95HF to set ISO/IEC 14443-A protocol
END/Select_Protocol
```

```
BEGIN/RAQ
  Send command 0x04 to CR95HF with RAQ parameters
  CALL Get_Data to receive and display the data
END/RAQ
```

```
BEGIN/UID
  Send command 0x04 to CR95HF to read the serial number
  CALL Get_Data to receive and display the data
END/UID
```

```
BEGIN/Get_Data
  Get the data length
  Display the data on the LCD in hex format
END/Get_Data
```

### Figure 7.41: Project PDL.

/* *************************** RFID LOCK *************************** */

This project is about using an RFID receiver and a passive RFID tag to operate a relay to open a lock.

A 13.56 MHz CR95HF type RFID reader chip is used in the design, operated in accordance with the standard ISO/IEC 14443 Type A. The communication between the chip and the microcontroller is established using a standard UART interface. The CR95HF chip is clocked from a 27.12 MHz crystal.

A compatible passive RFID tag is used in the design. The UID of the tag is read and if it is an acceptable tag then the relay is operated to open the lock. The relay operates for 5 s to open the lock and then stops. The program then waits for other activations.

An LCD is used to display various messages about the operation of the lock. The relay is connected to RC0 pin of the microcontroller via a transistor switch. The lock is assumed to operate when the Relay is energized.

An 8 MHz crystal is used for the PIC18F45K22 microcontroller in the project. The PLL is enabled so that the effective microcontroller clock rate is X4. i.e. 32 MHz.

Author: Dogan Ibrahim
Date: September 2013
File: MIKROC-RFID2.C

```
/* LCD Module connections
sbit LCD_RS at LATB4_bit;
sbit LCD_EN at LATB5_bit;
sbit LCD_D4 at LATB0_bit;
sbit LCD_D5 at LATB1_bit;
sbit LCD_D6 at LATB2_bit;
sbit LCD_D7 at LATB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define IRQ_IN LATC.RC6        // IRQ_IN is also the UART TX pin
#define SS1_0 LATA.RA2         // SS1_0 pin
#define SS1_1 LATE.RE1         // SS1_1 pin
#define RELAY LATC.RC0         // Relay

unsigned char Info[50];
unsigned char CMD, LEN, ErrorFlag, ID[30];
// This function initializes the chip after power-up so that it is in Ready state
// See the CR95HF Data sheet for the delays
```

### Figure 7.42: mikroC Pro for PIC Program.

```
c
// Initialize_CR95HF()
{
    Delay_Ms(10);                    // t4 delay time
    IRQ_N = 1;                       // Set IRQ_N = 1
    Delay_us(100);                   // t0 delay time
    IRQ_N = 0;                       // Lower IRQ_N
    Delay_us(500);                   // t2 delay time (typical 250)
    IRQ_N = 1;                       // IRQ_N high
    Delay_ms(10);                    // t5 delay time. The CR95HF is Ready now
}
```

```
c
// This function waits until the UART is ready and sends a byte to it
//
void WriteUart(unsigned char c)
{
    while(Uart1_Tx_Idle() == 0);
    Uart1_Write(c);
}
```

```
c
// This function waits until the UART is ready and reads a byte from it
//
unsigned char ReadUart()
{
    unsigned char c;
    while(Uart1_Data_Ready() == 0);
    c = Uart1_Read();
    return c;
}
```

```
c
// This function selects protocol 14443 Type A
//
void Select_Protocol_14443()
{
    unsigned char c;
    WriteUart(0x02);                 // Send Select Protocol command
    WriteUart(0x02);                 // Send length
    WriteUart(0x02);                 // Send protocol 14443 Type A
    WriteUart(0x00);
    //
    // Get result code (must be 0x00)
    //
    c = ReadUart();                  // Get result code
    LEN = ReadUart();                // get length
}
```

### Figure 7.42 cont'd





```c
if(c == 0x00)
{
    Lcd_Out(1,1,"Protocol Error");    // Error. Reset the device
    while(1);
}
else Lcd_Out(1,1,"Protocol Set ");
    Delay_Ms(1000);
}
//
// This function reads the data length and then reads all the data and displays
// on the LCD in hexadecimal format
//
void Get_Data()
{
    unsigned char i, Cnt, flag;
    unsigned char Txt[3];
    i = 0;
    flag = 0;
    Cnt = 0;
    while(flag == 0)        // Read data
    {
        if(Uart1_Data_Ready() == 1)    // If UART has a character
        {
            Info[j] = Uart1_Read();    // Get the character
            if(j == 0)
            {
                LEN = Info[0];        // Get the data length
                Cnt = LEN + 1;
            }
            i++;
            if(i == Cnt)flag = 1;    // If no more data, exit the loop
        }
    }
    ID[0] = 0x0;
    for(i=1; i < Cnt; i++)
    {
        ByteToHex(Info[i], Txt);    // Convert to hex
        strcat(ID, Txt);        // Append to ID
    }
}
//
// This function sends RAQ to the card and receives ATAQ response. The response
// is displayed on the LCD
//

## 图 7.42（续）

```c
void RAQI()
{
 unsigned char i, Cnt, flag, c;
 unsigned char Txt[3];

 WriteUart(0x04);       // Send IDN command
 WriteUart(0x02);       // Send length
 WriteUart(0x26);       // Send length
 WriteUart(0x07);       // Send length

 c = ReadUart();        // Read result code
 ErrorFlag = 0;         // Assume no error

 if(c != 0x80)          // If error
 {
   c = ReadUart();      // Read length
   ErrorFlag = 1;       // Set error flag
   return;
 }

 Get_Data();            // Get data
}

//
// This function receives the UID of the card and displays on the LCD
//
void UID()
{
 unsigned char i, Cnt, flag, c;
 unsigned char Txt[3];

 WriteUart(0x04);       // Send IDN command
 WriteUart(0x03);       // Send length
 WriteUart(0x93);       // Send length
 WriteUart(0x20);       // Send length
 WriteUart(0x08);       // Send length

 c = ReadUart();        // Get result code
 if(c != 0x80)
 {
   ErrorFlag = 1;       // error flag
   c = ReadUart();      // Read length
   return;
 }

 Get_Data();            // Get data and display it
}

void main()
{
ANSELA = 0; // Configure PORTA as digital
ANSELB = 0; // Configure PORTB as digital
ANSELC = 0; // Configure PORTC as digital
ANSELE = 0; // Configure PORTE as digital
TRISA.RA2 = 0; // Configure RA2 as output
IRQ_IN = 1;
TRISE.RE1 = 0; // Configure RE1 as output
TRISC.RC0 = 0; // Configure RC0 as output
TRISC.RC6 = 0; // Configure RC6 as output
RELAY = 0; // Relay OFF to start with

Lcd_Init(); // Initialize LCD
Delay_ms(10);

SSL_0 = 0; // Configure CR95HF to use UART
SSI_1 = 0; // Configure CR95HF to use UART
Initialize_CR95HF(); // Ready mode after power-up

UART1_Init(57600); // Initialize UART to 57600 Baud

Lcd_Cmd(_LCD_CURSOR_OFF); // Disable cursor
Lcd_Cmd(_LCD_CLEAR); // Clear LCD
Lcd_Out(1,1,"RFID LOCK"); // Display heading on LCD
Delay_Ms(2000); // Wait 1 s for the display
Lcd_Cmd(_LCD_CLEAR);

// Select the protocol used (14443 Type A)
//
Select_Protocol_14443A();
Delay_Ms(2000); // Wait 2 s
Lcd_Cmd(_LCD_CLEAR);
Lcd_Out(1,1,"READY"); // Display "READY" message

//
// This is the tag detection and relay energization part of the program
//
while(1)
{
 RAQ(); // Send RAQ and get ATAQ
 UID(); // get serial number

 if(ErrorFlag == 0) // if no errors in RAQ and UID
 {
 if(ID[0] == 'A' && ID[1] == 'D' && ID[2] == '3' && ID[3] == 'D' && // if tag matches ?
 ID[4] == '9' && ID[5] == '1' && ID[6] == '0' && ID[7] == '7')
 {
 Lcd_Cmd(_LCD_CLEAR);
 Lcd_Out(1,1,"Opened"); // Display "Opened" message
 RELAY = 1; // Energize the relay
 Delay_Ms(5000); // Wait for 5 s
 RELAY = 0; // de-energize the relay
 Lcd_Cmd(_LCD_CLEAR); // Clear LCD
 }
 }
 else
 {
 Lcd_Out(1,1,"Ready..."); // Error detected. Ready to try again
 }
 Delay_Ms(500); // Wait before re-try
}
```

## 图 7.42（续）

SPI 和 I²C 都是串行总线协议标准。SPI 协议最初由摩托罗拉开发并提出，用于基于微处理器和微控制器的接口应用。在使用 SPI 总线的系统中，一个设备充当主设备，其他设备充当从设备。主设备发起通信，并向从设备提供时钟脉冲。

I²C 是一种两线总线，最初由飞利浦开发，用于低速基于微处理器的通信应用。

在本项目中，我们将研究 MSSP 模块在 SPI 模式下的操作。

## SPI 模式下的 MSSP

SPI 模式允许 8 位数据同步同时发送和接收。在主模式下，设备使用三个信号，在从模式下，使用第四个信号。在本项目中，我们将研究如何在主模式下使用 MSSP 模块，因为在大多数微控制器应用中，微控制器是主设备。

在主模式下，PIC18F45K22 微控制器的以下引脚用于 SPI1 接口：

- 串行数据输出 (SDO1) - 引脚 RC5
- 串行数据输入 (SDI1) - 引脚 RC4
- 串行时钟 (SCK1) - 引脚 RC3

对于 SPI2 接口：

- 串行数据输出 (SDO2) - 引脚 RD4
- 串行数据输入 (SDI2) - 引脚 RD1
- 串行时钟 (SCK2) - 引脚 RD0

图 7.43 显示了 PIC18F45K22 微控制器在 SPI 模式下运行时的 MSSP 模块框图。

## SPI 模式寄存器

在 SPI 主模式下运行时，MSSP 模块有三个寄存器，‘x’ 为 1 或 2，对应所使用的 SPI 模块：

- MSSP 控制寄存器 (SSPxCON1)，
- MSSP 状态寄存器 (SSPxSTAT)，
- MSSP 接收/发送缓冲寄存器 (SSPxBUF)，
- MSSP 移位寄存器 (SSPxSR，不可直接访问)。

![](img/1211a917271e756b4192a7e17be95088_397_0.png)

图 7.43：SPI 模式下的 MSSP 模块。

## SSPxSTAT

这是状态寄存器，低 6 位为只读，高 2 位为读/写。图 7.44 显示了该寄存器的位定义。仅位 0、6 和 7 与 SPI 模式下的操作相关。位 7 (SMP) 允许用户选择输入数据采样时间。当 SMP = 0 时，输入数据在数据输出时间的中间采样；当 SMP = 1 时，采样在输出结束时进行。位 6 (CKE) 允许用户选择发送时钟沿。当 CKE = 0 时，发送发生在从空闲到活跃时钟状态的转换；当 CKE = 1 时，发送发生在从活跃到空闲时钟状态的转换。位 0 (BF) 是缓冲区满状态位。当 BF = 1 时，接收完成（即 SSPxBUF 已满）；当 BF = 0 时，接收未完成（即 SSPxBUF 为空）。

## SSPxCON1

这是控制寄存器（图 7.45），用于启用 SPI 模式并设置时钟极性和时钟频率。此外，发送冲突检测（位 7）和接收溢出检测（位 6）由该寄存器指示。

## SPI 模式下的操作

图 7.46 显示了一个主设备和从设备通过 SPI 总线通信的简化框图。在此图中，使用 SPI 模块 1。主设备的 SDO1 输出连接到从设备的 SDI1 输入，主设备的 SDI1 输入连接到从设备的 SDO1 输出。时钟 SCK1 由主设备提供。数据通信如下：

| SMP | CKE | D/A | P | S | R/W | UA | BF |
|---|---|---|---|---|---|---|---|
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |

- 位 7 **SMP**：SPI 数据输入采样位
  - 1 = 输入数据在数据输出结束时采样
  - 0 = 输入数据在数据输出中间采样
- 位 6 **CKE**：SPI 时钟沿选择位
  - 1 = 发送发生在从活跃到空闲时钟状态的转换
  - 0 = 发送发生在从空闲到活跃时钟状态的转换
- 位 0 **BF**：缓冲区满状态位
  - 1 = 接收完成 SSPxBUF 已满
  - 0 = 接收未完成 SSPxBUF 为空

图 7.44：SSPxSTAT 寄存器配置。仅描述在 SPI 主模式下运行时的位。





| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|-----|---|---|---|---|---|---|---|---|
| Name | WCOL | SSPOV | SSPOEN | CKP | SSPxM | SSPxM | SSPxM | SSPxM |

Bit 7 WCOL: 写冲突检测位
1 = 检测到冲突
0 = 未检测到冲突

Bit 6 SSPOV: 接收溢出指示位
1 = 发生溢出 [仅可在从模式下发生]
0 = 未发生溢出

Bit 5 SSPxEN: 同步串行端口使能位
1 = 使能串行端口并将 SCKx、SDOx、SDIx 配置为端口引脚的源
0 = 禁用串行端口并将这些引脚配置为 I/O 引脚

Bit 4 CKP: 时钟极性选择位
1 = 时钟的空闲状态为高电平
0 = 时钟的空闲状态为低电平

Bit 3-0 SSPxM: 同步串行端口模式选择位
0000 = SPI 主模式，时钟 = Fosc/4
0001 = SPI 主模式，时钟 = Fosc/16
0010 = SPI 主模式，时钟 = Fosc/64
0011 = SPI 主模式，时钟 = TMR2 输出/2
0100 = SPI 主模式，时钟 = SCK 引脚，SS 引脚控制使能
0101 = SPI 主模式，时钟 = SCK 引脚，SS 引脚控制禁用
1010 = SPI 主模式，时钟 = Fosc/4(SSPxADD+1)

图 7.45: SSPxCON1 寄存器位配置。仅描述在 SPI 主模式下运行时的位。

![](img/1211a917271e756b4192a7e17be95088_399_0.png)

图 7.46: SPI 总线上的主设备和从设备。

## 向从设备发送数据

要从主设备向从设备发送数据，主设备将数据字节写入其 SSP1BUF 寄存器。该字节也会自动写入主设备的 SSPISR 寄存器。一旦字节写入 SSP1BUF 寄存器，主设备 SCK1 引脚就会发出八个时钟脉冲，同时数据位从主设备 SSPISR 发送到从设备 SSPISR，即主设备和从设备 SSPISR 寄存器的内容被交换。在该数据传输结束时，SSP1IF 标志（PIR1 寄存器）和 BF 标志（SSP1STAT）将被置位，以指示传输完成。应注意，在当前字节移出之前不要将新字节写入 SSP1BUF，否则将发生溢出错误（由 SSP1CON1 的第 7 位指示）。

## 从从设备接收数据

要从从设备接收数据，主设备必须将一个“虚拟”字节写入其 SSP1BUF 寄存器，以启动从主设备发出的时钟脉冲。然后接收到的数据逐位移入主设备的 SSPISR。当完整的 8 位接收完成后，字节被传输到 SSP1BUF 寄存器，并置位 SSPIF 和 BF 标志。值得注意的是，接收到的数据是双缓冲的。

## SPI 主模式下的 MSSP 配置

在 SPI 通信成功进行之前，必须设置主设备的以下 MSSP 参数（假设为 SPI 模块 1）：

- 设置数据时钟速率，
- 设置时钟边沿模式，
- 清除 TRISC 的第 5 位（即 SDO1 = RC5 为输出），
- 清除 TRISC 的第 3 位（即 SCK1 = RC3 为输出），
- 使能 SPI 模式。

请注意，SDI1 引脚（引脚 RC4）的方向由 SPI 模块自动控制。

## 数据时钟速率

时钟由主设备提供，时钟速率可通过 SSP1CON1 寄存器的第 0–3 位由用户编程设置为以下值之一：

- Fosc/4，
- Fosc/16，
- Fosc/64，
- Timer2 输出/2。

## 时钟边沿模式

时钟边沿可通过寄存器 SSP1CON1（第 4 位）由用户编程，用户可以将时钟边沿设置为空闲高或空闲低。在空闲高模式下，当设备不传输时时钟为高电平；在空闲低模式下，当设备不传输时时钟为低电平。数据可以在时钟的上升沿或下降沿传输。SSP1STAT（第 6 位）的 CKE 位用于选择时钟边沿。

## 使能 SPI 模式

必须将 SSP1CON1 的第 5 位置位以使能 SPI 模式。要重新配置 SPI 参数，必须先清除该位，配置 SPI 模式，然后将 SSPEN 位重新置位为 1。

下面给出了一个示例，演示如何设置 SPI 参数。

## 示例 7.1

需要将 PIC18F45K22 微控制器的 MSSP 模块 1 设置为 SPI 模式运行。数据应在时钟的上升沿移位，且 SCK1 信号必须空闲低。所需数据速率至少为 1 Mbps。假设微控制器时钟速率为 16 MHz，且输入数据在数据输出时间的中间采样。MSSP 寄存器的设置应为何？

## 解答 7.1

寄存器 SSP1CON1 应设置如下：

- 清除 SSP1CON1 的第 6 位和第 7 位（即无冲突检测和无溢出）；
- 将第 4 位清除为 0 以选择时钟空闲低；
- 将第 0 到第 3 位设置为 0000 或 0001，以选择时钟速率为 Fosc/4（即 16/4 = 4 Mbps 数据速率）或 Fosc/16（即 16/16 = 1 Mbps）；
- 将第 5 位置位以使能 SPI 模式。

因此，寄存器 SSP1CON1 应设置为以下位模式：

```
00100000 i.e. 0x20
```

寄存器 SSP1STAT 应设置如下：

- 清除第 7 位，以在数据输出时间的中间采样输入数据；
- 清除第 6~0 位，以在 SCK1 时钟的上升沿（低到高）传输数据；
- SPI 模式下不使用第 5~0 位。

因此，寄存器 SSP1STAT 应设置为以下位模式：

```
00000000 i.e. 0x00
```

图 7.47 显示了项目的框图。本项目使用温度传感器 TC72。该传感器连接到 PIC18F45K22 微控制器的 SPI 总线引脚。此外，微控制器还连接到一个 LCD 以显示温度。

![](img/1211a917271e756b4192a7e17be95088_402_0.png)

图 7.47: 项目框图。

TC72 温度传感器的规格和操作如下详细描述。

## TC72 温度传感器

TC72 是一种与 SPI 总线兼容的数字温度传感器 IC，能够读取 –55 到 +125 °C 的温度。

该器件具有以下特性：

- 与 SPI 总线兼容，
- 10 位分辨率，0.25 °C/位，
- –40 到 +85 °C 时 ±2 °C 的精度，
- 2.65 至 5.5 V 的工作电压，
- 典型工作电流 250 µA，
- 1 µA 的关断工作电流，
- 连续和单次工作模式。

TC72 的引脚配置如图 7.48 所示。该器件通过标准 SPI 总线引脚 SDI、SDO 和 SCK 连接到 SPI 总线。引脚 CE 是片选使能引脚，用于在多个 TC72 应用中选择特定器件。CE 必须为逻辑 1 才能使能器件。当 CE 为逻辑 0 时，器件被禁用（输出为高阻态）。

![](img/1211a917271e756b4192a7e17be95088_402_1.png)

图 7.48: TC72 引脚配置。

TC72 可以在单次模式或连续模式下运行。在单次模式下，在发送读取温度请求后读取温度。在连续模式下，器件大约每 150 ms 测量一次温度。

温度数据以 10 位补码格式表示，分辨率为 0.25 °C/位。转换后的数据可在两个 8 位寄存器中获取。最高有效位（MSB）寄存器存储温度的整数部分，而最低有效位（LSB）寄存器存储小数部分。仅使用该寄存器的第 6 位和第 7 位。这些寄存器的格式如下所示：

| MSB | S | 2^6 | 2^5 | 2^4 | 2^3 | 2^2 | 2^1 | 2^0 |
|-----|---|-----|-----|-----|-----|-----|-----|-----|
| LSB | 2^-1 | 2^-2 | 0 | 0 | 0 | 0 | 0 | 0 |

其中 S 为符号位。下面给出了一个示例。

## 示例 7.2

TC72 的 MSB 和 LSB 设置如下：

```
MSB: 00101011
LSB: 10000000
```

求读取的温度。

## 解答 7.2

温度计算如下：

```
MSB = 2^5 + 2^3 + 2^1 + 2^0 = 43,
LSB = 2^-1 = 0.5
```

因此，温度为 43.5 °C。

## 表 7.2: TC72 温度输出数据。

| 温度 (°C) | 二进制 (MSB/LSB) | 十六进制 |
|------------------|------------------|-----|
| +125 | 0111 1101/0000 0000 | 7D00 |
| +74.5 | 0100 1010/1000 0000 | 4A80 |
| +25 | 0001 1001/0000 0000 | 1900 |
| +1.5 | 0000 0001/1000 0000 | 0180 |
| +0.5 | 0000 0000/1000 0000 | 0080 |
| +0.25 | 0000 0000/0100 0000 | 0040 |
| 0 | 0000 0000/0000 0000 | 0000 |
| -0.25 | 1111 1111/1100 0000 | FFC0 |
| -0.5 | 1111 1111/1000 0000 | FF80 |
| -13.25 | 1111 0010/1100 0000 | F2C0 |
| -25 | 1110 0111/0000 0000 | E700 |
| -55 | 1100 1001/0000 0000 | C900 |





图 7.49: 时钟极性。

## TC72 读/写操作

SDI 输入将数据写入 TC72 的控制寄存器，而 SDO 从设备输出温度数据。TC72 可以使用时钟 (SCK) 的上升沿或下降沿进行操作。当 CE 信号变高时，检测到时钟空闲状态。如图 7.49 所示，时钟极性 (CP) 决定数据是在时钟上升沿还是下降沿传输。

TC72 的最大时钟频率 (SCK) 规定为 7.5 MHz。数据传输由一个地址字节组成，后跟一个或多个数据字节。地址字节的最高位 (A7) 决定是执行读操作还是写操作。如果 A7 = 0，将发生一个或多个读周期；否则，如果 A7 = 1，将发生一个或多个写周期。多字节读操作将首先写入所需的最高寄存器，然后从高地址读到低地址。例如，可以发送温度高字节地址，A7 = 0，然后只要 CE 引脚保持有效 (CE = 1)，就可以读取结果高字节、低字节和控制寄存器。

从设备读取温度的步骤如下（假设使用 SPI 模块 1）：

- 根据所需的时钟速率和时钟边沿配置微控制器 SPI 总线。
- 通过设置 CE = 1 启用 TC72。
- 将温度结果高字节读取地址 (0x02) 发送到 TC72（表 7.3）。
- 将“虚拟”字节写入 SSP1BUF 寄存器，以启动从 SCK1 引脚发出的八个脉冲，然后读取温度结果高字节。
- 将“虚拟”字节写入 SSP1BUF 寄存器，以启动从 SCK1 引脚发出的八个脉冲，然后读取温度低字节。
- 设置 CE = 0 以禁用 TC72，以便可以开始新的数据传输。

表 7.3: TC72 内部寄存器。

| 寄存器 | 读地址 | 写地址 | Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0 |
|---|---|---|---|---|---|---|---|---|---|---|
| 控制寄存器 | 0x00 | 0x80 | 0 | 0 | 0 | OS | 0 | 1 | 0 | SHDN |
| LSB 温度 | 0x01 | N/A | T1 | T0 | 0 | 0 | 0 | 0 | 0 | 0 |
| MSB 温度 | 0x02 | N/A | T9 | T8 | T7 | T6 | T5 | T4 | T3 | T2 |
| 制造商 ID | 0x03 | N/A | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0 |

## TC72 的内部寄存器

如表 7.3 所示，TC72 有四个内部寄存器：控制寄存器、LSB 温度寄存器、MSB 温度寄存器和制造商 ID 寄存器。

### 控制寄存器

这是一个读写寄存器，用于选择操作模式：关断、连续或单次。读取时该寄存器的地址为 0x00，写入设备时为 0x80。表 7.4 显示了如何选择不同的模式。上电时，关断位 (SHDN) 设置为 1，以便设备在启动时处于关断模式，并在此模式下使用设备以最大限度地降低功耗。

通过向控制寄存器执行写操作来选择连续模式或单次模式，从而启动温度转换。写操作后约 150 ms，温度数据将在 MSB 和 LSB 寄存器中可用。单次模式执行一次温度测量，之后设备返回关断模式。在连续模式下，新的温度数据每 159 ms 可用一次。

### LSB 和 MSB 寄存器

这些是只读寄存器，包含 10 位测量温度数据。MSB 寄存器的地址是 0x02，LSB 寄存器的地址是 0x01。

### 制造商 ID

这是一个地址为 0x03 的只读寄存器。该寄存器将设备标识为温度传感器，返回 0x054。

表 7.4: 选择操作模式。

| 操作模式 | 单次 (OS) | 关断 (SHDN) |
|---|---|---|
| 连续 | X | 0 |
| 关断 | 0 | 1 |
| 单次 | 1 | 1 |

## 项目硬件

项目的电路图如图 7.50 所示。TC72 温度传感器连接到 PIC18F45K22 微控制器的 SPI 总线引脚，该微控制器由 4-MHz 晶振驱动。TC72 的 CE 引脚由微控制器的 RC0 引脚控制。LCD 按以下方式连接到微控制器的 PORTB：

| 微控制器 | LCD |
|---|---|
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | E |
| RB5 | R/S |
| RB6 | RW |

TC72 与微控制器之间的连接如下：

| 微控制器 | TC72 |
|---|---|
| RC0 | CE |
| RC3 | SCK |
| RC4 | SDO |
| RC5 | SDI |

![](img/1211a917271e756b4192a7e17be95088_406_0.png)

图 7.50: 项目电路图。

微控制器每秒向 TC72 传感器发送控制命令以启动温度转换。然后读取温度数据并在 LCD 上显示。

## 程序

### MPLAB XC8

项目的 MPLAB XC8 程序清单如图 7.51 所示 (XC8-SPI.C)。该程序从 TC72 传感器读取温度，并在 LCD 上每秒显示一次。在此版本的程序中，仅显示正温度，且仅显示整数部分。

该程序由多个函数组成。程序中使用的一些函数为

Init_LCD：此函数将 LCD 初始化为 4 位操作，带有 5 × 7 字符。该函数还调用 LCD_Clear 来清除 LCD 屏幕。

Init_SPI：此函数将微控制器 SPI 总线初始化为：

- 时钟速率：Fosc/4（即 1 MHz）
- 时钟空闲低，在时钟下降沿移位
- 在数据输出结束时采样输入数据

Send_To_TC72：此函数将一个字节加载到 SPI 寄存器 SSP1BUF，然后等待直到数据移位输出。

Read_Temperature：此函数与 TC72 传感器通信以读取温度。此函数执行以下操作：

1. 启用 TC72 (CE = 1，用于单字节写入),
2. 发送地址 0x80 (A7 = 1),
3. 清除 BF 标志，
4. 发送单次命令 (Control = 0001 0001),
5. 禁用 TC72 (CE = 0，单字节写入结束),
6. 清除 BF 标志，
7. 等待至少 150 ms 以便温度可用，
8. 启用 TC72 (CE = 1，用于多个数据传输),
9. 发送读取 MSB 命令 (读取地址 = 0x02),
10. 清除 BF 标志，
11. 发送虚拟输出以启动时钟并读取数据 (发送 0x00),
12. 将高温读入变量 MSB，
13. 发送虚拟输出以启动时钟并读取数据 (发送 0x00),
14. 将低温读入变量 LSB，
15. 禁用 TC72 数据传输 (CE = 0),
16. 将高结果复制到变量“result”。

## 基于 SPI 总线的数字温度计

本项目使用一种 TC72 类型的基于 SPI 总线的温度传感器 IC。该 IC 连接到 PIC18F45K22 型微控制器的 SPI 总线引脚（即 RC3=SCK、RC4=SDI 和 RC5=SDO），微控制器由 8 MHz 晶振驱动。

此外，微控制器的 PORT B 引脚连接到标准 LCD。

微控制器每秒读取温度，并在 LCD 上以正数显示（此版本的程序中不显示温度的小数部分或负温度）。

示例显示为：

```
23
Author: Dogan Ibrahim
Date: October 2013
File: XC8-SPI.C
*******************************************/
#include <xc.h>
#include <string.h>
#include <plib/spi.h>
#include <plib/xlcd.h>
#include <plib/delays.h>
#include <stdlib.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 80000000

#define CE PORTCbits.RC0
#define Ready SSPSTATbits.BF

unsigned char LSB, MSB;
int result;

//
// This function creates seconds delay. The argument specifies the delay time in seconds
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    
    for(i = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++) _delay_ms(10);
    }
}
```

图 7.51: MPLAB XC8 程序。

```
//
// This function creates milliseconds delay. The argument specifies the delay time in ms
//
void Delay_Ms(unsigned int ms)
{
    unsigned int i;
    for(i = 0 ; i < ms; i++)__delay_ms(1);
}
```

```
// This function creates 18 cycles delay for the xlcd library
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```
// This function creates 15 ms delay for the xlcd library
void DelayPORXLCD( void )
{
    __delay_ms(15);
    return;
}
```

```
// This function creates 5 ms delay for the xlcd library
void DelayXLCD( void )
{
    __delay_ms(5);
    return;
}
```

```
// This function clears the screen
void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}
```



```
}
//
// Initialize the LCD, clear and home the cursor
//
void init_LCD(void)
{
    OpenXLCD(FOUR_BIT & LINE_5X7);    // 8 bit, 5x7 character
    LCD_Clear();                      // Clear LCD
}
```

```
//
// Initialize the SPI bus
//
void init_SPI(void)
{
    OpenSPI(SPI_FOSC_4, MODE_01, SMPEND);    // SPI clk = 2MHz
}
```

```
//
// This function sends a control byte to the TC72 and waits until the
// transfer is complete
//
void Send_To_TC72(unsigned char cmd)
{
    SSPBUF = cmd;                    // Send control to TC72
    while(Ready);                    // Wait until data is shifted out
}
```

## 图 7.51（续）

```
// This function reads the temperature from the TC72 sensor
//
// Temperature data is read as follows:
//
// 1. Enable TC72 (CE=1, for single byte write)
// 2. Send Address 0x80 (A7=1)
// 3. Clear BF flag
// 4. Send One-Shot command (Control = 0001 0001)
// 5. Disable TC72 (CE=0, end of single byte write)
// 6. Clear BF flag
// 7. Wait at least 150ms for temperature to be available
// 8. Enable TC72 (CE=1, for multiple data transfer)
// 9. Send Read MSB command (Read address=0x02)
// 10. Read dummy byte
// 11. Send dummy output to start clock and read data (Send 0x00)
// 12. Read high temperature into variable MSB
// 13. Send dummy output to start clock and read data (Send 0x00)
// 14. Read low temperature into variable LSB
// 15. Disable TC72 data transfer (CE=0)
// 16. Copy high result into variable "result"
void Read_Temperature(void)
{
char dummy;
CE = 1; // Enable TC72
Send_To_TC72(0x80); // Send control write with A7=1
dummy = SSPBUF; // Clear BF flag
Send_To_TC72(0x11); // Set for one-shot operation
CE = 0; // Disable TC72
dummy = SSPBUF; // Clear BF flag
Delay_Ms(200); // Wait 200 ms for conversion
CE = 1; // Read MSB
Send_To_TC72(0x02); // Read MSB temperature address
dummy = SSPBUF; // Clear BF flag
Send_To_TC72(0x00); // Read temperature high byte
MSB = SSPBUF; // Save temperature and clear BF
Send_To_TC72(0x00); // Read temperature low byte
LSB = SSPBUF; // Save temperature and clear BF
CE = 0; // Disable TC72
result = MSB;
}
```

```
// This function formats the temperature for displaying on the LCD.
// We have to convert to a string to display on the LCD.
// Only the positive MSB is displayed in this version of the program
void Format_Temperature(char *tmp)
{
itoa(tmp,result,10); // Convert integer to ASCII
}
```

```
// This function clears the LCD, homes the cursor and then displays the
// temperature on the LCD
void Display_Temperature(char *d)
{
LCD_Clear(); // Clear LCD and home cursor
putsXLCD(d);
}
```

## 图 7.51（续）

```
void main(void)
{
   char msg[] = "Temperature...";
   char tmp[3];

   ANSELB = 0;       // Configure PORTB as digital
   ANSELC = 0;       // Configure PORTC as digital
   TRISCbits.RC0 = 0; // Configure RC0 (CE) as output
   TRISB = 0;        // Configure PORT B as outputs

   Delay_Seconds(1);

   // Initialize the LCD
   // Init_LCD();
   while(BusyXLCD());       // Wait if the LCD is busy
   WriteCmdXLCD(DON);       // Turn Display ON
   while(BusyXLCD());       // Wait if the LCD is busy
   WriteCmdXLCD(0x06);     // Move cursor right
   LCD_Clear();             // Clear LCD

   // Display a message on the LCD
   // putsXLCD(msg);
   Delay_Seconds(2);
   LCD_Clear();

   // Init_SPI();

   // Endless loop. Inside this loop read the TC72 temperature, display on the LCD,
   // wait for 1 s and repeat the process
   // for(;;)
   {
      Read_Temperature();   // Read the TC72 temperature
      Format_Temperature(tmp); // Format the data for display
      Display_Temperature(tmp); // Display the temperature
      Delay_Seconds(1);     // Wait 1 s
   }
}
```

## 图 7.51（续）

Format_Temperature：此函数将整数温度转换为ASCII字符串，以便在LCD上显示。

Display_Temperature：此函数调用LCD_Clear来清除LCD屏幕并将光标归位。然后通过调用函数putsXLCD显示温度。

主程序：在主程序开始时，配置端口方向，初始化LCD，将消息“Temperature...”发送到LCD，并初始化微控制器SPI总线。然后程序进入一个无限循环，在该循环中调用以下函数：

```
Read_Temperature();
Format_Temperature(tmp);
Display_Temperature(tmp);
One_Second_Delay();
```

## 显示负温度

图7.51给出的程序仅显示正温度。负温度在TC72中以补码形式存储。如果MSB字节的第8位置位，则温度为负，应取补码以找到正确的温度。例如，如果MSB和LSB字节为“1110 0111/1000 0000”，则正确温度为

```
1110 0111/1000 0000 → the complement is 0001 1000/0111 1111
```

加“1”求补码得到：0001 1000/1000 0000，即温度为“–24.5 °C”。

同样，如果MSB和LSB字节为“1110 0111/0000 0000”，则正确温度为

```
1110 0111/0000 0000 → the complement is 0001 1000/1111 1111
```

加“1”求补码得到：0001 1001/0000 0000，即温度为“–25 °C”。

在修改后的程序中，负温度和正温度都会显示，负温度前面插入符号“–”。在此版本的程序中，温度以整数格式显示，没有小数部分。Format_Temperature函数已修改，使得如果温度为负，则取补码，插入符号位，然后将值右移8位，并转换为ASCII字符串以供显示。

新的Format_Temperature函数如下所示：

```
// Positive and negative temperatures are displayed in this version of the program
//
void Format_Temperature(char *tmp)
{
if(result & 0x8000) // If negative
{
    result = ~result;    // Take complement
    result++;            // Take 2's complement
    result >>= 8;        // Get integer part
    *tmp++ = '-';        // Insert "-" sign
}
else
{
    result >>= 8;        // Get integer part
}
itoa(tmp,result,10);     // Convert integer to ASCII
}
```

## 显示小数部分

图7.51中的程序不显示温度的小数部分。该程序可以修改为同时显示小数部分。在新函数中，会考虑转换后数据的LSB字节，小数部分显示为“.00”、“.25”、“.50”或“.75”。LSB字节的两个最高有效位右移6位。小数部分随后取以下值之一：

| 右移后的LSB两位 | 小数部分 |
| :--- | :--- |
| 00 | .00 |
| 01 | .25 |
| 10 | .50 |
| 11 | .75 |

图7.52显示了修改后的程序（XC8-SPI2.C）。

## 项目7.6—使用RTC芯片的实时时钟

在本项目中，我们将使用实时时钟（RTC）芯片设计一个时钟。我们将使用三个按键开关来初始设置时钟：Mode、Up和Down。Mode按钮将选择日期和时间字段，Up和Down按钮将分别递增和递减所选字段。

有多种RTC芯片可供选择。本项目将使用的芯片是PCF8583八引脚DIL芯片。该芯片的规格如下：

- 时钟、闹钟和定时器功能；
- I²C总线接口；
- +2.5 V 至 +6 V 工作电压；
- 32.768 kHz时基（需要外部32.768 kHz晶体）；
- 可编程闹钟、定时器和中断功能；
- 240 × 8随机存取存储器（RAM）。

## 基于SPI总线的数字温度计

本项目使用TC72型SPI总线温度传感器IC。该IC连接到PIC18F45K22型微控制器的SPI总线引脚（即RC3-SCK、RC4-SDI和RC5-SDO引脚），微控制器使用8 MHz晶体振荡工作。

此外，微控制器的PORT B引脚连接到标准LCD。

微控制器每秒读取一次温度并在LCD上显示

此版本的程序显示温度的符号和小数部分。示例显示为：

- -23.75

作者：Dogan Ibrahim  
日期：2013年10月  
文件：XC8-SPI2.C

```
/******************************************************************/
#include <xc.h>
#include <string.h>
#include <plib\usart.h>
#include <plib\xlcd.h>
#include <plib\spi.h>
#include <stdio.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

#define CE PORTCbits.RC0
#define Ready SSPSTATbits.BF

unsigned char LSB, MSB;
int result_int,fract_part;

//
// This function creates seconds delay. The argument specifies the delay time in seconds
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)_delay_ms(10);
    }
}
```

图7.52：修改后的MPLAB XC8程序，同时显示小数部分。





```c
//
// This function creates milliseconds delay. The argument specifies the delay time in ms
//
void Delay_Ms(unsigned int ms)
{
    unsigned int i;

    for(i = 0; i < ms; i++) _delay_ms(1);
}
```

```c
//
// This function creates 18 cycles delay for the xlcd library
//
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```c
//
// This function creates 15 ms delay for the xlcd library
//
void DelayPORXLCD( void )
{
    __delay_ms(15);
    return;
}
```

```c
//
// This function creates 5 ms delay for the xlcd library
//
void DelayXLCD( void )
{
    __delay_ms(5);
    return;
}
```

```c
//
// This function clears the screen
//
void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}
```

```c
// Initialize the LCD, clear and home the cursor
//
void init_LCD(void)
{
    OpenXLCD(FOUR_BIT & LINE_5X7);        // 8 bit, 5x7 character
    LCD_Clear();                          // Clear LCD
}
```

```c
// Initialize the SPI bus
//
void init_SPI(void)
{
    OpenSPI(SPI_FOSC_4, MODE_01, SMPEND); // SPI clk = 2MHz
}
```

```c
// This function sends a control byte to the TC72 and waits until the
// transfer is complete
//
void Send_To_TC72(unsigned char cmd)
{
    SSPBUF = cmd;            // Send control to TC72
    while(Ready);            // Wait until data is shifted out
}
```

```c
// This function reads the temperature from the TC72 sensor
// Temperature data is read as follows:
//
// 1. Enable TC72 (CE=1, for single byte write)
// 2. Send Address 0x80 (A7=1)
// 3. Clear BF flag
// 4. Send One-Shift command (Control = 0001 0001)
// 5. Disable TC72 (CE=0, end of single byte write)
// 6. Enable TC72 (CE=1)
// 7. Wait at least 150ms for temperature to be available
// 8. Enable TC72 (CE=1, for multiple data transfer)
// 9. Send Read MSB command (Read address=0x02)
// 10. Clear BF flag
// 11. Send dummy output to start clock and read data (Send 0x00)
// 12. Read high temperature into variable MSB
// 13. Send dummy output to start clock and read data (Send 0x00)
```

### 图 7.52 续

```c
// 14. Read low temperature into variable LSB
// 15. Disable TC72 data transfer (CE=0)
// 16. Copy high result into variable "result"
// void Read_Temperature(void)
{
    char dummy;
    CE = 1; // Enable TC72
    Send_To_TC72(0x80); // Send control write with A7=1
    dummy = SSPBUF; // Clear BF flag
    Send_To_TC72(0x11); // Set for one-shot operation
    CE = 0; // Disable TC72
    dummy = SSPBUF; // Clear BF flag
    Delay_Ms(200); // Wait 200 ms for conversion
    CE = 1; // Enable TC72
    Send_To_TC72(0x02); // Read MSB temperature address
    dummy = SSPBUF; // Clear BF flag
    Send_To_TC72(0x00); // Read temperature high byte
    MSB = SSPBUF; // save temperature and clear BF
    Send_To_TC72(0x00); // Read temperature low byte
    LSB = SSPBUF; // Save temperature and clear BF
    CE = 0; // Disable TC72
    result = MSB*256+LSB; // The complete temperature
}
```

```c
// Positive and negative temperatures are displayed as well as the fractional part
void Format_Temperature(char* tmp)
{
    if(result & 0x8000) // If negative
    {
        result = ~result; // Take complement
        result += 1; // Take 2's complement
        int_part = result >> 8; // Get integer part
        *tmp++ = '-'; // Insert "-" sign
    }
    else
    {
        int_part = result >> 8; // Get integer part
    }
    itoa(tmp,result,10); // Convert integer to ASCII
    // Now find the fractional part. First we must find the end of the string "tmp"
    // and then append the fractional part to it
    // while(*tmp != '\0')tmp++; // find end of string "tmp"
}
```

```c
// Now add the fractional part as "0.0", "2.5", "50", or "7.5"
//
fract_part = result &0X000C;
fract_part = fract_part >> 6;    // Fractional part
switch(fract_part)               // frac is between 0-3
{
case 1:                          // Fractional part = 0.25
    *tmp++ = '.';
    *tmp++ = '2';                // decimal point
    *tmp++ = '5';                // "2"
    *tmp++ = '5';                // "5"
    break;
case 2:                          // Fractional part = 0.50
    *tmp++ = '.';                // decimal point
    *tmp++ = '5';                // "5"
    *tmp++ = '0';                // "0"
    break;
case 3:
    *tmp++ = '.';                // Fractional part = 0.75
    *tmp++ = '7';                // decimal point
    *tmp++ = '5';                // "7"
    break;
case 0:                          // Fractional part = 0.00
    *tmp++ = '.';                // decimal point
    *tmp++ = '0';                // "0"
    *tmp++ = '0';                // "0"
    break;
}
*tmp++ = '\0';                   // Null terminator
}
```

```c
//
// This function clears the LCD and then displays the temperature on the LCD
//
void Display_Temperature(char *d)
{
    LCD_Clear();                    // Clear LCD and home cursor
    putXLCD(d);
}
```

```c
void main(void)
{
    char msg[] = "Temperature...";
    char tmp[8];

    ANSELB = 0;                     // Configure PORTB as digital
    ANSELC = 0;                     // Configure PORTC as digital
    TRISCbits.RC0 = 0;              // Configure RC0 (CE) as output
}
```

### 图 7.52 续

```c
TRISB = 0;       // Configure PORT B as outputs
Delay_Seconds(1);
//
// Initialize the LCD
//
//
Init_LCD();
while(BusyXLCD());       // Wait if the LCD is busy
WriteCmdXLCD(DON);       // Turn Display ON
while(BusyXLCD());       // Wait if the LCD is busy
WriteCmdXLCD(0x06);      // Move cursor right
LCD_Clear();             // Clear LCD
//
// Display a message on the LCD
//
putsXLCD(msg);
Delay_Seconds(2);
LCD_Clear();
init_SPI();              // Initialize the SPI bus
//
// Endless loop. Inside this loop read the TC72 temperature, display on the LCD,
// wait for 1 s and repeat the process
//
for(;;)    // Endless loop
{
    Read_Temperature();    // Read the TC72 temperature
    Format_Temperature(tmp); // Format the data for display
    Display_Temperature(tmp); // Display the temperature
    Delay_Seconds(1);      // Wait 1 s
}
}
```

### 图 7.52 续

PCF8583 作为从 I2C 设备工作，读取设备地址为 0xA1 或 0xA3，写入设备地址为 0xA0 或 0xA2。

图 7.53 显示了项目的框图。

在深入设计细节之前，有必要回顾 I2C 总线通信协议的基本原理。I2C 是主设备与一个或多个从设备之间的双向双线通信。这两条线分别名为 SDA（串行数据）和 SCL（串行时钟）。两条线都必须使用合适的电阻上拉到电源电压。图 7.54 显示了一个典型的系统配置，其中一个主设备和三个从设备通过 I2C 总线进行通信。

大多数高级语言编译器都提供 I2C 通信库。我们也可以轻松开发自己的 I2C 库。虽然可用的库可以轻松使用，但有必要了解总线的基本工作原理。

![](img/1211a917271e756b4192a7e17be95088_421_0.png)

### 图 7.53：项目框图。

![](img/1211a917271e756b4192a7e17be95088_421_1.png)

### 图 7.54：I²C 系统配置。

![](img/1211a917271e756b4192a7e17be95088_421_2.png)

### 图 7.55：起始位和停止位条件。

在数据通过总线发送之前，I²C 总线必须处于空闲状态。数据以串行方式发送，并与时钟同步。当总线不忙时，SDA 和 SCL 线均为高电平。当 SCL 为高电平时，SDA 线的高到低跳变被识别为起始位。同样，当 SCL 为高电平时，SDA 线的低到高跳变被识别为停止位。图 7.55 显示了起始位和停止位条件。

每个时钟脉冲期间传输一位数据。当 SCL 为高电平时，总线上的数据必须保持稳定；否则，数据将被解释为控制信号。当 SCL 线为低电平时，数据可以改变。图 7.56 显示了总线上位传输的过程。





![](img/1211a917271e756b4192a7e17be95088_422_0.png)

总线上每个8位字节后面都跟随一个确认周期。确认周期有以下要求：

- 被寻址的从设备在接收到来自主设备的每个字节后必须产生一个确认信号。
- 主接收器在接收到来自从设备的每个数据字节后必须发送确认信号（最后一个字节除外）。
- 确认信号由设备在确认时钟高电平脉冲期间拉低SDA线来识别。
- 主接收器必须通过在确认时钟高电平脉冲期间不拉低SDA线来向发射器发送数据结束信号。在这种情况下，发射器保持SCL线为高电平，以便主设备可以产生STOP位。

I²C总线上的通信基于寻址，每个设备都有一个唯一的8位地址，通常由硬件配置设置。在发送任何数据之前，预期响应的设备地址在START位之后发送。

在PCF8583写周期期间，发生以下事件：

- 主设备发送START位。
- 主设备发送从设备地址。地址的第0位为0表示写操作。
- 从设备发送一个确认位。
- 主设备发送寄存器地址以指定要访问的从设备寄存器。
- 从设备发送一个确认位。
- 主设备发送所需数据。
- 从设备发送一个确认位。
- 主设备发送STOP位。

在PCF8583读周期期间，发生以下事件（8位地址模式）：

- 主设备发送START位。
- 主设备发送从设备地址。地址的第0位为1表示读操作。
- 从设备发送一个确认位。
- 从设备发送数据。
- 主设备发送确认位。
- 从设备发送最后一个字节。
- 主设备不发送确认位。
- 主设备发送STOP位。

在某些读取应用中，如RTC时钟项目，有时需要以实际设备地址的形式向从设备发送16位地址，后跟要访问的寄存器地址。在这样的应用中，PCF8583读周期如下：

- 主设备发送START位。
- 主设备以写模式发送从设备地址。地址的第0位为0表示写操作。
- 从设备发送一个确认位。
- 主设备发送寄存器地址。
- 从设备发送确认位。
- 主设备发送重复START位。
- 主设备以读模式发送从设备地址。地址的第0位为1表示读操作。
- 从设备发送确认位。
- 从设备发送数据。
- 主设备发送确认位。
- 从设备发送最后一个字节。
- 主设备不发送确认位。
- 主设备发送STOP位。

在时钟模式下，PCF8583 RTC芯片的操作由七个寄存器配置。图7.57显示了芯片的所有寄存器。其余寄存器用于配置定时器和闹钟功能，我们将在下一个项目中看到。

第一个寄存器是控制/状态寄存器。该寄存器在复位后默认加载0x00。就时钟操作而言，这里的重要位是位7。该位停止并重新启动内部时钟计数器。该位的正常状态为0，但在向芯片加载当前日期和时间信息期间必须将其设置为1以停止计数器。

日期和时间信息以BCD格式存储，高半字节保存10秒，低半字节保存1秒。例如，数字25以二进制模式“0010 0101”存储。数据在显示到LCD上或在新数据加载到寄存器之前，应转换为正确格式。

在编程期间了解寄存器格式很重要。图7.58–7.60分别给出了小时寄存器、年-日期寄存器和星期-月寄存器的格式。请注意，年-日期寄存器的格式与其他寄存器不同。年份存储在2位中，值为0–3。因此，例如，要显示年份2013，我们需要提供前三位数字（201x）并从时钟芯片读取最后一位数字。

| 寄存器 | 地址 | 高半字节 | 低半字节 |
|---|---|---|---|
| 百分之一秒 | 0 | 1/100秒 | 1/100秒 |
| 秒 | 2 | 10秒 | 1秒 |
| 分钟 | 3 | 10分钟 | 1分钟 |
| 小时 | 4 | 10小时 | 1小时 |
| 年/日 | 5 | 10天 | 1天 |
| 星期/月 | 6 | 10月 | 1月 |
| 定时器 | 7 | 10天 | 1天 |
| 闹钟控制 | 8 | 闹钟控制 | |
| 百分之一秒 | 9 | 1/10秒 | 1/100秒 |
| 闹钟秒 | 10 | 10秒 | 1秒 |
| 闹钟分钟 | 11 | 10分钟 | 1分钟 |
| 闹钟小时 | 12 | 10小时 | 1小时 |
| 闹钟日期 | 13 | 10天 | 1天 |
| 闹钟月 | 14 | 10月 | 1月 |
| 闹钟定时器 | 15 | RAM (240 字节) | |
| 空闲RAM | 16 | | |

图7.57: PCF8583寄存器。

![](img/1211a917271e756b4192a7e17be95088_424_0.png)

图7.58: 小时寄存器。

![](img/1211a917271e756b4192a7e17be95088_424_1.png)

图7.59: 年-日期寄存器。

![](img/1211a917271e756b4192a7e17be95088_424_2.png)

图7.60: 星期-月寄存器。

![](img/1211a917271e756b4192a7e17be95088_425_0.png)

## 项目硬件

图7.61显示了PCF8583芯片的引脚布局。引脚描述如下：

- OSC1: 振荡器或事件脉冲输入
- OSCO: 振荡器输入/输出
- A0: 地址输入
- Vss,Vdd: 电源线
- SDA: 数据引脚
- SCL: 时钟引脚
- INT: 中断输出引脚（低电平有效，开漏）

如果引脚A0连接低电平，则设备分别响应写入和读取地址0xA0和0xA1；否则，它分别响应写入和读取地址0xA2和0xA3。

项目的电路图如图7.62所示。PCF8583的SDA和SCL引脚分别连接到微控制器引脚SDA1 (RC4)和SCL1 (RC3)。引脚A0连接到地面以选择从设备地址0xA0和0xA1。一个LCD连接到PORTB以显示时钟。三个连接到PORTD引脚的按钮开关用于设置初始日期和时间：

- MODE (RD0): 此按钮用于选择要设置的日期或时间字段
- UP (RD1): 此按钮递增所选字段
- DOWN (RD2): 此按钮递减所选字段

使用32.768-kHz晶体向芯片提供定时脉冲。使用纽扣形3-V锂电池（CR2032）为RTC芯片供电，以便在微控制器电源关闭后它仍能保持时间。

如果您使用mikroElektronika RTC开发板与EasyPIC V7开发板，请在RTC开发板上设置以下跳线并将开发板插入PORTC：

- 将开关3设置为ON（连接SDA线）
- 将开关4设置为ON（连接SCL线）

![](img/1211a917271e756b4192a7e17be95088_426_0.png)

图7.62: 项目电路图。

此外，在EasyPIC V7开发板上设置以下跳线，以便在按下按钮时按钮状态从逻辑高电平变为逻辑低电平：

- 将J17设置为GND
- PORTD RD0开关设置为上拉
- PORTD RD1开关设置为上拉
- PORTD RD2开关设置为上拉

图7.63显示mikroElektronika RTC开发板。

![](img/1211a917271e756b4192a7e17be95088_426_1.png)

图7.63: mikroElektronika RTC开发板。

## 项目PDL

项目PDL如图7.64所示。

## 项目程序

mikroC Pro for PIC

mikroC Pro for PIC编译器的I²C库支持以下函数（“x”指的是具有多个模块的微控制器中使用的I²C模块）：

| 函数 | 描述 |
|---|---|
| I2Cx_Init | 初始化I²C库。I²C时钟速率必须作为参数输入 |
| I2Cx_Start | 在总线上发送START位 |
| I2Cx_Repeated_Start | 发送重复START位 |
| I2Cx_Is_Idle | 如果总线空闲则返回1，否则返回0 |
| I2Cx_Rd | 从从设备读取一个字节。如果参数为1则发送确认，否则不发送确认。 |
| I2Cx_Wr | 向从设备发送一个字节。如果没有错误则返回0 |
| I2Cx_Stop | 在总线上发送STOP位 |

mikroC Pro for PIC程序如图7.65（MIKROC-I2C.C）所示。在详细查看软件之前，让我们假设我们希望将日期和时间设置为10-09-2013 08:10:15。步骤如下：

- 按住MODE按钮的同时复位微控制器。
- LCD应显示：
  - 日期:
  - 31
- 继续按住UP按钮直到显示10。
- 按MODE按钮将字段更改为月：
  - 月份:
  - 12
- 继续按住DOWN按钮直到显示9。
- 按MODE按钮将字段更改为年：
  - 年份 (201x):
  - 6
- 继续按住UP按钮直到显示3（仅输入年份的最后一位数字）。
- 按MODE按钮将字段更改为小时：
  - 小时:
  - 23





### 主程序

```
Main Program:
BEGIN
Define LCD - microcontroller interface
Assign symbols MODE, UP, DOWN to port pins
Configure PORTB, PORTC, PORTD as digital
Configure RD0, RD1, RD2 as inputs
Initialize LCD
Initialize I²C bus
IF SETUP button
CALL Set_Date_Time to read new date and time values
CALL SET_RTC to load the new values into clock chip
ENDIF
DO FOREVER
CALL Read_Date_Time to read date and time from the clock chip
CALL Convert_Date_Time to convert into displayable format
CALL Display_Date_Time to display the date and time on the LCD
ENDDO
END
```

```
BEGIN/Set_Date_Time
Display maximum field value
WHILE MODE button not pressed
IF UP button pressed
Increment value
IF value > maximum
Set value = minimum
ENDIF
ENDIF
IF DOWN button pressed
Decrement value
IF value < minimum
Set value = maximum
ENDIF
ENDIF
WEND
Return new value to the calling program
END/Set_Date_Time
```

```
BEGIN/Set_RTC
Convert date and time into BCD
Load date and time to the clock chip
END/Set_RTC
```

```
BEGIN/Read_Date_Time
Get date and time from the clock chip
END/Read_Date_Time
```

```
BEGIN/Convert_Date_Time
```

### 图 7.64：项目 PDL.

```
Convert date and time into ASCII for display
END/Convert_Date_Time
BEGIN/Display_Date_Time
Display converted date on row 1
Display converted time on row 2
END/Display_Date_Time
```

### 图 7.64 续。

- 继续按住 UP 按钮，直到显示 8。
- 按 MODE 按钮将字段更改为分钟：
  - 分钟：
  - 59
- 继续按住 UP 按钮，直到显示 10。
- 按 MODE 按钮将字段更改为秒：
  - 秒：
  - 59
- 继续按住 UP 按钮，直到显示 15。
- 按 MODE 按钮终止设置。时钟应从设置的日期和时间开始工作。

在程序开始时，LCD 与微控制器之间的连接已定义。符号 MODE、UP、DOWN 和 SETUP 被分配到端口位，PORTB、PORTC、PORTD 配置为数字，RD0、RD1 和 RD2 引脚配置为输入。然后，初始化 LCD 和 I2C 模块。如果在复位期间按下 MODE 按钮（MODE = 0），程序进入 SETUP 阶段。在此阶段，如前所述，通过 UP/DOWN/MODE 按钮使用函数 Set_Date_Time 读取新的日期和时间值。此函数在 LCD 的第一行显示要修改的字段。用户通过按 UP 或 DOWN 按钮更改显示的值。当显示所需值时，按 MODE 按钮移动到下一个字段。此过程持续到选择最后一个字段值，然后程序调用函数 SET_RTC 将新的日期和时间值加载到 PCF8583 的寄存器中。

程序的其余部分在无限循环中执行。在此处，使用函数 Read_Date_Time 从 PCF8583 读取日期和时间。调用函数 Convert_Date_Time 将这些值转换为可在 LCD 上显示的形式。最后，调用函数 Display_Date_Time 显示日期和时间。

## 实时时钟

本项目关于使用 RTC 芯片 PCF8583 设计一个精确的实时时钟（RTC）。

PCF8583 芯片连接到 PIC18F45K22 微控制器的 I2C 引脚（模块 E1）。PCF8583 与微控制器之间的连接如下（SDA 和 SCL 线通过电阻上拉）：

| PCF8583 | 微控制器 |
|---------|----------|
| SDA     | SDA1 (RC4) |
| SCL     | SCL1 (RC3) |

PCF8583 的时钟定时由 32.768 kHz 晶体提供。使用 3 个按钮开关来初始设置时钟：

- MODE (RD0)：选择要设置的日期或时间字段
- UP (RD1)：递增值
- DOWN (RD2)：递减值

LCD 连接到微控制器的 PORTB，以帮助设置时钟并实时显示时钟数据。

微控制器使用 8 MHz 晶体运行，PLL 禁用（即实际运行时钟频率为 8 MHz）。

软件有 2 个阶段：SETUP 和 RUNNING。如果在启动期间按下 MODE 按钮，则进入 SETUP 阶段。在此阶段，时钟设置为当前日期和时间。如果在启动期间未按下 MODE 按钮，则进入 RUNNING 阶段，这是时钟的正常运行状态，日期和时间在 LCD 上以以下格式显示：

```
dd-mm-yyyy
hh:mm:ss
```

作者：Dogan Ibrahim  
日期：2013 年 10 月  
文件：MIKROC-12C.C

```
******************************************************************
```

```
// LCD module connections
sbit LCD_RS at LATB4_bit;
sbit LCD_EN at LATB5_bit;
sbit LCD_D4 at LATB0_bit;
sbit LCD_D5 at LATB1_bit;
sbit LCD_D6 at LATB2_bit;
sbit LCD_D7 at LATB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
```

### 图 7.65：mikroC Pro for PIC 程序。

```
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections
```

```
#define MODE PORTD.RD0        // MODE button
#define UP PORTD.RD1         // UP button
#define DOWN PORTD.RD2       // DOWN button
#define SETUP 0
```

```
unsigned char seconds, minutes, hours, day, month, year;
unsigned char newsecond, newmonth, newyear, newhour, newminutes, newseconds;
// This function reads the Date and Time from the RTC chip
void Read_Date_Time()
```

```
{
  I2C1_Start();              // Send START bit to RTC chip
  I2C1_Wr(0xD0);             // Address the RTC chip
  I2C1_Wr(0x02);             // Start from address 2 (seconds)
  I2C1_Repeated_Start();     // Start repeated START bit
  I2C1_Wr(0xD1);             // Address the RTC chip for reading
  seconds = I2C1_Rd(1);      // Read seconds, send ack
  minutes = I2C1_Rd(1);      // Read minutes, send ack
  hours = I2C1_Rd(1);        // Read hours, send ack
  day = I2C1_Rd(1);          // Read year/day, send ack
  month = I2C1_Rd(0);        // Read month, no ack (last byte)
  I2C1_Stop();               // Send STOP bit to RTC chip
}
```

```
//
// This function converts the date-time into correct format for displaying on the LCD. The
// numbers in RTC memory are in BCD form and are converted as follows:
//
// extract upper byte, shift right 4 bits, multiply by 10, add lower byte.
//
// For example, number 25 in RTC memory is stored as 31. I.e bit pattern: "0001 0101".
//
// After the conversion we obtain the required number 25.
//
// Convert_Date_Time()
```

```
{
  seconds = ((seconds & 0xF0) >> 4)*10 + (seconds & 0x0F);
  minutes = ((minutes & 0xF0) >> 4)*10 + (minutes & 0x0F);
  hours   = ((hours & 0xF0) >> 4)*10 + (hours & 0x0F);
  month   = ((month & 0x10) >> 4)*10 + (month & 0x0F);
  year    = (day & 0xC0) >> 6;
  day     = ((day & 0x30) >> 4)*10 + (day & 0x0F);
}
```

### 图 7.65 续

```
// Display the date and time on the LCD
//
void Display_Date_Time()
{
    //
    // Write day, month, year as: dd=mm=xxxx
    //
    Lcd_Chr(1, 1, (day / 10) + '0');
    Lcd_Chr(1, 2, (day % 10) + '0');
    Lcd_Chr(1, 4, (month / 10) + '0');
    Lcd_Chr(1, 5, (month % 10) + '0');
    Lcd_Chr(1, 10, year + '0');
    //
    // Write hour, minutes, seconds as: hh:mm:ss
    //
    Lcd_Chr(2, 1, (hours / 10) + '0');
    Lcd_Chr(2, 2, (hours % 10) + '0');
    Lcd_Chr(2, 4, (minutes / 10) + '0');
    Lcd_Chr(2, 5, (minutes % 10) + '0');
    Lcd_Chr(2, 7, (seconds / 10) + '0');
    Lcd_Chr(2, 8, (seconds % 10) + '0');
}
```

```
// This function gets the date and Time from the user via the 3 buttons. New values
// of Date and Time are returned to the calling program. Initially the maximum values
// are shown and these can be changed using the UP and DOWN buttons.
//
unsigned char Set_Date_Time(unsigned char *str, unsigned char min, unsigned char max)
{
    unsigned char c, Txt[4];
    ByteToStr(max, Txt);
    Lcd_Cmd(_LCD_CLEAR);
    Lcd_Out(1,1,str);
    Lcd_Out(1,4,Txt);
    c = max;
    Lcd_Out(2,1,Txt);
    while(MODE == 1)
    {
        if(UP == 0)
        {
            Delay_Ms(10);
            while(UP == 0);
            c++;
            if(c > max)c = min;
        }
        if(DOWN == 0)
        {
            Delay_Ms(10);
            while(DOWN == 0);
        }
    }
```





```c
c--;
if(c < min || c == 255)c = max;    // Decrement value
    // if less than min, rollover to max
ByteToStr(c, Txt);    // Convert selected value to string
Lcd_Out(2,1,Txt);    // Display selected value on LCD
}
Delay_Ms(10);
while(MODE == 0);    // Wait until MODE button is released
return c;    // return number to calling program
}
```

```c
// This function sets the RTC with the new Date and Time values. The number to be sent to
// the RTC chip is divided by 10, shifted left 4 digits, and the remainder is added to it. Thus,
// for example if the number is decimal 25, it is converted into bit pattern '0010 0101' and
// stored at the appropriate RTC memory location
//
void set_RTC()
{
//
```

```c
// Convert Date and Time into a format compatible with the RTC chip
//
seconds = ((newseconds / 10) << 4) + (newseconds % 10);
minutes = ((newminutes / 10) << 4) + (newminutes % 10);
hours   = ((newhour   / 10) << 4) + (newhour   % 10);
month   = ((newmonth  / 10) << 4) + (newmonth  % 10);
day     = (newyear < 6 ) + ((newday / 10) << 4) + (newday % 10);
```

```c
I2C1_Start();    // Send START bit to RTC chip
I2C1_Wr(0xA0);    // Address the RTC chip
I2C1_Wr(0x00);    // Start from address 0
I2C1_Wr(0x80);    // Pause RTC counter
I2C1_Wr(0x00);    // Write to hundredths memory location
I2C1_Wr(hundredths);    // Write to hundredths memory location
I2C1_Wr(seconds);    // Write to seconds memory location
I2C1_Wr(minutes);    // Write to minutes memory location
I2C1_Wr(hours);    // Write to hours memory location
I2C1_Wr(day);    // Write to year/day memory location
I2C1_Wr(month);    // Write to month memory location
I2C1_Stop();    // Send STOP bit
```

```c
I2C1_Start();    // Send START bit to RTC chip
I2C1_Wr(0xA0);    // Address the RTC chip
I2C1_Wr(0);    // Start from address 0 (Configuration reg.)
I2C1_Wr(0);    // Write 0 to Conf reg to start counter
I2C1_Stop();    // Send STOP bit
}
```

```c
void main()
{
    ANSELB = 0;        // Configure PORTB as digital
    ANSELC = 0;        // Configure PORTC as digital
    ANSELD = 0;        // Configure PORTD as digital
    TRISD.RD0 = 1;     // Configure RD0 (MODE)as input
    TRISD.RD1 = 1;     // Configure RD1 (UP) as input
    TRISD.RD2 = 1;     // Configure RD2 (DOWN) as input

    Lcd_Init();        // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF); // Disable cursor
    Lcd_Cmd(_LCD_CLEAR);      // Clear LCD

    I2C1_Init(100000);   // Initialize I2C module

    // If the MODE button is pressed on startup we must get into SETUP phase
    //
    if(MODE == SETUP)   // If SETUP mode
    {
      while(MODE == SETUP);   // Wait until MODE button is released
      newday = Set_Date_Time("DAY*", 1, 31);   // Get current day
      newmonth = Set_Date_Time("MONTH*", 1, 12); // Get current month
      newyear = Set_Date_Time("YEAR (201x)*", 3, 6); // Get current year (201x)
      newhour = Set_Date_Time("HOUR*", 0, 23);   // Get current hour
      newminutes = Set_Date_Time("MINUTES*", 0, 59); // Get current minutes
      newseconds = Set_Date_Time("SECONDS*", 0, 59); // Get current seconds
      //
      // We have got all the new Date and Time values. Now set the RTC with these values
      //
      Set_RTC();
    }

    //
    // Read the Date and Time from the RTC chip and display on the LCD in the following format:
    // Row 1: dd-mm-yyyy
    // Row 2: hh:mm:ss
    //
    Lcd_Out(1, 1, "dd-mm-2013*");
    Lcd_Out(2, 1, "hh:mm:ss*");
    while(1)
    {
      Read_Date_Time();      // Read Date and Time from RTC chip
      Convert_Date_Time();   // Convert into a form to display
      Display_Date_Time();   // Display Date and Time on the LCD
    }
}
```

## Figure 7.65 续

需要注意的是，PCF8583 RTC 芯片以 BCD 格式存储日期和时间值。例如，如果当前分钟数为 28，它在内部存储为“00101000”（即十进制 40）。函数 Convert_Date_Time 使用以下代码将 BCD 分钟转换为十进制：

```
minutes = ((minutes & 0xF0) >> 4)*10 + (minutes & 0x0F);
```

高半字节（“0010”）向右移动四位，变成十进制 2。然后乘以 10 得到 20。接着加上低半字节（8），得到所需的值 28。

函数 Display_Date_Time 将给定数字除以 10 以提取十位数字。然后，将字符 '0' 加到该数字上将其转换为 ASCII，并使用 LCD_Chr 函数显示。个位数字也通过求除以 10 的余数来确定。同样，该值转换为 ASCII 并在 LCD 上显示。使用以下代码：

```
Lcd_Chr(2, 4, (minutes/10) + '0');
Lcd_Chr(2, 5, (minutes % 10) + '0');
```

在加载时钟寄存器之前，进行相反的过程，即将数字转换为 BCD。例如，使用以下代码转换分钟数：

```
minutes = ((newminutes/10) << 4) + (newminutes % 10);
```

将数字除以 10 以找到十位数字。这个数字向左移动四位，使其占据高半字节位置。然后通过求余数确定个位数字，并将其作为第二个 BCD 数字添加到该数字中。

## MPLAB XC8

MPLAB XC8 编译器支持以下 I²C 函数（程序开头必须包含头文件 <plib/i2c.h>）：

| Function | Description |
| --- | --- |
| Ack2C | 生成确认信号 |
| CloseI2C | 禁用 MSSP 模块 |
| DataRdyI2C | 检查 I²C 缓冲区中是否有可用数据 |
| getcI2C | 从 I²C 总线读取一个字节 |
| IdleI2C | 从 I²C 总线读取字符串（主模式下） |
| IdleI2C | 循环直到 I²C 总线空闲 |
| NotAck2C | 生成非确认条件 |
| putcI2C | 向 I²C 总线写入一个字节 |
| putsI2C | 向 I²C 总线写入字符串 |
| RestartI2C | 生成重新启动条件 |
| StartI2C | 生成启动条件 |
| StopI2C | 生成停止条件 |

该程序基本上与 mikroC Pro for PIC 版本相似，但这里的初始化例程和 LCD 函数不同。此外，LCD 的 E、RS 和 RW 引脚分别连接到端口引脚 RB4、RB5 和 RB6。

MPLAB XC8 版本的程序留给读者作为练习。

## Project 7.7—实时闹钟

本项目是 Project 7.5 的扩展。在本项目中，我们使用 PCF8583 RTC 芯片设置每日闹钟。闹钟时间可以像上一个项目一样设置。使用 LED 指示闹钟状态（也可以使用蜂鸣器），当闹钟发生时 LED 亮起。闹钟状态持续到按下按钮停止闹钟。闹钟每天在同一时间发生。

Figure 7.66 显示了本项目的框图。按钮的功能如下：

- MODE：用于进入时钟设置模式。在重置微控制器时保持此按钮按下。在设置时钟或闹钟时间时，此按钮也用于在字段之间移动。
- UP：在时钟或闹钟设置期间使用。按下按钮会增加所选字段中的值。
- DOWN：在时钟或闹钟设置期间使用。按下按钮会减少所选字段中的值。
- ALARM SETUP：用于进入闹钟设置模式。在重置微控制器时保持此按钮按下。
- STOP ALARM：按下此按钮停止当前闹钟状态（关闭 LED）。闹钟将在每天相同的时间发生。

![](img/1211a917271e756b4192a7e17be95088_436_0.png)

Figure 7.66: 本项目框图。

必须将控制和状态寄存器（地址 0x00）的第 2 位置位，以启用闹钟功能。当闹钟发生时，PCF8583 的 INT 引脚从逻辑 1 变为逻辑 0 以指示闹钟状态。可以通过清除控制和状态寄存器的第 0 位来清除 INT 位。

闹钟功能通过寄存器 0x08 配置。Figure 7.67 显示了该寄存器的位定义。要设置每日闹钟，必须设置以下位：

- Bit 7：闹钟发生时降低 INT 引脚。
- Bit 4：设置每日闹钟。

设置每日闹钟时，忽略日期、月份和年份字段。当闹钟寄存器的内容与相关计数器寄存器匹配时，会生成闹钟。

使用 MODE、UP 和 DOWN 按钮将新日期和时间加载到芯片中，如上一个项目所述。使用 ALARM SETUP、MODE、UP 和 DOWN 按钮将新的每日闹钟时间加载到芯片中。以下步骤以将每日闹钟设置为每天 10:00:00 发生为例：

- 在按下 ALARM SETUP 按钮的同时重置微控制器。
- LCD 应该显示：
  ```
  ALRM HOUR:
  23
  ```
- 继续按下 UP 按钮，直到显示 10。
- 按下 MODE 按钮将字段更改为分钟：
  ```
  ALRM MINS:
  59
  ```
- 继续按下 UP 按钮，直到显示 0。
- 按下 MODE 按钮将字段更改为秒：
  ```
  ALRM SECS:
  59
  ```

![](img/1211a917271e756b4192a7e17be95088_437_0.png)





- 持续按下 UP 按钮，直到显示 0。
- 按下 MODE 按钮返回时钟模式。每日闹钟时间将设置为 10:00:00。

## 项目硬件

项目的电路图如图 7.68 所示。该电路与图 7.62 给出的电路类似，但此处使用了额外的按钮和一个 LED 用于项目的闹钟部分。此外，PCF8583 的闹钟输出引脚（INT）连接到微控制器的 RC2 引脚。请注意，该引脚为低电平有效，即通常为高电平，发生闹钟时变为低电平。

## 项目 PDL

项目 PDL 如图 7.68 所示。

![](img/1211a917271e756b4192a7e17be95088_438_0.png)

图 7.68：项目电路图。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.69 所示（MIKROC-12C2.C）。程序的主要部分与前一项目中给出的时钟设置和显示程序相同。在程序开始处，定义了 LCD 与微控制器之间的连接。符号 MODE、UP、DOWN、ALARM SETUP、STOP ALARM 和 SETUP 被分配到端口位，PORTB、PORTC、PORTD 被配置为数字，RD0:RD4 引脚配置为输入。然后，初始化 LCD 和 I²C 模块。如果在复位期间按下 MODE 按钮（MODE = 0），程序进入时钟设置阶段。

如果在复位期间按下 ALARM SETUP 按钮，程序进入闹钟设置阶段。此处，如前所述，通过 UP/DOWN/MODE 按钮读取闹钟小时、分钟和秒，使用 Set_Date_Time 函数。然后，调用 Set_RTC_Alarm 函数以加载 PCF8583 寄存器用于每日闹钟，使闹钟每天在选定时间精确发生。此处，闹钟寄存器加载为 0x90，这启用每日闹钟并选择 INT 引脚作为闹钟输出。在显示当前日期和时间时，程序持续检查 INT 引脚的状态（这也可以配置为外部中断，但外部中断引脚用于 LCD），如果该引脚变为 LOW，则认为发生闹钟条件。程序打开 ALARM LED 以指示闹钟条件。当前闹钟条件可以通过按下 STOP ALARM 按钮来清除。按下此按钮会调用 Reset_Alarm_Flag 函数，该函数清除定时器标志（位于控制和状态寄存器的第 0 位），将 INT 引脚设回 HIGH 以停止闹钟条件。

## 项目 7.8—SD 卡项目—将文本写入文件

在本项目和接下来的几个项目中，我们将使用 SD 卡作为存储设备。但在深入了解这些项目的细节之前，我们应该先了解 SD 卡存储设备的基本原理和操作。

SD 卡通常用于许多需要大量非易失性数据存储的电子设备中。一些应用领域如下：

- 数码相机，
- 摄像机，
- 打印机，
- 笔记本电脑，
- GPS 接收机，

## 实时闹钟

本项目关于使用 PCF8583 RTC 芯片设计一个精确的实时闹钟。

PCF8583 芯片连接到 PIC18F45K22 微控制器的 I2C 引脚（模块 1）。PCF8583 与微控制器之间的连接如下。SDA、SCL 和 INT 线通过电阻上拉：

| PCF8583 | 微控制器 |
|---------|----------|
| SDA | SDA1 (RC4) |
| SCL | SCL1 (RC3) |
| INT | RC2 |

PCF8583 的时钟时序由 32.768 kHz 晶体提供。在本项目中，时钟和每日闹钟均可设置。当发生闹钟时，连接到 RD7 引脚的 LED 将点亮。

- MODE (RD0): 进入时钟设置模式。设置期间也可更改字段
- UP (RD1): 增加值
- DOWN (RD2): 减小值
- ALARM SETUP (RD3): 进入闹钟设置模式
- STOP ALARM (RD4): 停止当前闹钟条件

LCD 连接到微控制器的 PORTB，以帮助设置时钟和闹钟时间，并实时显示时钟数据。

微控制器使用 8 MHz 晶体运行，PLL 禁用（即实际运行时钟频率为 8 MHz）。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC-12C22.C

```
// LCD module connections
sbit LCD_RS at LATB4_bit;
sbit LCD_EN at LATB5_bit;
sbit LCD_D4 at LATB0_bit;
sbit LCD_D5 at LATB1_bit;
sbit LCD_D6 at LATB2_bit;
sbit LCD_D7 at LATB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections
```

图 7.69：mikroC Pro for PIC 程序。

```
#define MODE PORTD.RD0 // MODE button
#define UP PORTD.RD1 // UP button
#define DOWN PORTD.RD2 // DOWN button
#define ALARM_SETUP PORTD.RD3 // ALARM SETUP button
#define STOP_ALARM PORTD.RD4 // Alarm stop button
#define ALARM_INT PORTC.RC2 // RTC clock alarm INT pin
#define ALARM_LED PORTD.RD7 // LED connected to RD7
#define SETUP 0
```

```
unsigned char seconds, minutes, hours, day, month, year;
unsigned char newday, newmonth, newyear, newhour, newminutes, newseconds;
//
//
```

```
// This function reads the Date and Time from the RTC chip
//
void Read_Date_Time()
{
 I2C1_Start(); // Send START bit to RTC chip
 I2C1_Wr(0xA0); // Address the RTC chip
 I2C1_Wr(0x02); // Start from address 2 (seconds)
 I2C1_Repeated_Start(); // Issue repeated START bit
 I2C1_Wr(0xA1); // Read from RTC after address
 seconds = I2C1_Rd(1); // Read seconds, send ack
 minutes = I2C1_Rd(1); // Read minutes, send ack
 hours = I2C1_Rd(1); // Read hours, send ack
 day = I2C1_Rd(1); // Read year/day, send ack
 month = I2C1_Rd(0); // Read month, no ack (last byte to read)
 I2C1_Stop(); // Send STOP bit to RTC chip
}
```

```
//
// This function convert the date-time into correct format for displaying on the LCD. The numbers
// in RTC memory are in BCD form and are converted as follows:
// "extract upper byte, shift right 4 bits, multiply by 10, add lower byte".
// For example, number 25 in RTC memory is stored as 37. i.e. bit pattern: "0010 0101". After the
// conversion we obtain the required number 25.
//
```

```
Convert_Date_Time()
{
 seconds = ((seconds & 0xF0) >> 4)*10 + (seconds & 0x0F);
 minutes = ((minutes & 0xF0) >> 4)*10 + (minutes & 0x0F);
 hours = ((hours & 0xF0) >> 4)*10 + (hours & 0x0F);
 month = ((month & 0x10) >> 4)*10 + (month & 0x0F);
 year = (day & 0xC0) >> 6;
 day = ((day & 0x30) >> 4)*10 + (day & 0x0F);
}
```

```
// Display the date and time on the LCD
//
void Display_Date_Time()
{
    //
    // Write day, month, year as: dd=mm=xxxy
    //
    Lcd_Chr(1, 1, (day / 10) + '0');
    Lcd_Chr(1, 2, (day % 10) + '0');
    Lcd_Chr(1, 4, (month / 10) + '0');
    Lcd_Chr(1, 5, (month % 10) + '0');
    Lcd_Chr(1, 10, year + '0');
    //
    // Write hour, minutes, seconds as: hh:mm:ss
    //
    Lcd_Chr(2, 1, (hours / 10) + '0');
    Lcd_Chr(2, 2, (hours % 10) + '0');
    Lcd_Chr(2, 4, (minutes / 10) + '0');
    Lcd_Chr(2, 5, (minutes % 10) + '0');
    Lcd_Chr(2, 7, (seconds / 10) + '0');
    Lcd_Chr(2, 8, (seconds % 10) + '0');
}
```

```
// This function gets the date and Time from the user via the 3 buttons. New values of Date
// and Time are returned to the calling program. Initially the maximum values are shown
// and these can be changed using the UP and DOWN buttons.
//
unsigned char Set_Date_Time(unsigned char *str, unsigned char min, unsigned char max)
{
    unsigned char c, Txt[4];

    ByteToStr(max, Txt);            // Convert maximum value to string in Txt
    Lcd_Cmd(_LCD_CLEAR);            //
    Lcd_Out(1,1,str);               // Display field name (e.g. "DAY-")
    Lcd_Out(2,1,Txt);               // Display maximum value to start with
    c = max;
    while(MODE == 1)                // While MODE button is not pressed
    {
        if(UP == 0)                 // If UP button is pressed (increment)
        {
            Delay_Ms(10);
            while(UP == 0);         // Wait until UP button is released
            c++;                    // Increment value
            if(c > max) c = min;    // If greater than max, rollover to min
        }
        if(DOWN == 0)               // If DOWN button is pressed
        {
            Delay_Ms(10);
            while(DOWN == 0);       // Wait until DOWN button is released
```

图 7.69（续）





```c
c--;
if(c < min || c == 255)c = max;    // Decrement value
// If less than min, rollover to max
}
ByteToStr(c, Txt);                 // Convert selected value to string
Lcd_Out(2,1,Txt);                  // Display selected value on LCD
Delay_Ms(10);
while(MODE == 0);                  // Wait until MODE button is released
return c;                          // Return selected number to calling program
}
```

```c
//
// This function sets the RTC with the new Date and Time values. The number to be sent to
// the RTC chip is divided by 10, shifted left 4 digits, and the remainder is added to it. Thus
// for example if the number is decimal 25, it is converted into bit pattern '0010 0101' and
// stored at the appropriate RTC memory location
//
void set_RTC()
{

// Convert Date and Time into a format compatible with the RTC chip
//
seconds = ((newseconds / 10) << 4) + (newseconds % 10);
minutes = ((newminutes / 10) << 4) + (newminutes % 10);
hours   = ((newhour   / 10) << 4) + (newhour   % 10);
month   = ((newmonth  / 10) << 4) + (newmonth  % 10);
day     = ((newday / 10) << 4) + (newday % 10);

I2C1_Start();                    // Send START bit to RTC chip
I2C1_Wr(0xA0);                   // Address the RTC chip
I2C1_Wr(0x00);                   // Start from address 0
I2C1_Wr(0x80);                   // Pause RTC counter
I2C1_Wr(0x00);                   // Write to hundredths memory location
I2C1_Wr(hundredths);             // Write to hundredths memory location
I2C1_Wr(seconds);                // Write to seconds memory location
I2C1_Wr(minutes);                // Write to hours memory location
I2C1_Wr(hours);                  // Write to year memory location
I2C1_Wr(day);                    // Write to day/day memory location
I2C1_Wr(month);                  // Write to month memory location
I2C1_Stop();                     // Send STOP bit

I2C1_Start();                    // Send START bit to RTC chip
I2C1_Wr(0xA0);                   // Address the RTC chip
I2C1_Wr(0);                      // Start from address 0 (Configuration reg.)
I2C1_Wr(0);                      // Write 0 to Configuration reg to start counter
I2C1_Stop();                     // Send STOP bit
}
```

```c
//
// This function sets the RTC alarm. The alarm is configured to occur every day
// at the set time. The BUZZER sounds when the alarm occurs
//
// void Set_RTC_Alarm()
// {
// // Convert Alarm Time into a format compatible with the RTC chip. For daily Alarm
// // setup the Date fields (day, month, year) are ignored
//
seconds = ((newseconds / 10) << 4) + (newseconds % 10);
minutes = ((newminutes / 10) << 4) + (newminutes % 10);
hours = ((newhour / 10) << 4) + (newhour % 10);
```

```c
I2C1_Start(); // Send START bit to RTC chip
I2C1_Wr(0xD0); // Address the RTC chip
I2C1_Wr(0x00); // Start from address 0
I2C1_Wr(0x00); // Enable Alarm Control register
I2C1_Stop();
```

```c
I2C1_Start(); // Address the RTC chip
I2C1_Wr(0xD0); // Start from address 8
I2C1_Wr(0x08); // Enable Daily alarms, enable INT output
I2C1_Wr(0x00); // Write to hundredths memory location
I2C1_Wr(0x00); // Write to seconds memory location
I2C1_Wr(minutes); // Write to minutes memory location
I2C1_Wr(hours); // Write to hours memory location;
I2C1_Stop(); // Send STOP bit
```

```c
// This function stops the alarm by clearing the timer register of the
// control and status register
//
// void Reset_Alarm_Flag()
// {
I2C1_Start(); // Send START bit to RTC chip
I2C1_Wr(0xD0); // Address the RTC chip
I2C1_Wr(0x00); // Start from address 0
I2C1_Wr(0x00); // Reset Alarm flag
I2C1_Stop(); // Send STOP bit
}
```

```c
void main()
{
ANSELB = 0; // Configure PORTB as digital
ANSELD = 0; // Configure PORTD as digital
TRISC.RC2 = 1; // Alarm INT input
TRISD.RD0 = 1; // Configure RD0 (MODE) as input
TRISD.RD1 = 1; // Configure RD1 (UP) as input
TRISD.RD2 = 1; // Configure RD2 [DOWN] as input
TRISD.RD3 = 1; // Configure RD3 [ALARM setup]
TRISD.RD4 = 1; // Configure RD4 as input [Alarm STOP]
TRISD.RD7 = 0; // Alarm LED is output
ALARM_LED = 0; // Alarm LED off to start with
Lcd_Init(); // Initialize LCD
Lcd_Cmd(_LCD_CURSOR_OFF); // Disable cursor
Lcd_Cmd(_LCD_CLEAR); // Clear LCD

I2C1_Init(100000); // Initialize I2C module
//
// If the MODE button is pressed on startup we must get into SETUP phase
//
if(MODE == SETUP) // If CLOCK SETUP mode
{
    while(MODE == SETUP); // Wait until MODE button is released
    // Get current day
    newday = Set_Date_Time("DAY*", 1, 31);
    // Get current month
    newmonth = Set_Date_Time("MONTH*", 1, 12);
    // Get current year (2013's): 3, 126;
    newyear = Set_Date_Time("YEAR (2013's):", 3, 126);
    // Get current year (201x)
    newyear = Set_Date_Time("YEAR", 0, 23);
    // Get current minutes
    newminutes = Set_Date_Time("MINUTES", 0, 59);
    // Get current seconds
    newseconds = Set_Date_Time("SECONDS", 0, 59);
    //
    // We have got all the new Date and Time values. Now set the RTC with these values
    //
    Set_RTC();
}
if(ALARM_SETUP == 0) // If ALARM SETUP mode
{
    while(ALARM_SETUP == 0); // Wait until ALARM button is released
    // Get current ALARM HOUR's: 0, 23;
    newhour = Set_Date_Time("ALARM HOUR's:", 0, 23);
    // Get current ALARM MIN's: 0, 59;
    newminutes = Set_Date_Time("ALARM MIN's:", 0, 59);
    // Get current ALARM SECS: 0, 59;
    newseconds = Set_Date_Time("ALARM SECS:", 0, 59);
    //
    // We have got the Day Time alarm. Now set the RTC clock to generate alarm
    // at this time every day. Sound the BUZZER when alarm is generated.
    //
    Set_RTC_Alarm();
}

//
// Read the Date and Time from the RTC chip and display on the LCD in the following format:
// Row 1: dd-mm-yyyy
// Row 2: hh:mm:ss
//
Lcd_Out(1, 1, "dd-mm-2013");
Lcd_Out(2, 1, "hh:mm:ss");
while(1)
{
  Read_Date_Time();            // Read Date and Time from RTC chip
  Convert_Date_Time();         // Convert into a form to display
  Display_Date_Time();         // Display Date and Time on the LCD

  if(ALARM_INT == 0)           // If alarm occurred (active LOW)
  {
    ALARM_LED = 1;             // Turn ON ALARM LED
    if(STOP_ALARM == 0)        // If STOP ALARM button pressed
    {
      ALARM_LED = 0;           // Turn OFF ALARM LED
      Reset_Alarm_Flag();      // Reset alarm flag back to 1
    }
  }
}
```

- 电子游戏，
- 个人数字助理 (PDA)，
- 移动电话，
- 嵌入式电子系统。

图 7.70 显示了典型 SD 卡的图片。

![](img/1211a917271e756b4192a7e17be95088_446_0.png)

## 图 7.70：典型 SD 卡。

## 表 7.5：不同尺寸 SD 卡规格。

| | 标准 SD | miniSD | microSD |
|---|---|---|---|
| 尺寸 | 32 × 24 × 2.1 mm | 21.5 × 20 × 1.4 mm | 15 × 11 × 1 mm |
| 卡重量 | 2.0 g | 0.8 g | 0.25 g |
| 工作电压 | 2.7–3.6 V | 2.7–3.6 V | 2.7–3.6 V |
| 写保护 | 是 | 否 | 否 |
| 引脚 | 9 | 11 | 8 |
| 接口 | SD 或 SPI | SD 或 SPI | SD 或 SPI |
| 电流消耗 | 100 mA (写入) | 100 mA (写入) | 100 mA (写入) |

SD 卡是一种闪存存储设备，旨在以小尺寸提供高容量、非易失性和可重写存储。SD 卡的存储容量在不断增加。目前，它们的容量从几千兆字节到 >128 GB 不等。SD 卡有三种尺寸：标准 SD 卡、miniSD 卡和 microSD 卡。表 7.5 列出了不同尺寸卡的主要规格。

SD 卡规格由 SD 卡协会维护，该协会拥有 >600 名成员。miniSD 和 microSD 卡在电气上与标准 SD 卡兼容，可以插入特殊适配器，并在标准卡插槽中用作标准 SD 卡。

SD 卡速度有三种不同的测量方式：千字节每秒 (kB/s)、兆字节每秒 (MB/s)，或类似于 CD-ROM 的“x”倍率，其中“x”对应 150 kB/s 的速度。因此，各种基于“x”的速度如下：

- 4x: 600 kB/s，
- 16x: 2.4 MB/s，
- 40x: 6.0 MB/s，
- 66x: 10 MB/s。

就存储容量而言，我们可以将 SD 卡分为三个系列：标准容量 (SDSC)、高容量 (SDHC) 和扩展容量 (SDXC)。SDSC 是较旧的卡，容量为 1–2 GB。SDHC 容量为 4–32 GB，SDXC 卡容量为 >32–128 GB。SD 和 SDHC 系列均有三种尺寸，但 SDXC 系列没有 mini 尺寸。

在本书的项目中，我们将仅使用标准 SD 卡。较小尺寸 SD 卡的用法几乎相同，此处不再赘述。

SD 卡可以通过两种不同的协议与微控制器接口：SD 卡协议和 SPI 协议。SPI 协议是最常用的协议，并且


这是本书中项目所使用的总线。SPI总线目前被微控制器接口电路用于与各种设备通信，例如

- 存储器件（SD卡），
- 传感器，
- 实时时钟（RTCs），
- 通信设备，
- 显示设备。

SPI总线的优点如下：

- 简单的通信协议，
- 全双工通信，
- 非常简单的硬件接口。

此外，SPI总线的缺点是

- 需要四个引脚，
- 无硬件流控制，
- 无从设备确认。

重要的是要意识到，没有任何国际委员会管辖SPI标准。因此，存在多种SPI总线实现版本。在某些应用中，MOSI和MISO线被合并为一条数据线，从而将线路要求减少到三条。某些实现有两个时钟，一个用于捕获（或显示）数据，另一个用于将数据时钟到设备中。另外，在某些实现中，片选线可能是高电平有效而非低电平有效。

标准SD卡有九个引脚，引脚布局如图7.71所示。根据所使用的接口协议，引脚具有不同的功能。表7.6给出了SD模式和SPI模式下每个引脚的功能。

![](img/1211a917271e756b4192a7e17be95088_448_0.png)

图7.71：标准SD卡引脚布局。

表7.6：标准SD卡引脚定义。

| 引脚 | 名称 | SD描述 | SPI描述 |
|---|---|---|---|
| 1 | CD/DAT3/CS | 数据线3 | 片选 |
| 2 | CMD/Datain | 命令/响应 | 主机到卡的命令和数据 |
| 3 | Vss1 | 电源地 | 电源地 |
| 4 | Vdd | 电源电压 | 电源电压 |
| 5 | CLK | 时钟 | 时钟 |
| 6 | Vss2 | 电源电压地 | 电源电压地 |
| 7 | DAT0 | 数据线0 | 卡到主机的数据和状态 |
| 8 | DAT1 | 数据线1 | 保留 |
| 9 | DAT2 | 数据线2 | 保留 |

## SPI模式下的SD卡操作

当SD卡以SPI模式运行时，仅使用七个引脚：

- 两个电源地，（引脚3和6），
- 电源（引脚4），
- 片选（引脚1），
- 数据输出（引脚7），
- 数据输入（引脚2），
- CLK（引脚5）。

三个引脚用于电源，剩下四个引脚用于SPI模式操作：

- 片选（引脚1），
- 数据输出（引脚7），
- 数据输入（引脚2），
- CLK（引脚5）。

上电时，SD卡默认使用SD总线协议。如果在接收复位命令期间CS信号被置有效，则卡切换到SPI模式。当卡处于SPI模式时，它只响应SPI命令。主机可以通过关闭电源再打开来复位卡。

大多数高级语言编译器通常提供一组用于初始化、读取和写入SD卡的命令库。一般来说，在使用SD卡之前不必了解其内部结构，因为可用的库函数可以轻松使用。然而，了解SD卡的某些内部结构很重要，以便能高效地使用它。在本节中，我们将简要介绍SD卡的内部架构和操作。

SD卡有一组寄存器，用于提供卡状态信息。当卡以SPI模式运行时，这些寄存器如下：

- 卡识别寄存器（CID），
- 卡特定数据寄存器（CSD），
- SD配置寄存器（SCR），
- 操作控制寄存器（OCR）。

CID由16字节组成，包含制造商ID、产品名称、产品修订版、卡序列号、制造商日期代码和一个校验字节。

CSD由16字节组成，包含卡特定数据，如卡数据传输速率、读/写块长度、读/写电流、擦除扇区大小、文件格式、写保护标志和校验和。

SCR长度为8字节，包含关于SD卡特殊功能能力的信息，例如安全支持和支持的数据总线宽度。

OCR仅4字节长，存储卡的VDD电压特性。OCR显示可以访问卡数据的电压范围。

所有SD卡SPI命令均为6字节长，最高位先行传输。第一个字节称为“命令”字节，其余5个字节为“命令参数”。命令字节的第6位设置为“1”，MSB位始终为“0”。利用剩余的6位，共有64个可能的命令，命名为CMD0到CMD63。一些重要的命令如下：

- CMD0 GO_IDLE_STATE（重置SD卡），
- CMD1 SEND_OP_COND（初始化卡），
- CMD9 SEND_CSD（获取CSD数据），
- CMD10 SEND_CID（获取CID数据），
- CMD16 SET_BLOCKLEN（选择以字节为单位的块长度），
- CMD17 READ_SINGLE_BLOCK（读取一个数据块），
- CMD24 WRITE_BLOCK（写入一个数据块），
- CMD32 ERASE_WR_BLK_START_ADDR（设置要擦除的第一个写块地址），
- CMD33 ERASE_WR_BLK_END_ADDR（设置要擦除的最后一个写块地址），
- CMD38 ERASE（擦除先前选定的所有块）。

响应命令时，卡发送一个称为R1的状态字节。该字节的MSB位始终为“0”，其他位指示各种错误条件。

## 读取数据

SPI模式下的SD卡支持单块和多块读取操作。主机应设置块长度，在有效读取命令后，卡响应一个响应标记，后跟一个数据块和一个CRC校验。块长度可以在1到512字节之间。起始地址可以是卡的任何有效地址范围。

在多块读取操作中，卡发送数据块，每个块末尾都附带其自身的CRC校验。

## 写入数据

SPI模式下的SD卡支持单块或多块写入操作。在接收到来自主机的有效写入命令后，卡将响应一个响应标记，并等待接收一个数据块。一个1字节的“起始块”标记被添加到每个数据块的开头。接收到数据块后，卡将响应一个“数据响应”标记，只要数据块无错误接收，卡将被编程。

在多块写入操作中，主机一个接一个地发送数据块，每个块前都带有一个“起始块”标记。卡在接收到每个数据块后发送一个响应字节。

卡可以从总线上插入和移除而不会造成任何损坏。这是因为所有数据传输操作都受CRC码保护，插入或移除卡导致的任何位变化都可以轻松检测。SD卡的典型供电电压为2.7 V。最大允许供电电压为3.6 V。如果要从标准5.0 V电源供电，应使用稳压器将电压降至2.7 V。

使用SD卡需要将卡插入带有外部触点的特殊卡座中（图7.72）。然后可以轻松连接到所需的卡引脚。

![](img/1211a917271e756b4192a7e17be95088_451_0.png)

图7.72：SD卡卡座。

## 项目描述

本项目关于使用卡文件系统。在本项目中，在SD卡上创建一个名为“MYFILE55.TXT”的文件。文本“This is MYFILE.TXT”最初被写入文件。文本“This is the added data...”被追加到文件中。该文件可以在PC上打开并验证其内容。

## 项目硬件

图7.73显示了本项目的电路图。SD卡插入卡座，卡座连接到微控制器的PORTC。SD卡与微控制器端口之间的接口如下：

| SD卡引脚 | 微控制器引脚 |
| :--- | :--- |
| CS | RC2 |
| CLK | RC3 |
| DO | RC3 |
| DI | RC5 |

![](img/1211a917271e756b4192a7e17be95088_452_0.png)

图7.73：本项目电路图。




```
BEGIN
Define CS port pin and direction
Define file open argument definitions
Configure PORTC as digital
Initialize SPI bus
Initialize Mmc_FAT library
Create new file (if it does not exist)
Position the cursor at the beginning for writing
Write text "This is a MMCFILE.TXT" to the file
Write "This is the added data..." to the file
Close the file
END
```

图 7.74：项目 PDL。

根据 SD 卡规格，当卡以 VDD = 3.3 V 的供电电压运行时，输入–输出引脚电压电平如下：

- 最小输出高电平电压，VOH = 2.475 V，
- 最大输出低电平电压，VOL = 0.4125 V，
- 最小要求输入高电平电压，VIH = 2.0625，
- 最大输入高电平电压，VIH = 3.6 V，
- 最大要求输入低电平电压，VIL = 0.825 V。

虽然卡片输出的电压（2.475 V）足以驱动 PIC 微控制器的输入端口，但微控制器的逻辑高电平输出（约 4.3 V）对于 SD 卡输入（最大 3.6 V）来说过高。因此，在 SD 卡的三个输入端使用 2.2 kΩ 和 3.3 kΩ 电阻搭建了分压器。因此，SD 卡输入端的最大电压限制在约 2.5 V：

SD card input voltage = 4.3 V × 3.3 K/(2.2 K + 3.3 K) = 2.48 V

微控制器由 5 V 电源供电，该电源使用带有 9 V 输入的 7805 型 5 V 稳压器获得。SD 卡所需的 2.7 V 至 3.6 V 电源使用带有 3.3 V 输出的 MC33269DT-3.3 型稳压器获得，并由 5 V 输入电压驱动。

## 项目 PDL

项目 PDL 如图 7.74 所示。

## 项目程序

### mikroC Pro for PIC

项目的程序清单如图 7.75 所示（MIKROC-SD1.C）。mikroC Pro for PIC 语言提供了一组广泛的库函数，用于读取和写入数据到

## SD 卡项目 - 向文件写入文本

在本项目中，SD 卡按以下方式连接到 PORTC：

- CS（片选） - RC2
- CLK（时钟） RC3
- DO（数据输出） RC4
- DI（数据输入） RC5

该程序在 SD 卡上创建一个名为 MYFILE5.TXT 的新文件，并将文本 "This is MYFILE.TXT." 写入文件。然后将字符串 "This is the added data..." 追加到文件中。

```
Author: Dogan Ibrahim
Date: October 2013
File: MIKROC-SD1.C
/* *******************************************************************
// MMC module connections
sbit Mmc_Chip_Select at LATC2_bit;
sbit Mmc_Chip_Select_Direction at TRISC2_bit;
// MMC module connections

#define FILE_READ 0x01        // read only
#define FILE_WRITE 0x02       // write only
#define FILE_APPEND 0x04      // append to file

char filename[] = "MYFILE5.TXT";
unsigned short cnt[] = "This is the added data...";
unsigned short character;
unsigned long file_size;

void main()
{
    unsigned char fhandle;

    ANSELC = 0;        // Configure PORTC as digital

    //
    // Initialise the SPI bus
    //
    SPI1_Init_Advanced(_SPI_MASTER_OSC_DIV4, _SPI_DATA_SAMPLE_MIDDLE,
                       _SPI_CLK_IDLE_LOW, _SPI_LOW_2_HIGH);

    //
    // Initialize the Mmc library. Wait until card detected
    //
    while(Mmc_Fat_Init());

    //
    // Create new file (if it does not exist)
    //
    fhandle = Mmc_Fat_Open(&filename, FILE_WRITE|0x80);

    //
    // Clear the file, start at the beginning for writing
    //
    Mmc_Fat_Rewrite();

    //
    // Write to the file, specifying the length of the text
```

## 图 7.75：mikroC Pro for PIC 程序。

```
// Mmc_Fat_Write("This is MYFILE.TXT", 19);
//
//
// Add more data to the end...
//
// Mmc_Fat_Append();
// Mmc_Fat_Write(txt,sizeof(txt));
// // Now close the file (releases the handle)
// //
// Mmc_Fat_Close();
// Wait here forever
while(1);
}
```

## 图 7.75 续

SD 卡（以及多媒体卡，MMC）。可以从卡的给定扇区写入或读取数据，也可以使用卡上的文件系统进行更复杂的应用。

mikroC Pro for PIC 编译器支持一个 SD 卡库（称为 Mmc 库），包含许多功能。下面列出了一些常用的文件处理函数：

- Mmc_Fat_Init（初始化卡）
- Mmc_Fat_QuickFormat（格式化卡）
- Mmc_Fat_Assign（分配将要使用的文件）
- Mmc_Fat_Reset（重置文件指针。打开当前分配的文件以供读取）
- Mmc_Fat_Rewrite（重置文件指针并清除分配的文件。打开分配的文件以供写入）
- Mmc_Fat_Append（将文件指针移动到分配文件的末尾，以便可以将新数据追加到文件中）
- Mmc_Fat_Read（读取文件指针指向的字节）
- Mmc_Fat_Write（将一块数据写入分配的文件）
- Mmc_Fat_Delete（删除文件）
- Mmc_Set_File_Date（将系统时间戳写入文件）
- Mmc_Fat_Get_File_Date（读取文件时间戳）
- Mmc_Fat_Get_File_Size（获取文件大小，以字节为单位）
- Mmc_Fat_Tell（获取文件中的光标位置）
- Mmc_Fat_Seek（设置文件中的光标位置）
- Mmc_Fat_Rename（重命名文件）
- Mmc_Fat_MakeDir（创建新目录）
- Mmc_Fat_Exists（返回有关文件是否存在的信息）
- Mmc_Fat_Activate（在使用多个文件时选择文件）
- Mmc_Fat_ReadN（读取多个字节）
- Mmc_Fat_Open（打开/创建文件）
- Mmc_Fat_Close（关闭当前打开的文件）
- Mmc_Fat_EOF（检查是否到达文件末尾）

必须通过 `SPIx_Init_Advanced` 例程使用以下参数初始化 SPI 模块。一旦 MMC/SD 卡初始化完成，SPI 模块即可以更高速度运行：

- SPI 主机，
- 主预分频器 64，
- 数据在数据输出时间的中间采样，
- 时钟空闲低，
- 串行输出数据在从低到高边沿变化时改变。

在本项目中，创建一个新文件，在文件中写入文本，然后关闭文件。在程序开始时，程序通过调用库函数 Mmc_Fat_Open 创建文件 MYFILE5.TXT，参数为 `filename` 和创建标志 0x80，这告诉函数如果文件不存在则创建新文件。文件名应采用 "filename.extension" 格式，尽管也可以指定八位文件名和三位扩展名，中间没有 "."，因为函数会插入 "."。创建标志的其他允许值见表 7.7。

| 标志 | 描述 |
| :--- | :--- |
| 0x01 | 只读 |
| 0x02 | 隐藏 |
| 0x04 | 系统 |
| 0x08 | 卷标 |
| 0x10 | 子目录 |
| 0x20 | 存档 |
| 0x40 | 设备（仅内部使用，磁盘上从不出现） |
| 0x80 | 文件创建标志。如果文件不存在且设置了该标志，将创建指定名称的新文件。 |

Mmc_Fat_Open 函数返回一个文件句柄。在多文件操作中，我们可以通过在 Mmc_Fat_Activate 函数调用中指定此句柄来选择要操作的文件。请注意，在读取或写入卡之前，SD 卡必须已格式化为 FAT16。大多数新卡已经格式化，但我们也可以使用 Mmc_Fat_QuickFormat 函数格式化卡。

调用函数 Mmc_Fat_Rewrite 以清除文件并将光标定位到开头，准备写入。使用函数 Mmc_Fat_Write 将初始文本写入文件。然后，调用函数 Mmc_Fat_Append 将第二个文本追加到文件中。最后，调用函数 Mmc_Fat_Close 关闭文件并释放句柄。

请注意，Mmc_Fat_Open 函数的参数之一是文件模式（FILE_READ、FILE_WRITE 或 FILE_APPEND）。在使用这些参数之前，必须在程序开始时做出以下定义：

```
#define FILE_READ 0x01 // read only
#define FILE_WRITE 0x02 // write only
#define FILE_APPEND 0x04 // append to file
```

## MPLAB XC8

对于程序的 MPLAB XC8 版本，我们将使用 PICDEM PIC18 Explorer 开发板（第 5 章）。Microchip 的子板 SD 卡板（称为 SD & MMC 卡用 PICtail 扩展板，见图 7.76）用作 SD 卡接口。该板直接插入 PICDEM PIC18 Explorer 开发板（图 7.77），并为演示板提供 SD 卡接口（注意，某些 SD & MMC 卡用 PICtail 扩展板的电平转换电路存在轻微设计缺陷。可以通过直接从 PICDEM Explorer 开发板为子板提供 3.3 V 电源来绕过这些问题。将

![](img/1211a917271e756b4192a7e17be95088_457_0.png)

图 7.76：SD & MMC 卡用 PICtail 扩展板。





![](img/1211a917271e756b4192a7e17be95088_458_0.png)

图 7.77: 子板插入 PICDEM 板。

子板连接器的电源引脚；并将此引脚连接到 PICDEM Explorer 板上的 +3.3-V 测试点)。

SD 卡子板上带有板载正稳压电荷泵直流/直流（DC/DC）转换器芯片（MCP1253），用于将 +5-V 电源转换为 SD 卡所需的 +3.3 V。此外，该板上还有缓冲器，为 SD 卡输入提供正确电压。板上提供了七个跳线帽，用于选择 SD 卡信号接口。应选择以下跳线帽：

| Jumper | 引脚 | 描述 |
| :--- | :--- | :--- |
| JP1 | 引脚 1-2 | SCK 连接到 RC3 |
| JP2 | 引脚 1-2 | SDI 连接到 RC4 |
| JP3 | 引脚 1-2 | SDO 连接到 RC5 |
| JP4 | 引脚 2-3 (默认) | 卡检测到 RB4 (未使用) |
| JP5 | 引脚 2-3 (默认) | 写保护到 RA4 (未使用) |
| JP6 | 引脚 2-3 (默认) | CS 连接到 RB3 |
| JP7 | 引脚 2-3 (默认) | 关机 (未使用) |

板上的默认跳线帽位置通过电路走线连接，如果需要不同的连接，应切断这些走线以更改跳线帽位置。本书中不使用“卡检测”、“写保护”和“关机”信号，跳线帽设置可保持原样。我们将使用前几章中描述的 ICD 3 编程器/调试器对 PIC18 Explorer 板进行编程。

SD 卡程序的 MPLAB XC8 版本稍微复杂一些。这是因为需要提取并加载若干包含文件到正确位置。加载所需文件的步骤如下（有关更多信息，请参见 Microchip Inc“应用笔记 1045 使用 Microchip 存储器磁盘驱动器文件系统库实现 I/O 功能”，位于文件夹“microchip_solutions_v2013-06-15\Microchip\MDD File System\Documentation”中）。

- 从 Microchip Inc 网站下载并安装“microchip solutions”库。撰写本书时，该库名为“microchip_solutions_v2013-06-15”。安装过程应在主 C:\ 文件夹下创建名为“microchip_solutions_v2013-06-15”的文件夹。
- 如前所述创建新的 MPLAB XC8 项目。选择处理器类型为 PIC18F8722，因为 PICDEM PIC18 Explorer 板随附该微控制器。创建新的主 C 源文件。
- 右键单击 MPLAB X IDE 左上角窗口中的“头文件”，选择“添加现有项”（图 7.78）。找到文件夹“microchip_solutions_v2013-06-15”，并从子文件夹中逐个选择以下文件：C:\Microchip Solutions\Microchip\MDD File System\FSIO.c C:\Microchip Solutions\Microchip\MDD File System\SD-SPI.c C:\Microchip Solutions\Microchip\PIC18 salloc\salloc.c C:\Microchip Solutions\Microchip\Include\Compiler.h C:\Microchip Solutions\Microchip\Include\GenericTypeDefs.h

![](img/1211a917271e756b4192a7e17be95088_459_0.png)

图 7.78: 添加所需头文件。

![](img/1211a917271e756b4192a7e17be95088_460_0.png)

```
C:\Microchip Solutions\MDD File System-SD Card\pic18\FSconfig.h
C:\Microchip Solutions\MDD File System-SD Card\pic18\HardwareProfile.h
C:\Microchip Solutions\Microchip\Include\MDD File System\FSdefs.h
C:\Microchip Solutions\Microchip\Include\MDD File System\SD-SPI.h
C:\Microchip Solutions\Microchip\Include\MDD File System\FSIO.h
C:\Microchip Solutions\Microchip\Include\PIC18 salloc\salloc.h
```

- 在编译器中设置文件路径：在 MPLAB X IDE 中选择 File -> Project Properties，然后如图 7.79 所示选择 XC8 编译器。
- 单击 Include Directories，浏览并包含以下文件夹（图 7.80）：microchip_solutions_v2013-06-15\Microchip\MDD File System microchip_solutions_v2013-06-15\Microchip\PIC18 salloc

![](img/1211a917271e756b4192a7e17be95088_460_1.png)

```
// File: 188722.lkr
//
// Sample linker script for the PIC18F8722 processor

LIBPATH .

FILES c018i.o
FILES clib.lib
FILES p18f8722.lib

CODEPAGE NAME=page START=0x0 END=0x1FFFF
CODEPAGE NAME=idlocS START=0x200000 END=0x200007 PROTECTED
CODEPAGE NAME=config START=0x300000 END=0x30000D PROTECTED
CODEPAGE NAME=devid START=0x3FFFFE END=0x3FFFFF PROTECTED
CODEPAGE NAME=ecdata START=0xF00000 END=0xF003FF PROTECTED
```

```
ACCESSBANK NAME=accessram START=0x0 END=0x5F
DATABANK NAME=gpr0 START=0x60 END=0xFF
DATABANK NAME=gpr1 START=0x100 END=0x1FF
DATABANK NAME=gpr2 START=0x200 END=0x2FF
DATABANK NAME=gpr3 START=0x300 END=0x3FF
DATABANK NAME=gpr4 START=0x400 END=0x4FF
DATABANK NAME=gpr5 START=0x500 END=0x5FF
DATABANK NAME=gpr6 START=0x600 END=0x6FF
DATABANK NAME=gpr7 START=0x700 END=0x7FF
DATABANK NAME=buffer1 START=0x700 END=0x8FF PROTECTED
DATABANK NAME=buffer2 START=0x900 END=0xAFF PROTECTED
DATABANK NAME=buffer3 START=0xB00 END=0xCFF PROTECTED
DATABANK NAME=gpr8 START=0xC00 END=0xCFF
DATABANK NAME=gpr9 START=0xD00 END=0xEFF
//DATABANK NAME=grr9 START=0xE00 END=0xEFF
//DATABANK NAME=gpr10 START=0xF00 END=0xFFF
DATABANK NAME=gpr11 START=0xF00 END=0xF5F
ACCESSBANK NAME=accesssfr START=0xF60 END=0xFFF PROTECTED

SECTION NAME=CONFIG ROM=config
SECTION NAME=_SRAM_ALLOC_HEAP RAM=gpr7
SECTION NAME=dataBuffer RAM=buffer1
SECTION NAME=FATBuffer RAM=buffer2

STACK SIZE=0x200 RAM=gpr9
```

图 7.81: 修改后的链接器文件。

- microchip_solutions_v2013-06-15\Microchip\Include
- microchip_solutions_v2013-06-15\MDD File System\Include\SD Card
- microchip_solutions_v2013-06-15\Microchip\Include\MDD File System
- microchip_solutions_v2013-06-15\Microchip\Include\PIC18 salloc

最后，在编写程序之前，我们必须修改编译器链接器文件，以包含用于数据读写的 512 字节扇区以及用于 FAT 分配的 512 字节扇区。这是通过编辑文件夹中的链接器文件 188722.lkr 并为 dataBuffer 和 FATBuffer 添加行来完成的。此外，还需要向链接器文件添加名为 _SRAM_ALLOC_HEAP 的节。修改后的链接器文件如图 7.81 所示（检查文件末尾的修改部分）。

## 设置配置文件

现在有必要根据我们的要求自定义一些头文件。使用 PICDEM PIC18 Explorer 演示板配合 PICtail SD 卡子板时，应进行以下修改（建议在修改前备份原始文件，以防需要恢复）：

- 修改文件 C:\Microchip Solutions\MDD File System-SD Card\Pic18\FSconfig.h 并启用以下定义：
  1. #define FS_MAX_FILES_OPEN 2
  2. #define MEDIA_SECTOR_SIZE 512
  3. #define ALLOW_FILESEARCH
  4. #define ALLOW_WRITES
     #define ALLOW_DIRS
     #define ALLOW_FORMATS
     #define USER_DEFINED_CLOCK
  5. #define USER_DEFINED_CLOCK
  确保文件对象分配是动态的。即：
  #if 1

- 修改文件 C:\Microchip Solutions\MDD File System-SD Card\Pic18\HardwareProfile.h 并设置以下选项（注意系统时钟为 10 MHz，但我们的项目将使用配置选项 OSC = HSPLL 将时钟乘以四倍，并应将其设置为 40 MHz）：
  1. 将时钟速率设置为 10 MHz：#define GetSystemClock() 40000000
  2. 启用 SD-SPI 接口。#define USE_SD_SPI_INTERFACE_WITH_SPI
  3. 定义要使用的 SD 卡接口引脚和 SPI 总线引脚：
     #define SD_CS_TRIS TRISBbits.RB3
     #define SD_CS LATBbits.LATB3
     #define SPI_CS_TRIS TRISDbits.TRISB3
     #define SD_CD PORTAbits.RA4
     #define SD_WE TRISAbits.TRISA4
     #define SD_WE_TRIS TRISAbits.TRISA4
     #define SPICON1 SSP1CON1
     #define SPISTAT SSP1STAT
     #define SPIBUF SSP1BUF
     #define SPISTAT_RBF SSP1STATbits.BF
     #define SPICON1bits SSP1CON1bits
     #define SPISTATbits SSP1STATbits
     #define SPICLOCK TRISCbits.TRISC3
     #define SPIIN TRISCbits.TRISC4
     #define SPIOUT TRISCbits.TRISC5
     #define SPICLOCKLAT LATCbits.LATC3
     #define SPIINLAT LATCbits.LATC4
     #define SPIOUTLAT LATCbits.LATC5
     #define SPICLOCKPORT PORTCbits.RC3
     #define SPIINPORT PORTCbits.RC4
     #define SPIOUTPORT PORTCbits.RC5





## MPLAB XC8 MDD 库函数

在编写程序之前，让我们先了解 MPLAB XC8 MDD 库函数。

MDD 库提供了大量“文件和磁盘操作”函数，可从我们的程序中调用和使用。这些函数可分为以下几组：

- 初始化卡片。
- 在卡片上打开/创建/关闭/删除/定位/重命名文件。
- 读取/写入已打开的文件。
- 在卡片上创建/删除/更改/重命名目录。
- 格式化卡片。
- 设置文件创建和修改日期和时间。

表 7.8–表 7.13 简要概述了每个函数。

### 表 7.8: 初始化卡片函数。

| 函数 | 描述 |
|---|---|
| FSInit | 初始化卡片 |

### 表 7.9: 打开/创建/关闭/删除/定位/重命名函数。

| 函数 | 描述 |
|---|---|
| FSfopen/FSfopenpgm | 此函数打开现有文件以供读取，或在文件末尾追加，或创建新文件以供写入。 |
| FSfclose | 更新并关闭文件。文件时间戳信息也会更新 |
| FSRemove/FSremovepgm | 删除文件 |
| FSrename | 更改文件名 |
| FindFirst/FindFirstpgm | 在当前目录中定位与指定名称和属性匹配的文件 |
| FindNext | 在当前目录中定位与先前指定的名称和属性匹配的下一个文件 |

pgm 版本用于 PIC18 微控制器，其中参数在 ROM 中指定。

### 表 7.10: 读取/写入函数。

| 函数 | 描述 |
|---|---|
| FSfread | 从打开的文件读取数据到缓冲区 |
| FSfwrite | 将数据从缓冲区写入打开的文件 |
| FSftell | 返回文件中的当前位置 |
| FSfprintf | 将格式化字符串写入文件 |

### 表 7.11: 创建/删除/更改/重命名目录。

| 函数 | 描述 |
| :--- | :--- |
| FSmkdir | 在当前工作目录中创建新子目录 |
| FSrmdir | 删除指定目录 |
| FSchdir | 更改当前工作目录 |
| FSrename | 更改目录名 |
| FSgetcwd | 返回当前工作目录的名称 |

### 表 7.12: 格式化卡片。

| 函数 | 描述 |
| :--- | :--- |
| FSformat | 格式化卡片 |

### 表 7.13: 文件时间戳函数。

| 函数 | 描述 |
| :--- | :--- |
| SetClockVars | 设置文件创建或修改时应用的日期和时间 |

### 表 7.14: MDD 库选项（在 FSconfig.h 中）。

| 库选项 | 描述 |
| :--- | :--- |
| ALLOW_WRITES | 启用写入函数以写入卡片 |
| ALLOWS_DIRS | 启用目录函数（必须启用写入） |
| ALLOW_FORMATS | 启用卡片格式化函数（必须启用写入） |
| ALLOW_FILESEARCH | 启用文件和目录搜索 |
| ALLOW_PGMFUNCTIONS | 启用 pgm 函数以从 ROM 获取参数 |
| ALLOW_FSPRINTF | 启用 Fsprintf 函数（必须启用写入） |
| SUPPORT_FAT32 | 启用 FAT32 功能 |

## 库选项

MDD 库中提供了若干选项。这些选项通过在包含文件 FSconfig.h 中取消注释或注释来分别启用或禁用。可用选项在表 7.14 中给出。

## 微控制器内存使用

MPLAB XC8 程序内存和数据内存与 MDD 库函数的使用情况如表 7.15 所示。请注意，512 字节的数据用于数据缓冲区

### 表 7.15: 使用 MDD 库的 MPLAB C18 内存使用情况。

| 包含的函数 | 程序内存（字节） | 数据内存（字节） |
|---|---|---|
| 只读模式（基本） | 11099 | 2121 |
| 启用文件搜索 | +2098 | +0 |
| 启用写入 | +7488 | +0 |
| 启用格式化 | +2314 | +0 |
| 启用目录 | +8380 | +90 |
| 启用 pgm 函数 | +288 | +0 |
| 启用 FSfprintf | +2758 | +0 |
| 启用 FAT32 支持 | +407 | +4 |

此外，还使用 512 字节用于文件分配表缓冲区。所需内存量还取决于同时打开的文件数量。在表 7.15 中，假设打开了两个文件。第一行显示最小内存要求，启用后续行中的任何功能时，将需要额外内存。

## 函数调用顺序

本节介绍读取或写入文件数据，或删除现有文件的函数调用顺序。

## 从现有文件读取

打开现有文件并从中读取的步骤如下：

- 调用 FSInit 以初始化卡片和 SPI 总线
- 调用 FSfopen 或 FSfopenpgm 以读取模式打开现有文件
- 调用 FSfread 从文件读取数据
- 调用 FSfclose 关闭文件

FSread 函数可以根据需要调用多次。

## 写入现有文件

打开现有文件并向其中追加数据的步骤如下：

- 调用 FSInit 以初始化卡片和 SPI 总线
- 调用 FSfopen 或 FSfopenpgm 以追加模式打开现有文件
- 调用 FSfwrite 将数据写入文件
- 调用 FSfclose 关闭文件

FSwrite 函数可以根据需要调用多次。

## 删除现有文件

删除现有文件的步骤如下：

- 调用 FSInit 以初始化卡片和 SPI 总线
- 调用 FSfopen 或 FSfopenpgm 以写入模式打开现有文件
- 调用 FSremove 或 FSremovepgm 删除文件
- 调用 FSfclose 关闭文件

XC8 版本项目的电路图如图 7.82 所示。

MPLAB XC8 版本项目的程序清单如图 7.83 所示（XC8-SD.C）。

## 项目 7.9—基于 SD 卡的温度数据记录仪

本项目介绍了温度数据记录仪系统的设计。环境温度每 10 秒读取一次，100 条记录存储在 SD 卡上，或者已保存文件的内容

![](img/1211a917271e756b4192a7e17be95088_466_0.png)

图 7.82: XC8 版本项目的电路图。

### /* **************************** 将短文本写入 SD 卡的项目 **************************** */

在这些项目中，使用 PIC18F8722 类型微控制器。微控制器使用 10 MHz 晶体振荡器运行。

SD 卡按以下方式连接到微控制器：

| SD 卡 | 微控制器 |
| :--- | :--- |
| CS | RB3 |
| CLK | RC3 |
| DI | RC4 |
| DO | RC5 |

该程序使用 Microchip MDD 库函数读取和写入 SD 卡。

在此版本的程序中，LED 连接到端口 RD0，当程序成功终止时 LED 将点亮。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：XC8-SD.C

```
/* **************************** */
#include <p18f8722.h>
#include <FSIO.h>

#pragma config WDT = OFF, OSC = HSPLL, LVP = OFF
#pragma config MCLRE = ON, FCMEN=2MX = PORTB, MODE = MC

#define LED PORTDbits.RD0
#define ON 1
#define OFF 0

/* **************************** START OF MAIN PROGRAM **************************** */
//
// Start of MAIN Program
//
void main(void)
{
FSFILE *MyFile;
unsigned char txt[]="This is a TEXT message";
TRISD = 0;
PORTD = 0;
// Initialize the SD card routines
//
while(FSInit());
// Create a new file called MESSAGE.TXT
//
MyFile = FSfopen("MESSAGE.TXT", "w+");
if(MyFile == NULL)while(1);
// Write message to the file
//
if(FSfwrite(txt, 1, 22, MyFile) == 22)while(1);
// Close the file
//
if(FSfclose(MyFile) == 0)while(1);
// Success. Turn On the LED
//
LED = ON;
while(1);
}
```

图 7.83: MPLAB XC8 程序。

![](img/1211a917271e756b4192a7e17be95088_468_0.png)

图 7.84: 项目框图。

已保存文件的内容将发送到 PC。该程序基于菜单，用户有以下选项（图 7.84）

- 将 SD 卡上的保存温度读数发送到 PC。
- 将温度读数保存到 SD 卡上的新文件。
- 将温度读数追加到 SD 卡上的现有文件。

项目框图如图 7.84 所示。

## 硬件描述

项目电路图如图 7.85 所示。SD 卡连接到微控制器。此外，UART 引脚（RX6 和 RX7）连接到 RS232

![](img/1211a917271e756b4192a7e17be95088_468_1.png)

图 7.85: 项目电路图。




通过 MAX232 电平转换芯片连接。温度通过 LM35DZ 类型模拟温度传感器感应，连接到 AN0 引脚。

LM35DZ 是一种三引脚模拟温度传感器，可在 0 到 +100 °C 的范围内以 1 °C 的精度测量温度。器件的一个引脚连接到电源（+5 V），另一个引脚连接到地，第三个引脚为模拟输出。传感器的输出电压与温度成正比，即 Vo = 10 mV/°C。例如，如果温度为 10 °C，则输出电压将为 100 mV。同样，如果温度为 35 °C，则传感器的输出电压将为 350 mV。

## 项目程序

### mikroC Pro for PIC

启动程序后，PC 屏幕上将显示以下菜单：

```
TEMPERATURE DATA LOGGER
1. Send temperature data to the PC
2. Save temperature data in a new file
3. Append temperature data to an existing file
Choice ?
```

然后用户需要选择所需选项。在选项结束时，程序不会返回菜单，系统应重新启动以再次显示菜单。

该项目的 mikroC Pro for PIC 程序清单如图 7.86（MIKROC-SD2.C）所示。在本项目中，SD 卡上创建了一个名为“TEMPERT.TXT”的文件来存储温度读数。

在主程序之前，程序开头创建了以下函数：

- Newline：此函数向 UART 发送回车和换行，使光标移动到下一行。
- Get_Temperature：此函数启动 A/D 转换，并将转换后的数据接收到名为 Vin 的变量中。然后计算该值对应的毫伏电压，并除以 10 以求得摄氏度的实际测量温度。找到的温度的小数部分随后使用函数 LongToStr 转换为字符串。从此字符串中删除前导空格，并将生成的字符串存储在字符数组 temperature 中。然后将测量温度的小数部分、回车和换行添加到该字符数组中，随后将其写入 SD 卡。

## 温度数据记录器项目

在本项目中，SD 卡按以下方式连接到 PORTC：

- CS RC2
- CLK RC3
- DO RC4
- DI RC5

此外，MAX232 类型 RS232 电平转换芯片连接到串行端口 RC6 和 RC7。另外，LM35DZ 类型模拟温度传感器连接到微控制器的模拟输入 AN0。

该程序基于菜单。用户可以选择将保存的温度数据发送到 PC，或在 SD 卡上读取并保存新数据，或读取温度数据并追加到现有文件。温度每 10 s 读取一次。

温度存储在名为“TEMPERT.TXT”的文件中。

作者：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-SD2.C

```
// MMC module connections
sbit Mmc_Chip_Select at LATC2_bit;
sbit Mmc_Chip_Select_Direction at TRISC2_bit;
// End of Mmc module connections

char filename[] = "TEMPERT.TXT";
unsigned short char temperature;
unsigned long file_size, rec_size;
unsigned char ch1,ch2,flag,flag_rec_status,choice;
unsigned char temperature[10],tx[12];

//
// This function sends carriage-return and line-feed to UART
//
void Newline()
{
  Uart1_Write(0x0D);    // Send carriage-return
  Uart1_Write(0x0A);    // Send line-feed
}

//
// This function sends a space character to UART
//
void Space()
{
  Uart1_Write(0x20);
}

//
// This function reads the temperature from analog input AN0
// void Get_Temperature()
void Get_Temperature()
{
    unsigned long Vin, Vdec,Vfrac;
    unsigned char op[12];
    unsigned char i,j;

    Vin = Adc_Read(0);        // Read from channel 0 (AN0)
    Vin = 488*Vin;            // Scale up the result
    Vin = Vin / 10;           // Convert to temperature in C
    Vdec = Vin / 100;         // Decimal part
    Vfrac = Vin % 100;        // Fractional part
    LongToStr(Vdec,op);       // Convert Vdec to string in "op"

    // Remove leading blanks
    j=0;
    for(i=0;i<=11;i++)
    {
        if(op[i] != ' ')
        {
            temperature[j]=op[i];
            j++;
        }
    }

    temperature[j] = ' ';     // Add " "
    ch1 = Vfrac / 10;         // fractional part
    ch2 = Vfrac % 10;
    j++;
    temperature[j] = 48+ch1;  // Add fractional part
    j++;
    temperature[j] = 48+ch2;
    j++;
    temperature[j] = 0x0D;    // Add carriage-return
    j++;
    temperature[j] = 0x0A;    // Add line-feed
    j++;
    temperature[j]='\0';
}
```

图 7.86：mikroC Pro for PIC 程序。

```
// Start of MAIN program
//
void main()
{
    unsigned char i;

    ANSELC = 0;        // Configure PORTC as digital
    ANSELA = 1;        // Configure RA0 as analog
    TRISA = 0x1;       // RA0 (AN0) is input

    // Configure the serial port
    //
    Uart1_Init(2400);

    // Initialise the SPI bus
    //
    SPI1_Init_Advanced(_SPI_MASTER_OSC_DIV64, _SPI_DATA_SAMPLE_MIDDLE,
                      _SPI_CLK_IDLE_LOW_, _SPI_LOW_2_HIGH);

    // Initialise the SD card FAT file system
    //
    while(Mmc_Fat_Init());

    // Display the MENU and get user choice
    //
    while(1)
    {
        Newline();
        Uart1_Write_Text("TEMPERATURE DATA LOGGER");   // Display heading on the PC
        Newline();
        Newline();
        Uart1_Write_Text("1. Send temperature data to the PC");   // Display opt 1 on the PC
        Newline();
        Uart1_Write_Text("2. Save temperature data in a new file");   // Display opt 2 on the PC
        Newline();
        Uart1_Write_Text("3. Append temperature data to an existing file");   // Display opt 3 on the PC
        Newline();
        Uart1_Write_Text("Choice ?");   // Get choice

        // Read a character from the PC keyboard
        //
        flag = 0;
        do
        {
            if (Uart1_Data_Ready() == 1)   // If data received
            {
                choice = Uart1_Read();   // Read the received data
                Uart1_Write(choice);   // Echo received data
                flag = 1;
            }
        } while (flag);
        Newline();
        Newline();
        rec_size = 0;

        // Now process user choice
        switch(choice)
        {
            case '1': status = Mmc_Fat_Assign(&filename,1);
            if(ret_status)
            {
            Uart1_Write_Text("File does not exist...");
            Newline();
            Uart1_Write_Text("Try again...");
            }
            else
            {
            // Read the data and send to UART
            Uart1_Write_Text("Sending saved data to the PC...");
            Newline();
            Mmc_Fat_Reset(&file_size);
            for(i=0; i<file_size; i++)
            {
            Mmc_Fat_Read(&character);
            Uart1_Write(character);
            }
            Newline();
            Uart1_Write_Text("End of data...");
            break;
            case '2':
            // Start the A/D converter, get temperature readings every
            // 10 s, and then save in a NEW file
            Uart1_Write_Text("Saving data in a NEW file...");
            Newline();
            Mmc_Fat_Assign(&filename,0x80); // Assign the file
            Mmc_Fat_Rewrite();
            Mmc_Fat_Write("TEMPERATURE DATA - SAVED EVERY 10 SECONDS\r\n",43);
            // Read the temperature from A/D converter, format and save
            // for(i = 0; i < 100; i++)
            {
```

图 7.86（续）

```
Mmc_Fat_Append();
Get_Temperature();
Mmc_Fat_Write(temperature,9);
rec_size++;
LongToStr(rec_size,tx);
Newline();
Uart1_Write_Text("Saving record.");
Uart1_Write_Text(tx);
delay_ms(10000);
break;
case '3':
// Start the A/D converter, get temperature readings every
// 10 s, and then APPEND to the existing file
//
Uart1_Write_Text("Appending data to the existing file...");
Newline();
ret_status = Mmc_Fat_Assign(&filename,1); // Assign the file
if(ret_status)
{
Uart1_Write_Text("File does not exist - can not append...");
Newline();
Uart1_Write_Text("Try again...");
Newline();
}
else
{
//
// Read the temperature from A/D converter, format and save
//
for(i = 0; i < 100; i++)
{
Mmc_Fat_Append();
Get_Temperature();
Mmc_Fat_Write(temperature,9);
rec_size++;
LongToStr(rec_size,tx);
Newline();
Uart1_Write_Text("Appending new record.");
Uart1_Write_Text(tx);
delay_ms(10000);
}
break;
default:
Uart1_Write_Text("Wrong choice.Try again...");
}
}
```





以下操作在主程序中执行：

- 将 UART 初始化为 2400 波特。
- 初始化 SPI 总线。
- 初始化 FAT 文件系统。
- 在 PC 屏幕上显示菜单。
- 从用户处获取一个选择（1 到 3 之间）。
- 如果选择 = 1，则打开保存的温度文件，读取温度记录，并将其发送到 PC。
- 如果选择 = 2，则创建一个新的温度文件，每 10 秒获取一次新的温度读数，并将 100 条记录存储在文件中。
- 如果选择 = 3，则指定温度文件，每 10 秒获取一次新的温度读数，并将其追加到现有的温度文件。一百条记录被追加到文件中。
- 如果选择不是 1–3，则在屏幕上显示错误消息。

菜单选项的详细说明如下：

选项 1：程序尝试打开名为 TEMPERT.TXT 的现有温度文件（此处请注意，使用了 Mmc_Fat_Assign 函数。我们也可以改用 Mmc_Fat_Open 函数）。如果文件不存在，则在屏幕上显示错误消息：“File does not exist...” 和 “Try again...”。另一方面，如果温度文件已存在，则在 PC 屏幕上显示消息：“Sending saved data to the PC...”。将调用 Mmc_Fat_Reset 函数，将文件指针设置到文件开头，并返回文件的字节大小。然后形成一个循环，使用函数 Mmc_Fat_Read 从卡片一次读取 1 个字节的温度记录，并将这些记录发送到 PC 屏幕。在数据结束时，将消息 “End of data...” 发送到 PC 屏幕。

选项 2：在此选项中，将消息 “Saving data in a NEW file...” 发送到 PC 屏幕，创建一个新文件，创建标志设置为 0x80。使用函数 Mmc_Fat_Write 将消息 “TEMPERATURE DATA – SAVED EVERY 10 SECONDS” 写入文件的第一行。然后，形成一个 for 循环，通过调用函数 Mmc_Fat_Append 将 SD 卡设置为文件追加模式，并通过调用函数 Get_Temperature 获取新的温度读数。然后将温度写入 SD 卡。此外，当前记录号会显示在 PC 屏幕上，以指示程序实际在运行。经过 10 秒延迟后重复此过程，直到向文件写入 100 条记录。此后，将再次显示主菜单。

![](img/1211a917271e756b4192a7e17be95088_476_0.png)

图 7.87：使用选项 2 在 SD 卡上保存温度记录。

选项 3：此选项与选项 2 非常相似。唯一的区别是，这里不创建新文件，而是以追加模式打开现有的温度文件，并向文件写入 100 条记录。如果文件不存在，则在 PC 屏幕上显示错误消息。

默认：如果用户输入的数字不在 1–3 范围内，则运行此选项，并在 PC 屏幕上显示错误消息 “Wrong choice...Try again...”。

可通过将微控制器的输出连接到 PC 的串行端口（例如 COM1），然后运行终端仿真软件（例如 Hyperterm 或 mikroC Pro for PIC 内置终端仿真器—USART Terminal）来测试该项目。将通信参数设置为 2400 波特、8 位数据位、1 位停止位、无奇偶校验位和无流控。

图 7.87 显示了在选择选项 2 以在新文件中保存温度记录时的 PC 屏幕快照。请注意，当温度记录写入 SD 卡时，当前记录号会显示在屏幕上。

图 7.88 显示了一个屏幕快照，其中选择了选项 1 以从 SD 卡读取温度记录并在 PC 屏幕上显示它们。

最后，图 7.89 显示了在选择选项 3 以将温度读数追加到现有文件时的屏幕快照。

### MPLAB XC8

该程序的 MPLAB XC8 版本留给读者作为练习。

![](img/1211a917271e756b4192a7e17be95088_477_0.png)

图 7.88：使用选项 1 在 PC 屏幕上显示记录。

## 项目 7.10—使用图形 LCD—显示各种图形

图形 LCD（GLCD）用于许多消费类应用，例如手机、MP3 播放器、GPS 系统、游戏和教育玩具。GLCD 的另一个重要应用领域是工业自动化和控制，其中各种工厂特性可以轻松监控或更改。

目前使用了多种 GLCD 屏幕和 GLCD 控制器。对于小型应用，带有 KS0107/8 控制器的 128 × 64 像素单色 GLCD 是最常用的显示器之一。对于更大的显示需求和更复杂的项目，可以选择带有 T6963（或 RA6963）控制器的 240 × 128 像素单色 GLCD 屏幕。对于基于彩色 GLCD 的应用，薄膜晶体管（TFT）类型显示器目前似乎是最佳选择。

![](img/1211a917271e756b4192a7e17be95088_477_1.png)

图 7.89：使用选项 3 在 SD 卡上保存温度记录。

在本项目中，我们将探讨如何将标准 128 × 64 GLCD 与基于微控制器的项目进行接口和使用。在这个简单的项目中，我们将看到如何在 GLCD 上显示各种图形。

### 128 × 64 像素 GLCD

这些 GLCD 的尺寸为 7.8 × 7.0 厘米，厚度为 1.0 厘米。可视区域为 6.2 × 4.4 厘米。显示器由 128 × 64 个像素组成，水平方向为 128 个像素，垂直方向为 64 个像素。显示器使用 +5 V 电源供电，典型电流消耗为 8 mA，并内置 KS0108 类型显示控制器。为在低环境光条件下提供可见性，提供了背光 LED。该 LED 在工作时消耗约 360 mA。基本上内部使用两个控制器：一个用于段 1–64，另一个用于段 65–128。

显示器通过一个 20 针 SIL（单列直插）类型连接器连接到外部世界。表 7.16 给出了引脚编号和相应的引脚名称。

各引脚的说明如下：

/CSA、/CSB：两个控制器的片选引脚。显示器在逻辑上分为两个部分，这些信号控制在任何时候应启用哪一半。

| 引脚号 | 引脚名称 | 功能 |
|--------|----------|------|
| 1 | /CSA 或 CS1 | 控制器 1 的片选 |
| 2 | /CSB 或 CS2 | 控制器 2 的片选 |
| 3 | Vss | 地 |
| 4 | Vdd | +5 V |
| 5 | V0 | 对比度调节 |
| 6 | D/I | 寄存器选择 |
| 7 | R/W | 读-写 |
| 8 | E | 使能 |
| 9 | DB0 | 数据总线位 0 |
| 10 | DB1 | 数据总线位 1 |
| 11 | DB2 | 数据总线位 2 |
| 12 | DB3 | 数据总线位 3 |
| 13 | DB4 | 数据总线位 4 |
| 14 | DB5 | 数据总线位 5 |
| 15 | DB6 | 数据总线位 6 |
| 16 | DB7 | 数据总线位 7 |
| 17 | RST | 复位 |
| 18 | VEE | 负电压 |
| 19 | A | LED +4.2 V |
| 20 | K | LED 地 |

VCC、GND：电源和地引脚。

V0：对比度调节。应使用 10 K 电位器来调节对比度。电位器的动触点应连接到此引脚，另外两个端子应连接到 VEE 和地。

D/I：寄存器选择引脚。逻辑高电平为数据模式，逻辑低电平为指令模式。

R/W：读-写引脚。逻辑高电平为读，逻辑低电平为写。

E：使能引脚。逻辑高电平到低电平以使能。

DB0–DB7：数据总线引脚。

RST：复位引脚。如果此引脚保持低电平至少 100 ns，则显示器将复位。在复位期间，显示器关闭，显示控制器无法执行任何命令。

VEE：用于对比度调节的负电压输出引脚。

A、K：背光的电源和地引脚。引脚 K 应连接到地，引脚 A 应通过 10-Ω 电阻连接到 +5 V 电源。

图 7.90 显示了 GLCD 与微控制器的连接，同时也显示了对比度调节电位器和背光 LED 的连接。

![](img/1211a917271e756b4192a7e17be95088_479_0.png)

图 7.90：将 128 x 64 GLCD 连接到微控制器。





## GLCD的操作

GLCD和KS0108控制器的内部操作非常复杂，超出了本书的范围。大多数高级微控制器编译器开发者为在其编程语言中使用这些显示器提供库。在本项目中，仅给出了使用GLCD库之前所需的基本信息。

图7.91显示了从编程显示器的角度来看GLCD的结构。128 x 64像素的显示器在逻辑上分为两半。有两个控制器：控制器A控制显示器的左半部分，控制器B控制显示器的右半部分，两个控制器独立寻址。显示器的每一半包含8页，每页高8位，宽8字节（64位）。因此，每一半包含64 x 64位。文本写入显示器的页中。因此，在显示器的两半部分中，对于给定的页，总共可以写入16个字符。考虑到有8页，显示器上总共可以写入128个字符。

显示器的原点位于左上角（图7.92）。X方向向右延伸，Y方向向下延伸至显示器底部。在X方向中，像素范围从0到127，而在Y方向中，像素范围从0到63。坐标(127, 63)位于显示器的右下角。

![](img/1211a917271e756b4192a7e17be95088_480_0.png)

![](img/1211a917271e756b4192a7e17be95088_481_0.png)

## mikroC Pro for PIC GLCD库函数

mikroC Pro for PIC语言支持128 x 64像素的GLCD，并为开发基于GLCD的项目提供大量函数库。实际上，有针对多种不同类型GLCD的库。在本节中，我们将介绍针对128 x 64 GLCD（使用KS0108控制器）提供的常用库函数。

### Glcd_Init

此函数初始化GLCD模块。GLCD控制线和数据线可由用户配置，但八条数据线必须位于同一端口。在调用此函数之前，必须使用以下格式的`sbit`类型语句定义GLCD与微控制器之间的接口。在以下示例中，假设GLCD数据线连接到PORTD，此外，CS1、CS2、RS、RW、EN和RST线连接到PORTB：

```
// GLCD pinout settings
char GLCD_DataPort at PORTD;

sbit GLCD_CS1 at RB0_bit;
sbit GLCD_CS2 at RB1_bit;
sbit GLCD_RS at RB2_bit;
sbit GLCD_RW at RB3_bit;
sbit GLCD_EN at RB4_bit;
sbit GLCD_RST at RB5_bit;

sbit GLCD_CS1_Direction at TRISB0_bit;
sbit GLCD_CS2_Direction at TRISB1_bit;
sbit GLCD_RS_Direction at TRISB2_bit;
sbit GLCD_RW_Direction at TRISB3_bit;
sbit GLCD_EN_Direction at TRISB4_bit;
sbit GLCD_RST_Direction at TRISB5_bit;

Example Call: Glcd_Init();
```

### Glcd_Set_Side

此函数根据参数（即x坐标）选择GLCD的一侧。0到63的值指定显示器的左侧，而64到127的值指定右侧。

```
Example Call: Glcd_Set_Side(0); // Select left hand side of display
```

### Glcd_Set_X

此函数设置所选显示器一侧内，从GLCD左边框开始的x轴位置。

```
Example Call: Glcd_Set_X(10); // Set position to pixel 10
```

### Glcd_Set_Page

此函数选择GLCD的一页。函数的参数是0到7之间的页码。

```
Example Call: Glcd_Set_Page(2); // Select Page 2
```

### Glcd_Write_Data

此函数将1个字节写入GLCD内存的当前位置，并移动到下一个位置。在调用此函数之前，应设置GLCD一侧和页码。

```
Example Call: Glcd_Write_Data(MyData);
```

### Glcd_Fill

此函数使用指定的字节模式填充GLCD内存，该模式作为参数传递给函数。

```
Example Call: Glcd_Fill(0); // Clears the screen
```

### Glcd_Dot

此函数在坐标x_pos, y_pos处在GLCD上绘制一个点。x和y坐标以及点的颜色作为参数传递。有效的x坐标为0–127，有效的y坐标为0–63，有效颜色为0–2，其中0清除点，1放置一个点，2反转点。

```
Example Call: Glcd_Dot(0, 10, 1); // Place a dot at x = 0, y = 10
```

### Glcd_Line

此函数在GLCD上绘制一条线。传递给函数的参数为

- x_start：线条起始位置的x坐标（0到127）
- y_start：线条起始位置的y坐标（0到63）
- x_end：线条结束位置的x坐标（0到127）
- y_end：线条结束位置的y坐标（0到63）
- colour：0到2之间的颜色值。0为白色，1为黑色，2反转每个点。

```
Example Call: Glcd_Line(0, 0, 5, 10, 1); // Draw a line from (0,0) to (5,10)
```

### Glcd_V_Line

此函数在GLCD上绘制一条垂直线。传递给函数的参数为

- y_start：线条起始位置的y坐标（0到63）
- y_end：线条结束位置的y坐标（0到63）
- x_pos：垂直线的x坐标（0到127）
- colour：0到2之间的颜色值。0为白色，1为黑色，2反转每个点。

```
Example Call: Glcd_V_Line(4, 10, 5, 1); // Draw a line from (5,4) to (5,10)
```

### Glcd_H_Line

此函数在GLCD上绘制一条水平线。传递给函数的参数为

- x_start：线条起始位置的x坐标（0到127）
- x_end：线条结束位置的x坐标（0到127）
- y_pos：水平线的y坐标（0到63）
- colour：0到2之间的颜色值。0为白色，1为黑色，2反转每个点。

```
Example Call: Glcd_H_Line(15, 55, 25, 1); // Draw a line from (15,25) to (55,25)
```

### Glcd_Rectangle

此函数在GLCD上绘制一个矩形。传递给函数的参数为

- x_upper_left：矩形左上角的x坐标（0到127）
- y_upper_left：矩形左上角的y坐标（0到63）
- x_bottom_right：矩形右下角的x坐标（0到127）
- y_bottom_right：矩形右下角的y坐标（0到63）
- colour：0到2之间的颜色值。0为白色，1为黑色，2反转每个点。

```
Example Call: Glcd_Rectangle(5, 5, 10, 10); // Draw rectangle between (5,5) and (10,10)
```

### Glcd_Rectangle_Round_Edges

此函数在GLCD上绘制一个圆角矩形。传递给函数的参数为：

- x_upper_left：矩形左上角的x坐标（0到127）
- y_upper_left：矩形左上角的y坐标（0到63）
- x_bottom_right：矩形右下角的x坐标（0到127）
- y_bottom_right：矩形右下角的y坐标（0到63）
- round radius：圆角半径
- colour：0到2之间的颜色值。0为白色，1为黑色，2反转每个点。

```
Example Call: Glcd_Rectangle_Round_Edges(5, 5, 10, 15, 1); // Draw rectangle between (5,5) and (10,15) with edge radius 1
```

### Glcd_Rectangle_Round_Edges_Fill

此函数在GLCD上绘制一个带颜色的填充圆角矩形。传递给函数的参数为：

- x_upper_left：矩形左上角的x坐标（0到127）
- y_upper_left：矩形左上角的y坐标（0到63）
- x_bottom_right：矩形右下角的x坐标（0到127）
- y_bottom_right：矩形右下角的y坐标（0到63）
- round radius：圆角半径
- colour：矩形边框的颜色。颜色值在0到2之间。0为白色，1为黑色，2反转每个点。

```
Example Call: Glcd_Rectangle_Round_Edges_Fill(5, 5, 10, 10, 15, 1); // Draw rectangle between (5,5) and (10,10) with edge radius 15
```

### Glcd_Box

此函数在GLCD上绘制一个方框。传递给函数的参数为：

- x_upper_left：方框左上角的x坐标（0到127）
- y_upper_left：方框左上角的y坐标（0到63）
- x_bottom_right：方框右下角的x坐标（0到127）
- y_bottom_right：方框右下角的y坐标（0到63）
- colour：方框填充的颜色。颜色值在0到2之间。0为白色，1为黑色，2反转每个点。

```
Example Call: Glcd_Box(5, 15, 20, 30, 1); // Draw box between (5,15) and (20,30)
```





## Glcd_Circle

此函数在 GLCD 上绘制一个圆。传递给该函数的参数如下：

- x_center: 圆中心的 x 坐标（0 到 127）
- y_center: 圆中心的 y 坐标（0 到 63）
- radius: 圆的半径
- colour: 圆线的颜色。颜色值在 0 到 2 之间。0 表示白色，1 表示黑色，2 表示反转每个点。

```
Example Call: Glcd_Circle(30, 30, 5, 1);
// Draw circle with center at (30,30), and radius 5
```

## Glcd_Circle_Fill

此函数在 GLCD 上绘制一个填充圆。传递给该函数的参数如下：

- x_center: 圆中心的 x 坐标（0 到 127）
- y_center: 圆中心的 y 坐标（0 到 63）
- radius: 圆的半径
- colour: 颜色值在 0 到 2 之间。0 表示白色，1 表示黑色，2 表示反转每个点。

```
Example Call: Glcd_Circle_Fill(30, 30, 5, 1);
// Draw a filled circle with center at (30,30), and radius 5
```

## Glcd_Set_Font

此函数设置将与函数 Glcd_Write_Char 和 Glcd_Write_Text 一起使用的字体。传递给该函数的参数为

- activeFont: 要设置的字体。需要格式化为 char 数组
- aFontWidth: 字体字符的宽度（以点为单位）。
- aFontHeight: 字体字符的高度（以点为单位）。
- aFontOffs: 表示 mikroC Pro for PIC 字符集与常规 ASCII 集之间差异的数字（例如，如果 A 在 ASCII 字符中为 65，而在 mikroC Pro for PIC 字符集中为 45，则 aFontOffs 为 20）

支持的字体列表如下：

- Font_Glcd_System3x5,
- Font_Glcd_System5x7,
- Font_Glcd_5x7,
- Font_Glcd_Character8x7.

```
Example Call: Glcd_Set_Font(&MyFont, 5, 7, 32);
//Use custom 5x7 font MyFont which starts with space character (32)
```

## Glcd_Set_Font_Adv

此函数设置将与函数 Glcd_Write_Char_Adv 和 Glcd_Write_Text_Adv 一起使用的字体。传递给该函数的参数为

- activeFont: 要设置的字体。需要格式化为 char 数组。
- font_colour: 设置字体颜色。
- font_orientation: 设置字体方向。

```
Example Call: Glcd_Set_Font_Adv(&MyFont, 0, 0);
```

## Glcd_Write_Char

此函数在 GLCD 上显示一个字符。如果未指定字体，则将使用库提供的默认 Font_GLCD_System5x7 字体。传递给该函数的参数为

- chr: 要显示的字符
- x_pos: 字符在 x 轴上的起始位置（0 到 127 - FontWidth）
- page_num: 字符将显示在其上的页码（0 到 7）
- colour: 字符的颜色，介于 0 和 2 之间。0 表示白色，1 表示黑色，2 表示反转每个点

```
Example Call: Glcd_Write_Char('Z', 10, 2, 1); //Display character 2 at x position 10, inside page 2
```

## Glcd_Write_Char_Adv

此函数在坐标 (x, y) 处的 GLCD 上显示一个字符。

- ch: 要显示的字符。
- x: 字符在 x 轴上的位置。
- y: 字符在 y 轴上的位置。

```
Example Call: Glcd_Write_Char_Adv('A', 20, 10); // Display A at (20,10)
```

## Glcd_Write_Text

此函数在 GLCD 上显示文本。如果未指定字体，则将使用库提供的默认 Font_GLCD_System5x7 字体。传递给该函数的参数为

- text: 要显示的文本
- x_pos: 文本在 x 轴上的起始位置。
- page_num: 文本将显示在其上的页码（0 到 7）
- colour: 颜色参数介于 0 和 2 之间。0 表示白色，1 表示黑色，2 表示反转每个点。

```
Example Call: Glcd_Write_Text("My Computer", 10, 3, 1); //Display "My Computer" at x position 10 in page 3
```

## Glcd_Write_Text_Adv

此函数在坐标 (x, y) 处的 GLCD 上显示文本。传递给该函数的参数如下：

- text: 要显示的文本
- x: 文本在 x 轴上的位置。
- y: 文本在 y 轴上的位置。

```
Example Call: Glcd_Write_Text_Adv("My Computer", 10, 10);
//Display text "My Computer" at coordinates (10,10)
```

## Glcd_Write_Const_Text_Adv

此函数在 GLCD 上显示文本，其中文本被假定位于微控制器的程序内存中。文本显示在坐标 (x, y) 处。传递给该函数的参数为

- text: 要显示的文本
- x: 文本在 x 轴上的位置。
- y: 文本在 y 轴上的位置。

```
const char Txt[] = "My Computer";
```

```
Example Call: Glcd_Write_Const_Text_Adv(Txt, 10, 10);
//Display text "My Computer" at coordinates (10,10)
```

## Glcd_Image

此函数在 GLCD 上显示位图图像。要显示的图像作为参数传递给该函数。位图图像数组必须位于微控制器的程序内存中。可以使用 mikroC Pro for PIC 编译器的 GLCD Bitmap Editor 将图像转换为常量，以便此函数可以显示它。

```
Example Call: Glcd_Image(MyImage);
```

## Project Hardware

项目的电路图如图 7.93 所示。GLCD 连接到微控制器的 PORTB 和 PORTD。微控制器由 8-MHz 晶振驱动。

## Project Program

mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.94 (MIKROC-GLCD1.C) 所示。在程序开始处，GLCD 连接

![](img/1211a917271e756b4192a7e17be95088_488_0.png)

### Figure 7.93: Circuit Diagram of the Project.

已定义，并且 PORTB 和 PORTD 被配置为数字。然后，在 GLCD 上绘制以下形状：

- 坐标 (5, 5)、(123, 59) 处圆角半径为 10 的圆角矩形；
- 坐标 (15, 15)、(113, 49) 处的矩形；
- 从 (50, 30) 到 (70, 30) 的直线；
- 圆心在 (30, 30)、半径为 10 的圆；
- 圆心在 (50, 42)、半径为 5 的填充圆；
- x 坐标为 80、页码为 3 的文本“Txt”；
- x 坐标为 80、页码为 4 的文本“LCD”；
- 坐标 (80, 38) 处的文本“micro”。

```
/******************************************************** 
GLCD LIBRARY EXAMPLE 
********************************************************/ 

This program uses some of the mikroC GLCD library functions to show how the functions should 
be used in programs. 

The program was loaded to a PIC18F45K22 microcontroller and operated with a 8 MHz crystal. 
The EasyPIC 7 development board is used for this project 

Author: Dogan Ibrahim 
Date: October, 2013 
File: MIKROC_GLCD1.C 
/********************************************************/ 

// GLCD module connections 
char GLCD_DataPort at PORTD; 

sbit GLCD_CS1 at RB0_bit; 
sbit GLCD_CS2 at RB1_bit; 
sbit GLCD_RS at RB2_bit; 
sbit GLCD_RW at RB3_bit; 
sbit GLCD_EN at RB4_bit; 
sbit GLCD_RST at RB5_bit; 

sbit GLCD_CS1_Direction at TRISB0_bit; 
sbit GLCD_CS2_Direction at TRISB1_bit; 
sbit GLCD_RS_Direction at TRISB2_bit; 
sbit GLCD_RW_Direction at TRISB3_bit; 
sbit GLCD_EN_Direction at TRISB4_bit; 
sbit GLCD_RST_Direction at TRISB5_bit; 
// End GLCD module connections 

void main() {
  ANSELB = 0;       // Configure PORTB as digital 
  ANSELD = 0;       // Configure PORTD as digital 

  Glcd_Init();      // Initialize GLCD 
  Glcd_Fill(0x00);  // Clear GLCD 
  Glcd_rectangle,round_edges(5,5,123,59,10,1); // Draw rectangle 
  Glcd_Rectangle(15,15,113,49,1); // Draw rectangle 
  Glcd_Line(30,70, 70, 30, 1); // Draw line 
  Glcd_Circle(30,30,10,1); // Draw circle 
  Glcd_Circle_Fill(50,42,5,1); // Draw filled circle 
  Glcd_Set_Font(GLCD_Font_Character8x7, 8, 7, 32); // Change Font 

  Glcd_Write_Text("Txt", 80, 3, 2); // Write string "Txt" 
  Glcd_Write_Text("LCD",80,4,1); // Write string "LCD" 
  Glcd_Write_Text_Adv("micro",80,38); // Write string "micro" 
}
```

### Figure 7.94: mikroC Pro for PIC Program.

![](img/1211a917271e756b4192a7e17be95088_490_0.png)

### Figure 7.95: Shapes Drawn on the GLCD.

图 7.95 显示了在 GLCD 上绘制的形状。

## 项目 7.11—气压计、温度计和高度计显示 (GLCD)

本项目关于使用传感器读取并显示 GLCD 上的气压、温度和海拔。

该项目基于使用名为 LPS331AP 的 MEMS 传感器。这基本上是一个气压传感器，但也可以测量环境温度。海拔是从气压测量值中数学计算得出的。

在将此传感器用于项目之前，有必要了解其特性和基本操作。该传感器的特性如下：

- 260–1260 mbar 绝对气压测量；
- 0 到 +80 °C 温度测量；
- 极低功耗（高分辨率模式下为 30 µA）；
- 毫巴中的 24 位数字气压输出；
- 摄氏度的 16 位数字温度输出；
- SPI 和 I²C 接口；
- +1.71 到 +3.6 V 供电电压。




LPS331AP 是一个 16 引脚器件，尺寸为 3 × 3 × 1 mm。在本项目中，它以 I²C 通信模式运行。以该模式运行时使用以下引脚：

| 引脚 | 描述 |
| --- | --- |
| 1 | VDD_IO (电源) |
| 4 | SCL (I²C 时钟) |
| 5 | GND |
| 6 | SDA (I²C 数据) |
| 7 | SA0 (I²C 设备地址最低有效位) |
| 8 | CS (设置为 1 以启用 I²C 模式) |
| 9 | INT2 (中断或数据就绪) |
| 11 | INT1 (中断或数据就绪) |
| 12 | GND |
| 13 | GND |
| 14 | VDD (电源) |
| 15 | VCCA (模拟电源) |
| 16 | GND |

当引脚 7 连接到电源电压时，器件的写地址和读地址分别为 0xBA 和 0xBB。同样地，当连接到地时，器件的写地址和读地址分别为 0xB8 和 0xB9。

图 7.96 显示了 LPS331AP 传感器的输出框图。该器件由 19 个寄存器控制（表 7.17）。24 位参考压力输出（寄存器 REF_P_XL、REF_P_L 和 REF_P_H）从测得的传感器压力中减去，通过寄存器 PRESS_OUT_XL_REG、PRESS_OUT_L 和 PRESS_OUT_H 得到 24 位输出压力。测得的压力与预加载到寄存器 THS_P_LOW_REG 和 THS_P_HIGH_REG 中的两个阈值压力进行比较。如果测得的压力高于 THS_P_HIGH_REG，则生成高压中断 (PH)。同样，如果测得的压力低于 THS_P_LOW_REG，则生成低压中断 (PL)。

![](img/1211a917271e756b4192a7e17be95088_491_0.png)

图 7.96: 项目框图。

表 7.17: LPS331AP 寄存器。

| 名称 | 类型 | 地址 (十六进制) |
|---|---|---|
| REF_P_XL | R/W | 08 |
| REF_P_L | R/W | 09 |
| REF_P_H | R/W | 0A |
| WHO_AM_I | R | 0F |
| RES_CONF | R/W | 10 |
| CTRL_REG1 | R/W | 20 |
| CTRL_REG2 | R/W | 21 |
| CTRL_REG3 | R/W | 22 |
| INT_CFG_REG | R/W | 23 |
| INT_SOURCE_REG | R | 24 |
| THS_P_LOW_REG | R/W | 25 |
| THS_P_HIGH_REG | R/W | 26 |
| STATUS_REG | R | 27 |
| PRESS_OUT_XL_REG | R | 28 |
| PRESS_OUT_L | R | 29 |
| PRESS_OUT_H | R | 2A |
| TEMP_OUT_L | R | 2B |
| TEMP_OUT_H | R | 2C |
| AMP_CTRL | R/W | 30 |

下面描述了一些重要寄存器的功能：

WHO_AM_I：该寄存器用于识别器件并返回 0xBB。

RES_CONF：该寄存器用于选择测量中使用的内部压力和温度平均值。加载推荐值 0x78 可将压力配置为 256 次平均，温度配置为 128 次平均。

CTRL_REG1：该寄存器控制活动/掉电模式（第 7 位）、压力和温度的输出数据速率（第 4–6 位）以及输出更新控制位（第 2 位）。加载 0x04 可将器件配置为进入掉电模式，进行一次性压力和温度测量，即必须发出测量请求。

CTRL_REG2：该寄存器的第 0 位控制一次性操作。当该位置 1 时，开始新的测量。该位在测量结束时清零。

STATUS_REG：该寄存器可用于检查是否有新的压力或温度数据可用。如果有新的温度数据可用，则第 0 位 (T_DA) 置 1。同样，当有新的压力数据可用时，第 1 位 (P_DA) 置 1。

PRESS_OUTxxx：24 位压力输出寄存器。

TEMP_OUTxxx：16 位温度输出寄存器。

项目框图如图 7.96 所示。压力以整数格式显示，而另外两个以小数格式显示：

```
P (mb) : nnn
T (C) : nn.n
A (ft) : nnn.n
```

## 项目硬件

项目电路图如图 7.97 所示。传感器通过上拉电阻连接到微控制器的 I2C 引脚。SA0 引脚连接到电源电压，因此器件的写地址和读地址分别为 0xBA 和 0xBB。CS 引脚连接到电源电压以选择 I2C 通信协议。GLCD 在默认配置下连接到 PORTB 和 PORTD 引脚。

![](img/1211a917271e756b4192a7e17be95088_493_0.png)

图 7.97: 项目电路图。

使用 8-MHz 晶振进行定时，但启用了时钟 PLL，因此实际运行时钟频率为 32 MHz。

## 项目 PDL

项目 PDL 如图 7.98 所示。

## 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序如图 7.99 所示 (MIKRO-GLCD2C)。在程序开始处，定义了 GLCD 与微控制器的连接。同时，定义了 LPS331AP 芯片的寄存器名称和地址。在主程序中，PORTB、PORTC 和 PORTD 被配置为数字模式。初始化 GLCD 模块并清除屏幕，初始化 I²C 模块（时钟速率为 100 kHz）。

然后程序以全分辨率和一次性操作模式初始化 LPS331AP 芯片。程序的其余部分在无限循环中执行。在这里，从传感器读取压力和温度，计算高度，并将所有三个参数显示在 GLCD 屏幕上。此过程每 5 秒重复一次。

根据 LPS331AP 数据手册，压力必须除以 4096（或右移 12 位）才能转换为毫巴。温度必须除以 480 然后加上 42.5 才能得到摄氏度读数。高度计算基于 LPS331AP 应用笔记中给出的公式。该公式仅取决于压力读数，且非常近似，公式为

Altitude (feet) = [1 - (Pressure / 1013.25)^0.190284] x 145,366.45.

项目中使用了以下函数：

- Pressure_Write：向传感器芯片写入一个字节。
- Pressure_Read：从传感器芯片读取一个字节。
- Init_Pressure：初始化传感器芯片。
- Read_Pressure_Value：向传感器芯片发送一次性信号以启动测量。当就绪时读取压力，转换为毫巴，并将值返回给调用程序。
- Read_Temperature_Value：当就绪时读取温度，转换为摄氏度，并返回给调用程序。

## 主程序

```
BEGIN
Define connections between LCD and microcontroller
Define LPS331AP register addresses
Configure PORTB, PORTC, PORTD as digital
Initialize GLCD
Initialize module
CALL Init_Pressure_Chip
DO FOREVER
  CALL Read_Pressure_Value
  CALL Read_Temperature_Value
  CALL Read_Altimeter_Value
  Display pressure, temperature, and altitude
  Wait 5 seconds
  Clear GLCD
ENDDO
END
BEGIN/Pressure_Write
Write byte to sensor chip
END/Pressure_Write
BEGIN/Pressure_Read
Read byte from sensor chip
Return the byte to calling program
END/Pressure_Read
BEGIN/Init_Pressure_Chip
Configure sensor resolution
Configure sensor to one-shot mode
Check chip identity
END/Init_Pressure_Chip
BEGIN/Read_Pressure_Value
Start conversion
Wait until reading is available
Get a pressure reading
Convert into millibars
Return the pressure to calling program
END/Read_Pressure_Value
BEGIN/Read_Temperature_Value
Wait until temperature is available
Read temperature
Convert into degrees Centigrade
Return temperature to calling program
END/Read_Temperature_Value
BEGIN/Read_Altimeter_Value
Convert pressure into altitude
Return altitude to calling program
END/Read_Altimeter_Value
BEGIN/Display_PTA
Display pressure
Display temperature
Display altitude
END/Display_PTA
```

图 7.98: 项目 PDL。

## 气压计、温度计和高度计显示

本程序使用 LPS331AP MEMS 压力传感器芯片。除了压力，该芯片还测量温度，高度计读数可从压力读数中获得。

该程序显示压力、高度和温度。该程序以一次性模式工作，即请求一个新样本，接收并显示该样本。然后请求一个新样本，以此类推。

启用了时钟 PLL，因此实际时钟频率为 32 MHz（在“项目 -> 编辑项目”中启用 4xPLL 并将振荡器频率设置为 32 MHz）。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC_GLCD2.C

```
// Glcd module connections
char GLCD_DataPort at PORTD;

sbit GLCD_CS1 at LATB0_bit;
sbit GLCD_CS2 at LATB1_bit;
sbit GLCD_RS at LATB2_bit;
sbit GLCD_RW at LATB3_bit;
sbit GLCD_EN at LATB4_bit;
sbit GLCD_RST at LATB5_bit;

sbit GLCD_CS1_Direction at TRISB0_bit;
sbit GLCD_CS2_Direction at TRISB1_bit;
sbit GLCD_RS_Direction at TRISB2_bit;
sbit GLCD_RW_Direction at TRISB3_bit;
sbit GLCD_EN_Direction at TRISB4_bit;
sbit GLCD_RST_Direction at TRISB5_bit;
// End Glcd module connections

// Define LPS331AP registers
#define REF_P_L 0x08 // Reference pressure (LSB)
#define REF_P_H 0x09 // Reference pressure (middle)
#define REF_P_P 0x0A // Reference pressure (MSB)
#define WHO_AM_I 0x0F // Device identification
#define RES_CONF 0x10 // Pressure resolution
#define CTRL_REG1 0x20 // Control register 1
#define CTRL_REG2 0x21 // Control register 2
#define CTRL_REG3 0x22 // Control register 3
#define INT_CFG 0x23 // Interrupt configuration register
#define INT_SOURCE 0x24 // Interrupt source register
#define THS_P_LOW_REG 0x25 // Threshold LOW register
#define THS_P_HIGH_REG 0x26 // Threshold HIGH register
```

图 7.99: mikroC Pro for PIC 程序。



#define STATUS_REG 0x27 // 状态寄存器
#define PRESS_OUT_X_L_REH 0x28 // 压力输出寄存器 (LSB)
#define PRESS_OUT_L 0x29 // 压力输出寄存器 (中间)
#define PRESS_OUT_H 0x2A // 压力输出寄存器 (MSB)
#define TEMP_OUT_L 0x2B // 温度输出寄存器 (LSB)
#define TEMP_OUT_H 0x2C // 温度输出寄存器 (MSB)
#define AMP_CTRL 0x30 // 模拟前端控制寄存器
#define Write_Addr 0xBA // 设备写寄存器
#define Read_Addr 0xB8 // 设备读寄存器

```c
void Pressure_Write(unsigned char address, unsigned char value)
{
    I2C1_Start(); // Send START bit
    I2C1_Wr(Write_Addr); // Send device address
    I2C1_Wr(address); // Send register address
    I2C1_Wr(value); // Send data
    I2C1_Stop(); // Send STOP bit
}
```

```c
unsigned char Pressure_Read(unsigned char address)
{
    unsigned char c = 0;
    I2C1_Start(); // Send START bit
    I2C1_Wr(Write_Addr); // Send device address
    I2C1_Wr(address); // Send register address
    I2C1_Repeated_Start(); // Send repeated START
    I2C1_Wr(Read_Addr); // Send device read address
    c = I2C1_Rd(0); // Read and send ack
    I2C1_Stop(); // Send STOP bit
    return c;
}
```

```c
// This function initializes the pressure chip
//
unsigned char Init_Pressure_Chip()
{
    unsigned char temp, flag = 0;
    Pressure_Write(RES_CONF, 0x78); // Select pressure and temp resolution
    Pressure_Write(CTRL_REG1, 0x04); // Configure One-shot mode
    Pressure_Write(CTRL_REG1, 0x84); // Configure chip active mode
    temp = Pressure_Read(WHO_AM_I_); // Read chip identity
    if(temp == 0xB8)flag = 1; // Error if wrong chip identity
    return flag;
}
```

```c
// This function reads and returns the pressure (24 bits). The reading is converted into
// millibars after dividing by 4096 (shifting right 12 bits)
//
long int Read_Pressure_Value()
{
    long int outP;
    unsigned char stat, P_DA, PressureM, PressureL;

    Pressure_Write(CTRL_REG2, 1);    // Send One-shot request

    // Check if new pressure data is available, if so read it
    // P_DA = 0;
    while(P_DA == 0)        // Wait until new pressure is available
    {
        stat = Pressure_Read(STATUS_REG);    // Read the status register
        P_DA = stat & 0x02;    // Extract P_DA
    }

    outP = Pressure_Read(PRESS_OUT_H);    // Read high byte
    PressureM = Pressure_Read(PRESS_OUT_L);    // Read middle byte
    PressureL = Pressure_Read(PRESS_OUT_X_L_REH);    // Read low byte

    outP = (outP << 8);    // Move to middle byte position
    outP |= PressureM;    // Add middle byte
    outP = (outP << 8);    // Move to upper byte position
    outP |= PressureL;    // Add low byte
    outP = (outP >> 12);    // Divide by 4096 (in mbars)
    return outP;    // Return the pressure
}
```

```c
// This function reads and returns the temperature (16 bits). The reading is converted into
// Degrees Centigrade after the following operation:
//
// (Value / 480) + 42.5
//
float Read_Temperature_Value()
{
    int OutT;
    unsigned char stat, T_DA, TempL;
    float DegreesC;

    // Wait until a new temperature data is available and if so get it
    //
    T_DA = 0;
    while(T_DA == 0)        // Wait for new temperature
    {
        stat = Pressure_Read(STATUS_REG);    // Read status register
        T_DA = stat & 0x01;    // extract T_DA bit
    }

    OutT = Pressure_Read(TEMP_OUT_H); // Read high byte
    TempL = Pressure_Read(TEMP_OUT_L); // Read low byte

    OutT = OutT << 8; // Move to left byte
    OutT = OutT | TempL; // Add low byte
    DegreesC = ((OutT / 480.0) + 42.5);
    return DegreesC; // Return the temperature
}
```

```c
//
// This function calculates the height (altimeter function) from the pressure
//
float Read_Altimeter_Value(long int Pressure)
{
    float Altitude_ft;
    Altitude_ft = Pressure/1013.25;
    Altitude_ft = pow(Altitude_ft, 0.190284);
    Altitude_ft = (1.0 - Altitude_ft)*145366.45;
    return Altitude_ft;
}
```

```c
//
// This function displays the pressure, temperature and altitude on the GLCD
// in the following format:
//
// P(mb): nnn
// T(C): n.n
// Alt(f): nnn.n
//
void Display_PTA(long int Pressure, float Temperature, float Altitude)
{
    unsigned char i, Txt[14];
    char *res;
    Glcd_Rectangle(5,5,120,55,1); // Draw rectangle
    Glcd_Write_Text("P(mb): ", 7, 1, 1); // Write string "Pressure (mb): "
    Glcd_Write_Text(Txt,"*",7,31);
    Glcd_Write_Text(Txt,"*",7,51);
    // Display temperature
    for(i=0; i<4; i++) Txt[i] = 0;
    FloatToStr(Temperature, Txt);
    res = strstr(Txt, ".");
    *(res + 2) = 0x00;
    Glcd_Write_Text(Txt, 45, 3, 1);

    // Display altitude
    for(i=0; i<4; i++) Txt[i] = 0;
    FloatToStr(Altitude, Txt);
    res = strchr(Txt, '.');
    *(res + 2) = 0x00;
    Glcd_Write_Text(Txt, 45, 5, 1);
}
```

```c
//
// Display Error message
//
void Error()
{
    Glcd_Write_Text("Error...", 5, 3, 1);        // Wrong device ID
    while(1);
}
void main()
{
    unsigned char stat;
    long int P;
    float T, A;
    ANSELB = 0;        // Configure PORTB as digital
    ANSELC = 0;        // Configure PORTC as digital
    ANSELD = 0;        // Configure PORTD as digital
    Glcd_Init();       // Initialize GLCD
    Glcd_Fill(0x00);   // Clear GLCD
    I2C1_Init(100000); // Initialize I2C
    Delay_Ms(10);      // Initialize pressure chip
    stat = Init_Pressure_Chip();
    if(stat != 0) Error();
    //
    // Loop to read and display the pressure, temperature and altitude
    //
    while(1)
    {
        P = Read_Pressure_Value();      // Read pressure
        T = Read_Temperature_Value();   // Read temperature
        A = Read_Altimeter_Value(P);    // Read altitude
        Display_PTA(P, T, A);          // Display Pressure, Temp, Altitude
        Delay_Ms(5000);                 // Wait 5 seconds
        Glcd_Fill(0x00);                // Clear GLCD
    }
}
```

![](img/1211a917271e756b4192a7e17be95088_501_0.png)

图 7.100: 项目的示例显示。

- Read_Altimeter_Value: 使用上述公式将压力转换为高度。
- Display_PTA: 在 GLCD 上显示压力、温度和高度。
- Error: 如果未识别传感器芯片，则显示错误消息。

图 7.100 显示了一个示例显示。

## 项目 7.12—在 GLCD 上绘制温度变化

### 项目描述

本项目演示了如何测量环境温度，然后在 GLCD 上实时绘制。温度每秒使用 LM35DZ 类型模拟传感器进行测量，然后在 GLCD 上实时绘制。

X 轴和 Y 轴在 GLCD 上绘制，轴刻度显示，Y 轴标签如图 7.101 所示。Y 轴为温度，X 轴为时间，其中每个像素对应实时中的 1 秒。

### 框图

本项目的框图如图 7.102 所示。

### 电路图

本项目的电路图如图 7.103 所示。LM35DZ 温度传感器连接到微控制器的模拟端口 RA0（或 AN0）。传感器

![](img/1211a917271e756b4192a7e17be95088_502_0.png)

图 7.101: 屏幕布局。

![](img/1211a917271e756b4192a7e17be95088_502_1.png)

图 7.102: 本项目的框图。

提供与所测温度成正比的输出电压。传感器的输出由

Vo = 10 mV/°C.

端口 B 和端口 D 与以前的项目一样连接到 GLCD。

### 项目 PDL

本项目的 PDL 如图 7.104 所示。

### 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序如图 7.105 (MIKROC-GLCD3.C) 所示。PIC18F45K22 微控制器上的 A/D 转换器为 10 位宽。因此，在 +5-V

![](img/1211a917271e756b4192a7e17be95088_503_0.png)

图 7.103: 本项目的电路图。

参考电压下，分辨率将为 5000/1024 或 4.88 mV，足以将温度测量精度达到 0.5 °C。

微控制器由 8 MHz 晶振驱动。PLL 被禁用，因此实际运行时钟频率为 8 MHz。

在程序开始时，使用位语句定义微控制器与 GLCD 之间的连接。GLCD 连接到微控制器的端口 B 和 D，因此使用 ANSEL 和 TRIS 语句将这两个端口都配置为数字输出端口。PORTA 配置为模拟，引脚 RA0（或 AN0）配置为输入。

然后使用 Glcd_Init 函数初始化 GLCD 库。在调用任何其他 GLCD 函数之前，必须先调用此函数。然后使用 Glcd_Fill(0x0) 清除 GLCD 屏幕，这将关闭 GLCD 的所有像素。

通过调用库函数 ADC_Init 初始化 A/D 转换器。通过调用函数 PlotAxis 绘制显示背景。此函数绘制 X 轴和 Y 轴。将屏幕左下角坐标为 (12, 60) 的部分作为我们显示的 (0, 0) 坐标。然后，使用...在 X 轴和 Y 轴上都放置刻度。




## 主程序

```
BEGIN
    Define the connection between the LCD and the microcontroller
    Configure PORTB and PORTD as digital output
    Configure PORTA as analog input
    Initialise GLCD
    Clear GLCD
    Initialise A/D converter
    CALL PlotAxis
DO FOREVER
    Read analog temperature from Channel 0
    Convert into millivolts
    Convert into Degrees centigrade
    Calculate the Y co-ordinate based on temperature reading
    CALL PlotXY to plot the temperature
    Wait 1 second
ENDDO
END
```

```
BEGIN/PlotAxis
    Draw X and Y axes
    Draw axes ticks
    Draw Y axis labels
END/PlotAxis
```

```
BEGIN/PlotXY
    Draw a line to join previous and current temperature values
    Update the previous X and Y values with current values
END/PlotXY
```

图 7.104：项目的程序设计语言（PDL）。

Glcd_Dot 语句。Y 轴使用 Glcd_Write_Text_Adv 语句从 10 °C 到 30 °C 以 5 °C 为步长进行标注。

程序随后进入由 for 语句形成的无限循环。在该循环中，通过调用函数 ADC_Get_Sample 并将通道号指定为 0（RA0 或 AN0），将模拟温度转换为数字格式并存储在变量 T 中。该数字值乘以 5000 并除以 1024 转换为毫伏。实际摄氏温度通过将毫伏电压除以 10 计算得出（Vo = 10 mV/°C）。

图形使用 GLCD 函数 Glcd_Line 绘制。该函数在指定的起始和结束 X、Y 坐标之间绘制一条线。变量 old_x、old_y、new_x 和 new_y 分别用于存储温度的旧 X、Y 值和新（当前）X、Y 值。在第一次迭代时，假设旧值和当前值相同，并通过将变量 flag 清除为 0 来识别。在所有其他

## GLCD 上的温度绘制

本项目展示了如何从模拟温度传感器读取温度，然后在 GLCD 上实时绘制。

本项目使用 LM35DZ 类型模拟温度传感器。该传感器有 3 个引脚：地、电源（+5 V）和输出引脚。传感器输出电压与所测温度成正比，即 V = 10mV/C。例如，在 15C 时输出电压为 150 mV。同样，在 30C 时输出电压为 300 mV，以此类推。

温度传感器连接到 PIC18F45K22 类型微控制器的模拟输入 RA0（或 AN0）。微控制器由 8 MHz 晶体振荡器驱动，PLL 已禁用，因此实际时钟频率为 8 MHz。项目中使用的 GLCD 基于 KS0108/108 类型控制器，分辨率为 128 x 64 像素。

程序首先绘制 X 轴和 Y 轴、坐标轴刻度以及 Y 轴标签。然后，从通道 0（RA0 或 AN0）读取温度，将其转换为数字，再转换为摄氏度。温度每秒实时绘制一次。即，水平轴表示时间，每个像素对应 1 秒。

GLCD 与以往 GLCD 项目一样，连接到微控制器的 PORTB 和 PORTD。

作者：Dogan Ibrahim  
日期：2013 年 10 月  
文件：MIKROC-GLCD3.C

```
unsigned char stp, old_x, old_y, new_x, new_y;
// GLCD module connections
char GLCD_DataPort at PORTD;

sbit GLCD_CS1 at RB0_bit;
sbit GLCD_CS2 at RB1_bit;
sbit GLCD_RS at RB2_bit;
sbit GLCD_RW at RB3_bit;
sbit GLCD_EN at RB4_bit;
sbit GLCD_RST at RB5_bit;

sbit GLCD_CS1_Direction at TRISB0_bit;
sbit GLCD_CS2_Direction at TRISB1_bit;
sbit GLCD_RS_Direction at TRISB2_bit;
sbit GLCD_RW_Direction at TRISB3_bit;
sbit GLCD_EN_Direction at TRISB4_bit;
sbit GLCD_RST_Direction at TRISB5_bit;
// End GLCD module connections.
```

图 7.105：PIC 的 mikroC Pro 程序。

```
// This function plots the X and Y axis. The origin is set at screen co-ordinates (12,60).
// First the two axes are drawn. Then the axes ticks are displayed for both X and Y axis.
// Finally, the Y axis labels are displayed (i.e. the temperature labels)
//
void PlotAxis()
{
    unsigned char i;

    Glcd_Line(12, 0, 12, 60, 1);    // Draw Y axis
    Glcd_Line(12, 60, 127, 60, 1);  // Draw X axis
    for(i=2; i<77; i+= 9)Glcd_Dot(16, i, 1);   // Display x axis ticks
    for(i=0; i<60; i+= 10)Glcd_Dot(11, i, 1);  // Display y axis ticks
    Glcd_Write_Text_Adv("30°",0,55);   // Y axis label
    Glcd_Write_Text_Adv("25°",0,35);   // Y axis label
    Glcd_Write_Text_Adv("20°",0,25);   // Y axis label
    Glcd_Write_Text_Adv("15°",0,15);   // Y axis label
    Glcd_Write_Text_Adv("10°",0,5);    // Y axis label
    Glcd_Write_Text_Adv("10",115,65);  // X axis label
    Glcd_Write_Text_Adv("10",115,65);  // Y axis label
}
```

```
// This function plots the temperature in real-time. The temperature is plotted by joining
// the data points with straight lines. The X axis is the time where each pixel corresponds
// to one second. The Y axis is the temperature in Degrees C
//
void PlotXY(float Temperature)
{
    Glcd_Line(old_x,old_y,new_x,new_y,1);    // Draw temperature changes
    old_x = new_x;    // Update old points
    old_y = new_y;
}
```

```
// Start of main program
//
void main()
{
    unsigned int T;
    unsigned char flag = 0;
    float mV, C;

    ANSELA = 1;    // Configure PORTA as analog
    ANSELB = 0;    // Configure PORTB as digital
    ANSELD = 0;    // Configure PORTD as digital
    TRISA = 1;     // RA0 is input (analog)
    TRISB = 0;     // PORT B is output
    TRISD = 0;     // PORT D is output

    Glcd_Init();    // Initialise GLCD
    Glcd_Fill(0x0); // Clear GLCD
}
```

```
ADC_Init();
PlotAxis();
// Plot X-Y axes and labels
for(;;)
{
    T = ADC_Get_Sample(0);    // Read temperature from channel 0
    mV = T*5000.0/1024.0;     // Temperature in mV
    C = mV / 10.0;             // Temperature in Degrees C
    if(flag == 0)             // If first time
    {
        new_x = 12;           // Start from x = 12
        old_x = new_x;
        new_y = -2*C+70;       // New temperature value
        old_y = new_y;
        flag = 1;             // Set so that not first time
    }
    else                      // Not first time
    {
        new_x++;              // Inc x by 1 (1 second each pixel)
        new_y = -2*C+70;       // New temperature value
    }
    PlotXY(C);
    Delay_Ms(1000);           // Wait 1 s
}
```

### 图 7.105（续）

迭代中，变量 flag 为 1，执行 if 语句的 else 部分。X 值加 1 以对应下一秒，并更新新的 Y 值。

Y 坐标（温度）计算如下：

Y 轴刻度与数据值 Y 坐标之间的关系可从表中得出：

| Y 轴刻度像素坐标 | Y 轴数据坐标（摄氏度） |
|---|---|
| 10 | 30 |
| 20 | 25 |
| 30 | 20 |
| 40 | 15 |
| 50 | 10 |

上述关系为线性关系，形式为直线 y = mx + C，其中 m 为直线斜率，C 为直线与 Y 轴的交点。该直线方程可由以下公式得出

```
y - y1 = m(x - x1),
where m = (y2 - y1)/(x2 - x1)
```

![](img/1211a917271e756b4192a7e17be95088_508_0.png)

图 7.106：温度示例显示。

通过取直线上的任意两点，可以轻松求出方程。考虑以下点

```
(x1, y1) = (30, 10) and (x2, y2) = (10, 50)
```

关系如下

```
y = -2x + 70.
```

因此，给定摄氏温度 C，可用于绘图的 y 坐标可按以下公式计算

```
new_y = -2*C + 70.
```

绘制一个点后，new_x 和 new_y 分别复制到 old_x 和 old_y，以便绘制下一个样本。

图 7.106 显示了温度的实时示例显示。

## 项目 7.13—使用以太网—基于 Web 浏览器的控制

以太网传统上在 PC 和笔记本电脑上实现，并广泛用于家庭、办公室和工业领域，以访问全球互联网和全公司范围的内联网。如今，互联网可以使用智能手机、PDA 和 IPAD 等更小的手持设备访问。这些设备大多基于微控制器，并使用单片以太网控制器设备进行连接。此类以太网控制器可以轻松配置、编程和



集成到嵌入式系统中，为系统提供与外部世界的以太网连接。

## 以太网连接

以太网最初由施乐（Xerox）于1972年发明，随后由施乐、DEC和英特尔（Intel）共同开发。它是一种基于标准IEEE 802.3的帧式网络技术。典型的基于以太网的局域网（LAN）的物理介质使用同轴电缆、双绞线、光纤，或可以是无线局域网（WLAN）的形式。目前，最常见的以太网形式称为100Base-T，提供最高100 Mbps的传输速率。较慢的以太网或10Base-T也常用于低速控制和监控项目。

以太网上的所有设备都连接在一起，通信基于带有碰撞检测的载波侦听多路访问（CSMA/CD）协议。只有一个节点发送其数据，而所有其他节点监听以避免碰撞。在可能发生碰撞的情况下，发送节点等待随机时间并尝试重新发送，希望避免碰撞。以太网电缆的最大长度取决于传输速度和使用的电缆类型。

如图7.107所示，以太网数据包包含：

- 六字节目的地址，
- 六字节源地址，
- 两字节数据类型，
- 四十五到1500字节数据，
- 四字节CRC。

此外，在以太网介质上传输时，一个7字节前导码字段和帧起始（SOF）分隔符字节会被附加到以太网数据包的开头。

各种网络通信协议都嵌入在以太网数据包中。例如，DECnet、IP和ARP协议都使用以太网作为通信协议。在本文中，我们将使用Web浏览器命令在PC和微控制器系统之间建立通信。Web浏览器基于传输控制协议（TCP）并使用端口80。TCP是一种高级协议，需要连接并提供保证的数据包传输，如果发生错误则进行重传。TCP数据包会被确认以确认安全的数据包传输。

| 目的地址 | 源地址 | 类型 | 数据 | CRC |
|---|---|---|---|---|

## 嵌入式以太网控制器芯片

市场上有许多以太网控制器芯片。虽然这些芯片可以作为元件购买，但在大多数应用中，使用带有集成以太网控制器芯片和网络连接插座（例如RJ45）的板子更容易且通常更便宜。ENC28J60是一款独立的28引脚以太网控制器芯片，符合IEEE 802.3规范，并使用SPI接口进行控制。本节稍后给出的项目中使用了该芯片。该芯片具有以下基本特性：

- 与10Base-T网络兼容，
- 支持半双工和全双工操作，
- 支持自动极性检测和纠正，
- 碰撞时自动重传，
- 八千字节发送/接收缓冲区，
- 支持单播、组播和广播地址，
- 链路和活动LED接口，
- 到RJ45连接器的差分信号接口。

图7.108显示了ENC28J60以太网控制器芯片与微控制器的框图和连接。基本上，该接口需要将SPI信号SI、SO和SCK连接到微控制器。此外，CS引脚也可以连接到微控制器I/O引脚。

一些高端PIC微控制器集成了以太网控制器。例如，PIC18F97J60是一款包含具有8千字节发送/接收缓冲区的10Base-T以太网控制器的微控制器。使用基于以太网的微控制器芯片的优势在于，除了以太网功能外，该芯片还提供模拟和数字I/O端口以及许多其他微控制器特性。

## 嵌入式以太网访问方法

一般来说，有四种访问方法可用于在PC和嵌入式以太网控制器之间建立连接（参见应用笔记AN292，Silicon Labs）：

![](img/1211a917271e756b4192a7e17be95088_510_0.png)

图7.108：将ENC28J60以太网控制器连接到微控制器。

- 在PC上使用Web浏览器，
- 在PC上使用HyperTerminal，
- 让嵌入式系统发送电子邮件，
- 使用基于在PC和嵌入式系统上开发软件的自定义应用程序，

### 在PC上使用Web浏览器

这可能是在PC上无需软件开发即可建立连接的最简单、最可靠的方法。该方法基于HTTP，自20世纪90年代以来一直是互联网上传输数据最广泛使用的协议。HTTP协议的目的是允许在浏览器（通常是PC）和存放数据项的Web服务器之间传输HTML文件。在此方法中，PC被称为*客户端*，微控制器系统被称为*服务器*。客户端通过输入服务器的*网址*来发送请求。假设服务器*网址*为192.168.10.15，那么在PC上输入以下命令将建立到微控制器系统的链接：

```
http://192.168.10.15
```

例如，微控制器系统随后可以向客户端发送一个HTML页面作为响应，以显示带有按钮的菜单。单击菜单上的按钮时，将带有适当命令尾的命令（例如GET）发送到服务器。服务器可以解码此命令尾并采取适当操作。

图7.109显示了使用Web浏览器界面的连接。

![](img/1211a917271e756b4192a7e17be95088_511_0.png)

### 使用HyperTerminal

HyperTerminal接口也称为*Telnet*接口。在这里，用户通过发出Telnet命令并指定IP地址来连接到微控制器系统。这种接口通常是交互式接口，并要求用户在PC上启动和终止连接。

![](img/1211a917271e756b4192a7e17be95088_512_0.png)

### 嵌入式系统发送电子邮件

在这种方法中，微控制器系统使用电子邮件协议发送其数据。外发电子邮件由SMTP处理，而入站邮件由POP、IMAP或HTTP等邮件服务器处理。使用此方法的缺点是，入站邮件可能在输入缓冲区中停留很长时间，直到被用户发现和读取。图7.110显示了使用电子邮件方法的连接。

### 使用自定义应用程序

开发用于网络连接的自定义应用程序提供了高度灵活的接口。然而，此方法的最大缺点是需要在PC和微控制器系统上开发网络软件。自定义开发通常使用两种协议：用户数据报协议（UDP）和TCP。TCP协议用于需要保证数据包传输且每个数据包的传输都被确认的应用程序。丢失的数据包会被重传。另一方面，UDP协议用于高传输速度比数据包安全传输更重要的场景。如果数据包丢失，没有确认和重传。

表7.18比较了TCP和UDP协议。

### 表7.18：比较TCP和UDP协议。

| 特性 | TCP | UDP |
|---|---|---|
| 速度 | 慢。数据包被确认，丢失的数据包被重传 | 快。无确认，无重传 |
| 复杂度 | 高 | 低 |
| 连接性 | 两个设备之间需要连接 | 不需要连接 |
| 数据包传输 | 保证 | 不保证。丢失的数据包不被重传 |
| 数据包开销 | 大 | 小 |

![](img/1211a917271e756b4192a7e17be95088_513_0.png)

图7.111：项目框图。

## 基于以太网的嵌入式控制项目示例

本节描述了使用以太网作为通信介质设计简单基于微控制器的自动化系统。在本项目中，使用基于Web浏览器的通信，其中PC是客户端，微控制器系统是服务器。图7.111显示了项目的框图。项目硬件分为两部分，通过网络集线器或交换机（或用于本地测试的交叉网线）连接；以太网控制器（或服务器）和PC（或客户端）。

以太网控制器由一个微控制器和一个ENC28J60以太网控制器芯片组成。两个LED（LED A和LED B）连接到微控制器的RD0和RD1输出引脚以模拟两个灯。这些LED在PC上启动的标准Web浏览器命令控制下切换。PC上没有软件开发。

### 项目硬件

图7.112显示了项目的电路图。微控制器围绕PIC18F45K22型微控制器芯片设计，运行频率为8 MHz。以太网控制器基于ENC28J60芯片，运行频率为25 MHz。微控制器与以太网芯片之间的接口基于SPI总线协议，其中以太网芯片的SI、SO和SCK引脚连接到微控制器的SPI引脚（PORTC）。以太网控制器芯片在3.3 V下运行，因此，其输出引脚SO在没有电平转换器的情况下无法驱动微控制器输入引脚。在图7.112中，使用74HCT245型缓冲器来提升引脚SO的输出电平。其他低成本芯片，例如74HCT08（与门）、74ACT125（四路三态缓冲器）或其他芯片也可以使用。

ENC28J60芯片的内部模拟电路要求将一个外部电阻从RBIA连接到地。该设备的一些数字逻辑在2.5 V下运行，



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





```
char StrtPage[] =
 "<html><body>\n"
 "<form name="input" method="get"><table align=center width=500 \n bgcolor=Red border=4><tr><td align=center colspan=2><font size=7 \n color=white face="Verdana">LED CONTROL</font></td></tr>\n"
 "<tr><td align=center bgcolor=Blue><input name="TA" type="submit" \n value="TOGGLE LED A"></td><td align=center bgcolor=Green>\n"
 "<input name="TB" type="submit" value="TOGGLE LED B"></td></tr>\n"
 "</table></form></body></html>';
```

系统的连通性可以通过使用 PING 命令从 PC 向以太网控制器发送数据包来检查。如果一切按预期工作，那么 PING 响应应该显示在 PC 屏幕上。要使用 PING 命令，单击“开始”按钮（Windows 7），键入 CMD，然后按回车键。然后输入命令

PING 192.168.1.15

你应该得到类似于以下行的响应：

```
Pinging 192.168.1.15 with 32 bytes of data:
Reply from 192.168.1.15: bytes = 32 time = 12 ms TTL = 128
Reply from 192.168.1.15: bytes = 32 time = 6 ms TTL = 128
Reply from 192.168.1.15: bytes = 32 time = 6 ms TTL = 128
Reply from 192.168.1.15: bytes = 32 time = 6 ms TTL = 128

Ping statistics for 192.168.1.15:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milliseconds:
    Minimum = 6 ms, Maximum = 12 ms, Average = 7 ms
```

系统的操作如下步骤描述：

- 将程序编译并加载到微控制器。将串行以太网板连接到开发板的 PORTC。使用集线器、交换机或路由器将 PC 与串行以太网板连接在一起，或者使用交叉网线进行本地测试。
- 在 PC 上打开 Web 浏览器（例如 Microsoft Internet Explorer 或 Firefox），并通过输入以下 URL 发送 HTTP 请求：http://192.168.1.15
- 收到此请求后，以太网控制器将连同 HTTP 头一起将图 7.117 所示的 HTML 代码发送到 Web 浏览器。Content-Type 字段由浏览器用来告知其接收的文档格式。HTML 标识为 "text/html"，普通文本标识为 "text/plain"。
- Web 浏览器随后显示图 7.118 所示的表单。
- 用户可以通过单击相应的按钮来切换 LED A 或 LED B。假设单击了 LED A 按钮，Web 浏览器将以下命令发送到以太网控制器：

```
GET /?TA=TOGGLE_LED+A
```

同样，如果按下按钮 B，Web 浏览器将以下命令发送到以太网控制器：

```
GET /?TB=TOGGLE_LED+B
```

- 以太网控制器检查接收到的命令（在函数 TCP 内部），并按需要切换 LED A 或 LED B。

## 项目 7.14—使用以太网—基于 UDP 的控制

这是另一个使用嵌入式以太网的项目。在本项目中，使用 UDP 协议在 PC 和微控制器系统之间建立通信。八个 LED 连接到微控制器的 PORTD。使用 Visual Studio Visual Basic 程序（VB.NET）在 PC 上开发了一个图形用户界面（GUI）程序。用户通过单击 GUI 表单的相应部分来指定 PORTD 的哪些位应打开。PC 程序与微控制器系统建立 UDP 通信，并发送关于应打开的 PORTD 位的数据包。微控制器系统使用 UDP 协议接收此数据包，然后打开所需的 PORTD 位。

### 硬件

本项目的电路图与图 7.112 给出的类似，但这里，八个 LED 连接到 PORTD，而不是仅 2 个。

### PC 程序

PC 程序基于 VB.NET。运行程序时，将显示图 7.119 所示的表单。该表单由 8 个文本框（名为 TextBox0 到 TextBox7）和 8 个按钮（名为 Button0 到 Button7）组成。文本框对应连接到微控制器的 LED，它们可以取两个值：ON 或 OFF。单击文本框下方的按钮会将文本框的内容从 ON 切换到 OFF，或从 OFF 切换到 ON。处于 ON 状态时，相应的 LED 亮起。

在选择 PORTD 的哪些位应为 ON 后，用户应单击 CONNECT 按钮与微控制器系统建立 UDP 通信。之后，应单击 SEND 按钮向微控制器系统发送数据包，以便打开所需的 LED。字节数组 PortArray 的元素为 0 或 1，它存储每个单独位的所需状态。UDP 数据包仅包含 1 个字节，即存储在变量 PortValue 中的字节，对应于

![](img/1211a917271e756b4192a7e17be95088_522_0.png)

图 7.119：PC 表单。

要打开的 PORTD 位。函数 ClientSocket.Send 用于将此字节发送到微控制器。

PC 程序清单如图 7.120 所示。

### 微控制器程序

mikroC Pro for PIC

微控制器程序如图 7.121（MIKRO-UDP.C）所示。在程序开始处，定义了串行以太网板与微控制器之间的连接。然后定义了以太网板的 MAC 地址和 UDP 通信中使用的 IP 地址。

本程序使用 UDP，但函数 SPI_Ethernet_UserTCP 必须带有返回语句进行声明，尽管程序中未使用 TCP 协议。

SPI_Ethernet_UserUDP 非常简单。它检查端口号，如果远程端口号无效（即不是 10001），则函数返回。否则，接收到的数据包使用函数 SPI_Ethernet_getByte 存储在数组 Txt 中，并将 Txt[0]（即用户选择对应的字节）的内容发送到 PORTD。

## 项目 7.15—数字信号处理—低通 FIR 数字滤波器项目

数字滤波器在许多数字信号处理应用中非常重要。数字滤波器的理论很复杂，超出了本书的范围。假设

```
Imports System.Net.Sockets
Imports System.Text
Imports System.Threading

Public Class Form1
    Public Text(1) As Byte
    Public PortArray(8) As New UdpClient
    Public ClientSocket

    Public ServerAddress As String = "192.168.1.15" ' Set the IP address of the server
    Public PortNumber As Integer = 10001 ' Set port number
```

```
Private Sub Button0_Click(sender As System.Object, e As System.EventArgs) Handles Button0.Click
    If TextBox0.Text = "OFF" Then
        TextBox0.Text = "ON"
        PortArray(0) = 1
    Else
        TextBox0.Text = "OFF"
        PortArray(0) = 0
    End If
End Sub
```

```
Private Sub Button1_Click(sender As System.Object, e As System.EventArgs) Handles Button1.Click
    If TextBox1.Text = "OFF" Then
        TextBox1.Text = "ON"
        PortArray(1) = 1
    Else
        TextBox1.Text = "OFF"
        PortArray(1) = 0
    End If
End Sub
```

```
Private Sub Button2_Click(sender As System.Object, e As System.EventArgs) Handles Button2.Click
    If TextBox2.Text = "OFF" Then
        TextBox2.Text = "ON"
        PortArray(2) = 1
    Else
        TextBox2.Text = "OFF"
        PortArray(2) = 0
    End If
End Sub
```

```
Private Sub Button3_Click(sender As System.Object, e As System.EventArgs) Handles Button3.Click
    If TextBox3.Text = "OFF" Then
        TextBox3.Text = "ON"
        PortArray(3) = 1
    Else
        TextBox3.Text = "OFF"
        PortArray(3) = 0
    End If
End Sub
```

```
Private Sub Button4_Click(sender As System.Object, e As System.EventArgs) Handles Button4.Click
    If TextBox4.Text = "OFF" Then
        TextBox4.Text = "ON"
        PortArray(4) = 1
    Else
        TextBox4.Text = "OFF"
        PortArray(4) = 0
    End If
End Sub
Private Sub Button5_Click(sender As System.Object, e As System.EventArgs) Handles Button5.Click
    If TextBox5.Text = "OFF" Then
        TextBox5.Text = "ON"
        PortArray(5) = 1
    Else
        TextBox5.Text = "OFF"
        PortArray(5) = 0
    End If
End Sub
Private Sub Button6_Click(sender As System.Object, e As System.EventArgs) Handles Button6.Click
    If TextBox6.Text = "OFF" Then
        TextBox6.Text = "ON"
        PortArray(6) = 1
    Else
        TextBox6.Text = "OFF"
        PortArray(6) = 0
    End If
End Sub
Private Sub Button7_Click(sender As System.Object, e As System.EventArgs) Handles Button7.Click
    If TextBox7.Text = "OFF" Then
        TextBox7.Text = "ON"
        PortArray(7) = 1
    Else
        TextBox7.Text = "OFF"
        PortArray(7) = 0
    End If
End Sub
Private Sub ButtonConnect_Click(sender As System.Object, e As System.EventArgs) Handles ButtonConnect.Click
    ClientSocket.Connect(ServerAddress, PortNumber)
End Sub
Private Sub ButtonSend_Click(sender As System.Object, e As System.EventArgs) Handles ButtonSend.Click
    Dim PortValue As Byte
    PortValue = 0
    For i = 0 To 7
        PortValue = PortValue + PortArray(i) * 2 ^ i
    Next
    Txt(0) = PortValue
    ClientSocket.Send(Txt, 1)
End Sub
```

图 7.120：PC 程序。





```
Private Sub ButtonExit_Click(sender As System.Object, e As System.EventArgs) Handles
ButtonExit.Click
ClientSocket.Close()
End Sub
End Class
```

### 图 7.120（续）

读者对为给定设计规格查找滤波器系数以及各种数字滤波器结构有足够的了解。有许多关于数字滤波器理论的书籍和参考资料可能会有所帮助。

在本项目中，我们将设计一个具有以下规格的低通 FIR 型数字滤波器：

| 窗函数类型 | 无窗函数 |
| :--- | :--- |
| 截止频率 | 50 Hz |
| 采样频率 | 1000 Hz |
| 滤波器阶数 | 10（11 个抽头） |

项目的框图如图 7.122 所示。在本项目中，使用了 Velleman PCSGU250（图 7.123）。这是一个可用作频率发生器、示波器、瞬态记录仪、频谱分析仪和频率绘图仪（伯德图绘图仪）的设备。

由 PCSGU250 生成的模拟信号施加到微控制器的一个模拟通道上。滤波后的信号通过 DAC 芯片转换为模拟信号，然后馈送到 PCSGU250 以绘制频率响应。

## 滤波器结构

有许多软件包可用于查找滤波器系数。在本书中，使用了非常流行的 ScopeFIR 程序。

使用 ScopeFIR 程序查找滤波器参数的步骤如下：

- 启动程序。
- 选择滤波器类型为低通、Windowed Sinc、11 个抽头、采样频率 100 Hz 和截止频率 50 Hz 来创建新项目（图 7.124）。
- 单击 Design 设计滤波器。程序将显示待设计滤波器的频率响应、滤波器系数和冲激响应。图 7.125 显示频率响应，图 7.126 显示所需的滤波器系数。

## UDP 以太网控制项目

本项目展示了如何在基于微控制器的项目中使用以太网。在本项目中，将串行以太网板（www.mikroe.com）连接到 EasyPIC V7 开发板。

该项目使用 UDP 方法在 PC 和微控制器系统之间建立基于以太网的通信。

PC 是客户端，微控制器系统是服务器。PC 程序使用 Visual Studio 和 Visual Basic 编程语言（VB.NET）编写。PC 以 UDP 数据包的形式向微控制器系统发送数据包。

8 个 LED 连接到 PORTD。用户通过 GUI 类型窗口交互式输入要打开的 LED。然后通过 UDP 将此消息传递到微控制器系统，微控制器随即打开所需的 LED。

本项目使用端口 10001 和 IP 地址 192.168.1.15。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC-UDP.C

```
// ************************************************************************/
// Ethernet NIC interface definitions
//
// Ethernet SPI Ethernet_Rst at RC0_bit;
sfbit SPI_Ethernet_CS at RC1_bit;
sfbit SPI_Ethernet_Rst_Direction at TRISC0_bit;
sfbit SPI_Ethernet_CS_Direction at TRISC1_bit;
//
// Define Serial Ethernet Board MAC Address, and IP address to be used for the communication
unsigned char MACaddr[6] = {0x00, 0x14, 0xA5, 0x76, 0x19, 0x3f};
unsigned char IPaddr[4] = {192,168,1,15};
unsigned char getRequest[10];
typedef struct
{
unsigned canCloseTCP:1;
unsigned lcdBroadcast:1;
}TethPktFlags;
//
// TCP routine. This is where the user request to toggle LED A or LED B are processed
//
//
unsigned int SPI_Ethernet_UserTCP(unsigned char *remoteHost,
unsigned int remotePort, unsigned int localPort,
unsigned int reqLength, TethPktFlags *flags)
{
    return (0);
}

// UDP routine. Must be declared even though it is used
// unsigned int SPI_Ethernet_UDPUser(uint16_t remoteHost,
                                    unsigned int remotePort, unsigned int localPort,
                                    unsigned int req_length, TEthPktFlags *flags)
{
    char Tx[10];
    char len=0;

    if(desport != 10001)return(0);    // Check that correct port is used
    while(reqlength--)
    {
        Tx[len++] = SPI_Ethernet_getByte();    // Extract the received bytes
    }

    PORTD = Tx[0];    // Turn ON required LEDs
    return;
}

// Start of MAIN program
// void main()
{
    ANSELC = 0;    // Configure PORTC as digital
    ANSELD = 0;    // Configure PORTD as digital
    TRISD = 0;    // Configure PORTD as output
    PORTD = 0;    // Clear PORTD to start with

    SPI1_Init();    // Initialize SPI module
    SPI_Ethernet_Init(MACAddr, IPAddr, 0x01);    // Initialize Ethernet module

    while(1)    // Do forever
    {
        SPI_Ethernet_doPacket();    // Process next received packet
    }
}
```

图 7.121：mikroC Pro for PIC 程序。

### 图 7.121（续）

滤波器系数为

- h[0] = h[10] = 0.0681
- h[1] = h[9] = 0.0810
- h[2] = h[8] = 0.0918
- h[3] = h[7] = 0.1001
- h[4] = h[6] = 0.1052
- h[5] = 0.1070

滤波器结构如图 7.127 所示。

## 硬件

项目的电路图如图 7.128 所示。MCP4921 12 位串行 DAC 芯片由 SPI 总线控制，用于 DAC。

## 项目 PDL

项目 PDL 如图 7.129 所示。

![](img/1211a917271e756b4192a7e17be95088_528_0.png)

![](img/1211a917271e756b4192a7e17be95088_528_1.png)

![](img/1211a917271e756b4192a7e17be95088_529_0.png)

图 7.124：ScopeFIR 滤波器设计程序。

![](img/1211a917271e756b4192a7e17be95088_529_1.png)

图 7.125：滤波器的频率响应。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.130（MIKROC-FIR.C）所示。在程序开始时，定义了 D/A 转换器芯片选择引脚连接。然后将 11 个滤波器系数存储在名为 h 的浮点数组中：

```
float h[N] = { 0.0681, 0.0810, 0.0918, 0.1001, 0.1052, 0.1070, 0.1052, 0.1001, 0.0918, 0.0810, 0.0681};
```

| 系数 |
| --- |
| 0.068146550155253907 |
| 0.081014025735235917 |
| 0.091886195306041848 |
| 0.100138842939668960 |
| 0.105922219467975030 |
| 0.107044350667617030 |
| 0.105922219467975030 |
| 0.100138842939668960 |
| 0.091886195306041848 |
| 0.081014025735235917 |
| 0.068146550155253907 |

图 7.126：滤波器系数。

![](img/1211a917271e756b4192a7e17be95088_530_0.png)

图 7.127：第 10 阶（11 抽头）FIR 滤波器结构。

![](img/1211a917271e756b4192a7e17be95088_531_0.png)

图 7.128：项目电路图。

```
BEGIN/MAIN
Configure the D/A chip select pin
Store filter coefficients in an array
Configure PORT C and PORTE as digital
Configure PORTC and PORTE as analog input
Initialize the SPI library
Initialize A/D converter module
Initialize Timer 1 for 1ms interrupts
Wait for Timer 0 interrupt (TMR)
END/MAIN
```

```
BEGIN/TMR
Get a new signal sample
Calculate the output sample
Send the output sample to the D/A converter
Delay the input signals by one sample time
Clear Timer 0 interrupt flag
END/TMR
```

图 7.129：项目 PDL。

## 有限脉冲响应滤波器设计

本项目展示了如何设计 FIR 型数字滤波器。

模拟正弦波信号馈送到微控制器的 AN0 (RA0) 模拟输入。D/A 转换器通过 SPI 总线连接到微控制器，以便滤波后的信号以模拟形式存在，并可使用频率绘图仪进行绘制。

在本示例中，设计了一个具有以下规格的低通滤波器：

- 滤波器类型：无窗函数
- 采样频率：1000 Hz
- 通带上限频率：50 Hz
- 滤波器阶数：10（11 个抽头）

FIR 滤波器系数使用 ScopeFIR 软件包获得。

滤波器响应使用 Velleman PCSGU250 型示波器 + 频率发生器 + 频率绘图仪设备进行绘制。

本项目使用 PIC18F45K22 微控制器。外部时钟由 8 MHz 晶体提供，但在内部使用 PLL 将时钟频率提高到 32 MHz（这是在编程过程中通过启用 4xPLL 并在“项目 -> 编辑项目”窗口中将时钟频率设置为 32 MHz 完成的）。

使用的 D/A 转换器是基于 SPI 总线的 MCP4921 转换器，具有 12 位分辨率，使用 +5 V 参考电压工作。

微控制器与 D/A 转换器之间的连接如下：

- 作者：Dogan Ibrahim
- 日期：2013 年 10 月
- 文件：MIKROC-FIR.C

```
// DAC module connections
sbit Chip_Select at LATE0_bit;
sbit Chip_Select_Direction at TRISE0_bit;
// End DAC module connections

#define N 10                // Filter order=10, having 11 taps

float Sample_xn, yn, x[N];
unsigned ADC;
unsigned char temp;
unsigned int DAC;
float h[N+1] = {0.0681, 0.0810, 0.0918, 0.1001, 0.1052, 0.1070, 0.1052, 0.1001, 0.0918, 0.0810,
                0.0681};
//
// Timer 1 interrupt service routine. The program jumps here every 1000us (the sampling
```

图 7.130：mikroC Pro for PIC 程序。





```c
// frequency is 1 kHz, i.e. Period = 1ms = 1000us). Here, a new output is calculated and sent
// to the D/A converter
//
void interrupt()
{
unsigned char j;
//
TMR0L = 6; // Re-load TMR0
ADC = ADC_Get_Sample(0); // Get new input Sample from AN0
x[0]=ADC;
yn = 0.0;
//
// Calculate a new output yn
//
for(i = 0; i <= N; i++)
{
yn = yn + h[i]*x[i];
}
//
// Output the new Sample via the D/A converter
//
DAC = yn;
Chip_Select = 0; // Select DAC chip
//
// Send High Byte
temp = (DAC >> 8) & 0x0F; // Store DAC[11..8] to temp[3..0]
temp |= 0x30; // Define D/A setting
SPI1_Write(temp); // Send high byte via SPI
//
// Send Low Byte
temp = DAC; // Store DAC[7..0] to temp[7..0]
SPI1_Write(temp); // Send low byte to SPI
Chip_Select = 1; // Deselect D/A converter chip
//
// Shift the input samples for the delay action
//
for(i = 0; i < N; i++)
{
x[N-i] = x[N-1-i];
}
//
// Re-enable Timer 0 interrupts
//
INTCON.TMR0IF = 0; // Clear Timer 0 interrupt flag
}
//***********************************************************************
// MAIN PROGRAM ***********************************************************************
// Start of MAIN program. In the main program the I/O ports are configured, SPI bus
// library is initialized, and the A/D converter module library is initialized. In addition,
// Timer 0 is configured to interrupt at every one millisecond and interrupts are enabled.
//
void main()
{
    TRISA0_bit = 1;       // AN0 (RA0) is input
    ANSEL0 = 0;           // AN0 is digital I/O
    ANSELA = 0;           // RA0 is analog I/O
    Chip_Select_Direction = 0; // Configuration CS pin as output
    Chip_Select = 1;      // Disable D/A converter
    SPI1_Init();          // Initialize SPI1
    ADC_Init();           // Initialize A/D converter
}
//
// Configure Timer 0 for 1000us (1ms) interrupts
//
T0CON = 0x44;           // Disable TMR0, 8-bit, prescaler-32
INTCON.TMR0IF = 0;        // Clear Timer 0 interrupt flag
INTCON.TMR0IE = 1;        // Enable Timer 0 interrupts
TMR0L = 6;                // Load TMR0
T0CON.TMR0ON = 1;         // Enable Timer 0
INTCON.GIE = 1;           // Enable global interrupts
for(;;)                   // Wait for Timer 0 interrupts
{
}
}
```

图 7.130
续

图 7.130 续

在主程序中，模拟输入 AN0（通道 0，或引脚 RA0）被配置为模拟输入，D/A 转换器被禁用，SPI 库和 A/D 转换器模块被初始化。随后，Timer 0 被配置为在每次采样时间（1000 µs）时产生中断。

时钟频率为 32 MHz 时，时钟周期为 0.03125 µs（注意，实际晶振频率为 8 MHz，但内部 PLL 模块用于将外部时钟频率乘以 4，从而得到 32 MHz 的工作时钟频率。这是通过在对微控制器进行编程之前，在 Project → Edit Project 窗口中启用 4xPLL 选项来完成的。此外，在该窗口中还应将振荡器频率选择为 32 MHz）。由于指令周期时间为四个时钟周期，实际定时器时钟频率为 8 MHz，即实际定时器时钟周期为 0.125 µs。定时器分频器设置为 32，使定时器寄存器 TMR0L 的值为 6。因此，当 Timer 0 被加载为 6 并且定时器和全局中断被启用时，定时器将每毫秒产生一次中断，程序将跳转到程序员声明的 ISR：

```
TMR0L = 256 - Delay/(Clock period x prescaler value)
```

或，

```
TMR0L = 256 - 1000 µs/(0.125 µs x 32) = 6
```

主程序随后进入循环并等待定时器中断发生。数字滤波操作在每毫秒进入一次的定时器 ISR 内部执行。这里，通过调用带通道号 0 的函数 ADC_Get_Sample 从模拟通道 AN0 获取一个新的输入样本，并计算输出样本。

程序随后将输出样本发送到 D/A 转换器。D/A 转换器宽度为 12 位，高半字节（位 8–11）先发送，随后是低字节（位 0–7）。函数 SPI1_Write 通过 SPI 总线将数据发送到 D/A 转换器。请注意，PIC18F45K22 微控制器支持两个 SPI 总线 I/O 引脚，在本项目中仅使用第一个 SPI 总线。这就是为什么 SPI 语句以数字 1 结尾的原因。以下语句用于将处理后的数据发送到 D/A 转换器：

```
Chip_Select = 0;    // Enable DAC chip
// Send High Byte
temp = (DAC >> 8) & 0x0F;    // Store DAC[11...8] to temp[3...0]
temp |= 0x30;    // Define D/A setting
SPI1_Write(temp);    // Send high byte via SPI
// Send Low Byte
temp = DAC;    // Store DAC[7...0] to temp[7...0]
SPI1_Write(temp);    // Send low byte via SPI
Chip_Select = 1;    // Disable D/A chip
```

随后使用以下代码将输入样本移位（延迟）一个采样时间：

```
for(i = 0; i < N; i++)
{
x[N-i] = x[N - i - 1];
}
```

在退出 ISR 之前，定时器中断标志 TMR0IF 被清除，以便处理器可以接受进一步的定时器中断。

请注意，设计中使用的 A/D 和 D/A 转换器为单极性（仅接受正电压），因此有必要将直流电平引入输入信号以将其上移，使其始终为正。这是通过单击 PCSGU250 屏幕右下角的 Offset 按钮来完成的。

此外，如果输入信号非常小（如低通滤波器的阻带中可能出现的情况），PCSGU250 设备在阻带中将无法给出准确的图表。

## 项目 7.16—汽车项目—局部互连网络总线项目

局部互连网络（LIN）是为汽车工业开发的一种串行网络协议。CAN 总线在汽车的每个电子元件中实现成本过高，因此出现了对廉价串行网络的需求。

![](img/1211a917271e756b4192a7e17be95088_536_0.png)

图 7.131：带有一个主节点和三个从节点的 LIN 总线。

LIN 总线是一种低成本串行协议，可以轻松在具有 UART 模块的微控制器上实现。总线由一个主节点和通常多达 16 个从节点组成。所有消息均由带有标识符的主节点发起。标识符匹配的从节点会回复该消息。由于这种双向通信，总线上不会发生冲突。在典型应用中，主节点是请求信息或向从节点发送命令的微控制器。从节点通常是响应主节点发送命令的传感器或执行器。

与 CAN 总线相比，LIN 总线具有以下优点和缺点：

- LIN 总线的最大数据速率为 19,200 bps，而 CAN 总线速度快得多，最高可达 1 Mbps。
- LIN 总线限制为 16 个节点（1 个主节点和最多 15 个从节点）。CAN 总线最多可有 128 个节点。
- LIN 总线是单线总线（加上底盘），而 CAN 总线是双线总线。
- LIN 总线的实现成本远低于 CAN 总线。

LIN 总线长度可达 40 m，通常用于车辆的以下部件：

- 车门、中央锁系统、后视镜。
- 车辆光传感器、天窗、灯光控制。
- 座椅加热器、占用传感器、座椅电机。
- 小型发动机控制，例如定速巡航、雨刷器、转向灯、空调控制、小型电机、传感器、方向盘。

图 7.131 显示了一个带有一个主节点和三个从节点的典型 LIN 总线实现。

## LIN 协议

LIN 协议可以用任何支持 UART 模块的微控制器实现。该协议由帧组成，每个帧包含两部分：报头和响应。该协议包含以下字段（图 7.132）：

![](img/1211a917271e756b4192a7e17be95088_537_0.png)

图 7.132：LIN 协议。

- 同步中断，
- 同步字段，
- 标识符字段，
- 数据字段，
- 校验和字段。

除同步中断外，每个字节均以标准串行格式发送（或接收），包含一个起始位、八个数据位和一个停止位。

同步中断：同步中断始终由主节点发起，表示帧的开始。它由一个起始位、至少 13 个 0 位，随后是一个停止位来标识。

同步字段：该字段由主节点作为同步分隔符发送，允许从节点同步。发送的数据为一个起始位、八个对应十六进制数 0x55（位模式 01010101）的数据位，以及一个停止位。

标识符字段：该字节由主节点发送，包含一个起始位、八个标识符位和一个停止位，格式如下：

- 位 0 到 3—LIN ID，
- 位 4 和 5—数据长度，
- 位 6 和 7—奇偶性。

| ID0 | ID1 | ID2 | ID3 | ID4 | ID5 | P0 | P1 |
|-----|-----|-----|-----|-----|-----|----|----|

LIN ID 位（ID0 到 ID3）表示帧响应部分中应响应的从节点的标识符。





The Data Length bits specify the number of bytes in the Data Field:

| ID5 | ID4 | 字节数 |
|---|---|---|
| 0 | 0 | 2 |
| 0 | 1 | 2 |
| 1 | 0 | 4 |
| 1 | 1 | 8 |

The last 2 bits of the identifier Field are parity bits that are used to detect possible errors (there is no error correction). The parity is calculated using the following algorithm:

```
P0 = ID0 ⊕ ID1 ⊕ ID2 ⊕ ID4
P1 = ID1 ⊕ ID3 ⊕ ID4 ⊕ ID5
```

Identifiers in the range 0x00 to 0x3B are known as Unconditional frame identifiers, and there is only one sender of these frames. The identifiers, known as Command Frame Identifiers and having codes 0x60, 0x3C, and 0x3D are known as Diagnostic Frames and are reserved for diagnostic purposes. The Command Frame with the first byte set to 0x00 is used to put all slaves into the Sleep mode.

Data Field: The Data Field can contain 2, 4, or 8 bytes, each having one start bit, eight data bits, and one stop bit.

Checksum Field: This is the last byte in a frame. This byte contains the inverted modulo – 256 sum of all bytes within the Data Field. The sum is calculated by adding all data bytes with any carry bits and then inverting the answer (the property of inverted modulo- 256 sum is that if the resultant number is added to the sum of all data bytes, the result will be 0xFF). For example, 0xFF + 0x01 = 0x01 and not 0x00.

## 项目描述

In this project, a master and a slave node are used. The slave node is connected to a temperature sensor. Temperature readings are sent to the master on request and are displayed on a LCD connected to the master.

Figure 7.133 shows the block diagram of the project.

![](img/1211a917271e756b4192a7e17be95088_539_0.png)

Figure 7.133: Block Diagram of the Project.

## 项目硬件

The circuit diagram of the project is shown in Figure 7.134. The MCP 201 LIN bus transceiver chip is used for the LIN bus to microcontroller interface. An LM35DZ-type temperature sensor is connected to the slave node.

The MCP 201 chip has the following features:

- Support up to 19,200 bps communication speed;
- Six- to 18-V supply voltage;
- Eight-pin DIL housing;
- Standard UART interface;
- Internal pull-up resistor and diode;
- A 40-mA current drive;
- Short-circuit current limit;
- Internal 5 V, 50-mA regulator.

![](img/1211a917271e756b4192a7e17be95088_539_1.png)

Figure 7.134: Circuit Diagram of the Project.

The MCP 201 provides half-duplex, bidirectional communications interface between a microcontroller and the LIN bus. The device translates the microcontroller logic levels to LIN logic, and vice versa.

The MCP 201 has the following pin definitions:

- Pin 1, RXD: Receive data output.
- Pin 2, CS/WAKE: Chip select (logic 1 to activate chip).
- Pin 3, VREG: +5-V output.
- Pin 4, TXD: Transmit data output.
- Pin 5, VSS: Ground.
- Pin 6, LIN: Lin bus connection.
- Pin 7, VBAT: 6- to 18-V input.
- Pin 8, FAULT: Fault detect output.

Two EasyPIC V7 development boards and two mikroElektronika LIN Bus Boards were used in the project development. These LIN Bus boards (Figure 7.135) have the following features:

- Baud rates up to 19,200 bps;
- Supply voltage 6–18 V;
- Conforming to LIN bus standards;
- Compatible with mikroC Pro for PIC compiler;
- Compatible with the EasyPIC V7 development board.

![](img/1211a917271e756b4192a7e17be95088_540_0.png)

Figure 7.135: mikroElektronika LIN Bus Board.

If you are using the LIN Bus board together with the EasyPIC V7 development board, then plug in the board to PORTC connector at the edge of the development board and set the following jumpers on both the MASTER and the SLAVE boards (these jumper settings connect the UART pins RC6 and RC7 to the board. Also, the CS is connected to the RC2 pin of the microcontroller);

- Set DIL switch SW1 1, 4, and 7 ON.
- Leave J1 on the MASTER node.
- Remove J1 from the SLAVE node.
- Apply an external 6- to 18-V DC supply to the VBAT connectors.
- Establish the LIN bus between the MASTER and SLAVE by connecting LIN and GND connectors of both boards together.

## 项目 PDL

The project PDL is shown in Figure 7.136.

## 项目程序

### mikroC Pro for PIC
### MASTER 节点

The mikroC Pro for the PIC program listing of the MASTER node is shown in Figure 7.137 (MIKROC-LINMSTR.C). At the beginning of the program, the connections between the LCD and the microcontroller are defined. Also, the CS connection of the MCP 201 chip is defined as pin RC2 of the microcontroller. Symbols SYNCH_FIELD, SLAVE_NODE, and No_Of_Bytes are assigned values.

Inside the main program, PORTB and PORTC are configured as digital, MCP 201 chip is disabled, LCD is initialized, and message “LIN BUS PROJECT” is displayed for 2 s. The remainder of the program is executed in an endless loop, formed using a while statement. Inside this loop, the HEADER is sent to the LIN bus using function Send_Header, response is received from the slave using function Get_Response, and the received data (temperature in this project) are displayed on the LCD.

## Send_Header 函数

This function sends the BREAK sequence, SYNCH_FIELD, and the IDENT FIELD. The BREAK sequence is accomplished by forcing the UART to generate a frame error (i.e. the

```
MASTER:
Main Program

BEGIN
Define connections between the LCD and microcontroller
Configure PORTB and PORTC as digital
Initialize LCD
Send a message to the LCD
Initialize UART
DO FOREVER
    CALL Send_Header
    CALL Get_Response
    Clear LCD
    Display temperature
    Wait 1 second
ENDDO

END

BEGIN/Send_Header
Send BREAK sequence
Send SYNCH FIELD
Send IDENT FIELD
END/Send_Header

BEGIN/Get_Response
Get response bytes from the slave
END/Get_Response
```

```
SLAVE:
Main Program

BEGIN
Define connections between the LCD and microcontroller
Configure RA0 as analog and PORTC as digital
Initialize UART
DO FOREVER
    Wait for BREAK sequence
    Get SYNC FIELD
    Get IDENT FIELD
    Enter
    Fetch the request
    If the request is for this node
        Read temperature from channel 0
        Send data to MASTER over the LIN bus
        CALL Calc_Checksum
        Send Checksum to MASTER over the LIN bus
    ENDIF
ENDDO

END
```

```
Begin/Calc_Checksum
Add all data bytes including carry bit
Invert the sum
Return the sum to the caller
END/Calc_Checksum
```

## LIN 总线控制项目

This project shows how to use the Automotive LIN bus in microcontroller projects.

In this project 2 LIN bus nodes, named MASTER and SLAVE communicate with each other at 9600 bps over the LIN BUS.

An LCD is connected to the MASTER node. An LM35DZ type temperature sensor is connected to the SLAVE node. The MASTER node requests the temperature every second from the SLAVE node. The SLAVE node reads the temperature and sends to the MASTER node which then displays on the LCD.

This project is based on the EasyPIC V7 development board and the mikroElektronika LIN bus boards. Two development boards are used, one as the MASTER, the other one as the SLAVE. LIN bus boards are attached to PORT C of each development board and the two boards are connected to each other with two cables (LIN bus and ground). The CS pins of the LIN bus boards are connected to RC2 pin of the microcontroller.

There is one MASTER and one SLAVE in this project.

This is the MASTER node program. The program works with 8 MHz clock (clock PLL is disabled)

Author: Dogan Ibrahim
Date: October, 2013
File: MIKROC-LINMSTR.C

```
/* LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define MCP201_CS PORTC.RC2
#define SYNCH_FIELD 0x55
#define SLAVE_NODE_ID 0x01
#define No_Of_Bytes 2
//
// This function sends HEADER to the SLAVE. The Header consists of:
// SYNCH BREAK, SYNCH FIELD, IDENT FIELD
```

Figure 7.137: mikroC Pro for PIC MASTER Program.





```c
// void Send_Header()
{
  bit P0, P1, ID0, ID1, ID2, ID3, ID4, ID5;
  unsigned char IDENT_FIELD, temp, Cnt, c;
//
// Enable BREAK sequence
//
  TXSTA1.TXEN = 1;       // Set TXEN bit
  TXSTA1.SENDB = 1;      // Set SENDB bit
  TXREG1 = 0x00;         // send dummy data to start the sequence
  Uart1_Write(SYNC_FIELD); // Send SYNC FIELD character
//
// The Node Identifier is set to 1, and number of bytes is 2. Thus, the IDENT FIELD has the
// format P1 P0 0000 001. Find parity bits P1 and P0 and add to the IDENT field
if(No_Of_Bytes == 2)      // No of bytes
  Cnt = 0;
else if(No_Of_Bytes == 4) // 2-bit field for the number of bytes
  Cnt = 2;
else if(No_Of_Bytes == 8) // Cnt is 0, 2 or 3 depending on byte count
  Cnt = 3;
//
  IDENT_FIELD = SLAVE_NODE_ID;
  Cnt <<= 4;
  IDENT_FIELD = Cnt | IDENT_FIELD;   // Add No of Bytes to IDENT field
  ID0 = IDENT_FIELD.F0;             // Bit 0
  ID1 = IDENT_FIELD.F1;             // Bit 1
  ID2 = IDENT_FIELD.F2;             // Bit 2
  ID3 = IDENT_FIELD.F3;             // Bit 3
  ID4 = IDENT_FIELD.F4;             // Bit 4
  ID5 = IDENT_FIELD.F5;             // Bit 5
  P0 = ID0 ^ ID1 ^ ID2 ^ ID4;       // Find P0
  P1 = ID0 ^ ID3 ^ ID4 ^ ID5;       // Find P1
  temp = 0;
  temp = P1 | P0;
  temp = temp << 6;
  IDENT_FIELD = IDENT_FIELD | temp; // Add the parity bits to IDENT field
  while(Uart1.Tx_Idle == 0);        // Wait until ready
  Uart1_Write(IDENT_FIELD);         // Send IDENT_FIELD
}
```

```c
// This function reads data from the SLAVE node. The last byte received is the Checksum
//
void Get_Response(unsigned char c[])
{
  unsigned char i, Checksum;
```

## 图 7.137（续）

```c
for(i = 0; i < No_Of_Bytes; i++)		// Do to read all data
{
    while(Uart1_Data_Ready() == 0);	// Wait until UART1 is ready
    c[i] = Uart1_Read();		// get data from UART
}
c[i] = 0x0;				// Insert NULL terminator
while(Uart1_Data_Ready() == 0);	// Wait until UART has data
Checksum = Uart1_Read();		// Read the Checksum
}
```

```c
// Start of MAIN program
//
void main()
{
    unsigned char Txt[3];

    ANSELB = 0;			// Configure PORTB as digital
    ANSELC = 0;			// Configure PORTC as digital
    MCP201_CS = 0;		// Disable MCP201 to start with
    TRISC.RC2 = 0;		// Configure RC2 as output

    Lcd_Init();			// Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF);	// LCD cursor OFF
    Lcd_Cmd(_LCD_CLEAR);		// Clear LCD
    Lcd_Out(1,1,"LIN BUS PROJECT");	// Write message on row 1
    Delay_ms(2000);		// Wait to see the message

    Uart1_Init(9600);		// Set UART baud rate to 9600bps
    MCP201_CS = 1;		// Activate MCP201

    while(1)			// Do FOREVER
    {
        Send_Header();		// Send LIN bus Header over the LIN bus
        Get_Response(Txt);		// Get Response from the SLAVE
        Lcd_Cmd(_LCD_CLEAR);	// Clear LCD
        Lcd_Out(2,1,Txt);		// Display data (temperature)
        Delay_ms(1000);		// Wait 1 s
    }
}
```

## 图 7.137（续）

未在预期时间接收到停止位的情况)。生成 BREAK 序列基本有两种方法：

- 1. 通过在引脚 RC6 上发送逻辑 0（起始位），并将线路保持低电平至少 13 个位时间，然后发送停止位。例如，如果波特率为 9600 bps，则 13 个位大约需要 1.3 ms。以下语句将生成 BREAK 序列：

```c
PORTC.RC6 = 0; // Send START bit
Delay_ms(2); // Wait for 2 ms
PORTC.RC6 = 1; // send STOP bit
```

- 2. 或者，我们可以强制 UART 模块发送 BREAK 序列。大多数 PIC18F 系列微控制器中扩展的 UART 支持发送 BREAK 序列。以下语句强制 UART 发送 BREAK 序列：

```c
TXSTA1.TXEN = 1; // Set TXEN bit
TXSTA1.SENDB = 1; // Set send-break (SENDB) bit
TXREG1 = 0x0; // Send dummy data to start the sequence
```

发送 BREAK 序列后，SYNCH_FIELD 字符 (0x55) 通过总线发送到从设备。接下来，通过组合从节点标识符、预期的数据字节数以及奇偶位 P1 和 P0 来形成 IDENT 字段，P1 和 P0 通过对相应位进行异或运算得到。

## Get_Response 函数

此函数从从设备读取数据字节，包括校验和字节。虽然接收了校验和，但为简单起见在此不进行验证。程序最终在 LCD 上显示温度。上述过程每秒重复一次。

## SLAVE 节点

SLAVE 节点的 mikroC Pro for PIC 程序清单如图 7.138 (MIKROC-LINSLAVE.C) 所示。在主程序开始时，PORTC 配置为数字输入，RA0 配置为模拟输入。UART 初始化为 9600 bps，并激活 MCP 201 芯片。程序的其余部分在使用 while 语句形成的无限循环中执行。在该循环内，程序等待直到接收到 BREAK 序列。检测 BREAK 序列有几种方法：

- 1. 在检测到起始位时启动定时器，在检测到停止位时停止定时器。如果定时器值等于或大于 13 个位时间（9600 bps 时为 1.3 ms），则假定已接收并终止 BREAK 序列。

- 2. 查找起始位，然后查找停止位，并假定在接收到停止位时 BREAK 序列终止。由于从设备等待时总线上唯一的通信是 BREAK 序列，这可能是检测 BREAK 序列最简单的方法。

- 3. 通过检查 UART 的帧错误位 (RCSTA1.FERR)。

## LIN 总线控制项目

本项目展示了如何在微控制器项目中使用汽车 LIN 总线。

在本项目中，名为 MASTER 和 SLAVE 的两个 LIN 总线节点以 9600 bps 通过 LIN 总线相互通信。

LCD 连接到 MASTER 节点。LM35DZ 类型温度传感器连接到 SLAVE 节点。MASTER 节点每秒从 SLAVE 节点请求一次温度。SLAVE 节点读取温度并发送到 MASTER 节点，MASTER 节点随后在 LCD 上显示。

本项目基于 easyPIC V7 开发板和 mikroElektronika LIN 总线板。使用了两个开发板，一个作为 MASTER，另一个作为 SLAVE。LIN 总线板连接到每个开发板的 PORTC，两个开发板通过两根电缆（LIN 总线和地）相互连接。LIN 总线板的 CS 引脚连接到微控制器的 RC2 引脚。

本项目中有一个 MASTER 和一个 SLAVE。

这是 SLAVE 节点程序。该程序使用 8MHz 时钟（时钟 PLL 已禁用）

作者：Dogan Ibrahim 日期：2013 年 10 月 文件：MIKROC-LINSLAVE.C

```c
#define MCP201_CS PORTC.RC2 // MCP201 CS bit
#define SLAVE_NODE_ID 0x01 // Our Identifier
#define SYNCH_FIELD 0x55 // SYNCH FIELD
//
// This function waits if UART is busy and then writes a character
//
void Write_Uart(unsigned char c)
{
    while(Uart_Tx_Idle() == 0); // Wait if UART is busy
    Uart_Write(c); // Write the character
}
//
// This function checks if a character is ready in UART and then reads it
//
unsigned char Read_Uart()
{
    unsigned char c;
    while(Uart_Data_Ready() == 0); // Wait to receive from the MASTER
    c = Uart_Read();
    return c;
}
```

### 图 7.138: mikroC Pro for PIC 从设备程序。

```c
}
//
// This function calculates the Checksum byte and returns to the calling program.
// The Checksum is calculated by adding all the data bytes (including carry bit)
// and then inverting the result
unsigned char Calc_Checksum(unsigned char N, unsigned char c[])
{
    unsigned char i, Checksum = 0;

    for(i = 0; i < N; i++)
    {
        Checksum = Checksum + c[i] - '0';    // Add data bytes (not ASCII)
        if(Checksum > 255)Checksum++;
    }    // Add carry (if any)
    Checksum = ~Checksum;    // invert the data
    return Checksum;
}
```

```c
// Start of MAIN program
//
void main()
{
    unsigned char c, i, Checksum, No_Of_Bytes, ID, MVID, Txt[7];
    unsigned int temp, mv;

    ANSELA = 1;    // RA0 is analog
    ANSELC = 0;    // Configure PORTC as digital
    TRISA.RA0 = 1;    // RA0 is input
    MCP201_CS = 0;    // Disable MCP201
    TRISC.RC2 = 0;    // Configure RC2 as output

    Uart1_Init(9600);    // Set UART baud rate to 9600 bps
    Delay_ms(100);    // Wait until UART is settled
    MCP201_CS = 1;    // Activate MCP201
```

```c
// START OF LOOP
//
while(1)    // Do FOREVER
{
    //
    // Wait to receive the BREAK sequence. The BREAK sequence is identified when Framing
    // error occurs
    //
    TRISC.RC7 = 1;    // Configure RC7 as input
    while(PORTC.RC7 == 1);    // Wait for START bit
```





```c
while(PORTC.RC7 == 0); // Wait for STOP bit
//
// Receive the SYNCH_FIELD byte
//
c = Read_Uart(); // Read a character
if(c == SYNCH_FIELD) // If SYNCH FIELD
{
    ID = Read_Uart(); // Read the IDENT FIELD
    MYID = ID & 0x0F; // Extract ID nibble
    if(MYID == SLAVE_NODE_ID) // If this node is requested
    {
        No_Of_Bytes = ID & 0x30; // Extract No Of Bytes to send
        No_Of_Bytes = No_Of_Bytes >> 4;
        if(No_Of_Bytes == 1 || No_Of_Bytes == 1)
        No_Of_Bytes = 2;
        if(No_Of_Bytes == 2)
        No_Of_Bytes = 4;
        if(No_Of_Bytes == 4)
        No_Of_Bytes = 8;
        if(No_Of_Bytes == 8)
        No_Of_Bytes = 8;
        temp = ADC_READ(0); // Read the analog temperature
        mV = temp*5; // In millivolts (approximate)
        mV = mV / 10; // Temperature in Degrees C
        IntToStr(mV, Txt); // Convert to string
        Ltrim(Txt); // Remove leading spaces
        for(i = 0; i < No_Of_Bytes; i++) // Do for all requested bytes
        {
            Write_Uart(Txt[i]); // Send temperature to MASTER
        }
        Checksum = Calc_Checksum(No_Of_Bytes, Txt); // Calculate the Checksum
        Write_Uart(Checksum); // Send the Checksum byte
    }
}
```

图 7.138（续）

在这个程序中，选项 2 用于检测 BREAK 序列的结束：

```
TRISC.RC7 = 1; // Configure RC7 as input
while(PORTC.RC7 == 1); // Wait for START bit
while(PORTC.RC7 == 0); // Wait for STOP bit
```

程序随后读取一个字节，并检查以确保接收到的字节确实是 SYNCH 字节（0x55）。然后，读取 IDENT 字段，程序提取 ID 以检查请求是否针对此节点。如果是，则从微控制器的模拟通道 0（RA0，AN0）读取温度，将其转换为字符串，并通过 LIN 总线发送到主节点设备。最后，计算并通过总线发送校验和。虽然发送了校验和，但为了简单起见，主节点不对其进行验证。程序随后等待下一个请求。

## 项目 7.17—汽车项目—CAN 总线项目

CAN 是由博世（德国一家电气设备制造商）在 20 世纪 80 年代初开发的串行总线通信协议。此后，CAN 在 ISO-11898 和 ISO-11519 中被标准化，确立了其作为汽车行业车载网络标准协议的地位。CAN 定义了传感器、执行器、控制器和其他节点在实时应用之间高效的通信协议。早期的 CAN 开发主要由车辆行业支持，并用于乘用车、船舶、卡车和其他类型的车辆。今天，CAN 协议也用于许多其他需要网络化嵌入式控制的领域，例如工业自动化、医疗应用、建筑自动化、织机和生产机械。

由于其简单性、高性能和可靠性，CAN 被广泛接受。在汽车工业早期，各种执行器和机电子系统是使用独立的本地控制器进行控制的。通过对车辆中所有电子设备进行联网，可以从中央点（即发动机控制单元）对它们进行控制，这提高了功能性，增加了模块化，并使诊断更加高效。

CAN 基于总线拓扑，总线通信只需要两根线。总线具有多主结构，总线上的每个设备都能够发送或接收数据。任何时候只能有一个设备发送数据，而所有其他设备都在监听。如果两个或多个设备同时尝试发送数据，则优先级较高的设备被允许发送其数据，而其他设备则返回接收模式。

CAN 在汽车工业中的应用导致了 CAN 控制器的大规模生产。今天，估计每年销售超过 4 亿个 CAN 模块，CAN 控制器集成在许多微控制器中（例如 PIC 微控制器），并且成本较低。

图 7.139 显示了一个带有三个节点的 CAN 总线。CAN 协议基于 CSMA/CD + AMP（带消息优先级仲裁的载波侦听多路访问/冲突检测协议），这与以太网局域网中使用的协议类似。当以太网检测到冲突时，发送节点停止传输。它们等待一段随机时间后再尝试发送。CAN 协议通过仲裁原理解决冲突问题，即只有优先级较高的节点才有权发送其数据。

![](img/1211a917271e756b4192a7e17be95088_551_0.png)

基本上有两种 CAN 协议：标准 CAN 2.0A 和 CAN 2.0B。CAN 2.0A 是早期标准，具有 11 位标识符，而 CAN 2.0B 是新的扩展标准，具有 29 位标识符。2.0B 控制器与 2.0A 控制器完全向后兼容，可以以任一格式接收和发送消息。有两种类型的 2.0A 控制器：第一种只能发送和接收 2.0A 消息，接收任何 2.0B 消息都会标记错误。第二种类型的 2.0A 控制器（称为 2.0B 被动）也可以发送和接收 2.0A 消息，但此外，它们会确认收到 2.0B 消息，然后忽略它们。

CAN 协议的一些特性如下：

- CAN 总线是多主总线。当总线空闲时，连接到总线的任何设备都可以开始发送消息。
- CAN 总线协议灵活。连接到总线的设备没有地址。这意味着消息不是基于地址从一个节点传输到另一个节点。系统中的所有节点接收总线上传输的每条消息，由系统中的每个节点决定接收到的消息是保留还是丢弃。单条消息可以发送给特定节点接收，也可以根据系统设计发送给多个节点。没有地址的另一个优势是，当添加新设备或从总线上移除现有设备时，无需更改任何配置数据，也就是说，总线是“可热插拔”的。
- CAN 协议的另一个特性是节点能够请求总线上其他节点的信息。这称为远程发送请求（RTR）。因此，与其等待节点连续发送信息，不如向节点发送请求以获取其信息。例如，在车辆中，发动机温度是一个重要参数。系统可以设计为定期通过总线发送温度。更优雅的解决方案是在需要时请求温度。这种方法可以最大限度地减少总线流量，同时仍然保持网络的完整性。

![](img/1211a917271e756b4192a7e17be95088_552_0.png)

图 7.140：CAN 逻辑状态。

- CAN 总线通信速度不是固定的。可以为连接到总线的设备设置任何通信速度。
- 总线上的所有设备都可以检测到错误。检测到错误的设备会立即通知所有其他设备。
- 多个设备可以同时连接到总线。可以连接到总线的设备数量没有逻辑限制。实际上，可以连接到总线的单元数量受总线延迟时间和电气负载的限制。

CAN 总线上的数据是差分的，并且可能有两种状态：**优势**状态和**劣势**状态。图 7.140 显示了总线上的电压状态。总线将逻辑位 0 定义为优势位，将逻辑位 1 定义为劣势位。当总线上存在仲裁时，优势位状态始终胜过劣势位状态的仲裁。在劣势状态下，差分电压 CANH 和 CANL 小于最小阈值，即 <0.5-V 接收器输入和 <1.5-V 发送器输出。在优势状态下，差分电压 CANH 和 CANL 大于最小阈值。

ISO-11898 规定，CAN 总线上的设备必须能够以 1 Mb/s 的速度驱动 40 米电缆。通常通过降低总线速度可以实现更长的总线长度。CAN 总线需要终止以尽量减少总线上的信号反射。ISO-11898 要求总线具有 120 Ω 的特性阻抗。总线可以采用以下一种方法终止：

- 标准终止，
- 分割终止，
- 偏置分割终止。

在标准终止中，如图 7.141(a) 所示，总线两端各使用一个 120-Ω 电阻，这是最常用的终止方法。在分割



![](img/1211a917271e756b4192a7e17be95088_553_0.png)

图 7.141：总线终止方法。

在终止处，总线两端被分割，并使用单个 60-Ω 电阻，如图 7.141(b) 所示。分割终止可减少辐射，且该方法正在变得流行。偏置分割终止与分割终止类似，但在此方法中，总线每一端使用分压器和电容器。该方法提高了总线的 EMC 性能（图 7.141(c)）。

CAN 中基本有四种消息帧：**数据、远程、错误和过载**帧。数据帧和远程帧需要由用户设置。其他帧由 CAN 硬件设置。

## 数据帧

数据帧有两种格式：标准格式和扩展格式。标准格式具有 11 位 ID，扩展格式具有 29 位 ID。数据帧由发送设备用于向接收设备发送数据，这是用户处理的最重要帧。标准数据帧以 SOF 位开始。随后是 11 位标识符和远程发送请求（RTR）位。标识符和 RTR 组成仲裁字段。控制字段宽 6 位，指示数据字段中有多少字节数据。数据字段可以是 0–8 字节。数据字段后跟 CRC 字段，用于检查接收到的位序列是否损坏。ACK 字段为 2 位，发送设备使用它来接收来自任何接收设备的有效帧确认。消息结束由 7 位帧结束（EOF）字段指示。在扩展数据帧中，仲裁字段宽 29 位。

数据字段由以下字段组成：

## 帧起始

此字段指示数据帧的开始，标准格式和扩展格式通用。

## 仲裁字段

当多个设备开始在总线上发送消息时，使用仲裁来解决总线冲突。此字段指示帧的优先级，并在标准格式和扩展格式之间有所不同。在标准格式中，有 11 位，最多可设置 2032 个 ID。扩展格式 ID 由 11 个基础 ID 和 18 个扩展 ID 组成。最多可设置 2032 × 2^18 个离散 ID。

在仲裁阶段，每个发送设备发送其标识符，并将其与总线上的电平进行比较。如果电平相等，设备继续发送。如果设备在尝试发送隐性电平时检测到总线上有显性电平，则它停止发送并成为接收设备。当仲裁结束时，总线上只剩下一个发送设备，该发送设备继续控制后续字段，仅发送数据字段。

## 控制字段

控制字段宽 6 位，指示要发送的消息中的数据字节数。此字段由两个保留位和四个数据长度码（DLC）位组成。控制字段的编码如表 7.19 所示，6 位可编码最多八个发送字节。

## 数据字段

此字段指示数据的实际内容。数据大小可从 0 到 8 字节不等。数据先传输最高有效位（MSB）。

## 表 7.19：控制字段编码。

| 数据字节数 | DLC3 | DLC2 | DLC1 | DLC0 |
|---|---|---|---|---|
| 0 | D | D | D | D |
| 1 | D | D | D | R |
| 2 | D | D | R | D |
| 3 | D | D | R | R |
| 4 | D | R | D | D |
| 5 | D | R | D | R |
| 6 | D | R | R | D |
| 7 | D | R | R | R |
| 8 | D 或 R | D 或 R | D 或 R | D 或 R |

D：显性电平，R：隐性电平。

## CRC 字段

CRC 字段用于检查帧中的传输错误。此字段由 15 位 CRC 序列和 1 位 CRC 分隔符组成。CRC 计算包括 SOF、仲裁字段、控制字段和数据字段。将计算出的 CRC 与接收到的 CRC 序列进行比较，如果不匹配，则假定发生错误。

## ACK 字段

ACK 字段指示帧已正常接收。此字段由 2 位组成，一位用于 ACK 时隙，一位用于 ACK 分隔符。

## 远程帧

远程帧由接收单元用于请求发送单元传输消息。远程帧由六个字段组成：**帧起始**、**仲裁字段**、**控制字段**、**CRC 字段**、**ACK 字段**和**帧结束字段**。远程帧与数据帧相同，只是没有数据字段。

## 错误帧

错误帧用于通知传输过程中发生的错误。此字段由 **错误标志** 和 **错误分隔符** 组成。错误帧由 CAN 硬件生成和发送。错误标志有两种类型：主动错误标志和被动错误标志。主动错误标志由六个显性位组成。被动错误标志由六个隐性位组成。错误分隔符由八个隐性位组成。

## 过载帧

过载帧由接收单元用于通知其尚未准备好接收帧。此帧由 **过载标志** 和 **过载分隔符** 组成。过载标志由六个显性位组成，其结构与错误帧的主动错误标志相同。过载分隔符由八个隐性位组成，此字段的结构与错误帧的错误分隔符相同。

## 位填充

CAN 总线使用位填充技术，定期同步发送-接收操作，以防止接收节点之间出现时序错误。如果出现五个连续相同电平的位，则在序列中添加 1 位反相数据。在发送数据帧或远程帧时，如果在 SOF 到 CRC 序列期间出现五个连续相同电平的位，则在下一位（即第六位）插入前 5 位之前的反相电平。在接收数据帧或远程帧时，如果在 SOF 到 CRC 序列期间出现五个连续相同电平的位，则从接收帧中删除下一位（第六位）。如果删除的第六位与前一位（第五位）电平相同，则检测到错误（填充错误）。

## 名义位时序

CAN 总线名义位率（NMR）定义为在不重新同步的情况下每秒传输的位数。NMR 的倒数是名义位时间。CAN 总线上的所有设备必须使用相同的位率，尽管每个设备可以有自己的不同时钟频率。一个消息位由四个不重叠的时间段组成：

- 同步段（Sync_Seg），
- 传播时间段（Prop_Seg），
- 相位缓冲段 1（Phase_Seg1），
- 相位缓冲段 2（Phase_Seg2）。

Sync_Seg 段用于同步总线上的各个节点，预期边缘位于此段内。Prop_Seg 段补偿网络内的物理延迟时间。Phase_Seg1 和 Phase_Seg2 段用于补偿边缘相位错误。这些段可以通过同步进行拉长或缩短。采样点是实际位值所在的时间点。采样点位于 Phase_Seg1 的末尾。CAN 控制器可以配置为采样三次并使用多数函数来确定实际位值。

每个段被分为称为时间量（Time Quantum，TQ）的单位。可以通过调整组成一个消息位的 TQ 数量以及组成其中每个段的 TQ 数量来设置所需的位时序。TQ 是从振荡器周期派生的固定单位，每个段的时间量可从 1 变化到 8。每个时间段的长度为：

- Sync_Seg 长度为一个时间量。
- Prop_Seg 可编程为一到八个时间量长。
- Phase_Seg1 可编程为一到八个时间量长。
- Phase_Seg2 可编程为二到八个时间量长。

通过设置位时序，可以设置采样点，使总线上的多个单元可以以相同的时序对消息进行采样。

名义位时间可编程，最小为八个时间量，最大为 25 个时间量。定义上，最小名义位时间为 1 µs，对应最大 1 Mbit/s 速率。名义位时间（T<sub>BIT</sub>）由以下公式给出

```
T<sub>BIT</sub> = T<sub>Q</sub>*(Sync_Seg + Prop_Seg + Phase_Seg1 + Phase_Seg2) (7.1)
```

NMR 为

```
NBR = 1/T<sub>BIT</sub>.
```

时间量由振荡器频率和可编程波特率预分频器派生，取值范围为 1 到 64 的整数。时间量可表示为

```
T<sub>Q</sub> = 2 * (BRP + 1)/F<sub>OSC</sub>.
```

其中

T<sub>Q</sub> 的单位为微秒，F<sub>OSC</sub> 的单位为兆赫兹，BRP 是波特率预分频器（0–63）。

我们也可以写成

```
T<sub>Q</sub> = 2 * (BRP + 1) * T<sub>OSC</sub>,
```

其中 T<sub>OSC</sub> 的单位为微秒。

下面给出了 NMR 计算示例。

## 示例 7.1

假设时钟频率为 20 MHz，波特率预分频器值为 1，名义位时间 T<sub>BIT</sub> = 8 * T<sub>Q</sub>，确定 NMR。

## 解答 7.1

根据上述公式，

```
T<sub>Q</sub> = 2 * (1 + 1)/20 = 0.2 µs.
```



另外，

T_BIT = 8 * T_Q = 8 * 0.2 = 1.6 µs

且

NBR = 1/T_BIT = 1/1.6 µs = 625,000 bits/s or 625 Kb/s.

为了补偿总线上各节点振荡器频率之间的相位偏移，每个 CAN 控制器必须同步到接收信号的相关信号沿。定义了两种同步类型：硬同步和重同步。硬同步仅在消息帧开始时执行，此时每个 CAN 节点将其当前位时间的 Sync_Seg 与传输的 SOF 的隐性或显性边缘对齐。根据同步规则，如果发生硬同步，则在该位时间内不会发生重同步。通过重同步，Phase_Seg1 可能会被延长，或 Phase_Seg2 可能会被缩短。相位缓冲段的变化量有一个由同步跳转宽度（SJW）给出的上限。SJW 可在 1 到 4 之间编程，其值被加到 Phase_Seg1，或从 Phase_Seg2 中减去。

## PIC 微控制器 CAN 接口

PIC 微控制器可用于基于 CAN 总线的项目。一般来说，任何类型的 PIC 微控制器都可以使用，但某些 PIC 微控制器（例如 PIC18F258）具有内置 CAN 模块，可简化基于 CAN 总线系统的设计。没有内置 CAN 模块的微控制器也可用于 CAN 总线应用，但需要额外的硬件和软件，使设计成本更高且更复杂。

图 7.142 显示了基于 PIC 微控制器的 CAN 总线应用的框图。此处使用的是没有内置 CAN 模块的 PIC 微控制器。

![](img/1211a917271e756b4192a7e17be95088_558_0.png)

图 7.142：使用任意 PIC 微控制器的 CAN 节点。

![](img/1211a917271e756b4192a7e17be95088_559_0.png)

图 7.143：带集成 CAN 模块的 CAN 节点。

微控制器通过外部 MCP2515 CAN 控制器芯片和 MCP2551 CAN 总线收发器芯片连接到 CAN 总线。此配置适用于使用任何 PIC 微控制器的现有设计的快速升级。

对于新的基于 CAN 总线的设计，使用带有内置 CAN 模块的 PIC 微控制器更容易。如图 7.143 所示，此类设备在芯片上包含内置 CAN 控制器硬件。要构建 CAN 节点，只需添加一个 CAN 收发器芯片。

在本项目中，PIC18F258 微控制器用于基于 CAN 总线的项目。本节给出的描述和工作原理通常也适用于其他带有 CAN 模块的 PIC 微控制器。

## PIC18F258 微控制器

PIC18F258 是一款带有集成 CAN 模块的高性能 8 位微控制器。该器件具有以下特性：

- 32 k 闪存程序存储器，
- 1536 字节 RAM 数据存储器，
- 256 字节 EEPROM 存储器，
- 二十二个 I/O 端口，
- 五通道 10 位 A/D 转换器，
- 三个定时器/计数器，
- 三个外部中断引脚，
- 高电流（25-mA）沉吸/源，
- 捕获/比较、脉冲宽度调制（PWM）模块，
- SPI/I²C 模块，
- CAN 2.0A/B 模块，
- 上电复位和上电定时器，
- 看门狗定时器，
- 优先级中断，
- DC 至 40-MHz 时钟输入，
- 8 × 8 硬件乘法器，
- 宽工作电压（2.0–5.5 V），
- 省电睡眠模式。

理解 CAN 模块的架构非常重要。在本节中，我们将探讨 PIC18F258 微控制器的 CAN 模块特性。

PIC18F258 微控制器 CAN 模块具有以下特性：

- 兼容 CAN 1.2、CAN 2.0A 和 CAN 2.0B，
- 支持标准和扩展数据帧，
- 可编程比特率高达 1 Mbit/s，
- 双缓冲接收器，
- 三个发送缓冲区，
- 两个接收缓冲区，
- 可编程时钟源，
- 六个接收滤波器，
- 两个接收滤波器掩码，
- 用于自测的环回模式，
- 低功耗睡眠模式，
- 中断功能。

CAN 模块分别使用端口引脚 RB3/CANRX 和 RB2/CANTX 用于 CAN 总线接收和发送功能。这些引脚通过 MCP2551 类型 CAN 总线收发器芯片连接到 CAN 总线。

PIC18F258 微控制器支持以下帧类型：

- 标准数据帧，
- 扩展数据帧，
- 远程帧，
- 错误帧，
- 过载帧，
- 帧间间隔。

节点使用滤波器来决定是否接受接收到的消息。消息过滤应用于整个标识符字段，掩码寄存器用于指定标识符中哪些位将与滤波器一起检查。

PIC18F258 微控制器中的 CAN 模块有六种操作模式：

- 配置模式，
- 禁用模式，
- 正常操作模式，
- 仅监听模式，
- 环回模式，
- 错误识别模式。

### 配置模式

CAN 模块在配置模式下初始化。在传输进行时，不允许模块进入配置模式。在配置模式下，模块不会发送或接收，错误计数器被清零，中断标志保持不变。

### 禁用模式

在禁用模式下，模块不会发送或接收。在此模式下，除非模块处于活动状态，否则内部时钟停止。如果模块处于活动状态，模块将等待 CAN 总线上的 11 个隐性位，将该条件检测为空闲总线，然后接受模块禁用命令。WAKIF 中断（唤醒中断）是禁用模式下唯一活动的 CAN 模块中断。

### 正常操作模式

这是 CAN 模块的标准操作模式。在此模式下，模块监控所有总线消息并生成确认位、错误帧等。这是唯一会发送消息的模式。

### 仅监听模式

此模式允许 CAN 模块接收消息，包括带有错误的消息。此模式可用于监控总线活动或检测总线上的波特率。对于自动波特率检测，必须至少有两个其他节点相互通信。可以通过测试不同的值直到接收到有效消息来确定波特率。在仅监听模式下，无法发送消息。

### 环回模式

在此模式下，消息可以从内部发送缓冲区定向到接收缓冲区，而无需在 CAN 总线上实际发送消息。此模式可用于系统开发和测试期间。

### 错误识别模式

此模式用于忽略所有错误并接收所有消息。在此模式下，所有消息（无论有效还是无效）都会被接收并复制到接收缓冲区。

### CAN 消息传输

PIC18F258 微控制器实现了三个专用发送缓冲区：TXB0、TXB1 和 TXB2。待发送的消息位于优先级队列中。在发送 SOF 之前，将比较所有排队发送的缓冲区的优先级。优先级最高的发送缓冲区将首先发送。如果两个缓冲区的优先级相同，则缓冲区编号最高的将首先发送。共有四个优先级别。

### CAN 消息接收

消息接收是一个更复杂的过程。PIC18F258 微控制器包含两个接收缓冲区 RXB0 和 RXB1，每个缓冲区都有多个接收滤波器（图 7.144）。所有接收到的消息都在消息组装缓冲区（MAB）中组装。一旦接收到消息，无论标识符类型和接收的数据字节数量如何，整个消息都会被复制到 MAB 中。

![](img/1211a917271e756b4192a7e17be95088_562_0.png)

接收到的消息具有优先级。RXB0 是高优先级缓冲区，它有两个消息接受滤波器 RXF0 和 RXF1。RXB1 是低优先级缓冲区，它有四个接受滤波器 RXF2、RXF3、RXF4 和 RXF5。还有两个可编程接受滤波器掩码 RXM0 和 RXM1 可用，每个接收缓冲区一个。

CAN 模块使用消息接受滤波器和掩码来确定 MAB 中的消息是否应加载到接收缓冲区。一旦 MAB 接收到有效消息，消息的标识符字段将与滤波器值进行比较。如果匹配，该消息将加载到相应的接收缓冲区。滤波器掩码用于确定标识符中哪些位将与滤波器一起检查。

### 计算时序参数

设置节点的时序参数对于总线的可靠运行非常重要。给定微控制器时钟频率和所需的 CAN 总线比特率，我们需要计算以下时序参数的值：

- 波特率预分频器值，
- Prop_Seg 值，
- Phase_Seg1 值，
- Phase_Seg2 值，
- SJW 值。

正确时序要求：

- Prop_Seg + Phase_Seg1 ≥ Phase_Seg2，
- Phase_Seg2 ≥ SJW。

下面给出了一个示例，以说明如何计算各种时序参数。

### 示例 7.2

假设微控制器振荡器时钟频率为 20 MHz，所需 CAN 比特率为 125 kHz，计算时序参数。

### 解答 7.2

使用 20-MHz 时钟频率，时钟周期为 50 ns。选择波特率预分频器值为 4，根据公式 (7.4)，

T_Q = 2 * (BRP + 1) * T_OSC

得到时间量子 T_Q = 500 ns。要获得 125 kHz 的 NBR，名义位时间必须为

T_BIT = 1/0.125 MHz = 8 µs, or 16T_Q.





Sync_Segment 是 1Tq。为 Prop_Seg 选择 2Tq，为 Phase_Seg1 选择 7Tq，剩下 6Tq 给 Phase_Seg2，并将采样点放在 10Tq（位于 Phase_Seg1 结束处）。

根据上述规则，SJW 将为最大允许值（即 4）。但是，只有在不同节点的时钟生成不稳定或不准确时（例如使用陶瓜谐振器时），才需要较大的 SJW。通常 SJW 为 1 即可。总之，所需的时序参数如下：

- 波特率预分频器 (BRP) – 4
- Sync_Seg – 1
- Prop_Seg – 2
- Phase_Seg1 – 7
- Phase_Seg2 – 6
- SJW – 1

采样点位于 10Tq，对应总位时间的 62.5%。

互联网上有多种可用于精确计算 CAN 总线时序参数的工具。有兴趣的读者应参考作者关于此主题的优秀著作，书名为“Controller Area Network Project, Elektor Int. Media, ISBN: 978-1-907920-04-2”。

## mikroC Pro for PIC CAN 函数

mikroC Pro for PIC 语言为 CAN 总线应用提供了两组库：一组用于带有内置 CAN 模块的 PIC 微控制器，另一组基于 SPI 总线，用于没有内置 CAN 模块的 PIC 微控制器。在本项目中，我们将仅查看适用于带有内置 CAN 模块的 PIC 微控制器的库函数。类似函数也适用于没有内置 CAN 模块的 PIC 微控制器。

mikroC CAN 函数仅受 MCP2551 或类似 CAN 收发器的 PIC18XXXX 微控制器支持。标准格式（11 位标识符）和扩展格式（29 位标识符）消息均受支持。

提供了以下 mikroC 函数：

- CANSetOperationMode，
- CANGetOperationMode，
- CANInitialize，
- CANSetBaudRate，
- CANSetMask，
- CANSetFilter，
- CANRead，
- CANWrite。

以下是这些函数的描述。

### 1. CANSetOperationMode

此函数用于设置 CAN 操作模式。函数原型为

```
void CANSetOperationMode(char wait_flag)
```

参数 wait_flag 为 0 或 0xFF。如果设置为 0xFF，函数将阻塞，直到请求的模式被设置后才返回。如果为 0，函数将以非阻塞调用方式返回。

模式可以是以下之一：

- _CAN_MODE_NORMAL - 正常操作模式，
- _CAN_MODE_SLEEP - 休眠操作模式，
- _CAN_MODE_LOOP - 环回操作模式，
- _CAN_MODE_LISTEN - 仅监听操作模式，
- _CAN_MODE_CONFIG - 配置操作模式，

### 2. CANGetOperationMode

此函数返回当前的 CAN 操作模式。函数原型为

```
char CANGetOperationMode(void)
```

### 3. CAN_Initialize

此函数初始化 CAN 模块。所有掩码寄存器均清零以允许所有消息。执行此函数后，将设置为正常模式。函数原型为

```
void CANInitialize(char SJW, char BRP, char PHSEG1, char PHSEG2, char PROPSEG, char CAN_CONFIG_FLAGS)
```

其中

- SJW 是同步跳变宽度，
- BRP 是波特率预分频器，
- PHSEG1 是 Phase_Seg1 时序参数，
- PHSEG2 是 Phase_Seg2 时序参数，
- PROSEG 是 Prop_Seg。

CAN_CONFIG_FLAGS 可以是以下配置标志之一：

| 值 | 含义 |
|---|---|
| _CAN_CONFIG_DEFAULT | 默认标志 |
| _CAN_CONFIG_PHSEG2_PRG_ON | 使用提供的 PHSEG2 值 |
| _CAN_CONFIG_PHSEG2_PRG_OFF | 使用 PHSEG1 或信息处理时间中的较大值 |
| _CAN_CONFIG_LINE_FILTER_ON | 使用 CAN 总线线路滤波器进行唤醒 |
| _CAN_CONFIG_FILTER_OFF | 不使用 CAN 总线线路滤波器 |
| _CAN_CONFIG_SAMPLE_ONCE | 在采样点采样总线一次 |
| _CAN_CONFIG_SAMPLE_THIRCE | 在采样点之前采样总线三次 |
| _CAN_CONFIG_STD_MSG | 仅接受标准标识符消息 |
| _CAN_CONFIG_XTD_MSG | 仅接受扩展标识符消息 |
| _CAN_CONFIG_DBL_BUFFER_ON | 使用双缓冲接收数据 |
| _CAN_CONFIG_DBL_BUFFER_OFF | 不使用双缓冲 |
| _CAN_CONFIG_ALL_MSG | 接受所有消息，包括无效消息 |
| _CAN_CONFIG_VALID_XTD_MSG | 仅接受有效的扩展标识符消息 |
| _CAN_CONFIG_VALID_STD_MSG | 仅接受有效的标准标识符消息 |
| _CAN_CONFIG_ALL_VALID_MSG | 接受所有有效消息 |

上述配置值可以按位 AND 以形成复杂的配置值。

### 4. CANSetBaudRate

此函数用于设置 CAN 总线波特率。函数原型为

```
void CANSetBaudRate(char SJW, char BRP, char PHSEG1, char PHSEG2, char PROPSEG, char CAN_CONFIG_FLAGS)
```

该函数的参数与函数 CANInitialize 相同。

### 5. CANSetMask

此函数设置用于消息过滤的掩码。函数原型为

```
void CANSetMask(char CAN_MASK, long value, char CAN_CONFIG_FLAGS)
```

CAN_MASK 可以是以下之一：

- _CAN_MASK_B1—接收缓冲区 1 掩码值，
- _CAN_MASK_B2—接收缓冲区 2 掩码值。

value 是掩码寄存器值。CAN_CONFIG_FLAGS 可以是 _CAN_CONFIG_XTD（扩展消息）或 _CAN_CONFIG_STD（标准消息）。

### 6. CANSetFilter

此函数设置过滤器值。函数原型为

```
void CANSetFilter(char CAN_FILTER, long value, char CAN_CONFIG_FLAGS)
```

CAN_FILTER 可以是以下之一：

- _CAN_FILTER_B1_F1—缓冲区 1 的过滤器 1，
- _CAN_FILTER_B1_F2—缓冲区 1 的过滤器 2，
- _CAN_FILTER_B2_F1—缓冲区 2 的过滤器 1，
- _CAN_FILTER_B2_F2—缓冲区 2 的过滤器 2，
- _CAN_FILTER_B2_F3—缓冲区 2 的过滤器 3，
- _CAN_FILTER_B2_F4—缓冲区 2 的过滤器 4。

CAN_CONFIG_FLAGS 可以是 _CAN_CONFIG_XTD（扩展消息）或 _CAN_CONFIG_STD（标准消息）。

### 7. CANRead

此函数用于从 CAN 总线读取消息。如果没有可用消息，则返回零。函数原型为

```
char CANRead(long *id, char *data, char *datalen, char *CAN_RX_MSG_FLAGS)
```

id 是 CAN 消息标识符。根据消息类型（标准或扩展），只能使用 11 或 29 位。data 是最多八个字节的数组，用于存储接收到的数据。datalen 是接收到的数据长度（1–8）。

CAN_RX_MSG_FLAGS 可以是以下之一：

- _CAN_RX_FILTER_1—接收缓冲区过滤器 1 接受了此消息。
- _CAN_RX_FILTER_2—接收缓冲区过滤器 2 接受了此消息。
- _CAN_RX_FILTER_3—接收缓冲区过滤器 3 接受了此消息。
- _CAN_RX_FILTER_4—接收缓冲区过滤器 4 接受了此消息。
- _CAN_RX_FILTER_5—接收缓冲区过滤器 5 接受了此消息。
- _CAN_RX_FILTER_6—接收缓冲区过滤器 6 接受了此消息。
- _CAN_RX_OVERFLOW—发生接收缓冲区溢出。
- _CAN_RX_INVALID_MSG—接收到无效消息。
- _CAN_RX_XTD_FRAME—接收到扩展标识符消息。
- _CAN_RX_RTR_FRAME—接收到 RTR 帧消息。
- _CAN_RX_DBL_BUFFERED—此消息已双缓冲。

如需要，上述标志可以按位 AND。

### 8. CANWrite

此函数用于向 CAN 总线发送消息。如果消息无法入队（缓冲区已满），则返回零。函数原型为

```
char CANWrite(long id, char *data, char datalen, char CAN_TX_MSG_FLAGS)
```

id 是 CAN 消息标识符。根据消息类型（标准或扩展），只能使用 11 或 29 位。data 是最多八个字节的数组，用于存储要发送的数据。datalen 是数据长度（1–8）。

CAN_TX_MSG_FLAGS 可以是以下之一：

- _CAN_TX_PRIORITY_0 - 发送优先级 0
- _CAN_TX_PRIORITY_1 - 发送优先级 1
- _CAN_TX_PRIORITY_2 - 发送优先级 2
- _CAN_TX_PRIORITY_3 - 发送优先级 3
- _CAN_TX_STD_FRAME - 标准标识符消息
- _CAN_TX_XTD_FRAME - 扩展标识符消息
- _CAN_TX_NO_RTR_FRAME - 非 RTR 消息，
- _CAN_TX_RTR_FRAME - RTR 消息。

如需要，上述标志可以按位 AND。

## CAN 总线编程

要在 CAN 总线上操作 PIC18F258 微控制器，应执行以下步骤：

- 配置 CAN 总线 I/O 端口方向（RB2 和 RB3）。
- 初始化 CAN 模块（CANInitialize）。
- 将 CAN 模块设置为 CONFIG 模式（CANSetOperationMode）。
- 设置掩码寄存器（CANSetMask）。
- 设置过滤器寄存器（CANSetFilter）。
- 将 CAN 模块设置为正常模式（CANSetOperationMode）。
- 写入/读取数据（CANWrite/CANRead）。

## CAN 总线项目描述——温度传感器和显示

这是一个基于 CAN 总线的简单双节点项目。项目的框图如图 7.145 所示。系统由两个 CAN 节点组成。一个节点（称为 COLLECTOR 节点）从外部半导体温度传感器读取温度。另一个节点（称为 DISPLAY 节点）每秒请求一次温度，然后在 LCD 上显示。此过程连续重复。

项目的电路图如图 7.146 所示。两个 CAN 节点使用一根 2 米长的双绞线连接在一起，两端均用 120-Ω 电阻终止。





![](img/1211a917271e756b4192a7e17be95088_569_0.png)

## COLLECTOR 处理器

COLLECTOR 处理器由带有内置 CAN 模块的 PIC18F258 微控制器和 MCP2551 收发器芯片组成。微控制器由 8-MHz 晶振驱动。MCLR 输入连接到外部复位按钮。微控制器的模拟输入 AN0 连接到 LM35DZ 型半导体温度传感器。该传感器可测量 0–100 °C 范围内的温度，并产生与测量温度成正比的模拟电压，即输出为 10 mV/°C。例如，在 20 °C 时，输出电压为 200 mV。

微控制器的 CAN 输出（RB2/CANTX 和 RB3/CANRX）连接到 MCP2551 型 CAN 收发器芯片的 TXD 和 RXD 输入。该芯片的 CANH 和 CANL 输出直接连接到端接的双绞线 CAN 总线。MCP2551 是一种八引脚芯片，支持最高 1 Mb/s 的数据速率。该芯片可驱动最多 112 个节点。连接到芯片引脚 8 的外部电阻控制 CANH 和 CANL 的上升和下降时间，从而降低 EMI。对于高速操作，此引脚应连接到地。芯片引脚 5 输出等于 VDD/2 的参考电压。

## DISPLAY 处理器

与 COLLECTOR 处理器一样，DISPLAY 处理器由 PIC18F258 微控制器和 MCP2551 收发器芯片组成。微控制器由 8-MHz 晶振驱动。MCLR 输入连接到外部复位按钮。微控制器的 CAN 输出（RB2/CANTX 和 RB3/CANRX）连接到 MCP2551 的 TXD 和 RXD 输入。收发器芯片的 CANH 和 CANL 引脚连接到 CAN 总线。一个 LCD 连接到微控制器的 PORTC 以显示温度值。

程序清单分为两部分：COLLECTOR 程序和 DISPLAY 程序。系统的操作如下：

- DISPLAY 处理器通过 CAN 总线向 COLLECTOR 处理器请求当前温度。
- COLLECTOR 处理器读取温度，对其进行格式化，并通过 CAN 总线发送到 DISPLAY 处理器。
- DISPLAY 处理器从 CAN 总线读取温度，然后在 LCD 上显示它。
- 上述过程每秒重复一次。

## DISPLAY 程序

图 7.147 显示了名为 CAN-DISPLAY.C 的 DISPLAY 程序的程序清单。在程序开始时，PORTC 引脚配置为输出，RB3 配置为输入（CANRX），RB2 配置为输出（CANTX）。在本项目中，CAN 总线比特率选择为 100 kb/s。在微控制器时钟频率为 8 MHz 时，时序参数计算结果为

/* *************************** CAN BUS EXAMPLE - NODE: DISPLAY *************************** */

这是 CAN 总线示例的 DISPLAY 节点。在本项目中使用 PIC18F258 型微控制器。使用 MCP2551 型 CAN 总线收发器将微控制器连接到 CAN 总线。微控制器由 8 MHz 晶振和外部复位按钮驱动。

微控制器的 CANRX 和 CANTX 引脚分别连接到收发器芯片的 RXD 和 TXD 引脚。收发器芯片的 CANH 和 CANL 引脚连接到 CAN 总线。

一个 LCD 连接到微控制器的 PORT C。环境温度从另一个 CAN 节点读取并在 LCD 上显示。

LCD 连接到微控制器的方式如下：

| 微控制器 | LCD |
|---|---|
| RC0 | D4 |
| RC1 | D5 |
| RC2 | D6 |
| RC3 | D7 |
| RC4 | RS |
| RC5 | EN |

CAN 速度参数如下：

| 微控制器时钟： | 8 MHz |
| CAN 总线比特率： | 100 Kb/s |
| Sync_Seg： | 1 |
| Prop_Seg： | 6 |
| Phase_Seg1： | 6 |
| Phase_Seg2： | 7 |
| SJW： | 1 |
| BRP： | 1 |
| 采样点： | 65% |

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：CAN-DISPLAY.C

```c
/* *************************** CAN BUS EXAMPLE - NODE: DISPLAY *************************** */

// LCD module connections
sbit LCD_RS at RC4_bit;
sbit LCD_EN at RC5_bit;
sbit LCD_D4 at RC0_bit;
sbit LCD_D5 at RC1_bit;
sbit LCD_D6 at RC2_bit;
sbit LCD_D7 at RC3_bit;

sbit LCD_RS_Direction at TRISC4_bit;
sbit LCD_EN_Direction at TRISC5_bit;
sbit LCD_D4_Direction at TRISC0_bit;
sbit LCD_D5_Direction at TRISC1_bit;
sbit LCD_D6_Direction at TRISC2_bit;
sbit LCD_D7_Direction at TRISC3_bit;
// End LCD module connections

void main()
{
    unsigned char temperature, dat[8];
    unsigned char init_flag, send_flag, flag, dt, len, read_flag;
    char SJW, BRP, Phase_Seg1, Phase_Seg2, Prop_Seg, btx[4];
    long id, mask;

    TRISC = 0;            // PORTC are outputs (LCD)
    TRISB = 0x08;         // RB2 is output, RB3 is input
    //
    // CAN BUS Parameters
    //
    SJW = 1;
    BRP = 1;
    Phase_Seg1 = 6;
    Phase_Seg2 = 7;
    Prop_Seg = 6;

    init_flag = _CAN_CONFIG_SAMPLE_THRICE &
                _CAN_CONFIG_PHSEG2_PRG_ON &
                _CAN_CONFIG_STD_MSG &
                _CAN_CONFIG_DBL_BUFFER_ON &
                _CAN_CONFIG_VALID_XTD_MSG &
                _CAN_CONFIG_LINE_FILTER_OFF;

    send_flag = _CAN_TX_PRIORITY_0 &
                _CAN_TX_XTD_FRAME &
                _CAN_TX_NO_RTR_FRAME;

    read_flag = 0;

    // Initialise CAN module
    //
    CANInitialize(SJW, BRP, Phase_Seg1, Phase_Seg2, Prop_Seg, init_flag);

    // Set CAN CONFIG mode
    //
    CANSetOperationMode(_CAN_MODE_CONFIG, 0xFF);

    // mask = -1;
    //
    // Set all MASK1 bits to 1's
    //
    CANSetMask(_CAN_MASK_B1, mask, _CAN_CONFIG_XTD_MSG);
    //
    // Set all Mask2 bits to 1's
    //
    CANSetMask(_CAN_MASK_B2, mask, _CAN_CONFIG_XTD_MSG);
    //
    // Set id of filter B2_F3 to 3
    //
    CANSetFilter(_CAN_FILTER_B2_F3, B2_F3, _CAN_CONFIG_XTD_MSG);
    //
    // Set CAN module to NORMAL mode
    //
    CANSetOperationMode(_CAN_MODE_NORMAL, 0xFF);

    // Configure LCD
    //
    Lcd_Init(); // initialized LCD
    Lcd_Cmd(_LCD_CLEAR); // Clear LCD
    Lcd_Out(1,1,"CAN BUS"); // Display heading on LCD
    Delay_ms(1000); // Wait for 2 seconds

    // Program loop. Read the temperature from Node:COLLECTOR and display
    // on the LCD continuously
    //
    for(;) // Endless loop
    {
     Lcd_Cmd(_LCD_CLEAR); // Clear LCD
     Lcd_Out(1,1,"Temp = "); // Display "Temp = "
     //
     // Send a message to Node:COLLECTOR and ask for data
     //
     dat[0] = 'T'; // Data to be sent
     id = 500; // Identifier
     CANWrite(id, dat, 1, send_flag); // Send T
     //
     // Get temperature from node:COLLECTOR
     //
     dt = 0;
     while(dt = CANRead(&id, dat, &len, &read_flag));
     if(dt == 3)
     {
     temperature = dat[0];
     ByteToStr(temperature,txt); // Convert to string
     Lcd_Out(1,8,txt); // Output to LCD
     Delay_ms(1000); // Wait 1 second
     }
    }
}
```

图 7.147：DISPLAY 程序清单。
图 7.147（续）

- SJW - 1
- BRP - 1
- Phase_Seg1 - 6
- Phase_Seg2 - 7
- Prop_Seg - 6

mikroC Pro for PIC CAN 总线函数 CANInitialize 用于初始化 CAN 模块。时序参数和初始化标志作为参数指定在此函数中。初始化标志由以下按位 AND 组成

```
init_flag = _CAN_CONFIG_SAMPLE_THRICE &
_CAN_CONFIG_PHSEG2_PRG_ON &
_CAN_CONFIG_STD_MSG &
_CAN_CONFIG_DBL_BUFFER_ON &
_CAN_CONFIG_VALID_XTD_MSG &
_CAN_CONFIG_LINE_FILTER_OFF;
```

此处指定对总线采样三次，指定标准标识符，启用双缓冲，并关闭行滤波器。

然后，操作模式设置为 CONFIGURATION，并指定了滤波器掩码和滤波器值。掩码 1 和掩码 2 均设置为全 1（-1 是写入 0xFFFFFFFF 的简写，即将所有掩码位设置为 1），因此要求所有滤波器位匹配。

缓冲区 2 的滤波器 3 设置为值 3，以便接收缓冲区接受值为 3 的标识符。

然后将操作模式设置为 NORMAL。程序随后配置 LCD，并在 LCD 上显示消息“CAN BUS”1 秒。

主程序循环连续执行，并以 **for** 语句开始。在此循环内，LCD 被清除，文本“TEMP= ”在 LCD 上显示。然后字符“T”通过总线发送，标识符等于 500（COLLECTOR 节点滤波器设置为接受标识符 500）。这是向 COLLECTOR 节点发送温度读数的请求。程序随后从 CAN 总线读取温度，将其转换为数组 **txt** 中的字符串，然后在 LCD 上显示它。经过 1 秒延迟后，上述过程重复。

## COLLECTOR 程序

图 7.148 显示了名为 CAN-COLLECTOR.C 的 COLLECTOR 程序的程序清单。此程序的初始部分与 DISPLAY 程序相同。在这里，接收滤波器设置为 500，以便程序可以接受标识符为 500 的消息。





/* ******************************************* CAN 总线示例 - 节点: COLLECTOR *******************************************/

这是 CAN 总线示例中的 COLLECTOR 节点。在本项目中使用了 PIC18F258 型微控制器。使用 MCP2551 型 CAN 总线收发器将微控制器连接到 CAN 总线。微控制器由 8 MHz 晶振工作，并带有外部复位按钮。

微控制器的 CANRX 和 CANTX 引脚分别连接到收发器芯片的 RXD 和 TXD 引脚。收发器芯片的 CANH 和 CANL 引脚连接到 CAN 总线。

LM35DZ 型模拟温度传感器连接到微控制器的 AN0 端口。微控制器在接收到请求时读取温度，然后将温度值作为一个字节发送到 CAN 总线上的 Node:DISPLAY 节点。

- CAN 速度参数为：
- 微控制器时钟：8 MHz
- CAN 总线比特率：100 Kb/s
- SJW：1
- Prop_Seg：6
- Phase_Seg1：6
- Phase_Seg2：7
- BRP：1
- 采样点：65%

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：CAN-COLLECTOR.C
***********************************************************************/

```
void main()
{
  unsigned char temperature, dat[8];
  unsigned short int_flag, send_flag, dt, len, read_flag;
  char SJW, BRP, Phase_Seg1, Phase_Seg2, Prop_Seg, txt[4];
  unsigned int temp;
  unsigned long mv;
  long id, mask;

  TRISA = 0xFF;       // PORT A are inputs
  TRISB = 0x08;       // RB2 is output, RB3 is input
  //
  // Configure A/D converter
  //
  ADCON1 = 0x80;
  //
  // CAN BUS Timing Parameters
  //
  // SJW = 1;
  BRP = 1;
  Phase_Seg1 = 6;
  Phase_Seg2 = 7;
  Prop_Seg = 6;
  init_flag = _CAN_CONFIG_SAMPLE_THIRCE & _CAN_CONFIG_PHSEG2_PRG_ON & _CAN_CONFIG_STD_MSG & _CAN_CONFIG_DBL_BUFFER_ON & _CAN_CONFIG_VALID_XTD_MSG & _CAN_CONFIG_LINE_FILTER_OFF;
  send_flag = _CAN_TX_PRIORITY_0 & _CAN_TX_XTD_FRAME & _CAN_TX_NO_RTR_FRAME;
  read_flag = 0;
  //
  // Initialise CAN module
  //
  CANInitialize(SJW, BRP, Phase_Seg1, Phase_Seg2, Prop_Seg, init_flag);
  //
  // Set CAN CONFIG mode
  //
  CANSetOperationMode(_CAN_MODE_CONFIG, 0xFF);
  mask = 1;
  //
  // Set all MASK1 bits to 1's
  //
  CANSetMask(_CAN_MASK_B1, mask, _CAN_CONFIG_XTD_MSG);
  //
  // Set all MASK2 bits to 1's
  //
  CANSetMask(_CAN_MASK_B2, mask, _CAN_CONFIG_XTD_MSG);
  //
  // Set id of filter B2_F3 to 500
  //
  CANSetFilter(_CAN_FILTER_B2_F3,500,_CAN_CONFIG_XTD_MSG);
  //
  // Set CAN module to NORMAL mode
  //
  CANSetOperationMode(_CAN_MODE_NORMAL, 0xFF);
  //
  // Program loop. Read the temperature from analog temperature
  // sensor
  //
  for(;;)
  {
  // Endless loop
  //
  // Wait until a request is received
  //
  dt = 0;
  while((dt = CANRead(&id, dat, &len, &read_flag)));
  if(id == 500 && dat[0] == 'T')
  {
  //
  // Now read the temperature
  //
  temp = Adc_Read(0); // Read temp
  mv = (unsigned long)temp * 5000 / 1024; // In mV
  temperature = mv/10; // In degrees C
  //
  // send the temperature to Node:Display
  //
  dat[0] = temperature;
  id = 3; // Identifier
  CANWrite(id, dat, 1, send_flag); // Send temperature
  }
  }
}
```

### 图 7.148：COLLECT 程序清单。

在程序循环内，程序等待直到接收到发送温度的请求。这里，请求通过接收字符 "T" 来识别。一旦接收到有效请求，温度被读取并转换为摄氏度（存储在变量 **temperature** 中），然后作为标识符值等于 3 的字节发送到 CAN 总线。上述过程永远重复。

图 7.149 总结了两个节点的操作。

| 节点: DISPLAY | 节点: COLLECTOR |
| :--- | :--- |
| 初始化 CAN 模块 | 初始化 CAN 模块 |
| 设置模式为 CONFIG | 设置模式为 CONFIG |
| 将掩码位设置为 1 | 将掩码位设置为 1 |
| 将过滤器值设置为 3 | 将过滤器值设置为 500 |
| 设置模式为 NORMAL | 设置模式为 NORMAL |
| 永远执行 | 永远执行 |
| 发送标识符为 500 的字符 "T" | 读取一个字符 |
| 读取标识符为 3 的温度 | 如果字符是 "T" |
| 将温度转换为字符串 | 读取温度 |
| 在 LCD 上显示温度 | 转换为 °C |
| 等待 1 秒 | 发送字符 |
| 结束循环 | 以标识符 3 发送 |
| | 结束条件 |
| | 结束循环 |

### 图 7.149：两个节点的操作。

## 项目 7.18 多任务

大多数复杂的实时系统由若干独立运行的任务组成。这需要某种形式的调度和任务控制机制。例如，考虑一个极其简单的实时系统，它必须以所需间隔闪烁 LED，同时查找来自键盘的按键输入。一种解决方案是在闪烁 LED 的同时，以固定间隔在循环中扫描键盘。虽然这种方法对简单系统可能有效，但在大多数复杂的实时系统中，通常采用实时操作系统（RTOS）或多处理方法。多处理超出了本项目的范围。

RTOS 是一个管理系统资源、调度系统中各种任务执行并提供任务间同步和消息传递服务的程序。有许多书籍和其他参考来源描述了各种 RTOS 系统的操作和原理。

每个 RTOS 都包含一个内核，提供低级功能，主要是调度、任务创建和任务间资源管理。大多数复杂的 RTOS 还提供文件处理服务、磁盘输入-输出操作、中断服务、网络管理、用户管理等等。

任务是多任务系统中的一个独立执行线程，通常拥有自己的本地数据集。多任务系统由若干独立任务组成，每个任务运行自己的代码并相互通信，以便有序地访问共享资源。最简单的 RTOS 由一个调度器组成，用于确定任务运行的顺序。该调度器通过执行上下文切换从一个任务切换到下一个任务，其中运行任务的上下文被保存，下一个任务的上下文被加载，以便执行可以正确地与下一个任务继续。任务通常以无限循环的形式存在，按调度器确定的顺序执行。

虽然存在许多正在使用的调度算法变体，但最常用的三种算法如下：

- 协作式调度，
- 轮转调度，
- 抢占式调度。

![](img/1211a917271e756b4192a7e17be95088_579_0.png)

### 协作式调度

这可能是最简单的算法（图 7.150），当任务没有有用工作要做，或正在等待某些资源可用时（例如按键按下或定时器超时），任务会自愿放弃中央处理器（CPU）的使用。该算法的缺点是某些任务可能会占用过多 CPU 时间，从而阻止其他重要任务在需要时运行。协作式调度用于没有时间关键应用程序的简单多任务系统。纯粹协作式调度的一种变体是对任务进行优先级排序，并在 CPU 可用时运行最高优先级的可计算任务。正如我们将在后面的示例项目中看到的，协作式调度可以使用 switch 语句轻松在微控制器中实现。

### 轮转调度

轮转调度（图 7.151）为每个任务分配相等的 CPU 时间份额。在最简单的形式中，任务位于循环队列中，当任务分配的 CPU 时间 ![](img/1211a917271e756b4192a7e17be95088_579_1.png) 过期时，该任务被放到队列末尾，新任务从队列前面取出。在许多实时应用程序中，轮转调度并不十分理想，其中每个任务可能根据所需处理的复杂程度具有不同的 CPU 需求。纯粹轮转调度的一种变体是提供基于优先级的调度，其中相同优先级的任务获得相等的 CPU 时间。也可以为每个任务分配不同的最大 CPU 时间。后面将给出一个关于轮转调度使用的示例项目。

### 抢占式调度

这是实时系统中使用最普遍、最复杂的调度算法。在这里，任务被赋予优先级，所有其他任务中优先级最高的任务获得 CPU 时间（图 7.152）。如果一个比当前正在执行的任务优先级更高的任务准备好运行，调度器保存当前任务的上下文，并通过加载其上下文切换到更高优先级的任务。通常，最高优先级任务运行至完成，或直到它变得不可计算（例如等待资源可用）。虽然抢占式调度非常强大，但需要小心，因为编程错误可能会将高优先级任务置于无限循环中，从而不将 CPU 释放给其他任务。一些实时系统采用轮转调度和抢占式调度的组合。在这样的系统中，时间关键任务通常被赋予优先级并在抢占式调度下运行，而不太时间关键的任务在轮转调度下运行，在它们之间共享剩余的 CPU 时间。

PIC 微控制器有许多商业可用、共享软件和开源的 RTOS 软件。下面简要介绍了一些流行的 RTOS 系统。

Salvo (www.pumpkininc.com) 是一种低成本、事件驱动、基于优先级的多任务 RTOS，专为数据和程序内存有限的微控制器设计。Salvo ![](img/1211a917271e756b4192a7e17be95088_580_0.png)

### 图 7.152：抢占式调度。





可用于许多微控制器系列，并支持大量编译器，例如 Keil C51、Hi-Tech 8051、Hi-Tech PICC-18、MPLAB C18 以及许多其他编译器。演示版本（Salvo Lite）可用于评估目的。Pro 版本是面向专业应用的顶级型号，支持无限数量的带优先级任务、事件标志、信号量、消息队列以及更多功能。

CCS 编译器（www.ccsinfo.com）来自 Custom Computer Services Inc，支持一种协作式 RTOS，包含多种用于启动和终止任务、在任务之间发送消息、使用信号量同步任务等功能。

CMX-Tiny+（www.cmx.com）支持大量微控制器。这是一种抢占式 RTOS，具有大量功能，例如事件标志、循环定时器、消息队列和信号量。尽管 CMX-Tiny+ 是一种复杂的 RTOS，但其缺点是成本相对较高。

PICos18（www.picos18.com）是一种面向 PIC18 微控制器的开源抢占式 RTOS。完整的文档和源代码免费提供给希望使用该产品的人。

MicroC/OS-II（http://micrium.com）是一种抢占式 RTOS，已移植到许多微控制器，包括 PIC 系列。这是一种非常复杂的 RTOS，提供信号量、邮箱、事件标志、定时器、内存管理、消息队列以及更多功能。

FreeRTOS（www.freertos.org）是一种开源 RTOS，可用于基于微控制器的项目。这是一种抢占式 RTOS，但可以配置为协作式或混合式操作。

最后，OSA-RTOS（http://picosa.narod.ru）是一种面向 PIC 微控制器的免费 RTOS。完整的源代码和文档可供下载。OSA 是一种协作式多任务 RTOS，提供许多功能，例如信号量、数据队列、互斥量、内存池、系统服务以及更多功能。

## 项目 7.19—使用协作式多任务

这是一个简单的项目，演示如何使用 C 语言轻松实现协作式多任务。这是一个带有两位七段 LED 的事件计数器示例。该项目计数外部事件并在 LED 上显示计数。本项目使用以下任务：

- 任务 1（REFRESH_COUNT）：该任务每 3 ms 刷新一次七段 LED 并显示当前计数。
- 任务 2（EVENT）：这是事件计数器任务。假设当推按开关从逻辑 1 变为逻辑 0 时发生一个事件。
- 任务 3（CLEAR_COUNT）：该任务清除计数。推按开关的 1 到 0 跳变会清除计数。
- 任务 4（STOP_COUNT）：该任务停止计数。推按开关的 1 到 0 跳变会清除计数。

![](img/1211a917271e756b4192a7e17be95088_582_0.png)

图 7.153：项目框图。

项目的框图如图 7.153 所示。

## 项目硬件

项目的电路图如图 7.154 所示。使用两位七段显示器来显示事件计数。使用三个推按开关分别用于启动事件、清除计数和停止计数。

## 项目 PDL

项目 PDL 如图 7.155 所示。

## 项目程序

mikroC Pro for PIC

协作式调度可以使用 _switch_ 语句轻松实现。例如，一个包含三个任务的系统可以按如下方式实现：

```
for(;;)
{
state = 1;
switch(state)
{
case 1:
  Implement TASK 1
  state = 2;
  break;
case 2:
  Implement TASK 2
  state = 3;
  break;
case 3:
  Implement TASK 3
  state = 1;
  break;
}
}
```

![](img/1211a917271e756b4192a7e17be95088_583_0.png)

图 7.154：项目电路图。

```
BEGIN
    Configure PORTA, PORTB, PORTD as digital
    Configure PORTA, PORTD as outputs, RB0:RB2 as inputs
    Disable the display
    Configure TIMER0 to interrupt at every millisecond
    DO FOREVER
        CALL TASK1
        CALL TASK2
        CALL TASK3
        CALL TASK4
    ENDDO
END

BEGIN/TIMER0 Interrupt
    Re-load TMR0L
    Decrement variable Timer by 1
    Re-enable Timer0 Interrupts
END/Timer0 Interrupt

BEGIN/DISPLAY
    Extract the bit pattern of the number to be displayed
    Return the bit pattern
END/DISPLAY

BEGIN/TASK1
    IF variable Timer equals 0
        Set variable Timer to 5
        Display variable Cnt
    ENDIF
END/TASK1

BEGIN/TASK2
    IF STOP_COUNT button is pressed
        Clear Count_Flag to 0
    ENDIF
END/TASK2
BEGIN/TASK3
    IF Clear_Count button is pressed
        Clear Cnt to 0
    ENDIF
END/TASK3
BEGIN/TASK4
    IF EVENT occurred
        Wait until event is removed
        Increment variable Cnt
    ENDIF
END/TASK4
```

图 7.155：项目 PDL。

图 7.155（续）

mikroC Pro for PIC 程序清单如图 7.156 所示（MIKROC-RTOS1.C）。在程序开始时，PORTA、PORTB 和 PORTC 被配置为数字。PORTB 和 PORTD 被配置为输出，RB0、RB1 和 RB2 被配置为输入。然后，定时器 0 被配置为每毫秒产生一次中断。主程序的其余部分实现了多任务循环，任务按顺序依次执行。

任务 1 每 5 ms 刷新一次七段显示器。全局变量 Timer 被加载为 5，每次产生定时器中断时减 1。当变量 Timer 为 0 时，刷新显示器。首先刷新 MSD 位，然后通过启用相应的位使能位刷新 LSD 位。

## 双七段显示器事件计数器

在本项目中，两个共阴极七段 LED 显示器连接到 PIC18F45K22 微控制器的 PORTD，微控制器由 8 MHz 晶振驱动。位 1（右位）使能引脚连接到端口引脚 RA0，位 2（左位）使能引脚连接到微控制器的端口引脚 RA1。

该程序是一个事件计数器。3 个推按开关按如下方式连接到 PORTB：

- RB0 Event 推按开关
- RB1 Stop_Count 推按开关
- RB2 Clear_Count 推按开关

假设当 RB0 从 1 变为 0 时发生事件。当事件发生时，变量 Cnt 加 1。显示器每 5 ms 刷新一次并显示计数。按下 Stop Count 按钮禁用计数。按下 Clear Count 按钮将计数清除为 0。

该程序使用协作式多任务，通过 switch 语句实现。程序中有 4 个任务：

- TASK1：每 5 ms 刷新显示器
- TASK2：禁用计数
- TASK3：将计数清零
- TASK4：检测到事件时递增计数

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC-RTOS1.C

```
/*======================================================
#define DIGIT1 PORTA.RA0     // Display DIGIT 1 enable
#define DIGIT2 PORTA.RA1     // Display DIGIT 2 enable
#define EVENT_PORTB.RB0      // Event input (push button)
#define STOP_COUNT PORTB.RB1 // STOP_COUNT push button
#define CLEAR_COUNT PORTB.RB2 // CLEAR_COUNT push button

unsigned char state = 1;     // Initial value of state variable
unsigned char Count_Flag = 1; // Set when counting is enabled
unsigned char refresh = 0;
unsigned char Cnt = 0;       // Initial value of count
unsigned int Timer = 5;
unsigned char sButton = 0;   // Refreshing time (ms)

// Generate Timer interrupts every milliseconds

void interrupt()
{
TMR0L = 225;    // Re-load Timer0 for 1ms interrupts
Timer--;        // Decrement variable Timer
INTCON = 0x20;       // Re-enable Timer0 interrupts
}
//
// This function finds the bit pattern to be sent to the port to display a number
// on the 7-segment LED. The number is passed in the argument list of the function.
//
unsigned char Display(unsigned char no)
{
    unsigned char Pattern;
    unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,0x7D,
        0x7D,0x07,0x7F,0x6F};
Pattern = SEGMENT[no];       // Pattern to return
    return (Pattern);
}
//
// This task refreshes the 7-segment LEDs every 5 milliseconds
//
void TASK1()
{
    unsigned char Msd, Lsd;

    if(Timer == 0)       // If 5 ms has elapsed
    {
    Timer = 5;       // Re-load variable Timer
    if(refresh == 0)       // Time to refresh MSD digit ?
    {
    refresh = 1;
    DIGIT1 = 0;
    Msd = Cnt / 10;       // MSD digit
    PORTD = Display(Msd);       // Send to PORTD
    DIGIT2 = 1;       // Enable digit 2
    }
    else if(refresh == 1)       // Time to refresh LSD digit ?
    {
    refresh = 0;
    DIGIT2 = 0;       // Disable digit 2
    Lsd = Cnt % 10;       // LSD digit
    PORTD = Display(Lsd);       // Send to PORTD
    DIGIT1 = 1;       // Enable digit 1
    }
    }
}
//
// This task stops the count
//
void TASK2()
```

图 7.156：mikroC Pro for PIC 程序。





## Figure 7.156

```c
{
    if(STOP_COUNT == 0)Count_Flag = 0;    // Clear count flag to stop counting
}
```

```c
// This task clears the count
void TASK3()
{
    if(CLEAR_COUNT == 0)Cnt = 0;    // Clear the count to 0
}
```

```c
// This task increments the event counter
void TASK4()
{
    if(EVENT == 0 && Count_Flag == 1) Sbutton = 1;    // if event and counting enabled
    if(EVENT == 1 && Sbutton == 1 && Count_Flag == 1)    // if event has been removed
    {
        Cnt++;
        Sbutton = 0;    // Increment count
    }
}
```

```c
// Start of MAIN Program
void main()
{
    ANSELA = 0;    // Configure PORTA as digital
    ANSELB = 0;    // Configure PORTB as digital
    ANSELD = 0;    // Configure PORTD as digital
    TRISA = 0;     // Configure PORTA as outputs
    TRISB = 7;     // Configure RB0, RB1, RB2 as input
    TRISD = 0;     // Configure PORTD as outputs

    DIGIT1 = 0;    // Disable digit 1
    DIGIT2 = 0;    // Disable digit 2

    // Set Timer0 to interrupt at every millisecond

    TOCON = 0xC5;    // Configure TOCON register
    TMR0L = 225;     // Load TMR0L register
    INTCON = 0xA0;   // Enable Timer0 Interrupts

    // Start of multitasking loop
    while(1)
    {
        switch(state)
        {
        case 1:
            TASK1();
            state = 2;
            break;
        case 2:
            TASK2();
            state = 3;
            break;
        case 3:
            TASK3();
            state = 4;
            break;
        case 4:
            TASK4();
            state = 1;
            break;
        }
    }
}
// Do TASK1
// Next task is TASK2
// Do TASK2
// Next task is TASK3
// Do TASK3
// Next task is TASK4
// Do TASK4
// Next task is TASK1
```

TASK2 清除标志 Count_Flag，因此计数停止，即发生事件时不会产生计数。

TASK3 通过清除变量 Cnt 来清除计数。

TASK4 检查 EVENT 按钮（RB0）的状态。该按钮通常处于逻辑 1 状态。当按钮被按下时，它变为逻辑 0，并在按钮释放后恢复为逻辑 1。重要的是，我们只在按钮按下并释放时产生一个计数。当发生事件（EVENT = 0）且计数使能（Count_Flag = 1）时，该任务最初将变量 Sbutton 设置为 1。此时，按钮处于按下状态，我们必须等待按钮释放后再递增计数；否则，如果按钮保持按下状态，计数会持续递增。以下程序代码检测按钮何时被按下，并且仅在按钮释放时才递增计数：

```c
if(EVENT == 0 && Count_Flag == 1) Sbutton = 1;
if(EVENT == 1 && Sbutton == 1 && Count_Flag == 1)
{
    Cnt++;
    Sbutton = 0;
}
```

## 项目 7.20—使用带有可变 CPU 时间分配的轮询多任务

在本项目中，我们将开发和使用一种带有可变 CPU 时间分配的轮询类型多任务软件。该软件名为 RTOS.C，可以包含在多任务程序中。每个任务分配由用户选择的最大处理时间。当达到此时间，或者任务通过调用函数自动放弃 CPU 时间时，调度器会终止该任务。调度器由中断驱动，并按顺序激活任务。

用户程序中的每个任务都组织为一个 C 函数，在循环中永久运行。任务首先要做的是调用调度器函数 InitTask，该函数将任务返回地址保存在名为 TStack 的数组中。此外，每个任务的最大分配持续时间（以毫秒为单位）也存储在数组 TTime 中。PIC18F 微控制器的程序计数器宽 24 位，在函数调用或中断后存储在三个 8 位堆栈寄存器 TOSL、TOSH 和 TOSU 中（图 7.157）。调度器在保存和恢复任务返回地址期间访问这些寄存器。

图 7.158 显示了多任务调度器的程序清单。在应用程序中，主程序最初按顺序调用所有任务，以便保存它们的返回地址。然后，调用函数 StartTasks。该函数调用 SetUpTmrInt 以配置定时器 TMR0，以便定时器中断可以

![](img/1211a917271e756b4192a7e17be95088_590_0.png)

每毫秒为调度器产生一次中断。此外，任务 0 的返回地址被压入堆栈并执行 RETURN，以便任务执行从任务 0 开始。在调度器的核心，我们有定时器 ISR。ISR 确定下一个要运行的任务并执行必要的上下文切换。ISR 内执行以下操作：

- 定时器寄存器 TMR0 重新加载以用于 1 毫秒中断。
- 保存当前 CPU 寄存器 W、STATUS 和 BSR。
- 如果当前任务的分配持续时间未到期，则重新启用定时器中断，并且 ISR 将控制权交回给同一任务，不进行上下文切换。
- 否则，将当前任务的返回地址保存在数组 TStack 中。
- 确定下一个任务的任务编号，并将其返回地址压入处理器堆栈。
- 恢复下一个任务的 CPU 寄存器 W、STATUS 和 BSR。
- 重新启用定时器中断，并且 ISR 将 CPU 控制权交给下一个任务。

三个名为 TimerA、TimerB 和 TimerC 的定时器寄存器在 ISR 内每毫秒递减一次，这些寄存器可用于任务定时应用。

### 项目描述

本项目与之前的项目相同，使用两位七段 LED 并配有四个任务：

任务 1（REFRESH_COUNT）：该任务每 3 毫秒刷新一次七段 LED 并显示当前计数。

任务 2（EVENT）：这是事件计数器任务。当推按开关从逻辑 1 变为逻辑 0 时，假设发生一个事件。

任务 3（CLEAR_COUNT）：该任务清除计数。推按开关的 1–0 跳变清除计数。

任务 4（STOP_COUNT）：该任务停止计数。推按开关的 1–0 跳变清除计数。

项目的框图如图 7.153 所示。

### 项目硬件

项目的电路图如图 7.154 所示。

## 图 7.158：调度器 (RTOS.C) 程序清单。

```c
#pragma disablecontextsaving
#define freq 8                // Clock frequency
#define Prescale 64           // Timer prescaler
#define T 1000                // 1000 us (1 ms) timer
#define Timervalue 256-((T*freq/(4*Prescale)))
#define StopTask while(1){Swapp = 1; INTCON.F2 = 1;}
#define SwapTask (Swapp = 1; INTCON.F2 = 1;)
unsigned char TMR0 = Timervalue;
unsigned char Temp, Wreg, Tstatus, Tbsr, Swapp = 0;
unsigned char Saved[MaxTsk][3];
unsigned char TaskNumber = 0;
unsigned char Count[MaxTsk][4];
unsigned int TCount[MaxTsk];
unsigned int TTime[MaxTsk];
signed char TimerA, TimerB, TimerC;

// The program jumps here every 1 ms
void interrupt()
{
  TMR0L = TMR0;               // Reload timer register
  TimerA--;
  TimerB--;                   // Two general purpose timers
  TimerC--;

  Wreg = WREG; Tstatus = STATUS; Tbsr = BSR;   // Get current context

  TCount[TaskNumber]++;
  if((Swapp == 1) || (TCount[TaskNumber] >= TTime[TaskNumber]))
  {
    TCount[TaskNumber] = 0;
    if(Swapp == 1)Swapp = 0;

    Saved[TaskNumber][0] = Wreg;   Saved[TaskNumber][1] = Tstatus;
    Saved[TaskNumber][2] = Tbsr;

    // Save return address of current task
    TStack[TaskNumber][0] = TOSL;   TStack[TaskNumber][1] = TOSH;
    TStack[TaskNumber][2] = TOSU;
    asm POP

    // Get next task, and save its return address on TOS
    TaskNumber++;
    if(TaskNumber > MaxTsk - 1)TaskNumber = 0;
    asm PUSH
    Temp = TStack[TaskNumber][0];   TOSL = Temp;
    Temp = TStack[TaskNumber][1];   TOSH = Temp;
    Temp = TStack[TaskNumber][2];   TOSU = Temp;

//
// Restore task registers and return from interrupt
//
INTCON = 0x20;
Temp = Saved[TaskNumber][1]; BSR = Saved[TaskNumber][2];
WREG = Saved[TaskNumber][0]; STATUS = Temp;
}
else
{
INTCON = 0x20; WREG = Wreg;
BSR = Tbsr; STATUS = Tstatus;
}
asm retfie 0
}
//
// Set up Timer0 Interrupts every 100 microseconds
//
void SetUpTmrInt(void)
{
TOCON = 0xC5; // Prescaler = 64
TMR0L = TMR0;
INTCON = 0xA0;
}
//
// Store tasks return addresses on stack
//
void initTask(unsigned char TaskNo, unsigned int t)
{
TStack[TaskNo][0] = TOSL; TStack[TaskNo][1] = TOSH;
TStack[TaskNo][2] = TOSU; TTime[TaskNo] = t;
asm POP
}
//
// Start tasks
//
void StartTasks(void)
{
SetUpTmrInt();
Temp = TStack[0][0]; TOSL = Temp;
Temp = TStack[0][1]; TOSH = Temp;
Temp = TStack[0][2]; TOSU = Temp;
asm RETURN
}
```





## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.159 所示（MIKROC-RTOS2.C）。程序开始时，使用符号 MaxTsk 指定任务数量，并将多任务调度器文件 RTOS.C 包含在程序中。

主程序将 PORTA、PORTB 和 PORTD 配置为数字。定时器变量 TimerA 设置为 4，以便在 Task0 中将 LED 刷新时间设置为每 4 ms。然后依次调用各个任务，并调用函数 StartTasks 来启动任务并将控制权交给多任务调度器。

TASK0 每 4 ms 刷新一次七段数码管。全局变量 TimerA 被赋值为 4，每次产生定时器中断时减 1。当变量 TimerA <= 0 时，刷新显示。首先刷新 MSD 位，然后通过启用相应的位使能位刷新 LSD 位。函数调用 InitTask(0, 1) 将 Task0 的返回地址压入堆栈，并为 TASK0 分配最大 1 ms 的处理时间。

TASK1 清除标志 Count_Flag，使计数停止，即发生事件时不产生计数。函数调用 InitTask(1, 1) 将 Task1 的返回地址压入堆栈，并为 TASK1 分配最大 1 ms 的处理时间。注意，此任务使用以下代码：

```c
while(1)
{
    while(STOP_COUNT == 1); // Wait until STOP_COUNT button is pressed
    Count_Flag = 0; // Clear Count_Flag to stop counting
    SwapTask(); // Return to scheduler (Give up the CPU)
}
```

注意，由于为该任务分配了 1 ms，如果未按下按钮，程序将在此处停留至少 1 ms。检查按钮是否按下的更快方法如下代码所示。在这里，检查按钮，如果未按下，任务通过调用函数 SwapTask 释放 CPU：

```c
while(1)
{
    if(STOP_COUNT == 0)Count_Flag = 0;
    SwapTask(); // Return to scheduler (Give up the CPU)
}
```

TASK2 通过清除变量 Cnt 来清除计数。

TASK3 检查 EVENT 按钮（RB0）的状态，并在检测到事件且计数使能（Count_Flag = 1）时递增事件计数 Cnt。

## 带轮询多任务的双七段数码管事件计数器

在本项目中，两个共阴极七段 LED 数码管连接到 PIC18F45K22 微控制器的 PORTD，微控制器由 8 MHz 晶体振荡器驱动。数码管 1（右数码管）使能引脚连接到微控制器的端口引脚 RA0，数码管 2（左数码管）使能引脚连接到端口引脚 RA1。

该程序是一个事件计数器。3 个按钮开关按以下方式连接到 PORTB：

- RB0 事件按钮开关
- RB1 停止计数按钮开关
- RB2 清除计数按钮开关

假设当 RB0 从 1 变为 0 时发生事件。当事件发生时，变量 Cnt 加 1。显示每 5 ms 刷新一次并显示计数。按下 Stop Count 按钮禁用计数。按下 Clear Count 按钮将计数清除为 0。

该程序使用轮询多任务算法，并进行了修改，分配给每个任务的 CPU 时间可以由用户设置。

程序中有 4 个任务：

- TASK0: 每 5 ms 刷新显示
- TASK1: 禁用计数
- TASK2: 将计数清零
- TASK3: 检测到事件时递增计数

作者：Dogan Ibrahim  
日期：2013 年 10 月  
文件：MIKROC-RTOS5.C

```c
/*----------------------------------------
#define MaxTsk 4 // Define number of tasks
#include "RTOS.C" // Include RTOS.C file
----------------------------------------*/
#define DIGIT1 PORTA.RA0 // Display DIGIT1 enable
#define DIGIT2 PORTA.RA1 // Display DIGIT 2 enable
#define EVENT PORTB.RB0 // Event input push button
#define STOP_COUNT PORTB.RB1 // STOP_COUNT push button
#define CLEAR_COUNT PORTB.RB2 // CLEAR_COUNT push button

unsigned char refresh = 0;
unsigned char Count_Flag = 1;
unsigned char Cnt = 0;

// This function finds the bit pattern to be sent to the port to display a number
// on the 7-segment LED. The number is passed in the argument list of the function.
//
```

### 图 7.159：mikroC Pro for PIC 程序。

```c
unsigned char Display(unsigned char no)
{
    unsigned char Pattern;
    unsigned char SEGMENT[] = {0x3F,0x06,0x5B,0x4F,0x66,0x6D,
                               0x7D,0x07,0x7F,0x6F,0x6F};
    Pattern = SEGMENT[no];
    return (Pattern);
}
//
// This task refreshes the 7-segment LEDs every 5 ms
//
void TASK0()
{
    unsigned char Msd, Lsd;

    InitTask(0, 1);        // Allocate max 1 ms to TASK0
    while(1)
    {
        if(TimerA <= 0)    // Time to refresh ?
        {
            TimerA = 4;   // Reload TimerA with 4 ms
            if(refresh == 0)  // Time to refresh MSD digit ?
            {
                refresh = 1;
                DIGIT1 = 0;
                Msd = Cnt / 10;   // MSD digit
                PORTD = Display(Msd); // Send to PORTD
                DIGIT2 = 1;   // Enable digit 2
            }
            else if(refresh == 1)  // Time to refresh LSD digit ?
            {
                refresh = 0;
                DIGIT2 = 0;   // Disable digit 2
                Lsd = Cnt % 10;   // LSD digit
                PORTD = Display(Lsd); // Send to PORTD
                DIGIT1 = 1;   // Enable digit 1
            }
        }
        SwapTask();    // Return to scheduler
    }
}
//
// This task stops the count
//
void TASK1()
{
    InitTask(1, 1);    // Allocate maximum 1 ms to TASK1
    while(1)
    {
        while(STOP_COUNT == 1);       // Wait until button is pressed
        Count_Flag = 0;               // Clear count flag to stop counting
        SwapTask();                     // Return to scheduler
    }
}
```

```c
// This task clears the count
//
//
// void TASK2()
// {
//     InitTask(2, 1);             // Allocate maximum 1 ms to TASK2
//     while(1)
//     {
//         while(CLEAR_COUNT == 1);   // Wait until button is pressed
//         Cnt = 0;                 // Clear Cnt
//         SwapTask();                // Return to scheduler
//     }
// }
```

```c
// This task increments the event counter
//
// void TASK3()
// {
//     InitTask(3, 1);             // Allocate maximum 1 ms to TASK3
//     while(1)
//     {
//         while(EVENT == 1);         // Wait until button press -release
//         while(EVENT == 0);
//         if(Count_Flag == 1)Cnt++;  // Increment Cnt
//         SwapTask();                  // Return to scheduler
//     }
// }
```

```c
// Start of MAIN Program
//
// void main()
// {
//     ANSELA = 0;                  // Configure PORTA as digital
//     ANSELB = 0;                  // Configure PORTB as digital
//     ANSELD = 0;                  // Configure PORTD as digital
//     TRISA = 0;                   // Configure PORTA as outputs
//     TRISB = 7;                   // Configure RB0, RB1, RB2 as input
//     TRISD = 0;                   // Configure PORTD as outputs
// }
```

图 7.159  
续

```c
DIGIT1 = 0;       // Disable digit 1
DIGIT2 = 0;       // Disable digit 2
TimerA = 4;       // Set TimerA variable to 4ms

TASK0();          // Initialize TASK0
TASK1();          // Initialize TASK1
TASK2();          // Initialize TASK2
TASK3();          // Initialize TASK3
StartTasks();     // Start Tasks
}

图 7.159  
续
```

## 项目 7.19—步进电机控制项目—简单单极电机驱动

本项目关于在基于微控制器的系统中使用步进电机。这是一个入门项目，其中步进电机由微控制器驱动。

在深入项目细节之前，简要了解步进电机的理论和操作是有价值的。

步进电机通常用于打印机、磁盘驱动器、位置控制系统以及许多需要精确位置控制的其他系统。步进电机有各种尺寸、形状、力矩和精度。步进电机有两种基本类型：单极和双极。

### 单极步进电机

单极步进电机有两个相同且独立的带中心抽头线圈，并带有五、六或八根导线（图 7.160）。

单极步进电机可以以三种模式驱动：单相全步进序列、双相全步进序列和双相半步进序列。

### 单相全步进序列

表 7.20 显示了向电机发送脉冲的序列。每个周期包含四个脉冲。

### 双相全步进序列

表 7.21 显示了向电机发送脉冲的序列。在此操作模式下产生的转矩更高。





![](img/1211a917271e756b4192a7e17be95088_599_0.png)

### 图 7.160: 单极步进电机绕组。

### 表 7.20: 一相全步进序列。

| 步骤 | a | c | b | d |
|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 0 |
| 2 | 0 | 1 | 0 | 0 |
| 3 | 0 | 0 | 1 | 0 |
| 4 | 0 | 0 | 0 | 1 |

## 双相半步进序列

表 7.22 显示了向电机发送脉冲的序列。这种操作模式可以更准确地控制电机旋转，但每个周期需要两倍的脉冲数。

如我们在项目后面将看到的，电机可以通过功率晶体管或功率 MOSFET 晶体管连接到微控制器。

### 表 7.21: 双相全步进序列。

| 步骤 | a | c | b | d |
|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 1 |
| 2 | 0 | 1 | 0 | 0 |
| 3 | 0 | 1 | 1 | 0 |
| 4 | 0 | 0 | 1 | 1 |

### 表 7.22: 双相半步进序列。

| 步骤 | a | c | b | d |
|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 0 |
| 3 | 0 | 1 | 0 | 0 |
| 4 | 0 | 1 | 1 | 0 |
| 5 | 0 | 0 | 1 | 0 |
| 6 | 0 | 0 | 1 | 1 |
| 7 | 0 | 0 | 0 | 1 |
| 8 | 1 | 0 | 0 | 1 |

## 双极步进电机

双极步进电机有两个相同且独立的线圈和四根导线，如图 7.161 所示。

双极步进电机的控制稍微复杂一些。表 7.23 显示了驱动序列。“+”和“–”符号表示应施加到电机引脚的电压极性。双极步进电机通常使用 H 桥电路驱动。

## 项目描述

在本项目中，使用了一台单极步进电机，电机旋转 100 圈后停止。

![](img/1211a917271e756b4192a7e17be95088_600_0.png)

### 图 7.161: 双极步进电机绕组。

| 步骤 | a | c | b | d |
|---|---|---|---|---|
| 1 | + | - | - | - |
| 2 | - | + | - | - |
| 3 | - | - | + | - |
| 4 | - | - | - | + |

## 项目硬件

本项目的电路图如图 7.162 所示。在本项目中，使用了一台 UAG2 型单极步进电机。电机通过 IRL520N 型功率 MOSFET 晶体管连接到微控制器的 RB0:RB3 引脚。UAG2 是一款步进角为 18° 的小型步进电机。因此，一圈完整旋转需要 20 个脉冲。在本示例中，电机旋转 100 圈（即给出 2000 个脉冲），然后停止。每个脉冲之间插入 3-ms 延迟以减慢电机速度。

![](img/1211a917271e756b4192a7e17be95088_601_0.png)

### 图 7.162: 项目电路图。

UAG2 电机的引脚连接如下：

| 引脚 | 描述 |
|---|---|
| 1 | 第一线圈起端 |
| 3 | 第一线圈中间连接 |
| 5 | 第一线圈末端 |
| 2 | 第二线圈起端 |
| 4 | 第二线圈中间连接 |
| 6 | 第二线圈末端 |

## 项目 PDL

项目 PDL 如图 7.163 所示。

## 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.164 所示 (MIKROC-USTP1.C)。电机以一相全步进序列模式运行。在程序开始时，定义所需的旋转圈数和电机步进角。在主程序中，数组 Step 存储每个周期要发送到电机的脉冲序列。PORTB 配置为数字输出。然后，计算周期计数，并在两个 *for* 循环中向电机发送脉冲。电机旋转 100 圈，向电机发送 2000 个脉冲。每个脉冲之间插入 3-ms 延迟。因此，电机运行 6 秒。电机速度可计算为每分钟 1000 转 (rpm)。

![](img/1211a917271e756b4192a7e17be95088_602_0.png)

### 图 7.163: 项目 PDL。

## 单极步进电机项目

在本项目中，一台 UAG2 型单极步进电机通过 IRL520N 型 MOSFET 晶体管开关连接到 PIC18F45K22 微控制器的 PORTB。

程序使电机旋转 100 次然后停止。总共向电机发送 2000 个脉冲。每个脉冲之间插入 3ms 延迟。因此，电机在 6 秒内旋转 100 圈 (2000 x 3 ms = 6 s) 然后停止。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC-USTP1.C

```
const unsigned int Req_Rev_Count = 100;    // Required no of revs
const unsigned char Step_Size = 18;        // Motor Step Size (degrees)

void main()
{
    unsigned char Step[4] = {1, 2, 4, 8};
    unsigned int One_Rev_Step, Step_Count, Cycle_Count, j;
    unsigned char i;

    ANSELB = 0;        // Configure PORTB as digital
    TRISB = 0;         // Configure PORTB as digital

    One_Rev_Step = 360/Step_Size;   // No of steps for 1 revolution
    Step_Count = Req_Rev_Count*One_Rev_Step; // Total no of steps required
    Cycle_Count = Step_Count/4;     // No of cycles

    for(j = 0; j < Cycle_Count; j++)   // Do for all cycles
    {
        for(i = 0; i < 4; i++)    // Do for all steps
        {
            PORTB = Step[i];      // Send pulses to the motor
            Delay_Ms(3);          // 3 ms delay between each pulse
        }
    }
    while(1);    // End. Wait here forever
}
```

### 图 7.164: mikroC Pro for PIC 程序。

## 项目 7.20—步进电机控制项目—单极电机复杂控制

在本项目中，单极步进电机按以下顺序控制：

- 顺时针旋转 200 圈，
- 等待 5 秒，
- 逆时针旋转 50 圈，
- 等待 3 秒，
- 顺时针旋转 100 圈，
- 等待 1 秒，
- 停止。

## 项目硬件

本项目的电路图如图 7.165 所示。在本项目中，使用了一颗 UCN5804B 型步进电机控制器芯片。该芯片可以驱动小型单极步进电机，最高可达 +35 V 和 1.25 A。芯片通过其 Step（引脚 11）和 Direction（引脚 14）引脚连接到微控制器。芯片还具有半步（引脚 10）和相位（引脚 9）选择输入。根据引脚 9 和 10 的连接方式，芯片可以在一相全步进、双相全步进或双相半步进序列模式下运行。在本项目中，引脚 9 和 10 均连接到地，以在双相全步进序列模式下运行。方向输入控制电机的旋转方向。当向 Step 输入施加脉冲时，电机旋转一步。请注意，微控制器输出引脚上使用了二极管，以保护引脚免受负电压影响。

## 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.166 所示 (MIKROC-USTP2.C)。步进电机的速度取决于步进输入之间的时间延迟。如果步进之间的时间延迟为 T，电机步进常数为 β 度，则电机每秒旋转 β/T 步。由于一圈完整旋转为 360°，每秒的旋转圈数为 β/360T。每分钟的旋转圈数，即

```
RPM = 60β/360T
```

或

```
RPM = β/6T.
```

![](img/1211a917271e756b4192a7e17be95088_605_0.png)

### 图 7.165: 项目电路图。

也可以写成

T = β/6xRPM.

在本项目中，电机的 β = 18°，因此

T = 3/RPM，其中 T 的单位为秒

或

T = 3000/RPM，其中 T 的单位为毫秒。

如果所需的每分钟转数为 500 rpm（假设这低于电机可提供的最大每分钟转数），则每个步进之间的延迟为

T = 3000/500 = 6 ms

## 复杂单极步进电机旋转

在本项目中，一台 UAG2 型单极步进电机通过 UCN5804B 型电机控制器芯片连接到 PIC18F45K22 微控制器的 PORTB。

程序按要求顺时针或逆时针旋转电机，每次旋转之间设置所需的延迟量。

在本项目中，电机按以下方式旋转：

- 顺时针旋转 200 圈
- 等待 5 秒
- 逆时针旋转 50 圈
- 等待 3 秒
- 顺时针旋转 100 圈
- 等待 1 秒
- 停止

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC-USTP2.C

```
#define STEP_PORT.RB0 // UCN5804B Step input
#define DIRECTION_PORTB.RB7 // UCN5804B Direction input

const unsigned char Step_Size = 18; // Motor Step Size (degrees)
const unsigned int RPM = 500; // Required RPM

unsigned int Step_Count, Delay;

// This Function operates the stepper motor as requested. "revcnt" is the rev count, "revdir"
// is the rev direction, and "gapdly" is the intergap Delay
// If the rev count is negative the motor rotates in the required direction continuously
// If rev is equal to 0 then the motor stops

void Stepper_Motor(int revcnt, unsigned char revdir, unsigned int gapdly)
{
    unsigned int k,p;

    if(revcnt < 0)
    {
        DIRECTION = revdir;
        for(;)
        {
            // Send pulse to the motor
            STEP = 1;
            STEP = 0;
            VDelay_Ms(Delay);
        }
    }
}
```

### 图 7.166: mikroC Pro for PIC 程序。





```
}
else
{
  p = revcnt*Step_Count;
  DIRECTION = revdir;
  for(k = 0; k < p; k++)
  {
    STEP = 1;          // Send pulse to the motor
    STEP = 0;
    VDelay_Ms(Delay);
  }
  for(k = 0; k < gapdly; k++)Delay_Ms(1);  // Inter command delay
}
```

```
//
// This is the main program. The required Rev_Count, Rev_Direction, and Inter_Delay
// must be specified here. In this example, the motor rotates 200 revs clockwise, then
// waits 5s, rotates 50 revs anticlockwise, waits 3s, rotates 100 revs clockwise, waits
// 1s and then stops
//
void main()
{
  int Rev_Count[] = { 200, 50, 100, 0};    // 0 is the terminator
  unsigned char Rev_Direction[] = { 0, 1, 0};  // 0=clockwise, 1=anticlockwise
  unsigned char Inter_Delay[] = {5000, 3000, 1000};  // Delay in ms

  unsigned char j;

  ANSELB = 0;          // Configure PORTB as digital
  TRISB = 0;           // Configure PORTB as digital
  Step = 0;            // Step 0 to start with

  j = 0;
  Delay = 3000/RPM;    // Delay after each command
  Step_Count = 360/Step_Size;

  while(Rev_Count[j] != 0)
  {
    Stepper_Motor(Rev_Count[j], Rev_Direction[j], Inter_Delay[j]);
    j++;
  }

  while(1);            // End. Wait here forever
}
```

程序中使用三个数组来指定所需的转数、旋转方向和步间间隔；

Rev_Count：此数组存储所需的转数。0 项指定数组的结束。负值表示电机需要在指定方向上连续旋转。

Rev_Direction：此数组存储对应的电机旋转方向。0 指定顺时针，1 指定逆时针旋转。

Inter_Delay：此数组存储每个命令后所需的延迟。

对于本项目中的示例，数组应具有以下值：

```
Rev_Count[ ] = {200, 50, 100, 0}; // 0 is the terminator
Rev_Direction[ ] = {0, 1, 0}; // 0 = clockwise 1 = anticlockwise
Inter_Delay[ ] = {5000, 3000, 1000}; // Delay is in ms
```

程序开始时，符号 STEP 和 DIRECTION 分别分配给端口引脚 RB0 和 RB7。然后，初始化上述数组，计算步数，并形成一个循环。在该循环内，通过调用函数 Stepper_Motor 激活电机。该数组有三个参数：转数、旋转方向和每个命令后的延迟。如果转数为负，则电机在指定方向上连续旋转。当转数指定为 0 时，旋转停止。电机通过设置所需方向，然后向 UCN5804N 控制器芯片的 STEP 输入发送脉冲来旋转。

## 项目 7.21—步进电机控制项目—简单双极电机驱动

### 项目描述

在本项目中，使用双极步进电机。电机向一个方向旋转 10 转，然后停止 5 秒，接着向另一个方向旋转 10 转，然后停止。

![](img/1211a917271e756b4192a7e17be95088_609_0.png)

图 7.167：项目电路图。

## 项目硬件

项目的电路图如图 7.167 所示。在本项目中，使用 A3967SLB 型双极步进电机控制器芯片。该芯片可通过其 MS1 和 MS2 输入以以下模式操作双极步进电机：

- 全步，
- 半步，
- 四分之一步，
- 八微步。

在本项目中，使用全步模式，其中 MS1 = MS2 = 0。其他感兴趣的引脚有：

STEP：该引脚上的低到高跳变使电机旋转一步。

ENABLE：此输入（低电平有效）启用芯片输出。

RESET：此引脚（低电平有效）复位芯片。正常操作期间 RESET = 1。

SLEEP：此引脚（低电平有效）将芯片置于睡眠模式以降低功耗。

DIR：此引脚控制旋转方向。

OUT1A/B：这些是线圈 1 的连接。

OUT2A/B：这些是线圈 2 的连接。

本项目使用 mikroElektronika 双极步进电机驱动板。该板插入 EasyPIC V7 开发板的 PORTB。该板（图 7.168）具有以下特性：

- 750 mA、30 V 输出额定值，
- 全步和微步模式，
- 与双极步进电机直接接口，
- 与 EasyPIC V7 开发板完全兼容。

双极步进电机驱动板与 PORTB 之间的连接如下：

| PORTB | 驱动板 |
|---|---|
| RC0 | ENABLE |
| RC1 | STEP |
| RC2 | RESET |
| RC3 | SLEEP |
| RC4 | MS1 |
| RC5 | MS2 |
| RC6 | DIR |

![](img/1211a917271e756b4192a7e17be95088_610_0.png)

图 7.168：mikroElektronika 双极步进电机驱动板。

![](img/1211a917271e756b4192a7e17be95088_611_0.png)

图 7.169：39HS02 双极步进电机。

本项目使用的电机类型是 39HS02（图 7.169）。该电机具有以下特性：

- 1.8° 步距角（一圈 200 步），
- ±5% 步距角精度，
- 0.6 A 相电流，
- 四根引线（线圈 1：棕色 + 灰色，线圈 2：橙色 + 绿色）。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.170 所示（MIKROC-BSTP.C）。程序开始时，用符号定义控制器引脚。在主程序中，启用控制器芯片。然后，形成一个循环，向电机发送 2000 步（10 转）以一个方向（DIR = 0）旋转。5 秒延迟后，改变方向（DIR = 1），并向电机发送另外 2000 步以使其反向旋转。请注意，每步之间插入 1 毫秒延迟，因此旋转速度为 RPM = 1.8°/6 x 1 x 10^-3 s = 300。

### MPLAB XC8

MPLAB XC8 程序如图 7.171 所示（XC8-BSTP.C）。该程序与 mikroC 版本类似。

## 双极步进电机旋转

在本项目中，一种 39HS 型双极步进电机通过 A3967SLB 型双极电机控制器芯片连接到 PIC18F45K22 微控制器的 PORTB。

程序使电机顺时针旋转 10 转，停止 5 秒，然后逆时针旋转 10 转并停止。

39HS 电机的步距角为 1.8 度，因此，一圈需要向电机发送 200 个脉冲（步）。对于 10 转，需要发送 2000 个脉冲。DIR 输入控制旋转方向。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC.BSTP.C

```
/******************************************************************/
#define ENABLE PORTB.RB0 // A3967SLB ENABLE input
#define STEP PORTB.RB1 // A3967SLB STEP input
#define RST PORTB.RB2 // A3967SLB RESET input
#define SLP PORTB.RB3 // A3967SLB SLEEP input
#define MS1 PORTB.RB4 // A3967SLB MS1 input
#define MS2 PORTB.RB5 // A3967SLB MS2 input
#define DIR PORTB.RB6 // A3967SLB DIR input
//
// This is the main program. The motor turns 10 revolutions clockwise with 1ms delay
// between each step. Then the motor stops for 5 seconds. The motor then rotates
// anticlockwise for 10 revolutions and then stops.
//
void main()
{
  unsigned int i;

  ANSELB = 0; // Configure PORTB as digital
  TRISB = 0; // Configure PORTB as digital

  // A3967SLB chip configuration
  //
  ENABLE = 0; // Enable the controller chip
  RST = 1; // Disable RESET
  SLP = 1; // Disable SLEEP
  MS1 = 0; // Full-step sequence
  MS2 = 0;
  STEP = 0; // Step = 0 to start with

  // First rotate clockwise 10 revolutions
  //
  DIR = 0;
  for(i = 0; i < 2000; i++)
  {

```

图 7.170：PIC 的 mikroC 程序。





```
STEP = 1;
// Send STEP pulses
STEP = 0;
Delay_Ms(1);
}
Delay_Ms(5000); // Wait 5 s
// Now rotate anticlockwise 10 revolutions
// DIR = 1;
for(i = 0; i < 2000; i++)
{
STEP = 1; // Send STEP pulses
STEP = 0;
Delay_Ms(1);
}
// End. Wait here forever
} while(1);
```

图 7.170（续）

## 项目 7.22—直流电机控制项目—简单电机驱动

直流电机广泛应用于许多工业、商业和家用领域。在本项目中，直流电机通过顺时针或逆时针旋转来控制。

直流电机的简化电气电路图如图 7.172 所示。

电机转矩与流过电机的电流成正比：

T = K_T i. (7.2)

反电动势由以下公式给出：

V_e = K_e w, (7.3)

其中 w 为电机角速度（弧度/秒）。我们可以为电机电路写出以下公式：

V - V_e = Ri + L di/dt (7.4)

或

V = Ri + L di/dt + K_e w. (7.5)

同时，

T = J dw/dt. (7.6)

```
/********************************************************************************
 * BIPOLAR STEPPER MOTOR ROTATION
 ************************************************************************************/
```

在本项目中，一款 39HS 型双极步进电机通过一款 A3967SLB 型双极电机控制芯片连接到 PIC18F45K22 微控制器的 PORTB。

该程序使电机顺时针旋转 10 圈，停止 5 秒，然后逆时针旋转 10 圈并停止。

39HS 电机的步距角为 1.8 度，因此，一圈完整旋转需要向电机发送 200 个脉冲（步）。对于 10 圈，我们需要发送 2000 个脉冲。DIR 输入控制旋转方向。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：XC8-BSTP.C

```
#include <xc.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP

#define _XTAL_FREQ 8000000

#define ENABLE PORTBbits.RB0       // A3967SLB ENABLE input
#define STEP PORTBbits.RB1         // A3967SLB STEP input
#define RST PORTBbits.RB2          // A3967SLB RESET input
#define SLP PORTBbits.RB3          // A3967SLB SLEEP input
#define MS1 PORTBbits.RB4          // A3967SLB MS1 input
#define MS2 PORTBbits.RB5          // A3967SLB MS2 input
#define DIR PORTBbits.RB6          // A3967SLB DIR input

// This function creates seconds delay. The argument specifies the delay time in seconds
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(i = 0; j < s; i++)
    {
        for(i = 0; i < 100; i++)_delay_ms(10);
    }
}

// This is the main program. The motor turns 10 revolutions clockwise with 1ms delay
// between each step. Then the motor stops for 5 seconds. The motor then rotates
// anticlockwise for 10 revolutions and then stops.
void main()
{
    unsigned int i;
    ANSELB = 0;
    TRISB = 0;
    // Configure PORTB as digital
    // Configure PORTB as digital
    //
    // A3967SLB chip configuration
    //
    // Enable the controller chip
    ENABLE = 0;
    // Disable RESET
    RST = 1;
    // Disable SLEEP
    SLP = 1;
    // Full-step sequence
    MS1 = 0;
    MS2 = 0;
    // Step = 0 to start with
    STEP = 0;
    //
    // First rotate clockwise 10 revolutions
    //
    DIR = 0;
    for(i = 0; i < 2000; i++)
    {
        STEP = 1;
        // Send STEP pulses
        STEP = 0;
        _delay_ms(1);
    }
    Delay_Seconds(5);
    // Wait 5 s
    //
    // Now rotate anticlockwise 10 revolutions
    //
    DIR = 1;
    for(i = 0; i < 2000; i++)
    {
        STEP = 1;
        // Send STEP pulses
        STEP = 0;
        _delay_ms(1);
    }
    // End. Wait here forever
    while(1);
}
```

图 7.171：MPLAB XC8 程序。

![](img/1211a917271e756b4192a7e17be95088_615_0.png)

图 7.172：直流电机简化电气电路，其中，R 为电机电阻；L 为电机电感；J 为电机惯量；Vb 为反电动势（emf）。

因此，由公式 (7.2) 和 (7.6) 得：

\( i = J/K_T \, dw/dt \). (7.7)

结合公式 (7.5) 和 (7.7)，

\( V = \frac{RJ}{K_T} \frac{dw}{dt} + \frac{LJ}{K_T} \frac{d^2w}{dt^2} + K_e w \). (7.8)

在小型电机中，电感可以忽略不计。如果我们从公式 (7.8) 中去掉二阶电感项，则得到

\( V = \frac{RJ}{K_T} \frac{dw}{dt} + K_e w \). (7.9)

对两边进行拉普拉斯变换，电机转速与施加电压之间的关系简单地由以下公式给出：

\( \frac{w(s)}{V(s)} = \frac{K_T}{K_T K_e + RJ s} \). (7.10)

我们可以如图 7.173 所示展示直流电机的开环传递函数。

闭环电机传递函数用于速度控制应用。图 7.174 显示了闭环传递函数，其中电机转速通过光学编码器或测速发电机进行感应，并与所需转速进行比较。数字控制器通常是微控制器或 PC，用于生成控制信号以驱动电机获得所需转速。

## 项目描述

本项目旨在控制直流电机的旋转方向。使用了两个按钮开关：一个用于控制方向，另一个用于启动/停止电机。

![](img/1211a917271e756b4192a7e17be95088_616_0.png)

图 7.173：直流电机开环传递函数。

![](img/1211a917271e756b4192a7e17be95088_616_1.png)

图 7.174：闭环直流电机速度控制。

![](img/1211a917271e756b4192a7e17be95088_617_0.png)

图 7.175：项目框图。

图 7.175 显示了项目的框图。

## 项目硬件

项目的电路图如图 7.176 所示。H 桥电路由四个 MOSFET 晶体管构成，连接到微控制器的 PORTB。电机按以下表格控制：

| 开/关按钮 | 方向按钮 | RB3 | RB2 | RB1 | RB0 | 电机状态 |
|---|---|---|---|---|---|---|
| 0 | X | 0 | 0 | 0 | 0 | 0 (0x00) 关闭 |
| 1 | 0 | 0 | 1 | 0 | 1 | 1 (0x05) 顺时针 |
| 1 | 1 | 1 | 0 | 1 | 0 | 0 (0x0A) 逆时针 |

![](img/1211a917271e756b4192a7e17be95088_617_1.png)

图 7.176：项目电路图。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.177 所示（MIKROC-DCMTR1.C）。符号 ONOFF 和 DIR 分别分配给 I/O 端口 RA0 和 RA1。电机由两个按钮控制，可顺时针旋转、逆时针旋转或停止。

```
/********************************************************************
 DC MOTOR CONTROL
 =============================================

 In this project a DC motor is connected to PORTB of a microcontroller via an H-bridge circuit,
 constructed from 4 MOSFET transistors.

 Two push-button switches are used to control the motor. Normally the motor rotates
 anticlockwise. Pressing the DIR button changes the direction of rotation. Pressing the ON/OFF
 button stops the motor.

 Author: Dogan Ibrahim
 Date: October 2013
 File: MIKROC-DCMTR1.C
********************************************************************/
#define ONOFF PORTA.RA0
#define DIR PORTA.RA1
#define ON 1
#define ClockWise 0x05
#define AntiClockWise 0x0A

// Two buttons are used to control the motor movements: The motor turns clockwise,
// anticlockwise, or stops
//
void main()
{
  ANSELA = 0;       // Configure PORTA as digital
  ANSELB = 0;       // Configure PORTB as digital
  TRISA = 0;        // Configure PORTB as output
  TRISA = 3;        // Configure RA0 and RA1 as inputs

  for(;;)           // Do forever
  {
    if(ONOFF == ON) // The motor is normally ON
    {
      if(DIR == 0)
        PORTB = ClockWise;
      else
        PORTB = AntiClockWise;
    }
    else
      PORTB = 0;    // If the ON/OFF button is pressed, stop the motor
  }
}
```

图 7.177：mikroC Pro for PIC 程序。

![](img/1211a917271e756b4192a7e17be95088_619_0.png)

图 7.178：使用 LMD18200T 进行直流电机控制。

与使用四个晶体管不同，我们也可以使用电机控制器芯片，例如 LMD18200T（图 7.178）。该芯片直接连接到电机。对于固定速度应用，我们可以向 PWM 输入施加逻辑 1。DIR 输入控制电机方向。

## 项目 7.23—用于电机速度测量的自制光学编码器

光学编码器用作电机速度和位置控制应用中的传感器。有几种可用的光学传感器类型，例如增量传感器、绝对传感器和线性传感器。本书未涵盖编码器技术，感兴趣的读者可以在互联网上搜索更多信息和制造商数据表。

在本项目中，我们将探讨一种光学传感器的设计，用于测量和显示电机转速。在该设计中，一个圆形盘片连接到待测速度的电机轴上。盘片边缘等距开有孔（图 7.179）。一个光源（例如红外线）发出光线，当盘片旋转时，光线穿过这些孔。在盘片的另一侧，一个光探测器感应孔是否从其前方通过。然后将此信息传递给微控制器，微控制器在给定时间间隔内计数从探测器前方通过的孔的数量。然后将该读数转换为电机转速。





## 项目硬件

![](img/1211a917271e756b4192a7e17be95088_620_0.png)

在本项目中，一个带有八个孔的小盘片固定在电机轴上（图 7.180）。孔数增加时，精度会提高。大多数商用编码器提供 ≥200 个孔。红外光源和光探测器对在

![](img/1211a917271e756b4192a7e17be95088_620_1.png)

本项目中使用，如图 7.181 所示。光探测器的输出连接到微控制器的 RA0 引脚。电机转速在 LCD 上显示。

## 项目程序

```
mikroC Pro for PIC
```

在本项目中，微控制器的 Timer0 被配置为每 100 ms 产生一次中断，并在该时间间隔内计数经过探测器前的孔数。如果 n 是 100 ms 内经过的孔数，那么每秒经过的孔数为 10n。如果 N 是编码器盘片上的孔数，那么盘片每秒旋转 10n/N 转，即，

电机转速 = 10n/N 转/秒

在本项目中，N = 8，因此

电机转速 = 10n/8 = 1.25n 转/秒

转速通常以转/分钟为单位测量。因此，将右边乘以 60，我们得到

电机转速（转/分钟）= 60 × 1.25n = 75n。

## 光学编码器电机转速测量

本项目使用自制光学编码器。编码器有 8 个孔，并连接到直流电机轴。使用红外光源和探测器，并连接到微控制器以计数经过探测器前的孔数。然后以 RPM 计算转速并在 LCD 上显示。

Timer 0 被配置为 16 位模式，以每 100 ms 产生一次中断。在 100 ms 内经过探测器前的孔数被计数，然后如文中所述计算 RPM。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC-ENCODER.C

```
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_DS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define ENCODER PORTA.RA0
unsigned int RPM, Cnt=0;
unsigned char Txt1[] = "RPM= ";
unsigned char DsplCnt=0;

void interrupt(void)
{
  TMR0H = 0x3C;       // Reload TMR0 for 100ms interrupts
  TMR0L = 0xB0;
  RPM = 75*Cnt;
  IntToStr(RPM, Txt1+4); // Convert to string
  Cnt = 0;
  DsplCnt++;
  if(DsplCnt == 10)   // 1 s ?
  {
    DsplCnt = 0;
    Lcd_Cmd(_LCD_CLEAR); // Clear LCD
    Ltrim(Txt1+4);       // Remove leading spaces
  }
  Lcd_Out(1,1,Txt1);
    // Display speed every second
    INTCON.T0IF = 0;
    // Re-enable TMR0 interrupts
}

//
// Two buttons are used to control the motor movements: The motor turns clockwise,
// anticlockwise, or stops
//
void main()
{
    ANSELA = 0; // Configure PORTA as digital
    ANSELB = 0; // Configure PORTB as digital
    TRISB = 0; // Configure PORTB as output
    TRISA = 1; // Configure RA0 as input
    Lcd_Init(); // Initialize LCD
    // Configure TMR0 is 16 bit mode to generate interrupts every 100 ms
    T0CON = 0x85; // 16-bit mode, prescaler = 4
    TMR0H = 0x3C; // Load 0x3CB0 for 100 ms interrupts
    TMR0L = 0x0B;
    INTCON = 0xA0; // Enable TMR0 and global interrupts
    while(1)
    {
        while(ENCODER == 0); // Wait if 0
        Cnt++; // Increment encoder count
        while(ENCODER == 1); // Wait if 1
    }
}
```

### 图 7.182（续）

因此，通过计数 100 ms 内经过探测器前的孔数，我们可以轻松求出电机转速（转/分钟）。

在某些应用中，电机转速以弧度/秒为单位测量。由于每转为 2π 弧度，电机在 1 s 内的旋转量为 10n × 2π/N。因此，电机转速（弧度/秒）由以下公式给出：

电机转速（弧度/秒）= 10n × 2π/N。

在本项目中，N = 8，因此，

电机转速（弧度/秒）= 7.85n。

mikroC Pro for PIC 程序清单如图 7.182 所示。主程序初始化 LCD，配置定时器，然后进入无限循环。在该循环内，经过探测器前的孔数被计数并存储在变量 Cnt 中。

Timer 0 被配置为 16 位模式，以每 100 ms 产生一次中断。100 ms（100,000 µs）中断要加载到定时器寄存器中的值计算如下：

```
TMR0H:TMR0L = 65536 – 100,000/(4 × T × Prescaler).
```

在时钟频率为 8 MHz（T = 0.125 µs）且分频器值为 4 时，

```
TMR0H:TMR0L = 15,536 which is 0x3CB0 in hexadecimal
```

即，TMR0H = 0x3C 且 TMR0L = 0xB0。

在 ISR 内，电机转速以转/分钟计算。转速每秒（每进入 10 次 ISR）在 LCD 上显示一次。本项目使用的电机转速为 5800 RPM，显示如下：

```
RPM = 5800
```

## 项目 7.24—直流电机闭环转速控制—开/关控制

本项目关于使用微控制器对直流电机进行闭环转速控制。在项目中，使用光学编码器检测电机转速并应用反馈以实现所需转速。电机控制信号采用 PWM 波形形式。

PWM 波形常用于电源控制应用，如电机控制、泵控制和加热控制。通过改变占空比（导通时间），我们可以控制施加到负载的平均电压（或功率）。

如果 Vi 是 PWM 信号的幅值，则提供给负载的平均电压由以下公式给出：

```
Average voltage = \frac{t_{ON}}{t_{ON} + t_{OFF}} \cdot V_i = \frac{t_{ON}}{T} \cdot V_i.
```

tON 与平均输出电压之间的关系是线性的，当 tON 从 0 变化到 T（0–100% 占空比）时，提供给负载的平均电压从 0 变化到 +Vi。因此，我们可以通过控制 tON 时间来控制电机电压，从而控制电机转速。

在本项目中，使用微控制器的内置 PWM 模块生成 PWM 信号。我们可以选择几千赫兹到 ≥ 10 kHz 的 PWM 频率。这里，我们选择了 10 kHz（T = 0.1 ms）。我们可以找到生成所需 PWM 波形的寄存器值。在 8-MHz 时钟下：

```
PR2 = \frac{\text{PWM period}}{\text{TMR2 prescale value} * 4 * T_{OSC}} - 1
```

或

```
PR2 = \frac{0.1 \times 10^{-3}}{4 * 4 * 0.125 \times 10^{-6}} - 1 = 49 \text{ or } 0x31 \text{ in hexadecimal.}
```

同样，

```
CCPR1L : CCP1CON<5 : 4> = \frac{\text{PWM pulse width}}{\text{TMR2 prescale value * T}_{OSC}}
```

或

```
CCPR1L : CCP1CON<5 : 4> = \frac{\text{Duty cycle} \times 10^{-3}}{4 + 0.125 \times 10^{-6}} = 2000 \times \text{Duty cycle},
```

其中占空比以毫秒为单位。

因此，对于 0.001 ms 的占空比，CCPR1L:CCP1CON<5:4> = 2，这给出的平均电压为

```
Average voltage = \frac{0.001}{0.1} V_i = 0.01 V_i
```

对于 100% 占空比，占空比 = 0.1 ms 且

CCPR1L:CCP1CON<5:4> = 200，这给出的平均电压等于 $V_i$。

总结来说，当我们将寄存器值从 2 变更到 200 时，施加到电机的平均电压将从 0.01$V_i$ 线性变化到 $V_i$。结合上述方程，我们可以写出平均负载电压的表达式如下：

```
Average load voltage = \frac{\text{CCPR1L : CCP1CON} < 5 : 4 >}{2000 \times 0.1} V_i
```

或

```
Average voltage = \frac{\text{CCPR1L : CCP1CON}(5 : 4)}{200} V_i,
```

加载到 CCPR1L:CCP1CON<5:4> 的值从 2 变化到 200。

CCPR1L:CCP1CON<5:4> 寄存器组合宽 10 位。假设要加载到寄存器对中的数为整数 N，则要加载到 CCPR1L 的值可以通过将 N 右移 2 位得到。要加载到 CCP1CON 的第 5 和第 4 位的数可以通过取 N 的两个最低有效位并左移 4 位得到。然后将 CCP1CON 的第 2 和第 3 位设置为 1 以



PWM操作。以下程序代码展示了如何加载PWM寄存器对：

```
CCPR1L = N >> 2;
Temp = N & 0x03;
Temp = Temp << 4;
CCP1CON = Temp | 0x0C;
```

在本项目中，使用了前一项目中描述的自制光学编码器（带有八个孔）。编码器数据每10 ms读取一次。如果n是0.01秒内通过探测器前方的孔数，那么1秒内有100n个孔通过。如果N是编码器上的孔数，电机转速由以下公式给出：

Motor speed = 100n/N 转/秒

当N = 8时，

Motor speed = 100n/8 = 12.5 转/秒

或

电机转速（转/分）= 750n

定时器中断TMR0设置为每10 ms产生一次中断，电机转速在中断服务例程中计算。

假设预分频值为128，时钟为8 MHz（T = 0.125 µs），10 ms中断的TMR0寄存器值可由以下公式得出：

TMR0L = 256 - 10000/(4 x 0.125 x 128) = 100.

## 项目硬件

项目电路图如图7.183所示。电机转速通过光学编码器反馈至微控制器的RA0输入。微控制器的PWM输出通过MOSFET晶体管驱动电机。一个LCD连接到PORTB，用以显示实际电机转速（转/分）。

![](img/1211a917271e756b4192a7e17be95088_627_0.png)

图7.183：项目电路图。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC程序清单如图7.184所示（MIKROC-MTRONOFF.C）。在主程序开始时，配置I/O端口并初始化LCD。然后，配置PWM模块以产生周期为9.1 ms的脉冲。定时器2用于为PWM模块提供时钟，定时器0配置为每10 ms产生一次中断。所需转速设置为2000 RPM，死区为100，即要求保持转速在2000 ± 100 RPM之间。主程序的其余部分计数编码器脉冲。

在中断服务例程中，重新加载定时器寄存器TMR0L，计算电机转速，并使用以下程序代码应用开/关控制动作：

```
/* IF SLOW */
if(RPM < (DesiredRPM - Deadband))
{
    SetSpeed(200); // Rotate motor FAST
}
/* IF FAST */
if(RPM > (DesiredRPM + Deadband))
{
    SetSpeed(2); // Rotate motor SLOW
}
```

## 闭环开/关电机转速控制

在本项目中，使用反馈和简单的开/关型控制来控制直流电机。电机转速使用自制光学编码器进行测量。

如果电机转速高于所需转速，则切断电机供电；反之，如果电机转速低于所需转速，则向电机施加全功率。

电机通过VN66AFD型MOSFET晶体管连接到微控制器。微控制器的PWM模块用于向电机提供控制脉冲。一个LCD连接到PORTB，LCD每秒显示一次实际电机转速。

光学编码器连接到微控制器的RA0输入。电机由CCP1 (RC2)输出驱动。

使用自制光学编码器。编码器有8个孔，并连接到直流电机轴上。使用红外光源和探测器，并连接到微控制器以计数通过探测器前方的孔数。然后以RPM计算转速并在LCD上显示。

作者：Dogan Ibrahim
日期：2013年10月
文件：MIKROC-MTRONOFF.C

```
LCD module connections:
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define ENCODER PORTA.RA0
unsigned int Cnt = 0;
unsigned int RPM, DesiredRPM, DeadBand;
unsigned char Txt[7] = "RPM=   ";
unsigned char DsplyCnt = 0;

//
// This function sets the motor speed
//
```

图7.184：mikroC Pro for PIC程序。

```
void SetSpeed (unsigned char N)
{
    unsigned char Temp;

    CCPR1L = N >> 2;
    Temp = N & 0x03;
    Temp = Temp << 4;
    CCP1CON = Temp | 0x0C;
}
```

// 这是定时器0中断服务例程。程序每10 ms跳转到这里。
// 实际电机转速与所需转速进行比较，电机要么
// 以全电压（最大转速）运行，要么以低电压（最小转速）运行。电机
// 转速在LCD上显示。

```
void interrupt(void)
{
    TMR0L = 100;        // Reload Timer register
    RPM = 750*Cnt;      // Actual motor speed (in RPM)
    Cnt = 0;

    /* IF SLOW */
    if(RPM < (DesiredRPM - Deadband))
    {
        SetSpeed(200);    // Rotate motor FAST
    }

    /* IF FAST */
    if(RPM > (DesiredRPM + Deadband))
    {
        SetSpeed(2);      // Rotate motor SLOW
    }

    DsplyCnt++;
    if(DsplyCnt == 100)    // 1 second (10msx100=1s) ?
    {
        DsplyCnt = 0;
        Lcd_Cmd(_LCD_CLEAR);   // Clear LCD
        Lcd_Out(1,1,"RPM=");   // Convert into string
        Ltrim(Txt+4);          // Remove leading spaces
        Lcd_Out(1,1,Txt);      // Display speed every second
    }

    INTCON.T0IF = 0;    // Re-enable TMR0 interrupts
}
```

// 所需RPM设置为2000，DeadBand设置为100 RPM

```
void main()
{
    ANSELA = 0;        // Configure PORTA as digital
    ANSELB = 0;
    ANSELC = 0;
    TRISA = 1;
    TRISB = 0;
    // Configure PORTB as digital
    // Configure PORTC as digital
    // Configure RA0 as input
    // Configure RB0 as input
    LCD_Init();
    // Initialize LCD
    // Configure the PWM module
    //
    // Set Timer 2 ON and prescaler to 4
    T2CON = 0x05;
    // Load Timer 2 PR2 register with 49
    PR2 = 0x31;
    // Motor Off to start with
    CCPR1L = 0;
    // Configure CCP1 (RC2) as output
    TRISC = 0;
    // Enable PWM module
    CCP1CON = 0x0C;
    // Use Timer 2 for the PWM module (CCP1)
    CCPTMRS0 = 0;
    // Configure TMR0 in 8 bit mode to generate interrupts every 10ms
    //
    // 8-bit mode, prescaler = 128
    T0CON = 0xC6;
    TMR0L = 100;
    // Timer value for 10ms timer overflow
    INTCON = 0xA0;
    // Enable TMR0 interrupts

    DesiredRPM = 2000;
    DeadBand = 100;
    // Desired RPM
    // Deadband range

    while(1)
    {
        while(ENCODER == 0);
        Cnt++;
        while(ENCODER == 1);
    }
}
```

图7.184（续）

函数SetSpeed相应地加载PWM模块的CCPR1L和CCP1CON寄存器。LCD每秒显示一次实际电机转速。

# 索引

注：带有“f”的页码表示图表；“t”表示表格。

## A

- A39675LB双极步进电机，609
- Ab函数，47
- 以太网访问方法，510–513
  - 电子邮件，512
  - 使用自定义应用程序，512
  - 使用HyperTerminal，511
  - 在PC上使用Web浏览器，511，511f
- Acos函数，48
- 动作命令，339
- 有源RFID标签，370
- ADC_Get_Sample函数，504，535
- ADC_Init函数，503–504
- Adc_Read()函数，131–136，144–146
- 实时闹钟，436–439，436f–438f，440f
- GLCD高度表显示，490–501，491f，493f，495f–496f，501f
- 任意波形生成，229–232，232f–233f，235f
- 数组，12–14
  - 字符，12–13
- Asin函数，48
- 汇编语言指令，45
- 汇编程序，2
- Atan函数，48
- Atan2函数，48
- 自动项目参见CAN总线；本地互连网络（LIN）总线

## B

- GLCD气压计显示，490–501，491f，493f，495f–496f，501f
- 波特率，290，303–304
- BEGIN-END，52，52f
- CAN总线有偏分割终止，552–553
- 双极A/D转换器，216
- 双极步进电机，600
  - 驱动，608–611，609f–612f，614f
  - 驱动序列，601f
  - 绕组，600f
- CAN总线中的比特填充，556
- 蓝牙，5f
  - 主机模式中的串行通信，361–369，362f，364f，368f
  - 程序测试，368–369
  - 从机模式中的串行通信，333–361，335f–336f，338f，338f–339f，343f–348f，353f–354f，356f
    - 建立连接，342
    - 手动连接，342–346
    - 修改，355
    - 编程，352–355
    - 项目测试，355
  - RN4X蓝牙，334–335，334f
- BusyUSART函数，199
- 蜂鸣器，156

## C

- C，<address>命令，341
- 带键盘和液晶显示器的计算器，190–201，190f–194f，202f
  - 使用内置键盘功能的程序，197f，198–201，199f
  - 基于PC的，304–306，305f，307f，310f
- CAN总线，535–536，550–577，551f
  - 比特填充，556
  - 配置模式，561
  - 数据帧，553–555
  - 禁用模式，561
  - 错误帧，555
  - 错误识别模式，562
  - 仅监听模式，561
  - 环回模式，561
  - 消息接收，562–563
  - 消息发送，562
  - 名义比特时序，556–558
  - 正常操作模式，561
  - 过载帧，555–556
  - PIC微控制器接口，558–559，558f–559f
  - PIC18F258微控制器，559–561
  - 远程帧，555
  - 温度传感器和显示项目，568–569，569f–570f，577f
    - COLLECTOR处理器，569
    - COLLECTOR程序，574–577，575f
    - DISPLAY处理器，569–570
    - DISPLAY程序，570–574，571f
  - 终止方法，553f





## C

### CAN 总线
- 时序参数计算，563–564
- CAN_Initialize 函数，565, 574
- CANGetOperationMode 函数，565
- CANRead 函数，567
- CANSetBaudRate 函数，566
- CANSetFilter 函数，566
- CANSetMask 函数，566
- CANSetOperationMode 函数，565
- CANWrite 函数，567

### 卡片识别寄存器 (CID)
- 450

### 卡片特定数据寄存器 (CSD)
- 450

### 带碰撞检测的载波侦听多路访问 (CSMA/CD) 协议
- 509
- 带消息优先级仲裁 (CSMA/CD + AMP)，550

### 大小写敏感
- 11

### CCS C 编译器
- 10, 581

### 更改命令
- 339

### 字符数组
- 12–13

### 时钟板
- 310–311

### RFID
- 372f

### 时钟
- 实时，414–435, 421f–422f, 426f, 428f, 430f
- 闹钟，436–439, 436f–438f, 440f

### 时钟边沿模式
- 401

### 时钟极性 (CP)
- 404, 404f

### 闭环直流电机速度控制
- 616, 616f, 624–630, 627f–628f

### CloseUSART 函数
- 299

### CMX-Tiny+
- 581

### 命令帧标识符
- 538

### 注释
- 11

### 共阳极七段数码管
- 109, 116f–117f

### 共阴极七段数码管
- 109, 115f

### 复杂指令集计算机
- 参见 CISC

### 配置
- 位，指定，45
- CAN 模块模式，561

### 常量
- 12, 44–45

### 触点消抖
- 194–198

### 触点噪声
- 194–198

### 控制流
- 迭代语句，17
- 选择语句，15

### 控制寄存器
- 405

### 控制器局域网
- 参见 CAN 总线

### 以太网控制器芯片
- 510

### CONV 函数
- 55

### Convert_Date_Time 函数
- 429, 434

### 协作式调度
- 579, 579f
- 多任务，581–589, 582f–584f, 586f

### Cos 函数
- 47

### Cosh 函数
- 47

### CR95HF
- 585f
- 操作模式，374
- 启动序列，374

### CustomChar 函数
- 164–168

## D

### D 命令
- 340
- 使用的基本设置，341f

### 数据波特率
- 400

### CAN 总线中的数据帧
- 553–555
- ACK 字段，555
- 仲裁字段，554
- 控制字段，554, 555f
- CRC 字段，555
- 数据字段，554
- 帧起始，554

### 数据内存
- 6

### DataReadUSART 函数
- 299

### 直流电机控制
- 613–619, 617f–619f
- 闭环传递函数，616f
- 电气电路，615f
- 开环传递函数，616f

### delay 函数
- 46–47

### _delay3 函数
- 46–47

### Delay_ms 函数
- 76–77, 92–93

### _delay_ms 函数
- 46–47, 74

### _delay_ms(5) 函数
- 149

### _delay_ms(15) 函数
- 149

### Delay_Seconds 函数
- 74, 80, 94, 160

### _delay_us 函数
- 46–47

### 诊断帧
- 538

### LED 骰子
- 85–94, 90f–92f, 92f, 93f, 95f
- 双骰子项目，94–98, 100f–102f
- 使用随机数生成器，94, 97, 99f

### 数字信号处理 (DSP)
- 522–535, 528f–532f
- 滤波器结构，525–527, 530f

### 数字温度计
- 168–171, 168f–170f

### 数模转换器 (DAC)
- 214–216, 215f

### 直流 (DC) 电机控制系统
- 3–4, 6f

### CAN 模块禁用模式
- 561

### Display 函数
- 123, 127

### Display_Time 函数
- 429, 435

### Display_PTA 函数
- 501

### Display_Temperature 函数
- 412

### DISPLAY 函数
- 55–57

### Do 语句
- 19

### DO–END
- 54, 54f

### DO–FOREVER
- 54, 54f

## E

### CAN 模块错误识别模式
- 562

### 以太网
- 550
- 基于 UDP 的控制，521–522, 522–523f, 526f
- 基于 Web 浏览器的控制，508–521, 513f–517f, 519f
- 连接性，509
- 嵌入式访问方法，510–513
- 嵌入式控制器芯片，510, 510f
- 数据包格式，509f

### 使用外部中断的四位多路复用七段事件 LED 计数器
- 175–186, 178f–180f, 183f, 186f–187f

## F

### FloatToStr 函数
- 294–296

### 流程图
- 51–57
- 在其中表示 for 循环，36

### 液位控制系统
- 3, 3f, 5f
- 带键盘和 LCD，57

### 键盘和 LCD 字体
- 4f

### LCD 字体
- 160–168, 164f–167f

### For 语句
- 17–18, 84–85, 116–118, 123, 127–128, 131–136, 144–146, 289, 504, 574
- 循环，92–93, 107–109, 125–126, 194, 219–220, 475, 602
- 在流程图中表示，63

### Format_Temperature 函数
- 412–413

### 4 × 4 键盘
- 参见 键盘

### 四位多路复用七段 LED 计数器
- 125–128, 127f–130f, 132f
- 使用外部中断，175–186, 178f–180f, 183f, 186f–187f

### FreeRTOS
- 581

### 带 LCD 的频率计
- 262–268, 262f–265f

### FSclrOpen 函数
- 465–466

### FSOpen 函数
- 465–466

### FSStoppgm 函数
- 465–466

### FSInit 函数
- 465–466

### FSread 函数
- 465

### FSremove 函数
- 466

### FSremovepgm 函数
- 466

### FSwrite 函数
- 465

### 函数
- 20
- 库，20, 21t

## G

### G 命令
- 339

### Getkeypad 函数
- 192–198

### Get_Response 函数
- 546–550

### GetUSART 函数
- 300

### Get_Temperature 函数
- 469, 475

### Gled_Box 函数
- 484

### Gled_Circle 函数
- 485

### Gled_Circle_Fill 函数
- 485

### Gled_Dot 函数
- 482–483

### Gled_Fill 函数
- 482

### Gled_H_Line 函数
- 483

### Gled_Image 函数
- 487

### Gled_Init 函数
- 481–482, 503

### Gled_Line 函数
- 483, 504–507

### Gled_Rectangle 函数
- 483–484

### Gled_Rectangle_Round_Edges 函数
- 484

### Gled_Set_Font 函数
- 484

### Gled_Set_Font_Adv 函数
- 486

### Gled_Set_Page 函数
- 482

### Gled_Set_Slide 函数
- 482

### Gled_Set_X 函数
- 482

### Gled_V_Line 函数
- 483

### Gled_Write_Char 函数
- 485–486

### Gled_Write_Char_Adv 函数
- 486

### Gled_Write_Const_Text_Adv 函数
- 487

### Gled_Write_Data 函数
- 482

### Gled_Write_Text 函数
- 485–486

### Gled_Write_Text_Adv 函数
- 486–487

### 带 LCD 输出的全球定位系统 (GPS)
- 306–317, 310f–314f, 317f

### Goto 语句
- 19

### GPIO 命令
- 339

### 图形用户界面 (GUI)
- 521

### 图形 LCD 显示器 (GLCDs)
- 477–490, 488f–497f
- 上的气压计、温度计和高度计显示，490–501, 491f, 495f–496f, 501f
- 显示坐标，481f
- 128 × 64 像素，478–479
- 操作，480
- 在其上绘制温度变化，501–508, 502f–505f, 508f
- 在其上绘制的形状，490f
- 结构，480f

## H

### #pragma config 语句
- 74

### HD44780 LCD 控制器模块
- 141–142
- 的引脚配置，142t

### 高级语言
- 2

### HighLow 游戏
- 206–214
- 208f–210f, 213f–214f
- 生成随机数，207

### HTTP
- 511

### 人体身高测量
- 248–258, 249f–251f, 253f, 255f

### HyperTerminal
- 297, 298f, 511

## I

### <值 1>, <值 2> 命令
- 341

### I/O 引脚
- 访问单个，45
- 使用较少引脚的双骰子项目，98–109, 105f, 106f, 107f, 108f, 110f, 111f, 112f–113f

### I²C 总线
- 396, 420, 421f, 422, 435, 491, 493

### If 语句
- 15–17

### IF—THEN—ELSE-IF
- 52, 53f

### IF—THEN—ELSEIF
- 52, 53f

### If_LCD 函数
- 407

### Init_Pressure 函数
- 494

### Init_SPI 函数
- 407

### Initialize_CR95HF 函数
- 379

### InitTask 函数
- 590

### TC72 的内部寄存器
- 404t

### 互联网
- 508

### Interrupt isr 函数
- 160

### 中断服务程序 (ISRs)
- 46, 56–57, 175–177, 179, 182–186, 235–236, 242, 244, 352, 363–367, 590–591, 627

### 迭代语句
- 17

### Itoa 函数
- 48, 152

## K

### K 命令
- 341

### 键盘
- 计算器，190–201, 190f–195f, 199f, 202f
- High/Low 游戏，206–214, 208f–210f, 213f–214f
- 结构，191f

### Keypad_Init 函数
- 198

### Keypad_Key_Click 函数
- 198

### Keypad_Key_Press 函数
- 198

## L

### Labs 函数
- 47

### Led_Chr 函数
- 435

### Led_Out 函数
- 164–168

### Led_Out 函数
- 146

### 库函数
- 20, 21t
- 外设库，49
- 软件，46–49

### 发光二极管 (LEDs)
- 充电，70–76, 72f–75f
- 电流灌入模式，70–71, 71f
- 电流源模式，71–72, 72f
- 复杂闪烁，76–77, 77f–79f
- 骰子，85–98, 90f–92f, 92f, 93f, 95f, 97f, 99f
- 随机数，78–80, 80f–82f
- 七段 LED 计数器，109–118, 114f–117f, 117f, 118f–119f
- 电压表，129–140, 133f–135f, 137f

### 液晶显示器 (LCD)
- 计算器，190–201, 190f–195f, 199f, 202f
- 自定义字体，160–168, 164f–167f
- 带 LCD 的频率计，262–268, 262f–265f
- GLCDs，477–490, 478f, 479f–481f, 488f–490f
- High/Low 游戏，206–214, 208f–210f, 213f–214f
- 带 LCD 输出的 GPS，306–317, 310f–314f, 317f
- 电压表，140–152, 143f–145f, 147f, 148f, 151f, 152f–153f
- 将 LCD 连接到微控制器，142–143
- HD44780 LCD 模块，141–142, 142f

### CAN 模块仅监听模式
- 561

### LM35DZ
- 温度传感器，469, 501–502, 503f

### LM80C31
- 电机控制器芯片，619, 619f

### 局部互连网络 (LIN) 总线
- 535–550, 540f, 541f, 542f, 543f, 547f–549f
- GetResponse 函数，546–550
- 主节点，541
- 一个主节点和三个从节点，536f
- 协议，536–538, 537f
- Send_Header 函数，541–546
- 从节点，546–550

### RFID 锁
- 387–389, 388f, 390f–391f

### Log 函数
- 48

### Logic10 函数
- 48

### 逻辑探针
- 81–85, 83f–84f, 86f–87f, 87f, 88f–89f

### LongToStr 函数
- 146, 193, 306, 469

### CAN 模块环回模式
- 561

### 循环
- 63f, 63

### 低通 FIR 数字滤波器
- 522–535, 528f–532f
- 系数，530f
- 结构，525–527

### LPS331AP 传感器
- 490–501
- 寄存器，492

### LSB 寄存器
- 405

### LTrim 函数
- 146, 306

## M

### Main Program 函数
- 412

### 制造商 ID
- 405

### 主模式
- 361–369
- 蓝牙串行通信，361–369, 362f, 364f, 368f

### 主同步串行端口 (MSSP) 模块
- 389–396
- SPI 主模式配置，400
- 在 SPI 模式下，396–397, 397f

### MAX232
- 291–292
- 引脚配置，292f

### MCP 201 LIN 总线
- 538–539

### Measure 函数
- 289–290

### 机械身高计
- 248f

### Memcmp 函数
- 48

### 内存组织
- 参见 数据内存；组织；程序内存，组织

### CAN 总线中的消息接收
- 562–563, 562f

### CAN 总线中的消息发送
- 562

### MFRC522 RFID 标签
- 376–377
- 内存组织，377f

### Micro/OS-II
- 581

### 微计算机
- 定义，1

### 微控制器
- 定义，1
- 液位控制系统，3f
- 程序开发，51
- PDL 和流程图，52–57

### 微处理器
- 2

### mikroBUS
- 311

### mikroC Pro
- 9
- 数组，12–13
- 函数，20
- 库，20, 21t
- 控制操作，15–19
- 运算符，15
- 指针，13–14





- 程序结构, 10–12, 10f

- 结构, 14

- 变量类型, 11t

- 微型电子琴, 258–261, 259f–261f

- Mmc_Fat_Activate 函数, 455–456

- Mmc_Fat_Append 函数, 455, 475

- Mmc_Fat_Assign 函数, 455

- Mmc_Fat_Close 函数, 456–457

- Mmc_Fat_Delete 函数, 455

- Mmc_Fat_EOF 函数, 456

- Mmc_Fat_Exists 函数, 455

- Mmc_Fat_Get_File_Date 函数, 455

- Mmc_Fat_Get_File_Size 函数, 455

- Mmc_Fat_Init 函数, 455

- Mmc_Fat_MakeDir 函数, 455

- Mmc_Fat_Open 函数, 456–457, 456f

- Mmc_Fat_QuickFormat 函数, 456–457

- Mmc_Fat_Read 函数, 455–457, 475

- Mmc_Fat_ReadData 函数, 456

- Mmc_Fat_Rename 函数, 455

- Mmc_Fat_Reset 函数, 455, 475

- Mmc_Fat_Rewrite 函数, 455–457

- Mmc_Fat_Seek 函数, 455

- Mmc_Fat_Tell 函数, 455

- Mmc_Fat_Write 函数, 455–457, 475

- Mmc_Set_File_Date 函数, 455

- 电机速度
  - 控制, 闭环, 624–630, 627f–628f
  - 测量, 619–624, 620f–622f

- MPLAB C18 C 编译器, 10

- MPLAB X IDE, 29

- MPLAB XC8 C 编译器, 10

- MPLAB XC8 C 编译器, 10, 29–49

- MDI 库函数, 463, 463f–464t

- 对其他开发板进行编程, 39–42

- XC8 语言特性, 42–49
  - 访问变量的单个位, 45
  - 访问单个 I/O 引脚, 45
  - 汇编语言指令, 45
  - 常量, 44–45
  - 中断服务例程, 46
  - 外设库, 49
  - 持久限定符, 45
  - 程序启动, 46
  - 程序模板, 43–44, 43f
  - 软件库函数, 46–49
  - 指定配置位, 45
  - 变量类型, 44, 44t

- MSB 寄存器, 405

- Mult 函数, 20

- 多任务, 578–581
  - 协作式调度, 579, 579f, 581–589, 582f–584f
  - 抢占式调度, 580–581, 580f
  - 轮转调度, 579–580, 579f, 590–594, 590f, 592f, 595f

### N

- 负温度, 显示, 413–414

- 换行函数, 294–296, 469

- NMEA 语句, 310, 312, 316–317

- CAN 总线中的标称位时序, 556–558

- CAN 模块的正常操作模式, 561

- Number 函数, 94

- Numbers 函数, 98, 105–106

### O

- 100Base-T, 509–510

- 128 × 64 像素, 478–479, 479f
  - 引脚配置, 478t

- 单相全步进序列, 598, 599f

- 开关温度控制, 317–325, 317f

- OpenADC 函数, 136

- 直流电机开环传递函数, 616, 616f

- OpenSPIX 函数, 226

- OpenXLCD 函数, 149–150

- OpenUSART 函数, 300

- 操作控制寄存器 (OCR), 450

- C 语言中的运算符, 15

- 光电编码器, 619–624, 620f–622f

- 电子琴, 微型, 258–261, 259f–261f

- OSA-RTOS, 581

- CAN 总线中的过载帧, 555–556

### P

- 并行 LCD, 141

- 被动 RFID 标签, 370, 370f, 375–377

- PCF8583 RTC 芯片, 414–435
  - 引脚布局, 425f
  - 寄存器, 424f
    - 小时, 424f
    - 星期—月份, 424f
    - 年—日期, 424f

- PCSGU250, 525, 528f

- 外设库, 49

- 持久限定符, 45

- 个人计算机 (PC)
  - 基于 PC 的计算器, 304–306, 305f, 307f, 310f
  - 使用网页浏览器在其上进行以太网访问, 511, 511f

- PIC18F258 微控制器, 559–561
  - 另请参见 CAN 总线

- PIC18 C 编译器, 9–10

- PICDEM PIC18 Explorer 开发板, 26–29, 26f
  - 框图, 28f
  - 模块连接, 28–29
  - 编程和调试, 29

- Picocont, 333

- PICos18, 581

- PICTail 扩展板, 457f–458f, 462

- PlotAxis 函数, 503–504

- 指针, 13–14

- 抢占式调度, 580–581, 580f

- Pressure_Read 函数, 494

- Pressure_Write 函数, 494

- 程序
  - 启动, 46
  - 模板, 43–44, 43f

- 程序描述语言 (PDL), 51–57

- 程序存储器, 6

- 伪随机数生成器函数, 94

- 脉冲宽度调制 (PWM) 模块, 156, 244, 247, 624–627

- PutXCLCD 函数, 150

- PutrXLCD 函数, 150

- PutrsUSART 函数, 303

- PutXLCD 函数, 150

- SD 卡中读取数据, 451

- Read_Pressure_Value 函数, 494

- Read_Temperature 函数, 407

- Read_Temperature_Value 函数, 494

- ReadUSART 函数, 303

- 实时时钟 (RTC), 414–435, 421f–422f, 426f, 428f, 430f
  - 闹钟, 436–439, 436f–438f, 440f

- 实时操作系统 (RTOS), 578, 580

- 精简指令集计算机 另请参见 RISC

- 寄存器
  - 报警控制, 437f
  - LPS331AP 传感器, 492f
  - PCF8583A RTC 芯片, 423f
  - SPI 模式, 397–398

- 相对湿度测量, 277–290, 277f, 279f, 281f, 282f–283f, 290f
  - 确认, 279
  - 转换命令, 279
  - 转换信号输出, 280–281
  - 重置, 277–278
  - 状态寄存器, 279–280
  - 传输启动序列, 278

- CAN 总线中的远程帧, 555

- 远程发送请求 (RTR), 551, 553–554

- REPEAT—UNTIL, 55, 55f

- Request_Short_Info 函数, 379

- Reset_Sequence 函数, 289–290

- 返回语句, 147

- RN41 蓝牙模块, 334–335, 334f

- Round 函数, 49

- 轮转调度, 579–580, 579f
  - 具有可变 CPU 时间分配的多任务, 590, 592f, 595f

- RS232, 304
  - 带串行输出的温度计, 290–304, 291f, 292f–295f, 298f–301f

- RTOS.C, 590

### S

- SA, <value> 命令, 339

- Salvo, 580–581

- 锯齿波形生成, 217–219, 218f–223f, 225f, 227f

- 移位指令, 164–171

- ScoopFitter 程序, 525, 529f

- SD 卡, 446f, 452f–454f, 457f–461f, 466f–467f
  - 基于 SD 卡的温度数据记录仪, 466–476, 468f, 470f, 476f–477f
    - 删除现有文件, 466
    - 卡座, 451f
    - MPLAB XC8 库选项, 464, 464f
    - MDD 库函数, 463, 463f–464f
    - 微控制器内存使用, 464–465, 465f
    - SPI 模式下的操作, 449–450
    - 读取数据, 451
    - 从现有文件读取, 465
    - 函数调用序列, 465
    - 设置配置文件, 462
    - 设置, 447f
    - 标准卡引脚定义, 449f
    - 引脚布局, 448f
    - 写入数据, 451
    - 写入现有文件, 465

- SD 配置寄存器 (SCR), 450

- Select_Protocol_14443 函数, 385–386

- 选择语句, 15

- 半被动 RFID 标签, 370

- Send_Command 函数, 363

- Send_Header 函数, 541–546

- Send_To_TC72 函数, 407

- 排序, 52, 53f

- SerDRAMAdd 函数, 151

- 串行时钟极性, 404f

- 蓝牙主模式串行通信, 361–369, 362f, 364f, 368f

- 从模式, 333–361, 334f–336f, 338f–339f, 343f–348f, 353f–354f, 356f
  - 所需引脚, 291f
  - 带 RS232 串行输出的温度计, 290–304, 291f–295f, 298f–299f, 301f
  - 使用 USB-RS232 转换器电缆, 297
  - 使用 USB-UART 端口, 299–304, 300f

- 串行以太网板, 515f

- 串行 LCD, 141

- 设置命令, 339

- Set_Date_Time 函数, 429, 439

- Set_RTC_Alarm 函数, 439

- SetSpeed 函数, 630

- 7 段 LED 计数器, 109–118, 114f–117f, 117f, 118f–119f
  - 四位多路复用, 125–128, 127f–130f, 132f
  - 两位多路复用, 120–125, 122f–123f, 121f, 125f–126f, 126f

- SHT11
  - 湿度传感器和相对湿度传感器, 277f

- Sin 函数, 47, 234–235

- 正弦波形, 234–239, 237f, 239f–240f

- Sinh 函数, 47

- 从模式蓝牙串行通信, 333–361, 334f–336f, 338f–339f, 343f–348f, 353f–354f, 356f

- Sleep 函数, 49

- SM, <value> 命令, 340

- SN, <value> 命令, 340

- SO, <value> 命令, 340

- 软件库函数, 46–49

- 声音生成, 156–160, 156f–159f, 161f

- Sound_Play 函数, 157

- SP, <string> 命令, 340

- SPI_Write 函数, 535

- SPI 总线, 216–217, 217f
  - 编译时项目, 389–414, 406f, 408f, 415f
  - 时钟边沿模式, 401
  - 控制寄存器, 405
  - 数据时钟速率, 400
  - 显示小数部分, 414
  - 显示负温度, 413–414
  - 启用 SPI 模式, 401–402
  - LSB 和 MSB 寄存器, 405
  - 制造商 ID, 405
  - SPI 主模式的 MSSP 配置, 400
  - SPI 模式下的 MSSP, 396–397, 397f
  - MSSP 模块, 389–396
  - SPI 模式下的操作, 398, 399f
  - 从从设备接收数据, 400
  - 向从设备发送数据, 400
  - SPI 模式寄存器, 397–398, 398f–399f
  - TC72 内部寄存器, 404f, 405
  - TC72 读/写操作, 404–405
  - TC72 温度传感器, 402–403

- SPI_Ethernet_dhcp 函数, 519

- SPI_Ethernet_init 函数, 516

- SPI_Ethernet_UserTCP 函数, 522

- SPI_Ethernet_UserUDP 函数, 522

- SPI_Init 函数, 219–220, 516

- SPI_Set_Active 函数, 222

- SPI_Init 函数, 220

- SPIx_Init_Advanced 函数, 220

- SPIx_Read 函数, 220

- SPIx_Write 函数, 220

- CAN 总线分段终止, 552–553

- Sqrt 函数, 49

- 方波, 239–247, 243f–247f

- SR, 341–346

- String 函数, 207, 212

- SndXCON 寄存器, 398, 399f

- SspxSTAT 寄存器, 398, 398f

- 标准化器, 248
  - 机械式, 248

- CAN 总线标准化, 552–553

- StartTasks 函数, 590, 594

- 语句
  - 迭代, 17
  - 选择, 15

- 步进电机控制
  - 双极电机驱动, 608–611, 609f–612f, 614f
  - 单极电机复杂控制, 604–608, 605f–606f
  - 单极电机驱动, 598–602, 601f–603f

- Stepper_Motor 函数, 608

- Strchr 函数, 296

- 字符串函数, 49

- 结构, 14

- SU, <value> 命令, 340

- 子程序, 55, 56f
  - 结构, 56–57, 56f

- SwapTask 函数, 594

- Switch 语句, 16, 193, 582

### T

- Tan 函数, 47

- Tanh 函数, 47

- TC72 温度传感器, 402–403
  - 内部寄存器, 404f, 405
  - 引脚配置, 402f
  - 读/写操作, 404–405

- TCP 协议, 509, 512, 512f, 519

- Telnet 接口, 511

- 温度
  - 基于 SD 卡的数据记录仪, 466–476, 468f, 470f, 476f–477f
  - 测量, 277–290, 277f, 279f, 281f, 282f, 283f–285f, 290f
    - 确认, 279
    - 转换命令, 279
    - 信号输出转换, 280–281
    - 重置, 277–278
    - 状态寄存器, 279–280
    - 传输启动序列, 278
  - 开关控制, 317–325, 317f–320f, 324f, 325





- 温度（续）
  - 基于CAN的传感器与显示，568，569f–570f，577f
  - COLLECTOR处理器，569
  - COLLECTOR程序，574–577，575f
  - DISPLAY处理器，569–570
  - DISPLAY程序，570–574，571f
  - TC72温度传感器，402–403
  - GLCDs上的变化曲线绘制，501–508，502f–505f，508f
- 终端仿真软件，297
- 温度计
  - 数字式，168–171，168f–170f
  - GLCDs显示，490–501，491f，493f，495f–496f，501f
  - 带RS232串行输出，290–304，291f，292f–294f，298f–301f
- 39HS02双极步进电机，611f
- CAN总线时序参数计算，363–364
- Toast函数，49
- tolower函数，49
- toupper函数，49
- 超声换能器，249f
- Transmission_StartSequence函数，289–290
- 三角波形生成，229，230f–231f
- Trunc函数，49
- 双骰子项目，94–98，100f–102f，104f
  - 使用更少I/O引脚，98–109，105f，106f，106t，107f，108f，110f，111f，112f–113f
- 两位多路复用7段LED，120–125，120f–121f，121t，122f–124f，126f
- 二维数组，13
- 双相全步进序列，598，599f
- 双相半步进序列，599，600t

### U

- UART2步进电机，601–602
- UART通信，374–375
- UART_Set_Active函数，297
- Uart1_Data_Ready函数，306
- Uart1_Read函数，306
- Uart1_Read_Text函数，316
- UARTx_Data_Ready函数，296
- UARTx_Init函数，296
- UARTx_Read函数，296
- UARTx_Read_Text函数，296
- UARTx_Tx_Idle函数，296
- UARTx_Write函数，297
- UARTx_Write_Text函数，297
- UCNS804B步进电机，604
- UDP协议，512，512f，519
  - 基于以太网的控制，521–522，522f–523f，526f
- 超声波人体身高测量，248–258，249f–251f，253f，255f
- 无条件帧标识符，538
- 单极性A/D转换器，216
- 单极性步进电机，598–599
  - 复杂控制，604–608
  - 驱动，598–600，601f–603f
  - 绕组，599，599f
- 通用串行总线（USB）
  - USB-RS232转换器电缆，297
  - USB-UART端口，299–304，300f
- 通用同步—异步接收—发送器（UART），292
- 通用同步—异步接收—发送器（USART），306
- 无符号长整型，144–146

### V

- 变量
  - 访问单个位，45
  - 名称，11
  - 类型，111，44，44f
- Void函数，20
- 电压，140，150–152，143f–145f，147f，148f，151t，152f–153f
  - LCD，129–140，133f–135f，137f

### W

- 波形生成，214–247，215f
  - 任意波形，229–234，232f–233f，235f
  - DAC，215–216，215f
  - 锯齿波形，217–219，218f–223f，225f，227f
  - 正弦波形，234–239，237f，239f–240f
  - SPI总线，216–217，217f
  - 方波波形，239–247
  - 三角波形，229，230f–231f
- 基于Web浏览器的以太网板控制，508–521，509f–517f，519f
- While循环，138，389，541，546
- WriteCmdXLCD函数，151
- WriteSPI函数，226
- WriteUSART函数，303
- SD卡数据写入，451

### X

- XC8。参见MPLAB XC8编译器
- XC8语言特性

