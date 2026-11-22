

![](img/29c1e26d256d271a32813b5132218e81_450_0.png)

图 6.38. 存储在数据数组 prData[] 中的 18 个只读数据。（经 ARM® Limited 许可复制。版权所有 © ARM Limited。）

当项目在断点处停止时，单击 Call Stack + Locals 窗口将其打开。然后单击其前面的加号展开 prData 数组。您可以发现所有 18 个数据字已被读出并存储在此数组中，如图 6.38 所示。

与我们在用户头文件 DRAEEPROMwoll.h 的写数据数组 pwData[] 中初始化的 18 个数据字相比，您可以发现所有 18 个数据字都已写入 EEPROM 空间，并成功读出并存储在此读数据数组 prData[] 中。

现在让我们使用中断驱动方法来处理类似的 EEPROM 数据写入和读取操作。

## 6.7.4.2 使用 DRA 方法（中断驱动）对 EEPROM 进行编程

如我们在第 6.7.2.2 节中讨论过的，只有数据写入完成才能向 NVIC 控制器产生一个中断，以通知处理器数据已写入 EEPROM。对于中断数据写入操作，其执行方式与向 EEPROM 进行轮询数据写入类似。区别在于，您不需要检查 EEDONE 寄存器中的 WORKING 位，而是需要通过将 INT 位（bit[0]）设置为 1 来启用 EEPROM 中断寄存器（EEINT）。当 EEDONE 寄存器中的 WORKING 位从 1 变为 0 时，会产生写入完成中断。您需要在中断处理程序 FLASH_Handler() 内检查 Flash Controller Raw Interrupt Status（FCRIS）寄存器中的 ERIS 位（bit[2]），以确认该中断是由该 EEPROM 写入完成动作触发的，因为闪存和 EEPROM 在 TM4C123GH6PM MCU 系统中使用相同的中断向量。

由于本项目与上一个项目非常相似，我们只需对项目 DRAEEPROMpoll 进行小幅修改，即可创建新项目 DRAEEPROMInt。

在 C:\ARM Class Projects\Chapter 6 文件夹下创建一个新文件夹 DRAEEPROMInt，然后在 Keil® ARM-MDK uVision5 IDE 中创建一个新项目 DRAEEPROMInt。创建头文件 DRAEEPROMInt.h 和源文件 DRAEEPROMInt.c，并将它们添加到上面创建的项目 DRAEEPROMInt 中。

将头文件和源文件 DRAEEPROMpoll.h 和 DRAEEPROMpoll.c 复制，并分别粘贴到 DRAEEPROMInt.h 和 DRAEEPROMInt.c 中。我们需要对头文件和源文件进行一些修改，以便在每个数据字写入 EEPROM 时产生中断，并在 EduBASE 培训板上点亮相关 LED（PBn）。

必要的修改包括以下内容：

- 1. 向头文件添加一些系统头文件和一些宏，因为我们需要这些来在数据写入 EEPROM 时执行中断功能。
- 2. 使用两个 API 库函数 IntRegister() 和 IntEnable() 注册闪存中断处理程序并启用闪存中断，以减少我们的编码工作量，因为 EEPROM 使用与闪存相同的中断向量和处理程序。
- 3. 启用 GPIO Port B 并将其低 4 位设置为数字输出引脚，因为低 4 个引脚 PB3~PB0 连接到 EduBASE 培训板上的 4 个 LED PB3~PB0。
- 4. 通过设置 EEPROM 中断（EEINT）寄存器中的 INT 位来启用 EEPROM 写入完成中断。该寄存器 EEPROM_EEINT 及其 bit[0] INT（EEPROM_EEINT_INT）的宏定义在系统头文件 hw_eeprom.h 中。
- 5. 通过向 FCMISC 寄存器中的 EMISC 位（bit[2]）写入 1 来清除任何先前的 EEPROM 中断。通过向 FCIM 寄存器中的 EMASK 位（bit[2]）写入 1 来启用或取消屏蔽 EEPROM 中断。这些宏定义在系统头文件 hw_flash.h 中。
- 6. 配置 EEPROM 中断处理程序，它与闪存中断处理程序 FLASH_Handler() 相同，通过检查 Flash Controller Raw Interrupt Status（FCRIS）寄存器中的 ERIS 位（bit[2]）来识别 EEPROM 中断。该寄存器 FLASH_FCRIS 和 ERIS 位 FLASH_FCRIS_ERIS 的宏定义在系统头文件 hw_flash.h 中。
- 7. 当第一个、第二个、第三个和第四个数据字写入 EEPROM 块时，点亮相关 LED PB0~PB3。
- 8. 在退出中断处理程序之前，将 FCRIS 寄存器中的 ERIS 位清除为 0，以便将来可以产生后续的 EEPROM 中断。这可以通过向 FCMISC 寄存器中的 EMISC 位（bit[2]）写入 1 来完成。FCMISC 寄存器 FLASH_FCMISC 和 EMISC 位 FLASH_FCMISC_EMISC 的宏定义在系统头文件 hw_flash.h 中。
- 9. 当所有数据字都已写入 EEPROM 时，通过重置 EEPROM 中断（EEINT）寄存器中的 INT 位来禁用 EEPROM 中断。

现在让我们逐一进行这些修改。首先从头文件开始。

## 6.7.4.2.1 修改头文件 DRAEEPROMInt.h

打开此头文件，并将带有灰色背景高亮显示并在图 6.39 中所示的代码添加到此文件中。让我们仔细看看这些新添加的代码。

- 两个系统头文件 interrupt.h 和 hw_flash.h 分别在第 9 行和第 10 行添加到此文件中。第一个头文件包含两个 API 函数 IntRegister() 和 IntEnable() 的定义。我们需要使用这两个函数来注册闪存中断处理程序并启用 FLASH/EEPROM 中断，原因是我们试图减少编码工作量，因为如果直接使用 DRA 方法访问每个相关寄存器来完成这些工作，将非常耗时且代码量大。第二个文件包含与闪存相关的控制寄存器的宏。

- 在第 14 行，我们定义了闪存的中断顺序号。事实上，您可以使用其他数字来定义闪存。通常，它应该大于 15。

- 第 15~17 行定义了三个与 GPIO Port B 相关的寄存器。由于我们不想包含系统头文件 tm4c123gh6pm.h，因为该文件与某些其他头文件（例如 hw_eeprom.h 和 hw_flash.h）之间存在一些冲突定义，因此我们直接在此处定义这些寄存器。

```
/////////////////////////////////////////////////
// DRAEEPROMInt.h - Header File for DRAEEPROMInt.c
/////////////////////////////////////////////////
#include <stdint.h>
#include <stdbool.h>
#include "inc/hw_flash.h"
#include "inc/hw_eeprom.h"
#include "driverlib/eeprom.h"
#include "driverlib/interrupt.h"
#include "inc/hw_flash.h"
#define SREEPROM 0x400FE558
#define HWREG(x) (*((volatile unsigned long *)(x)))
#define OFFSET_FROM_ADDR(x) ((x) >> 2)
#define GPIO_PORTB_DATA_R 0x00055FC
#define GPIO_PORTB_DIR_R 0x0005400
#define GPIO_PORTB_DEN_R 0x000551C
#define GPIO_PORTB_PCTL_R 0x000552C
#define GPIO_PORTB_AMSEL_R 0
void FLASH_Handler(void);
uint32_t EEPROMInt(uint32_t *pui32Data, uint32_t ui32Addr, uint32_t ui32Count);
void EEPROMRead(uint32_t *pui32Data, uint32_t ui32Addr, uint32_t ui32Count);
uint32_t pwData[] = {0x12345678, ...};
```

- 两个全局变量 EEIntFlag 和 wCount 在第 18 行声明并初始化。第一个变量用作函数 EEPROMWrite() 内 while() 循环的循环条件，以等待字写入完成中断发生。wCount 用于在 EEPROM 中断处理程序内识别哪个数据字已写入 EEPROM，以便点亮相关 LED。

- 中断处理程序 FLASH_Handler() 在第 19 行声明。我们将稍后在此处理程序内开发代码来处理和处理任何与 EEPROM 相关的中断。

## 6.7.4.2.2 修改源文件 DRAEEPROMInt.c

打开源文件 DRAEEPROMInt.c 并执行以下修改。此源文件中仅需要在三个部分进行修改：

- 1. 将 main() 函数体中的变量 uiCount 改为 4，因为我们只需要写入 4 个数据字。
- 2. 通过添加一些新代码来修改函数 EEPROMWrite()。
- 3. 向中断处理程序 FLASH_Handler() 添加新代码以响应中断。

打开函数 EEPROMWrite()，并将图 6.40 所示的代码添加到此函数中。新添加的代码已用灰色背景高亮显示。让我们仔细看看这些新添加的代码，了解它们的工作原理。

- 两个 API 函数 IntRegister() 和 IntEnable() 在第 4 行和第 5 行执行，以注册闪存中断处理程序 FLASH_Handler() 并启用闪存中断。

```
uint32_t EEPROMWrite(uint32_t *puData, uint32_t uiAddr, uint32_t uiCount)
{
  uint32_t uiStatus;

  //enable NVIC INT FLASH_Handler:
  IntEnable(INT_FLASH);

  HWREG(NVIC_ST_CTRL | NVIC_ST_CTRL_CLK_SRC) = 0x02;   // enable clock to Port B
  HWREG(GPIO_PORTB_DIR) |= 0x0F;   // set PB0 - PB3 as output pins
  HWREG(GPIO_PORTB_DEN) |= 0x0F;   // enable PB0 - PB3 as digital function

  // wait for WORKING bit clear
  do {uiStatus = HWREG(EEPROM_EEDONE);}while(uiStatus & EEPROM_EEDONE_WORKING);
  HWREG(EEPROM_EEOFFSET) = 0;
  HWREG(EEPROM_EEOFFSET) = EEPROMBlockFromAddr(uiAddr);
  HWREG(EEPROM_EEOFFSET) = 0xFF; // EEPROM_EEADDR(uiAddr);
  HWREG(EEPROM_EEINT) = EEPROM_EEINT_INT;   // enable the EEPROM interrupt
  HWREG(FLASH_FCMISC) = FLASH_FCMISC_ERISC;   // clear any previous ERIS interrupt
  HWREG(FLASH_FCMISC) = FLASH_FCMISC_WRISC;   // unmask bit[2](ERIS) in the FCM register

  while(uiCount)
  {
    EEIntFlag = 1;   // increment EEIntFlag by 1
    HWREG(EEPROM_EERDWR) = *puData;   // write the data into EEPROM
    while(!EEIntFlag) ;   // wait for the data write complete interrupt
    puData++;   // update data pointer to next data
    uiCount--;   // update the data count
    HWREG(EEPROM_EEOFFSET)++;   // increment EEPROM offset to point to the next word
    { HWREG(EEPROM_EEOFFSET) = 0; }
    HWREG(EEPROM_EEINT) = 0x0;   // disable the EEPROM interrupt
  }
  return(HWREG(EEPROM_EEDONE));
}
```

图 6.40. 修改后的函数 EEPROMWrite()。

