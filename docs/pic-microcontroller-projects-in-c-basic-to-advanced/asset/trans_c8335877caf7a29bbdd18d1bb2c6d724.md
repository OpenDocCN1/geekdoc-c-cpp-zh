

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

