

BOOTCFG 寄存器中的位在系统复位后会被置为 1（请参阅图 6.3）。此外，FMC 中的 ERASE 位（bit[1]）也应设置为 1，以使擦除操作能够有效工作（请参阅图 6.5）。

- 3. 轮询 FMC 寄存器，直到 ERASE 位被清零。或者，您可以使用 FCIM 寄存器中的 PMSK 位启用编程中断，以便在擦除操作完成时产生中断。

执行以下操作，将 32 位字写入（编程）闪存：

- 1. 将源数据写入 FMD 寄存器。
- 2. 将目标地址写入 FMA 寄存器。
- 3. 将闪存写入密钥和 WRITE 位写入 FMC 寄存器。取决于 BOOTCFG 寄存器中 KEY 位的值，必须将 0xA442 或 0x71D5 写入 WRKEY 字段，才能发生闪存写入。由于系统复位后 BOOTCFG 寄存器中的 KEY 位会被置为 1，因此应将 0xA442 写入 FMC 寄存器的 WRKEY 字段（请参阅图 6.3）。此外，FMC 中的 WRITE 位（bit[0]）应设置为 1，以使写入操作立即生效（请参阅图 6.5）。
- 4. 轮询 FMC 寄存器，直到 WRITE 位被清零。

在 TivaWare™ for C 系列软件中，所有与闪存相关的寄存器和参数都已使用不同的宏定义，以方便用户构建其应用程序。让我们仔细看看这些宏和参数。

### 6.7.1.1.2 闪存寄存器和参数的编程宏

TivaWare™ for C 系列软件包中，所有与闪存相关的寄存器和参数都已使用不同的宏定义。所有这些宏和参数均定义在系统头文件 tm4c123gh6pm.h 中。表 6.19 显示了这些寄存器的一些定义。

表 6.19. 闪存寄存器及其宏。

| 寄存器 | 宏 |
|---|---|
| 闪存地址寄存器 (FMA) | FLASH_FMA_R |
| 闪存数据寄存器 (FMD) | FLASH_FMD_R |
| 闪存控制寄存器 (FMC) | FLASH_FMC_R |
| 闪存控制器原始中断状态寄存器 (FCRIS) | FLASH_FCRIS_R |
| 闪存控制器中断屏蔽寄存器 (FCIM) | FLASH_FCIM_R |
| 闪存控制器屏蔽中断状态和清除寄存器 (FCMISC) | FLASH_FCMISC_R |
| 闪存控制 2 寄存器 (FMC2) | FLASH_FMC2_R |
| 闪存写缓冲区有效寄存器 (FWBVAL) | FLASH_FWBVAL_R |
| 闪存写缓冲区 N 寄存器 (FWBN) | FLASH_FWBN_R |
| 闪存大小寄存器 (FSIZE) | FLASH_FSIZE_R |
| SRAM 大小寄存器 (SSIZE) | FLASH_SSIZE_R |
| ROM 大小映射寄存器 (ROMSWMAP) | FLASH_ROMSWMAP_R |
| ROM 控制寄存器 (RMCTL) | FLASH_RMCTL_R |
| 引导配置寄存器 (BOOTCFG) | FLASH_BOOTCFG_R |

```c
// FLASH registers (FLASH CTRL)
////////////////////////////////////////////////
#define FLASH_FMA_R      (*((volatile uint32_t *)0x400FD000))
#define FLASH_FMD_R      (*((volatile uint32_t *)0x400FD004))
#define FLASH_FMC_R      (*((volatile uint32_t *)0x400FD008))
#define FLASH_FCRIS_R    (*((volatile uint32_t *)0x400FD00C))
#define FLASH_FCIM_R     (*((volatile uint32_t *)0x400FD010))
#define FLASH_FCMISC_R   (*((volatile uint32_t *)0x400FD014))
#define FLASH_FMC2_R     (*((volatile uint32_t *)0x400FD020))
#define FLASH_FWVAL_R    (*((volatile uint32_t *)0x400FD030))
#define FLASH_FWBVAL_R   (*((volatile uint32_t *)0x400FD040))
#define FLASH_FSIZE_R    (*((volatile uint32_t *)0x400FD0FC))
#define FLASH_SSIZE_R    (*((volatile uint32_t *)0x400FD104))
#define FLASH_ROMSWMAP_R (*((volatile uint32_t *)0x400FED00))
#define FLASH_RMCTL_R    (*((volatile uint32_t *)0x400FED04))
#define FLASH_BOOTCFG_R  (*((volatile uint32_t *)0x400FE1D0))
#define FLASH_USERREG0_R (*((volatile uint32_t *)0x400FE1E0))
#define FLASH_USERREG1_R (*((volatile uint32_t *)0x400FE1E4))
#define FLASH_USERREG2_R (*((volatile uint32_t *)0x400FE1E8))
#define FLASH_USERREG3_R (*((volatile uint32_t *)0x400FE1EC))
#define FLASH_FMPRE0_R   (*((volatile uint32_t *)0x400FE200))
#define FLASH_FMPRE1_R   (*((volatile uint32_t *)0x400FE204))
#define FLASH_FMPRE2_R   (*((volatile uint32_t *)0x400FE208))
#define FLASH_FMPRE3_R   (*((volatile uint32_t *)0x400FE20C))
#define FLASH_FMPPE0_R   (*((volatile uint32_t *)0x400FE400))
#define FLASH_FMPPE1_R   (*((volatile uint32_t *)0x400FE404))
#define FLASH_FMPPE2_R   (*((volatile uint32_t *)0x400FE408))
#define FLASH_FMPPE3_R   (*((volatile uint32_t *)0x400FE40C))
```

图 6.21. 最常用闪存寄存器的宏。

图 6.21 显示了为与闪存相关的寄存器定义的最常用宏。用于闪存的最常用参数的宏在图 6.22 中显示。

结合为闪存寄存器和参数定义的这些宏，以及我们在第 6.6.1.11 节中讨论的操作序列，我们可以开始构建第一个项目，以擦除和编程闪存空间中的多个字。

### 6.7.1.1.3 构建用于对闪存编程多个字的项目

执行以下操作以创建新项目 DRAFLash：

- 1. 打开 Windows 资源管理器窗口，在 C:\ARM Class Projects\Chapter 6 文件夹下创建一个名为 DRAFLash 的新文件夹。
- 2. 打开 Keil® ARM-MDK\Version5，转到 Project|New uVision Project 菜单项以创建新的 µVision 项目。在打开的向导中，浏览到上面步骤 1 中创建的新文件夹 DRAFLash。在“文件名”框中输入 DRAFLash，然后单击“保存”按钮以创建此项目。
- 3. 在下一个向导中，您需要为该项目选择设备 (MCU)。展开三个图标：Texas Instruments、Tiva C Series 和 TM4C123x Series，然后通过单击从列表中选择目标设备 TM4C123GH6PM。单击 OK 关闭此向导。

```c
// FLASH Bit Field Macros
//////////////////////////////////////////////////
//////////////////////////////////////////////////

#define FLASH_FMC_WRKEY        0x44420000     // FLASH write key
#define FLASH_FMC_COMT         0x00000008     // Commit Register Value
#define FLASH_FMC_MERASE       0x00000004     // Mass Erase Flash Memory
#define FLASH_FMC_ERASE        0x00000002     // Erase a Page of Flash Memory
#define FLASH_FMC_WRITE        0x00000001     // Write a Word into Flash Memory
#define FLASH_FMC_WRIS         0x00000000     // PROGWRITE Into Flash Memory
#define FLASH_FCRIS_PRIS       0x00000002     // Programming Raw Interrupt Status
#define FLASH_FCRIS_ARIS       0x00000001     // Access Raw Interrupt Status
#define FLASH_FCIM_MMASK       0x00000002     // Programming Interrupt Mask
#define FLASH_FCMISC_MAMSK     0x00000002     // Access Interrupt Mask
#define FLASH_FCMISC_AMISC     0x00000001     // Programming Interrupt Mask Status & Clear
#define FLASH_FCMISC_AMISC     0x00000001     // Access Masked Interrupt Status & Clear
#define FLASH_FMC2_WRBUF       0x00000001     // Buffered Flash Memory Write
#define FLASH_FWBVAL_WFB_M     0xFFFFFFFF     // Flash Memory Write Buffer
#define FLASH_FWBN_DATA_M      0xFFFFFFFF     // Data Memory Write Buffer
```

图 6.22. 最常用闪存参数的宏。

- 4. 接下来将打开软件组件向导，您需要使用此向导为项目设置软件开发环境。展开两个图标：CMSIS 和 Device，并在 Sel. 列中勾选 CORE 和 Startup 复选框，然后单击 OK 按钮，因为构建项目需要这两个组件。

执行以下操作以创建新源文件 DRAFlash.c：

- 1. 在“项目”窗格中，展开 Target 文件夹，右键单击 Source Group 1 文件夹，然后选择 Add New Item to Group 'Source Group 1'。
- 2. 选择 C 文件 (.c)，在 Name: 框中输入 DRAFlash，然后单击 Add 按钮将此源文件添加到项目中。
- 3. 将图 6.23 中显示的代码输入到此源文件中。
- 4. 现在转到 Project\\Build\\target 菜单项以获取项目映射文件 DRAFlash.map。我们需要此映射文件的原因是确定闪存块中擦除和写入数据的起始地址。因为为了运行我们的项目，项目映像文件稍后也将下载到此闪存中。因此，我们必须确保尝试擦除和写入的闪存块不是项目映像文件将被下载到的同一块。

```c
// DRAFlash.c - Main Application File
//////////////////////////////////////////////////
//////////////////////////////////////////////////

#include <stdint.h>
#include <stdbool.h>
#include "tm4c123gh6pm.h"

int main(void)
{
}
```

图 6.23. 源文件 DRAFlash.c 的初始代码。

