

该寄存器的宏 SYSCTL_SREEPROM 和位 R0 SYSCTL_SREEPROM_R0 定义在系统头文件 hw_sysctl.h 中。

基于上述讨论，现在我们准备构建示例项目以执行 EEPROM 编程、读取和写入操作。

## 6.7.4 构建示例 EEPROM 编程项目

现在让我们开始构建一些示例项目以执行 EEPROM 编程操作。我们将开发两个项目来说明如何使用 DRA 模型访问 EEPROM 以执行读取和写入操作：

- 使用 DRA 方法通过轮询或检查 EEDONE 寄存器中的 WORKING 位来执行 EEPROM 读取和写入。
- 使用 DRA 方法以中断驱动方式从 EEPROM 读取并写入 EEPROM。

我们将使用 SD 方法的 EEPROM 编程作为作业留给学生处理，因为这相对简单。

首先让我们使用 DRA 方法访问 EEPROM，以轮询策略执行读取和写入操作。

### 6.7.4.1 使用 DRA 方法编程 EEPROM（轮询驱动）

执行以下操作以创建新项目 DRAEEPROMpoll：

- 1. 打开 Windows 资源管理器窗口，在 C:\ ARM Class Projects\Chapter 6 文件夹下创建名为 DRAEEPROMpoll 的新文件夹。
- 2. 打开 Keil® ARM-MDK uVision5，转到 Project ▾ New uVision Project 菜单项以创建新的 µVision 项目。在打开的向导中，浏览到上面步骤 1 中创建的新文件夹 DRAEEPROMpoll。在 File name 框中输入 DRAEEPROMpoll，然后单击 Save 按钮创建此项目。
- 3. 在下一个向导中，您需要为该项目选择设备 (MCU)。展开三个图标：Texas Instruments、Tiva C Series 和 TM4C123x Series，然后通过单击从列表中选择目标设备 TM4C123GH6PM。单击 OK 关闭此向导。
- 4. 接下来将打开 Software Components 向导，您需要使用此向导为项目设置软件开发环境。展开两个图标：CMSIS 和 Device，在 Sel 列中勾选 CORE 和 Startup 复选框，然后单击 OK 按钮，因为我们需要这两个组件来构建项目。

### 6.7.4.1.1 创建头文件 DRAEEPROMpoll.h

参考第 6.7.2.2 节，我们可以按照该顺序构建此项目。我们需要为此项目构建一个头文件和一个源文件。执行以下操作以创建新头文件 DRAEEPROMpoll.h：

- 1. 在 Project 窗格中，展开 Target 文件夹，右键单击 Source Group 1 文件夹，然后选择 Add New Item to Group 'Source Group 1'。
- 2. 选择 Header File (.h)，在 Name: 框中输入 DRAEEPROMpoll，然后单击 Add 按钮将此头文件添加到项目中。
- 3. 将图 6.35 所示的代码输入到此头文件中。

```
//********************************************************
// DRAEEPROMPoll.h - Head File for DRAEEPROMPoll.c
//********************************************************
#include <stdint.h>
#include <stdbool.h>
#include "inc/hw_memmap.h"
#include "inc/hw_types.h"
#include "driverlib/sysctl.h"
#include "driverlib/eeprom.h"
#define SREEPROM 0x400FE558
#define HWREG(x) (*((volatile unsigned long *)(x)))
#define OFFSET_FROM_ADDR(x) (((x >> 2) & 0xF))
uint32_t EEPROMInit(void);
uint32_t EEPROMWrite(uint32_t *puiData, uint32_t uiAddr, uint32_t uiCount);
void EEPROMRead(uint32_t *puiData, uint32_t uiAddr, uint32_t uiCount);
uint32_t pData[] = {0x12345678, 0x23456789, 0x3456789A, 0x456789AB, 0x56789ABC,
0x6789ABCD, 0x789ABCDE, 0x89ABCDEF, 0x9ABCDEFA, 0xABCDEFAB,
0xBCDEFABC, 0xCDEFABCD, 0xDEFABCDE, 0xEFABCDEF, 0x00112233,
0xABA8ABAB, 0x11223344, 0x22334455};
```

图 6.35. 头文件 DRAEEPROMPoll.h。

让我们仔细看看这个头文件，了解它的工作原理。

- 第 4~7 行的代码用于声明本项目将使用的一些有用的系统头文件。
- 从第 9 行代码开始，定义了一些系统控制寄存器宏。首先将 EEPROM 软件复位 (SREEPROM) 寄存器定义为常量 0x400FE558。然后在第 10 行定义宏 HWREG(x)，该宏用于将常量转换为地址或指针。在第 11 行定义宏 OFFSET_FROM_ADDR()，该宏用于从给定的字节偏移地址获取字偏移地址。
- 三个用户定义的 EEPROM 操作函数 EEPROMInit()、EEPROMWrite() 和 EEPROMRead() 在第 12~14 行声明。使用这三个函数，可以在源文件中执行 EEPROM 的初始化、向其中写入数据以及从中读取数据。
- 在第 15 行，创建并用 18 个字初始化了数据数组 prData[]。该数据数组稍后将发送到 EEPROMWrite() 函数，以将其写入源文件中的 EEPROM 块。

### 6.7.4.1.2 创建源文件 DRAEEPROMPoll.c

执行以下操作以创建新的 C 源文件 DRAEEPROMPoll.c：

- 1. 在 Project 窗格中，展开 Target 文件夹，右键单击 Source Group 1 文件夹，然后选择 Add New Item to Group 'Source Group 1'。
- 2. 选择 C File (.c)，在 Name : 框中输入 DRAEEPROMPoll，然后单击 Add 按钮将此源文件添加到项目中。
- 3. 将图 6.36 所示的第一部分代码输入到此源文件中。

让我们仔细看看这部分源文件的第一部分，了解它的工作原理。

- 用户定义的头文件 DRAEEPROMPoll.h 在第 4 行被包含，因为我们需要在此源文件中使用该头文件中的所有宏和用户定义函数。
- 第 7 行和第 8 行的代码用于声明一些局部变量和数据数组。变量 uiStatus 用于接收函数的运行状态，以检查函数是否成功执行。数据数组 prData[] 用于检索和保存数据

```c
// DRAEEPROMpoll.c - Main Application File
// ********************************************************

#include "DRAEEPROMpoll.h"

int main(void)
{
    uint32_t uiStatus, pData[10];
    uint32_t uiAddress = 0x100, uiCount = 18;
    HWREG(SYSCTL_RCGCEEPROM) = SYSCTL_RCGCEEPROM_R0; // enable clock to EEPROM
    uiStatus = EEPROMInit(); // initialize EEPROM
    if (uiStatus) return 1;
    uiStatus = EEPROMWrite(pData, uiAddress, uiCount); // writing data into EEPROM
    if (uiStatus) return 1;
    EEPROMRead(pData, uiAddress, uiCount); // reading data from EEPROM
    while(1) {}
}

uint32_t EEPROMInit(void)
{
    uint32_t uiStatus;
    volatile uint_fast8_t uiDelay;
    // wait for WORKING bit is cleared to 0...
    while(HWREG(EEPROM_EEDONE) & EEPROM_EEDONE_WORKING()); // wait for WORKING bit is cleared...
    uiStatus = HWREG(EEPROM_EESUPP); // check the PRETRY & ERETRY bits values
    if(uiStatus & (EEPROM_EESUPP_P_PRETRY|EEPROM_EESUPP_ERETRY))
    { // reset the EEPROM by setting and clearing SREEPROM register
        HWREG(SYSCTL_SREEPROM) = SYSCTL_SREEPROM_R0;
        for(uiDelay = 0; uiDelay < 16; uiDelay++);
        HWREG(SYSCTL_SREEPROM) = 0x0;
    }
    while(HWREG(EEPROM_EEDONE) & EEPROM_EEDONE_WORKING()); // wait for WORKING bit is cleared to 0...
    uiStatus = HWREG(EEPROM_EESUPP); // check the PRETRY & ERETRY bits values again
    if(uiStatus & (EEPROM_EESUPP_P_PRETRY|EEPROM_EESUPP_ERETRY))
    {
        return(EEPROM_INIT_ERROR);
    }
    else
    {
        return(EEPROM_INIT_R_ETRY);
    }
    return(EEPROM_INIT_OK);
}

uint32_t EEPROMWrite(uint32_t *puiData, uint32_t uiAddr, uint32_t uiCount)
{
    uint32_t uiStatus;
    // wait for WORKING bit clear...
    do {uiStatus = HWREG(EEPROM_EEDONE);}while(uiStatus & EEPROM_EEDONE_WORKING);
    // configure & setup EEBLOCK & EEPROMSET
    HWREG(EEPROM_EEBLOCK) = EEPROMBlockFromAddr(uiAddr);
    HWREG(EEPROM_EEOFFSET) = OFFSET_FROM_ADDR(uiAddr);
    while(uiCount)
    {
        // write the data into the EEPROM
        HWREG(EEPROM_EEWRDR) = *puiData; // wait for writing to be done
        do{uiStatus = HWREG(EEPROM_EEDONE);}while(uiStatus & EEPROM_EEDONE_WORKING);
        puiData++; // update the data pointer to next data
        uiCount--; // update the data count
        HWREG(EEPROM_EEOFFSET)++; // increment EOFFSET to point to the next word
        if(HWREG(EEPROM_EEOFFSET) == 0)
        {
            HWREG(EEPROM_EEBLOCK) += 1; // increment block number to point to next block.
        }
    }
    return(HWREG(EEPROM_EEDONE));
}
```

