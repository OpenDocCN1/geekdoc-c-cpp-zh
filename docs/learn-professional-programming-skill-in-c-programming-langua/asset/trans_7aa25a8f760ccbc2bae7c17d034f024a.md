

## 程序 # 8

编写一个程序，当鼠标进入该区域时，鼠标将隐藏在该区域内。

### 程序

```c
//include header files here
void main()
{
    union REGS reg;
    int gd = DETECT, gm;
    //to initialize the graphic driver
    initgraph(&gd, &gm, "C:\\tc\\bgi");
    reg.x.ax = 1; //load the mouse pointer
    int86(0x33,&reg,&reg);
    reg.x.ax = 0x10; //service number
    reg.x.cx = 200; //set initial horizontal boundary
    reg.x.dx = 100; //set initial vertical boundary
    reg.x.si = getmaxx() - 200; //set final horizontal boundary
    reg.x.di = getmaxy() - 100; //set final vertical boundary
    int86(0x33,&reg,&reg); //call interrupt 0x33
    getch();
    closegraph();
}
```

## 中断号 10h (0x10)

中断号 10h (0x10) 为不同操作提供以下不同服务：

| 服务号 | 用途和输入值 | 返回值 |
| :--- | :--- | :--- |
| 0x00 | 中断 10h (0x10) 的此服务用于设置视频模式。输入值：AH = 0x00 //服务号 AL = 将视频模式作为输入。不同的图形模式及其对应值在头文件 GRAPHICS.H 的 graphics_modes 实体中定义。 | 无返回值 |
| 0x01 | 此服务用于设置光标类型。它隐藏或增大/减小光标的大小。输入值：AH = 0x01 CH = 光标起始扫描行（光标顶部）CL = 光标结束扫描行（光标底部）如果要在屏幕上隐藏光标，则以这样的方式设置 CH 和 CL 的值，使得起始扫描行大于结束扫描行，例如，当 CH = 1 且 CL = 0 时，在这种情况下光标将被隐藏。 | 无返回值 |
| 0x02 | 此服务用于设置屏幕上的光标位置。输入值：AH = 0x02 BH = 页号（图形模式为 0）DH = 行 DL = 列 | 无返回值 |
| 0x03 | 此服务用于读取光标位置和光标大小。输入值：AH = 0x03 | 此服务号返回以下输出：CH = 光标起始扫描行 BH = 视频页 CL = 光标结束扫描行 DH = 行 DL = 列 |
| 0x06 | 此服务用于向上滚动窗口。输入值：AH = 0x06 AL = 要滚动的行数。BH = 空白行上使用的属性 CH = 滚动窗口左上角的行。CL = 滚动窗口左上角的列。DH = 滚动窗口右下角的行。DL = 滚动窗口右下角的列 | 无返回值 |
| 0x07 | 此服务用于向下滚动窗口。输入值：AH = 0x07 AL = 要滚动的行数 BH = 空白行上使用的属性 CH = 滚动窗口左上角的行 CL = 滚动窗口左上角的列 DH = 滚动窗口右下角的行 DL = 滚动窗口右下角的列 | 无返回值 |
| 0x09 | 此服务用于在光标位置写入字符和属性。输入值：AH = 09 AL = 要写入的 ASCII 字符 BH = 显示页号 BL = 字符属性（文本）前景色（图形）CX = 要写入的字符计数 | 无返回值 |
| 0x0A | 此服务用于仅在光标位置写入字符。输入值：AH = 0A AL = 要写入的 ASCII 字符 BH = 显示页号 BL = 前景色（仅图形模式）CX = 要写入的字符计数 | 无返回值 |

## 程序 # 9

编写一个程序，在光标位置在屏幕上显示字符 * 10 次。

### 程序

```c
#include<dos.h>
void main( )
{
    _AH = 0x0A; //Service number of character write
    _AL = '*'; //character to write
    _BH = 0; //Screen page number
    _CX = 10; //Number of characters to write
    geninterrupt(0x10); //Generate interrupt # 10h
}
```

## 磁盘管理

磁盘管理是指如何控制和管理计算机磁盘以及如何对其执行输入和输出操作。以下两种方法用于控制和管理磁盘并对其执行不同的输入和输出操作：

- 使用 BIOS 函数的磁盘管理
- 使用库函数的磁盘管理

## 使用 BIOS 函数的磁盘管理

中断号 13h (0x13) 用于控制磁盘并对其执行不同的输入和输出操作。以下是中断号 13h (0x13) 的不同服务号列表，用于对磁盘执行不同的输入和输出操作：

| 服务号 | 用途和输入值 | 输出 |
| :--- | :--- | :--- |
| 0x02 | 中断 0x13 的此服务号用于读取磁盘扇区。输入值：AH = 0x02 AL = 要读取的扇区数（1-128）CH = 磁道/柱面号（0-123）CL = 扇区号（1-17）DH = 磁头号（0-15）DL = 驱动器号（0 = A，1 = 第二个软盘等，80h = 第一块硬盘，81h = 第二块硬盘等）ES: BX = 缓冲区指针 | 返回以下值：AH = 状态 AL = 已读取的扇区数 CF = 0 如果成功 CF = 1 如果出错 |
| 0x03 | 中断 0x13 的此服务号用于将数据写入磁盘块。磁盘包含大量块。磁盘的每个块包含磁头、扇区和磁道。这三个参数指定单个块的地址。因此，如果我们要将数据写入指定块，则为该指定块提供三个输入，例如磁头号、扇区号和磁道号。输入值：AH = 0x03 //服务号 AL = 要写入的块数 BX = 数据的偏移地址 CH = 块的磁道号 CL = 块的扇区号 DH = 块的磁头号 DL = 驱动器号（0 = A，1 = 第二个软盘等，80h = 第一块硬盘，81h = 第二块硬盘等）ES = 数据缓冲区的段地址 | 返回以下值：AH = 返回值 CF = 0 如果没有错误发生 CF = 1 如果发生错误 错误将在 AH 寄存器中返回。 |
| 0x05 | 中断 0x13 的此服务号用于格式化磁盘磁道。输入值：AH = 0x05 AL = 每磁道扇区数 CX = 磁道/柱面号（0 到 1023）DH = 磁头号（从 0 到 15）DL = 驱动器号 ES:BX = 缓冲区地址 | 将状态值返回到 AH 寄存器。如果发生错误，则返回 CF = 1，否则如果成功则返回 CF = 0。 |

## 使用库函数的磁盘管理

C++ 编程语言提供用于控制磁盘并对其执行不同输入和输出操作的内置库函数。磁盘管理内置函数在头文件 DOS.H 中声明。以下是这些函数的详细信息：

- getdfree() 函数
- _dos_getdiskfree() 函数
- getfat() 函数
- getfatd() 函数
- absread() 和 abswrite() 函数

## getdfree() 函数

此函数用以字节为单位获取磁盘的可用空间。以下是其一般声明：

```c
void getdfree(unsigned char drive, struct dfree *disk_table);
```

getdfree() 函数接受两个参数。第一个参数 drive 指定驱动器号（0 = 默认，1 = A，2 = B，等等），第二个参数 struct dfree 是在 DOS.H 头文件中声明的内置结构，包含有关磁盘的信息。以下是该结构的一般声明：

```c
struct dfree
{
    unsigned df_avail;     //可用空闲簇
    unsigned df_total;     //总簇数
    unsigned df_bsec;      //每扇区字节数
    unsigned df_sclus;     //每簇扇区数
};
```

getdfree() 函数使用第一个参数 drive 获取驱动器说明符，并使用第二个参数 *disk_table 获取 dfree 结构变量的内存地址，并用磁盘特性填充 dfree 结构。当 getdfree() 函数成功执行时，它不返回任何值；当发生错误时，它将 df_sclus 设置为 0xFFFF。以下程序详细演示了这一点：

## 程序 # 10

### 程序

```c
//include header files here
void main()
{
    struct dfree free;
    long avail;
    int drive = 3; //drive A = 1, drive B = 2, drive C = 3,
    //drive D = 4 etc
    //get information from dfree structure
    getdfree(drive, &free);
    if(free.df_sclus == 0xFFFF) //if error occurs
    {
        perror("Error.");
        exit(1);
    }
    avail = (long) free.df_avail * (long) free.df_bsec * (long) free.df_sclus;
    cout<<"The available free space of drive "<<drive<<" = "<<avail<<" bytes";
}
```

## _dos_getdiskfree() 函数

此函数用以字节为单位获取磁盘的可用空间。以下是其一般声明：

```c
unsigned _dos_getdiskfree(unsigned char drive, struct diskfree_t *disk_table);
```

此函数接受两个参数。第一个参数 drive 指定驱动器号（0 = 默认，1 = A，2 = B，等等），并

