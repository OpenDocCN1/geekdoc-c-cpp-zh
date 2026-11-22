

Startup_TM4C123.s，已添加到本项目中。使用此处理程序时，必须确保程序中使用的此处理程序名称与启动文件中定义的名称完全一致。否则，如果为该处理程序使用了不同的名称，可能会遇到一些编译错误。强烈建议使用此启动文件中定义的默认处理程序名称。参考此启动文件以获取要在程序中使用的处理程序名称。此中断的处理代码很简单，只需通过 GPIO 端口 B 的引脚 PB0 在 EduBASE Trainer 上打开 PB0 LED。

现在我们准备好编译、链接、下载并运行此项目，以通过 GPIO 端口 D 的引脚 PD3 测试中断功能。等等！在执行这些工作之前，请确保项目使用的环境满足编译器、链接器、下载 ICDI 和运行器的要求。

## 5.4.2.3 设置环境以编译和链接项目

要为本项目设置正确的环境，需要执行以下操作：

- 1. 包含项目中使用的所有头文件所需的路径。完成此工作有两种方法。第一种方法是通过 Project|Options for Target 'Target 1' 菜单的 C/C++ 选项卡包含系统头文件。由于我们使用了 tm4c123gh6pm.h 头文件，需要浏览到文件夹：C:\ti\TivaWare_C_Series-2.0.1.11577\inc，选择该头文件，并将其添加到 C/C++ 选项卡下的 Include Paths 框中。第二种方法是将此头文件复制并粘贴到 Windows 资源管理器中的项目文件夹 C:\ARM Class Projects\Chapter 5\GPIO1Int。第二种方法更好，因为此头文件已添加到项目中，使其可移植。

- 2. 打开 Project|Options for Target 'Target 1' 菜单中的 Debug 选项卡，确保正在使用的调试器在 Use 框中为 Stellaris ICDI。如果不是，从列表中选择它并单击 OK 按钮。

现在是时候编译、下载并运行项目了。在项目运行期间，按下 EduBASE Trainer 上的位置开关 SW2，将发生一个 PD3 高电平触发中断，并被定向到相关处理程序 GPIOPort_Handler。在处理程序内部，EduBASE Trainer 上的 PB0 LED 将被点亮。当释放 SW2 开关时，LED 将熄灭，因为它在代码的 while(1) 循环中被关闭。

## 5.4.3 使用 CMSIS 核心宏处理 NVIC 寄存器的 GPIO 中断

在本节中，我们将使用为 NVIC 中断控制寄存器定义的 CMSIS 核心宏来设置和配置一些 GPIO 端口和引脚，以执行中断生成、优先级检测、中断使能和中断处理过程。

在 5.2.3 节中，我们已简要讨论和介绍了为 NVIC 中断控制寄存器定义的 CMSIS 核心宏。有关这些宏定义的更多详细信息，请参阅表 5.5。

如在 5.4.1 节中讨论的那样，提供了两个软件包来支持用户使用 TM4C123GH6PM MCU 系统构建应用程序项目。TivaWare™ 软件包提供了两个系统头文件：tm4c123gh6pm.h 和 TM4C123GH6PM.h。在本节中，我们将使用头文件 TM4C123GH6PM.h 和

![](img/29c1e26d256d271a32813b5132218e81_331_0.png)

core_cm4.h，它们由 CMSIS Core 包提供，因为前者为所有 GPIO 端口提供所有结构定义，而后者为所有 NVIC 寄存器提供所有结构定义。

### 5.4.3.1 CMSIS 核心头文件中定义的常用数据结构

图 5.14 显示了一个框图，演示了使用 CMSIS 核心宏处理 NVIC 中断控制寄存器的 GPIO 中断。

两个重要寄存器 NVIC_PRI0_R 和 NVIC_EN0_R 用于控制相关的 GPIO 中断寄存器，以配置中断的优先级，并使选定的 GPIO 端口能够向处理器生成中断请求。

为了方便和帮助用户构建和开发其应用程序，TivaWare™ 软件包提供了另一个系统头文件 TM4C123GH6PM.h，用于为所有外设寄存器和 IRQ 编号定义一组特殊结构，以使用户的程序整洁简单。

这些结构是基于 TM4C123GH6PM MCU 系统中使用的所有外设（内部和外部外设）、NVIC 寄存器和系统控制寄存器，以一对一的关系定义的。这意味着每个外设都有一个对应的结构，并以以下方式定义：

- 首先，使用外设名称和该外设使用的所有寄存器和常量来定义每个外设的结构类型。
- 然后，将外设定义为外设结构类型的指针。

外设 WatchDog0 和 GPIOA 的结构类型示例分别在图 5.15 和 5.16 中显示。

定义外设的结构类型后，每个外设可以进一步定义为所定义结构类型的指针。图 5.17 显示了使用外设 GPIOA 结构类型 GPIOA_Type 将 GPIOA-GPIOF 定义为 GPIOA_Type 的指针的示例，每个端口的基地址不同。此处还显示了使用 WatchDog0_Type 结构类型将 WATCHDOG0 定义为该类型的指针。

使用外设结构类型将外设定义为该类型的指针的优点是，用户的程序代码可以大大缩短并

```c
typedef struct {
__IO uint32_t LOAD; /*!< WATCHDOG0 Structure */
__IO uint32_t VALUE; /*!< Watchdog Load */
__IO uint32_t CTL; /*!< Watchdog Control */
__IO uint32_t INTCLR; /*!< Watchdog Interrupt Clear */
__IO uint32_t RIS; /*!< Watchdog Raw Interrupt Status */
__IO uint32_t MIS; /*!< Watchdog Masked Interrupt Status */
__IO uint32_t RESERVED0[256]; /*!< Watchdog Masked Interrupt Status */
__IO uint32_t TEST; /*!< Watchdog Test */
__IO uint32_t RESERVED1[505]; /*!< Watchdog Test */
__IO uint32_t LOCK; /*!< Watchdog Lock */
} WATCHDOG_Type;
```

图 5.15. 结构类型示例—WATCHDOG_Type。

简化，因此使其易于编码和理解。例如，使用此定义，要访问外设内部的每个寄存器（例如 GPIOA），可以使用指针格式，以下代码行是有效的：

- GPIOA->DEN = 0x1;
- GPIOA->DIR = 0x2;
- GPIOA->DATA = 0x3;

```c
typedef struct {
__IO uint32_t RESERVED0[255]; /*!< GPIOA Structure */
__IO uint32_t DATA; /*!< GPIO Data */
__IO uint32_t DIR; /*!< GPIO Direction */
__IO uint32_t IS; /*!< GPIO Interrupt Sense */
__IO uint32_t IBE; /*!< GPIO Interrupt Both Edges */
__IO uint32_t IEV; /*!< GPIO Interrupt Event */
__IO uint32_t IM; /*!< GPIO Interrupt Mask */
__IO uint32_t RIS; /*!< GPIO Raw Interrupt Status */
__IO uint32_t MIS; /*!< GPIO Raw Interrupt Status */
__IO uint32_t IC; /*!< GPIO Interrupt Clear */
__IO uint32_t AFSEL; /*!< GPIO Alternate Function Select */
__IO uint32_t RESERVED1[55]; /*!< GPIO 2-mA Drive Select */
__IO uint32_t DR2R; /*!< GPIO 2-mA Drive Select */
__IO uint32_t DR4R; /*!< GPIO 4-mA Drive Select */
__IO uint32_t DR8R; /*!< GPIO 8-mA Drive Select */
__IO uint32_t ODR; /*!< GPIO Open Drain Select */
__IO uint32_t PUR; /*!< GPIO Pull-Up Select */
__IO uint32_t PDR; /*!< GPIO Pull-Down Select */
__IO uint32_t SLR; /*!< GPIO Slew Rate Control Select */
__IO uint32_t DEN; /*!< GPIO Digital Enable */
__IO uint32_t LOCK; /*!< GPIO Lock */
__IO uint32_t CR; /*!< GPIO Commit */
__IO uint32_t AMSEL; /*!< GPIO Analog Mode Select */
__IO uint32_t PCTL; /*!< GPIO Port Control */
__IO uint32_t ADCCTL; /*!< GPIO ADC Control */
__IO uint32_t DMACTL; /*!< GPIO DMA Control */
} GPIOA_Type;
```

图 5.16. 结构类型示例—GPIOA_Type。

```c
#define WATCHDOG0    ((WATCHDOG0_Type *) WATCHDOG0_BASE)
#define WATCHDOG1    ((WATCHDOG0_Type *) WATCHDOG1_BASE)
#define GPIOA        ((GPIOA_Type *) GPIOA_BASE)
#define GPIOB        ((GPIOB_Type *) GPIOB_BASE)
#define GPIOC        ((GPIOC_Type *) GPIOC_BASE)
#define GPIOD        ((GPIOD_Type *) GPIOD_BASE)
#define GPIOE        ((GPIOE_Type *) GPIOE_BASE)
#define GPIOF        ((GPIOF_Type *) GPIOF_BASE)
```

图 5.17. 使用结构类型定义外设的一些示例。

每个定义的含义，例如 `#define GPIOB ( ( GPIOA_Type * ) GPIOB_BASE )`，是将外设 GPIOB 定义为以 GPIOB_BASE 为起始地址的 GPIOA_Type 结构的指针。这样一来，外设宏 GPIOB 现在是一个结构（而非常量），它包含此外设涉及的所有寄存器。要访问此外设中的每个寄存器，应使用指针格式 →。此结构的起始地址是 GPIOB_BASE，也在此头文件中定义。

同样，所有外设的寄存器都可以通过使用这种指针定义以这种方式访问和初始化。

表 5.16 显示了使用普通外设寄存器宏访问寄存器与使用外设结构类型指针定义的外设宏之间的比较。可以发现，结构体类型指针定义的代码行更短，易于记忆和编程。

在 TM4C123GH6PM MCU 系统中，所有外设都已使用这种结构体类型指针格式定义。表 5.17 显示了最常用的外设结构体类型定义。所有这些结构定义都可以在 TivaWare™ 软件包提供的 CMSIS Cortex-M4 外设层头文件 TM4C123GH6PM.h 中找到。

### 5.4.3.2 TivaWare™ 系统头文件中定义的 IRQ 编号

除了所有外设及其相关寄存器外，系统头文件 TM4C123GH6PM.h 还包含所有异常和中断的宏定义，特别是 TM4C123GH6PM 系统中使用的所有异常和中断的 IRQ 编号定义。

表 5.16. 普通定义与结构体定义在寄存器访问中的比较。

| 普通定义访问 | 结构体类型定义访问 |
|---|---|
| GPIO_PORTA_DATA_R = 0x001 | GPIOA->DATA = 0x1 |
| GPIO_PORTB_DATA_R = 0x001 | GPIOB->DATA = 0x1 |
| GPIO_PORTA_DIR_R = 0x001 | GPIOA->DIR = 0x1 |
| GPIO_PORTB_DEN_R = 0x001 | GPIOB->DEN = 0x1 |
| GPIO_PORTA_IS_R = 0x001 | GPIOA->IS = 0x1 |
| GPIO_PORTF_IEV_R = 0x001 | GPIOF->IEV = 0x1 |
| GPIO_PORT_ICR_R = 0x001 | GPIOE->ICR = 0x1 |

